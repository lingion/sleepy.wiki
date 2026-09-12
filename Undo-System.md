# 撤回系统

> 一句话 TL;DR:课表数据改错可一键退回。这页讲撤回的粒度、快照何时捕获、复合动作怎么并成一步,给普通用户和想改这套机制的开发者看。

## 工作方式:全库快照,单级撤回

撤回的核心是 `UndoManager`,一个进程内单例,只持有一个快照槽(`app/src/main/java/com/lingion/sleepy/data/undo/UndoManager.kt:33`)。每次改动写库之前,先把整个数据库的状态拍下来:全部课表、全部课程、默认表 id,装进 `UndoSnapshot`(`UndoManager.kt:9-13`)。

单级语义,两点直接推论:

- 撤回没有 redo。点撤回取走快照后槽即清空,不能「撤回的撤回」(`UndoManager.kt:18-19`、`UndoManager.kt:61-65`)。
- 快照只在内存里,不落盘。App 进程被杀,未撤回的改动就是终态(`UndoManager.kt:19`)。

恢复走的也是全库路径:`ScheduleRepository.restoreLastSnapshot()` 在一个 Room 事务里清空两张表、按「先课表后课程」的顺序重插快照(课程外键指向课表 id,顺序颠倒会触发约束异常)、再恢复默认表(`app/src/main/java/com/lingion/sleepy/data/repository/ScheduleRepository.kt:42-61`)。恢复结束后会刷新全部 widget 和课前提醒(`ScheduleRepository.kt:58`),并清理指向已消失课程的冲突层置顶偏好(`ScheduleRepository.kt:59`)。

## 撤回的粒度

粒度是「一次用户动作」,与底层写了几条 SQL 无关。具体到界面上的操作:

| 用户动作 | 撤回效果 | 捕获点 |
| --- | --- | --- |
| 加一门课 | 整门课消失 | `insertCourse`(`ScheduleRepository.kt:162-163`) |
| 编辑课程(改名/改时间/删时段) | 回到编辑前 | `applyDiff`(`ScheduleRepository.kt:281-282`) |
| 删课/删课程组 | 课和被回收的节位一起回来 | `deleteCourse`(`ScheduleRepository.kt:221-222`)、`deleteCourseGroup`(`ScheduleRepository.kt:231-232`) |
| 批量导入(覆盖或追加) | 整次导入一步退光 | 导入入口开批,见下节 |
| 复制课表 | 副本整表消失,不留空壳 | `duplicateTable` 开批(`ScheduleViewModel.kt:149`) |
| 建表/删表/改课表节次 | 表级回退 | `insertTable`(`ScheduleRepository.kt:75-76`)、`deleteTable`(`ScheduleRepository.kt:123-124`)、`updateTableRemappingCourses`(`ScheduleRepository.kt:98-99`) |

有一类动作明确不产生快照:切换当前课表(`setDefault`)。注释里的定语是「导航动作」,捕获它会让撤回按钮把用户切回上一张表,违背「撤回键不是返回键」的语义(`ScheduleRepository.kt:137-143`)。导入路径里建新表后的设默认,由同批内的插表/插课快照覆盖,不受影响(`ScheduleRepository.kt:140`)。

## 快照何时捕获:写前必拍

捕获逻辑收敛在 `ScheduleRepository.captureForUndo()`,读三样东西:全表、全课程、默认表 id(`ScheduleRepository.kt:33-39`)。规则是公开写方法执行前第一行就拍,这样快照永远是「改动前」的库态。当前共有 14 个公开写方法这么做(完整清单见下文测试一节)。

两个刻意的例外:

- `reclaimUnusedEdgeNodes` 删课后回收课表边缘节位时直接走 DAO,绕过捕获(`ScheduleRepository.kt:246-268`)。删课路径已经拍下了含完整 timeJson 的删前快照,撤回即回到删前,课程和节位一起复原,无需叠加中间快照(`ScheduleRepository.kt:241-245`)。
- 撤回动作自身不产生快照。恢复期间 `restoring` 标志为 true,`capture` 直接返回,防止 undo 生成新的 undo(`UndoManager.kt:39`、`UndoManager.kt:52-53`、`ScheduleRepository.kt:44-56`)。

## beginBatch:复合动作并成一步

建表加插课、导入里改表加插课,一次用户动作会连续触发多次 `capture`。批机制保证整个动作只保留第一拍:

```kotlin
UndoManager.beginBatch()
try {
    // 多次写库,每次写前的 capture 只保留第一次
} finally {
    UndoManager.endBatch()
}
```

`beginBatch` 递增 `batchDepth`;批内 `capture` 只在首拍生效(`batchCaptured` 标志),其余跳过(`UndoManager.kt:43-59`)。`try/finally` 收口是硬要求,分支里的 early return 也要退出批边界(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportSheet.kt:1290`、`ImportSheet.kt:1487`)。

批边界还有一条锚定规则:`beginBatch` 会把槽里的旧快照作废(0→1 时重置 `batchCaptured`,`UndoManager.kt:47`)。没有这条,上一个动作(比如刚复制完课表)留下的快照会被本批误当成起点,撤回会跳过本动作直接回到更早,刚复制的副本被连根拔(`UndoManager.kt:45-48` 注释)。

代码里现有三处开批:

- 导入应用:整个导入(可能含改表、插课、扩节次)是一个动作(`ImportSheet.kt:1290-1487`)。
- 复制课表:建副本表 + 复制全部课程一步回退,撤回不再留下空表壳(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleViewModel.kt:139-162`)。
- 加课保存:课程行落库 + 新建节位的 timeJson 写回是一个动作(`app/src/main/java/com/lingion/sleepy/ui/screen/edit/AddCourseScreen.kt:371-386`)。

## 撤回栈深度:1

没有栈。槽容量为 1,新快照覆盖旧快照(`UndoManagerTest.kt:21-29` 验证覆盖),`poll` 取走后为空(`UndoManagerTest.kt:9-18`)。连做两个动作,只能撤回第二个;再点一次,提示「没有可撤回的操作」(`app/src/main/res/values/strings.xml:53`)。

## UI 入口

撤回按钮在课表页顶栏左侧,紧挨切换课表按钮右边,图标 `Icons.AutoMirrored.Outlined.Undo`,文案「撤回」(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:422-430`、`strings.xml:52`)。

按钮随 `UndoManager.hasSnapshot` 显隐——槽里的 `mutableStateOf` 让 Compose 自动订阅,有快照才出现,没有就不渲染(`UndoManager.kt:34-35`、`ScheduleScreen.kt:422`)。点击后调 `viewModel.undoLastChange()`,内部走 `restoreLastSnapshot()`;无可撤回时弹 toast「没有可撤回的操作」(`ScheduleScreen.kt:155-161`、`ScheduleViewModel.kt:253-258`)。撤回成功后选中态交回默认表(`ScheduleViewModel.kt:256`)。

撤回按钮只存在于课表页。widget、导入页、编辑页都没有独立的撤回入口。

## 测试如何锁住这套契约

两个测试文件,互补:

`UndoManagerTest`(`app/src/test/java/com/lingion/sleepy/data/undo/UndoManagerTest.kt`)锁管理器行为,6 个用例:

- 单槽语义:poll 清空,二次 poll 为空(`UndoManagerTest.kt:9-18`)
- 新快照覆盖旧快照(`UndoManagerTest.kt:21-29`)
- `restoring` 抑制捕获(`UndoManagerTest.kt:32-41`)
- 批内多次 capture 只保第一拍(`UndoManagerTest.kt:44-56`)
- 上一动作的旧快照不被新批复用——批首拍必须锚定本动作开始前(`UndoManagerTest.kt:59-78`)
- 非批单写在新动作后必须重新捕获(`UndoManagerTest.kt:81-88`)

`UndoCaptureCoverageTest`(`app/src/test/java/com/lingion/sleepy/data/undo/UndoCaptureCoverageTest.kt`)锁仓库层覆盖,思路是扫 `ScheduleRepository.kt` 源码文本做断言(仓库测试环境无 Robolectric,Room 实例无法在 JVM 构造,沿用源码即契约的先例,`UndoCaptureCoverageTest.kt:14-17`):

- 14 个公开写方法(清单在 `UndoCaptureCoverageTest.kt:28-33`)方法体内必须出现 `captureForUndo()`,漏一个,对应动作的撤回按钮就消失一次(`UndoCaptureCoverageTest.kt:45-51`)
- `applyDiff` 的捕获必须发生在第一次 DAO 写之前,保证快照是改动前时点(`UndoCaptureCoverageTest.kt:54-65`)

给贡献者:新增任何写库的公开方法,把它加进 `mustCapture` 清单并在方法体首行调 `captureForUndo()`;一次动作写多步时,在 UI 层用 `beginBatch`/`endBatch` 包住,`try/finally` 收口。

## 相关页面

- [课表主页](Schedule-Screen)
- [导入导出](Import-Formats)
- [课程数据模型](Course-Model)

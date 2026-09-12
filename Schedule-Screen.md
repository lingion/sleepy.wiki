# 课表页总览

> 一句话 TL;DR:课表页是 App 首页,这页讲顶栏从左到右每个元素、课表切换弹窗、周视图/网格切换器、视图记忆契约、时间显示模式与两种空态。

本文基于 v1.0.54(versionCode 58)。

课表页是启动默认 Tab(`app/src/main/java/com/lingion/sleepy/MainActivity.kt:191`)。页面按数据状态分三支:无课表、有表无课、正常课表(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:117-143`)。正常形态自上而下是顶栏、视图切换器、周次 Pager。周视图与网格的内部渲染见 [周视图](Week-View) 与 [网格视图](Grid-View)。

## 顶栏

顶栏是一条 surface 背景的 Row,内边距水平 12dp、垂直 6dp(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:400-405`)。整体用 Box 叠加布局:翻周三件套居全宽正中,左右操作区绝对定位在两缘(`ScheduleScreen.kt:407-414`)。

```text
+------------------------------------------------------------------+
| [课表][撤回]     ‹    第 3 周    ›     [加课][分享]              |
+------------------------------------------------------------------+
```

所有圆钮共用 `WeekNavButton`:32dp 圆形、surfaceContainerHigh 底、内边距 6dp、图标 onSurfaceVariant 色(`ScheduleScreen.kt:546-568`)。从左到右:

1. **课表切换**(CalendarMonth 图标):点开课表切换弹窗,见下文(`ScheduleScreen.kt:417-421`)。
2. **撤回**(Undo 图标):仅当 `UndoManager.hasSnapshot` 为 true 才渲染(`ScheduleScreen.kt:422-429`)。快照槽本身是 Compose state,有无快照直接驱动按钮显隐(`app/src/main/java/com/lingion/sleepy/data/undo/UndoManager.kt:35,41`);仓库每个写方法执行前拍全库快照(`app/src/main/java/com/lingion/sleepy/data/repository/ScheduleRepository.kt:31-40`),复合动作批内只保首个(`UndoManager.kt:52-59`)。快照单级、不落盘,进程被杀即失效(`UndoManager.kt:15-18`)。点撤回调 `undoLastChange()`,无可撤回时 Toast「没有可撤回的操作」(`ScheduleScreen.kt:154-161`;`app/src/main/res/values/strings.xml:53`)。撤回细节见 [撤回系统](Undo-System)。
3. **‹ › 翻周箭头**:调 `changeWeek(±1)`,范围钳制在 1..maxWeek,越界直接忽略(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleViewModel.kt:243-247`)。主体是 HorizontalPager,页数等于 maxWeek:手势滑动写回 ViewModel(`ScheduleScreen.kt:217-221`),箭头与胶囊操作用 `scrollToPage` 同步 Pager(`ScheduleScreen.kt:224-229`)。每页独立过滤该周课程并算节假日灰显天(`ScheduleScreen.kt:236-254`)。
4. **「第 N 周」胶囊**:见下小节。箭头与胶囊间距 8dp(`ScheduleScreen.kt:438,520`)。
5. **加课**(Add 图标):进添加课程编辑页(`ScheduleScreen.kt:530-534`)。
6. **分享**(IosShare 图标):弹「分享课表」底部弹窗(`ScheduleScreen.kt:536-540`;`app/src/main/java/com/lingion/sleepy/ui/component/ShareScheduleSheet.kt:52-57`),列 WakeUp JSON / 分享文本 / ICS / Sleepy 原生格式四个导出条目,条目间 0.5dp 分隔线,点中即走系统分享(`ShareScheduleSheet.kt:64-147`)。

### 「第 N 周」胶囊

胶囊显示当前浏览的周次(`strings.xml:31`)。配色随位置变化:在实际周为 primaryContainer 实底加 onPrimaryContainer 文字;否则底色降到 60% 不透明(alpha 0.6)、文字转 primary 色(`ScheduleScreen.kt:452-456`;alpha 档位 `app/src/main/java/com/lingion/sleepy/ui/theme/Theme.kt:336`)。点击行为二选一:在实际周弹选周菜单,不在则一键跳回实际周(`ScheduleScreen.kt:457-465`)。「实际周」由 `DateUtils.currentWeek(startDate)` 实时计算,与用户翻到哪周无关(`ScheduleScreen.kt:393-397`)。

学期未开始或已结束时,胶囊变成「学期未开始 · 第 N 周」或「学期已结束 · 第 N 周」,周数随翻周实时变化(`ScheduleScreen.kt:443-451`;`strings.xml:625-627`)。三态判定在 `DateUtils.semesterStatus`(`app/src/main/java/com/lingion/sleepy/util/DateUtils.kt:20-28`)。

### 选周菜单

在实际周点胶囊弹 DropdownMenu:宽 280dp、surfaceContainerHighest 底色(`ScheduleScreen.kt:470-476`),标题「跳转到周次」(`strings.xml:731`),FlowRow 平铺 1..maxWeek 的 40dp 圆形周数块,当前浏览周 primary 实底加粗(`ScheduleScreen.kt:485-513`)。

## 课表切换弹窗

顶栏最左的日历图标触发 `showTableSwitcher`(`ScheduleScreen.kt:147,153`),弹出 `TableSwitcherDialog`:AlertDialog,标题「切换课表」(`strings.xml:51`),列表限高 360dp 可滚动、行距 4dp(`ScheduleScreen.kt:329-341`)。

- 当前表:整行 primaryContainer 底、onPrimaryContainer 文字,行尾 18dp 对勾图标(`ScheduleScreen.kt:343-367`)。
- 其他表:surfaceContainer 底,表名最多两行,行内边距垂直 10dp、水平 8dp(`ScheduleScreen.kt:350-359`)。
- 点任意行立即切换并关闭弹窗(`ScheduleScreen.kt:349,188-191`)。

切换走 `selectTable`:选中表写入会话态并复位周记忆,浏览周落回新表的实际周(`ScheduleViewModel.kt:119-123`);同时把该表设为数据库默认表,桌面组件跟随刷新(`ScheduleViewModel.kt:124-132`)。设默认表不拍撤回快照——切表按导航动作处理,否则撤回键亮起、点一下会把用户切回原表(`ScheduleRepository.kt:137-143`)。

## 周视图 / 网格切换器

顶栏下方一条全宽 SegmentedSwitcher(外边距水平 16dp、垂直 8dp,`ScheduleScreen.kt:196-204`),两个选项来自 `ViewMode` 枚举:`Full` =「周视图」、`Cards` =「网格」(`ScheduleScreen.kt:80-83`;`strings.xml:421-422`)。

视觉规格:高 42dp;容器 14dp 圆角、surfaceContainer 底、内边距 4dp;选中段 thumb 是 secondaryContainer 色块、12dp 圆角(`app/src/main/java/com/lingion/sleepy/ui/component/SegmentedSwitcher.kt:96-125`)。容器底色可通过 `containerColor` 参数覆盖——课表页直接铺在页面背景上用默认值,嵌进同色卡片时传 surfaceContainerHighest 降一级保对比(`SegmentedSwitcher.kt:59-69`)。

切换动画:单个 thumb 由物理弹簧从旧段滑到新段,无回弹、高硬度,约 150ms 收束(`SegmentedSwitcher.kt:75-86`;弹簧参数 `app/src/main/java/com/lingion/sleepy/ui/component/SleepyMotion.kt:11-14`)。文字逐字符上色:thumb 像素区间与每个字符矩形求横向交集,按覆盖率在未选中色/选中色间插值,色块边缘扫过哪个字,那个字才变色(`SegmentedSwitcher.kt:139-161,206-236`)。字符矩形来自 `getBoundingBox` 逐字取值并缓存(`SegmentedSwitcher.kt:239-247`),布局未就绪时退化为整词变色(`SegmentedSwitcher.kt:217`)。thumb 位移在布局阶段读弹簧真值,亚像素余数交 `graphicsLayer` 补偿,高刷屏上无整数跳格(`SegmentedSwitcher.kt:111-125`)。

## 视图模式的会话内记忆

切换器选中态由 MainActivity(AppRoot 会话层)持有,与当前 Tab 同级(`MainActivity.kt:222-230`)。契约两条:

- 启动只读一次「启动默认视图」偏好(`KEY_START_VIEW`,值 "full"/"cards",默认 full)作为初始视图(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:58,383-384`)。
- 会话内手动切换只写内存,不回写偏好;下次启动仍按设置页选的默认视图(`MainActivity.kt:222-225`)。

状态提在这层的原因:加课/编辑课程 overlay 与切 Tab 都会把 ScheduleScreen 整页移出组合树,页内 remember 会销毁,只有 AppRoot 级状态能活过往返(`MainActivity.kt:222-224`)。切换回调经 `onViewModeChange` 上抛(`ScheduleScreen.kt:200`;`MainActivity.kt:409-410`)。

## 课程时间显示模式

设置页「课程时间显示」二选一:「节次」(默认)或「时间」(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/GeneralSettingsScreen.kt:160-173`;`AppPrefs.kt:226-231`;`strings.xml:327-330`)。课表页进入时读一次(`ScheduleScreen.kt:107`),设置改动同时刷新桌面组件(`GeneralSettingsScreen.kt:169`)。

- 周视图(Full)消费该设置:`displayMode == "time"` 时课程行左栏渲染「08:00-⏎08:45」时间段(连字符后折行,标签宽 42dp),否则渲染「第 N 节」短标签(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:1090-1127`)。时间段由 `TimeTableUtils.courseTimeParts` 按节次表换算(`app/src/main/java/com/lingion/sleepy/util/TimeTableUtils.kt:91`)。
- 网格视图(Cards)不受该设置影响:CardsGridView 没有此参数(`CourseTableView.kt:104-125`),左栏时间格固定同时显示节号与时间(`CourseTableView.kt:403-418`)。

## 空态

### 还没有课表

一张表都没有时,页面只剩居中卡片:extraLarge 圆角、surfaceContainer 底(`ScheduleScreen.kt:615-627`),标题「还没有课表」,说明「前往「课表管理」导入,或手动创建第一张课表。」(`strings.xml:21-22`)。两个 56dp 高全宽按钮(`SleepyTheme.Buttons.ctaHeight`,`Theme.kt:347`):主按钮「导入第一张课表」进导入流,副按钮「手动创建第一张课表」走建表流(`ScheduleScreen.kt:642-658`)。此态没有加课入口——没有表载体,课程无处挂靠(`ScheduleScreen.kt:117-119`)。

### 有表无课

表存在但没课时,卡片标题「「表名」还是空的」,说明「往这张课表里加课,或导入新的课表」,按钮「手动添加课程」与「前往课表管理」(`ScheduleScreen.kt:570-613`;`strings.xml:732-733,24,23`)。数据侧行为:没有课表时不造占位表(`ScheduleViewModel.kt:72-77`);用户手动选过表后,数据变更不再把选中切回默认表(`ScheduleViewModel.kt:78-84`);首次加载落实际周,此后课程增删不重置你正在看的周(`ScheduleViewModel.kt:98-106`)。

## 相关页面

- [周视图](Week-View)
- [网格视图](Grid-View)
- [撤回系统](Undo-System)
- [通用设置](General-Settings)

> 源码:app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt · ScheduleViewModel.kt · app/src/main/java/com/lingion/sleepy/ui/component/SegmentedSwitcher.kt · CourseTableView.kt · ShareScheduleSheet.kt · SleepyMotion.kt · app/src/main/java/com/lingion/sleepy/MainActivity.kt · app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt · DateUtils.kt · app/src/main/java/com/lingion/sleepy/data/undo/UndoManager.kt · app/src/main/java/com/lingion/sleepy/data/repository/ScheduleRepository.kt

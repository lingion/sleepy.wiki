# Data Layer

> 本文基于 v1.0.54(versionCode 58)。课表数据住在一个 Room 库里:两张表、三条 Migration、一个 Repository 入口;轻量设置和旁路数据走 SharedPreferences。写给要动数据层的贡献者。

## Room 总览

数据库类 `AppDatabase`,version = 6,`exportSchema = false`(`app/src/main/java/com/lingion/sleepy/data/AppDatabase.kt:12-16`)。库文件名 `sleepy.db`(`AppDatabase.kt:23`),进程内单例,`AppDatabase.get(context)` 用双检锁惰性构建(`AppDatabase.kt:28-41`)。Room 库版本 2.7.0(`app/build.gradle.kts:120-123`,runtime + ktx + KSP compiler)。

`@Entity` 实体只有两个:

| 表 | 实体 | 列数 | 结构要点 |
| --- | --- | --- | --- |
| `courses` | CourseEntity | 23 | 自增主键 id;索引 tableId / day / (startWeek, endWeek);外键 tableId → time_tables.id,删课表 CASCADE 连带删课(`data/entity/CourseEntity.kt:13-24`) |
| `time_tables` | TimeTableEntity | 10 | 名称、学期起点 startDate、总周数 maxWeek、每日节数 nodesPerDay、节次时间 timeJson、颜色、isDefault、smartConfigJson、createdAt(`data/entity/TimeTableEntity.kt:11-44`) |

`SmartPeriodConfig`(`data/entity/SmartPeriodConfig.kt:22-29`)看着像第三张表,实际是 `@Serializable` 配置对象,序列化后存在 time_tables 的 smartConfigJson 一列里;自定义主题(CustomThemeStore)走 SharedPreferences。两者都不进 Room。

CourseEntity 的列分四组:身份(自增 id、groupId、tableId)、展示(课程名 courseName、教师 teacher、教室 room、备注 note、别名 alias)、时间与周次(day、startNode、step、startWeek、endWeek、type 四种周次类型、非常规标志 isIrregularNode / isIrregularTime 及其兼容列 ownTime、起止钟点 startTime / endTime)、样式(颜色 color、颜色模式 colorMode,另有 credit / level 两个兼容列)。字段语义与 WakeUp 原版 CourseBean 保持兼容,只去掉了冗余字段、补了显示用字段(`CourseEntity.kt:9-12`),逐字段说明见[课程数据模型](Course-Model)。

两个 DAO 的公开方法逐一列出。

CourseDao(`data/dao/CourseDao.kt`),共 21 个:

| 方法 | 说明 | 锚点 |
| --- | --- | --- |
| insert / insertAll | 插入,`OnConflictStrategy.REPLACE` | `CourseDao.kt:15-19` |
| update / updateAll | 单条 / 批量按 id 更新(updateAll 服务行级 diff) | `CourseDao.kt:21-26` |
| insertKeepId | 带非零 id 插入,已存在则覆盖 | `CourseDao.kt:32-33` |
| deleteByIds / deleteById | 按 id 批量 / 单条删 | `CourseDao.kt:36-40` |
| deleteByTableId | 清空某表全部课程 | `CourseDao.kt:42-43` |
| deleteByGroupId | 删同 groupId 全部行 | `CourseDao.kt:45-46` |
| deleteAll | 清空全表(撤回恢复用) | `CourseDao.kt:48-50` |
| getAll / getById | 全库课程 / 按 id 查 | `CourseDao.kt:52-57` |
| observeByTable | 某表课程 Flow,按 day, startNode, startWeek 排序 | `CourseDao.kt:59-60` |
| observeByTableAndDay | 某表某天课程 Flow | `CourseDao.kt:62-63` |
| getByTableAndDayOnce | 某表某天一次性读 | `CourseDao.kt:65-66` |
| getByTable / getByGroupId | 一次性读整表 / 读同组 | `CourseDao.kt:68-72` |
| countByTable / totalCount | 计数 | `CourseDao.kt:74-78` |
| replaceAll | `@Transaction`,整表先删后插(覆盖式导入) | `CourseDao.kt:81-85` |
| replaceGroup | `@Transaction`,同组先删后插 | `CourseDao.kt:88-92` |

TimeTableDao(`data/dao/TimeTableDao.kt`),共 12 个:

| 方法 | 说明 | 锚点 |
| --- | --- | --- |
| insert / insertAll | 插入(REPLACE)/ 整批重插(撤回恢复用) | `TimeTableDao.kt:14-19` |
| update | 单条更新 | `TimeTableDao.kt:21-22` |
| deleteById / deleteAll | 删单表 / 清空全表 | `TimeTableDao.kt:24-29` |
| getById / observeById | 按 id 一次性读 / Flow | `TimeTableDao.kt:31-35` |
| observeAll | 全部课表 Flow,按 createdAt 倒序 | `TimeTableDao.kt:37-38` |
| getAll | 全部课表一次性读 | `TimeTableDao.kt:40-41` |
| count | 计数 | `TimeTableDao.kt:43-44` |
| setDefault | 单条 UPDATE 把目标行设为唯一默认(`isDefault = (id = :id)`) | `TimeTableDao.kt:46-47` |
| getDefault | 读默认课表 | `TimeTableDao.kt:49-50` |

## 迁移链

迁移集中在 `data/Migrations.kt`,`ALL_MIGRATIONS` 聚合注册进构建器,当前共三条(`Migrations.kt:48`)。清单从 3 → 4 起步,更早版本没有登记条目。

每条的实际变更如下(SQL 逐条照抄源码):

```kotlin
// MIGRATION_3_4 (Migrations.kt:24-31)
ALTER TABLE courses ADD COLUMN colorMode INTEGER NOT NULL DEFAULT 0

// MIGRATION_4_5 (Migrations.kt:33-39)
ALTER TABLE courses ADD COLUMN isIrregularNode INTEGER NOT NULL DEFAULT 0
ALTER TABLE courses ADD COLUMN isIrregularTime INTEGER NOT NULL DEFAULT 0
UPDATE courses SET isIrregularTime = 1 WHERE ownTime = 1

// MIGRATION_5_6 (Migrations.kt:41-45, SQL 定义在 :51-53)
ALTER TABLE courses ADD COLUMN alias TEXT NOT NULL DEFAULT ''
```

三条全是 `ALTER TABLE ADD COLUMN`,旧行落默认值,升级后渲染行为不变。4 → 5 额外带一条 UPDATE:ownTime=1 的旧行回填 isIrregularTime=1,把旧「自定义时间」语义并入新标志(`Migrations.kt:16-19`)。5 → 6 的 SQL 抽成独立常量 `MIGRATION_5_6_STATEMENTS`,注释写明「单一事实来源」,迁移测试用 sqlite-jdbc 直接执行同一份(`Migrations.kt:50-53`)。

构建器里没有 `fallbackToDestructiveMigration`,不使用破坏性迁移。源码注释原文:「严禁 fallbackToDestructiveMigration — 任意版本升会清空用户课表;任何 schema 改动必须先在 Migrations.kt 登记,再升 version」(`AppDatabase.kt:36-37`)。配套流程写在 Migrations.kt 头注释:登记 Migration → 挂进 ALL_MIGRATIONS → 推 version(`Migrations.kt:7-10`)。

## ScheduleRepository:封装与事务边界

UI 层只调 `ScheduleRepository`,不直接碰 DAO(`data/repository/ScheduleRepository.kt:15-19`)。单例挂在 `SleepyApp`:`val database`、`val repository` 两个 lazy 属性(`SleepyApp.kt:26-27`)。

封装的职责有四块:读方法透传 DAO(观察类返回 Room Flow,一次性读返回 List);写方法统一在第一行调 `captureForUndo()` 拍改动前全库快照(`ScheduleRepository.kt:33-39`);写完统一调 `onDataChanged()` 刷全部 widget 并重排课前提醒(`ScheduleRepository.kt:326-334`);删课、删组、覆盖导入、撤回恢复四条路径再调 `pruneDefaultTopPrefs()`,清掉指向已消失课程的冲突置顶偏好(`ScheduleRepository.kt:309-320`)。写方法共 14 个,唯一例外是 `setDefault`:切当前课表被定性为导航动作,拍快照会让撤回键变返回键(`ScheduleRepository.kt:137-143`)。

消费方只有一条路径:主界面的 ScheduleViewModel 持 `SleepyApp.get().repository`(`ui/screen/schedule/ScheduleViewModel.kt:46`),桌面组件的 WidgetTableResolver 同样经单例取数(`widget/WidgetTableResolver.kt:19`),谁也不自带 SQL。

事务边界分两层:

- DAO 层 `@Transaction` 两处,都是先删后插的原子复合:`CourseDao.replaceAll`(整表覆盖导入,`CourseDao.kt:81-85`)和 `CourseDao.replaceGroup`(整组替换,`CourseDao.kt:88-92`)。
- `db.withTransaction` 两处:撤回恢复 `restoreLastSnapshot` 在单个事务里清空两表、按「先课表后课程」顺序重插(courses 的外键指向 time_tables.id,顺序颠倒会触发外键约束异常),最后恢复 default 表(`ScheduleRepository.kt:46-54`);教务直连导入 `JwImportViewModel.importAsNewTable` 把建表、设默认、落课程包进一个事务,注释写明「中途失败回滚,避免留下空课表」(`data/jw/JwImportViewModel.kt:602-633`)。

其余写方法是单条 DAO 调用,Room 自己保证单语句原子性,没有显式事务。复合动作(导入建新表等)由调用方用 `UndoManager.beginBatch()` 包住,批内多次 capture 只保留第一次,整个动作回退到同一时点(`undo/UndoManager.kt:20-31`);导入弹层、复制课表、编辑课程三处入口都这么包(`ui/screen/imports/ImportSheet.kt:1290`、`ui/screen/schedule/ScheduleViewModel.kt:149`、`ui/screen/edit/AddCourseScreen.kt:375`)。

课程编辑保存走行级 diff:`RowKeyDiffer.diff` 按 groupId 分桶、桶内用 RowKey(day、startNode、step、startWeek、endWeek、type、room、teacher 八字段)比对,产出 DiffResult 的插入/更新/删除三类(`data/diff/RowKeyDiffer.kt:23-73`、`data/diff/RowKey.kt:14-23`),`applyDiff` 按「删 → 改 → 插」落库并回收边缘节点(`ScheduleRepository.kt:281-289`),编辑页保存入口把现况行喂给 diff 再交 repo(`AddCourseScreen.kt:362-363`)。细节见[课表编辑](Edit-Table)。

## timeJson:存表字段 JSON 的取舍

课表作息(timeJson)存成 time_tables 的一个 TEXT 列,内容是节次时间数组:`[{"node":1,"start":"08:00","end":"08:45"}, ...]`(`util/TimeTableUtils.kt:6-13`)。字段默认值直接委托 `TimeTableUtils.DEFAULT_TIME_JSON`,实体注释写明目的是「保持与 UI 渲染 / 解析器**单一来源**」(`TimeTableEntity.kt:26-30`);TimeTableUtils 侧同一段常量的注释称它为 timeJson 的「**唯一权威默认值**」,实体构造、解析、渲染都从这里走(`TimeTableUtils.kt:21-27`,默认 12 节、45-50 分钟)。存 JSON 而非拆成节次表的取舍,源码没有专门注释陈述理由,可从实现落点读出几点:

- 作息跟着课表走。每张表自带一份,不同课表可以有不同的节次划分;不存在全局作息表,也没有第二张 schema 要维护。
- 数组可变长。默认 12 节,用户能加边缘节次(第 0、-1、N+1 节);删课、删组后仓库扫描全表,回收无人引用的边缘节点,回写仍走 `tableDao.update`(`ScheduleRepository.kt:246-268`)。
- 改作息联动课程。`updateTableRemappingCourses` 在 timeJson 变更时重排全部课程:普通课按新旧表重算节次编号,ownTime 课按钟点反算,映射不上的保持原节次(`ScheduleRepository.kt:98-121`)。
- 自动模式不直接写 timeJson。智慧节次配置存 smartConfigJson,空串表示该表走手动模式(`TimeTableEntity.kt:38-41`);由 SmartPeriodConfig 推导出节次后再参与计算。
- 解析有容错。`parseNodes` 整体 try/catch,坏 JSON 返回空列表、不向上抛异常(`TimeTableUtils.kt:44-55`)。

## AppPrefs:SharedPreferences 单文件

`util/AppPrefs.kt` 是 object 单例,全部读写落同一个 SharedPreferences 文件 `sleepy_prefs`(`AppPrefs.kt:22-23`)。头注释写明动机:「App 级别轻量设置 — 避免引入 DataStore 依赖」(`AppPrefs.kt:18-21`)。key 常量 45 个,从主题模式、提醒开关到冲突样式、缩放系数、别名开关(`AppPrefs.kt:35-89`)。

读写形态:getXxx/setXxx 成对出现,setter 里用 `require` 校验合法值(如冲突样式只收 stack / fold / rail,`AppPrefs.kt:262-268`),落盘走 `apply()` 异步写。旧 key 的兼容有两个先例:三态主题模式(light / dark / system)上线后,旧布尔 KEY_DARK 保留为迁移源,无新 key 时才生效(`AppPrefs.kt:95-106`);冲突叠层/竖轨收窄量拆成两个独立 key 后,首次读取时把旧共用 key 的值各复制一份,旧 key 停写仅作迁移源(`AppPrefs.kt:270-296`)。

响应式更新走三条通道:

- `changeBus`:`MutableSharedFlow<String>`,replay = 1、extraBufferCapacity = 16、`DROP_OLDEST`(`AppPrefs.kt:29-34`)。网格缩放、周视图缩放、圆角比例、两栏开关、别名开关等 setter 落盘后 `tryEmit` 对应 key(如 `AppPrefs.kt:454-457`、`:470-476`、`:514-533`),UI 收集 changeBus 主动 recompose,不依赖 SharedPreferences 监听器(注释:主视图在 Compose 里读 prefs,没有显式订阅者就感知不到变更)。
- `conflictDefaultTop` 走 StateFlow:内存值为真相源,读取先查内存(`AppPrefs.kt:319-324`);写入同步换 StateFlow → 订阅方同一帧 recompose,再异步落盘 + 发 changeBus(`AppPrefs.kt:326-330`)。冷启动由 `primeConflictDefaultTop` 把磁盘 JSON 载入内存,幂等(`AppPrefs.kt:343-346`)。它存的是冲突簇置顶图层,JSON 形如 `{"day:startNode:step": layerRepId}`,编解码用 org.json,注释写明避免引第三方(`AppPrefs.kt:314-317`、`:361-379`)。
- `themeKeyFlow` 是第三种形态:`callbackFlow` 包一层 `OnSharedPreferenceChangeListener`,注册即发当前值,`distinctUntilChanged` 去重(`AppPrefs.kt:131-143`)。

同一文件还有第三个消费者:SleepyApp 启动时异步 touch 一次 sleepy_prefs 触发磁盘预载,不阻塞主线程(`SleepyApp.kt:42-46`)。

## 旁路存储两例

两条数据不进 Room:一条在 AppPrefs 管理界面之外,一条压根不在磁盘。

撤回快照不落盘。UndoManager 是进程内单例槽,存 tables + courses + defaultTableId 的全库快照,单级语义:撤回不可再撤回,App 进程被杀快照即失效;`restoring` 标志抑制恢复动作自身再生成快照(`data/undo/UndoManager.kt:16-32`)。数据层只在公开写方法执行前 capture、恢复时事务内重插,机制详见[撤回系统](Undo-System)。

节假日数据缓存在 sleepy_prefs 里。HolidayManager 从网络拉取法定节假日后,按 `holiday_entries_{年份}` + `_{年份}_loaded` 标记写进与 AppPrefs 同一个 SharedPreferences 文件,拉成功一次即落盘、进程重启仍有效(`util/HolidayManager.kt:30-31`、`:43-46`、`:59-68`),用户范围化覆盖段(编辑/新增/删除节日段)也存同一文件的 KEY_HOLIDAY_OVERRIDES(`AppPrefs.kt:88`、`:570-578`),详见[通用设置](General-Settings)。

## 数据流

单向:UI → ViewModel → Repository → DAO → SQLite。

- 读走 Flow 收集。ScheduleViewModel 组合 `repo.observeAllTables()` 与 `repo.observeCourses(tableId)` 驱动主界面(`ScheduleViewModel.kt:66-70`、`:92-94`),库一变,收集方拿到新列表,不手动 invalidate。
- 写走协程调 repo。repo 拍快照 → DAO 落库 → `onDataChanged()` 刷 widget、重排通知,一个方法链走完(`ScheduleRepository.kt:326-334`)。
- 桌面组件不在进程外另开数据面。WidgetTableResolver 从同一单例读表,失败静默降级(`widget/WidgetTableResolver.kt:19`、`:55`)。
- 破坏面收敛。两 DAO 之外没有别的 SQLite 访问路径,校验数据行为只需盯 data/ 这一个包;DAO 方法名即全部 SQL 面,前文两张表列尽。

写路径的撤回快照有一条硬契约:除 `restoreLastSnapshot` 自身,任何公开写方法第一行必须调 `captureForUndo()`,漏一行等于该操作不可撤回。14 个现存写方法都守住了这条线,`UndoCaptureCoverageTest` 用逐方法源码段检查锁住这个面,漏一个 capture 对应动作的撤回按钮就不亮(`app/src/test/java/com/lingion/sleepy/data/undo/UndoCaptureCoverageTest.kt:18-48`)。

## allowBackup 备份边界

Manifest 开了系统备份:`android:allowBackup="true"`,同时挂 `dataExtractionRules` 与 `fullBackupContent`(`app/src/main/AndroidManifest.xml:23-25`)。两份规则文件都只圈了两样东西:`sleepy.db`(database 域)和 `sleepy_prefs.xml`(sharedpref 域)(`app/src/main/res/xml/backup_rules.xml`、`data_extraction_rules.xml`,后者覆盖 cloud-backup 与 device-transfer 两通道)。边界由此划定:云备份和设备迁移带走的只有课表库加设置文件;`custom_themes`、`widget_bindings` 等其他 SharedPreferences 文件不在清单里,换机后需在 App 内重建。

## 相关页面

- [课程数据模型](Course-Model)
- [撤回系统](Undo-System)
- [课表编辑](Edit-Table)
- [架构总览](Architecture)

> 源码:app/src/main/java/com/lingion/sleepy/data/(AppDatabase.kt、Migrations.kt、dao/CourseDao.kt、dao/TimeTableDao.kt、entity/CourseEntity.kt、entity/TimeTableEntity.kt、entity/SmartPeriodConfig.kt、repository/ScheduleRepository.kt、undo/UndoManager.kt)、util/AppPrefs.kt、util/TimeTableUtils.kt、util/HolidayManager.kt、app/src/main/res/xml/backup_rules.xml、app/src/main/res/xml/data_extraction_rules.xml、app/src/main/AndroidManifest.xml

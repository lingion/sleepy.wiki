# 架构总览

> 一句话 TL;DR:Sleepy 用单 Activity + Jetpack Compose 承载全部界面,四 Tab 加 overlay 栈导航,数据沿 UI → ViewModel → Repository → Room 单向流动,桌面组件和通知读同一个仓库。写给想读代码、想提 PR 的贡献者。本文基于 v1.0.54。

代码基线 v1.0.54(versionCode 58,`app/build.gradle.kts:16-17`),单模块 `:app`,minSdk 26 / targetSdk 37。Kotlin 2.1.10,Compose BOM 2024.10.00 + Material 3,Room 2.7.0,WorkManager 2.9.1,jsoup 1.18.1(`README.md:330-344`)。`androidx.navigation` 依赖有声明(`app/build.gradle.kts:114`)但主界面没有用 Navigation Graph——导航是自己管的,见下文。

## 模块分层图

```
┌────────────────────────────────────────────────────────────┐
│ ui/  UI 层(Compose)                                        │
│   screen/   7 个页面域 32 个文件                            │
│     schedule/ today/ edit/ imports/ manage/ mine/ widget/  │
│   component/ 12 个通用组件(CourseTableView、弹窗、底栏)     │
│   theme/    5 套预设 + 深浅色 + 自定义配色推导              │
└────────────┬───────────────────────────────────────────────┘
             │ collectAsState(StateFlow)/ 方法调用
┌────────────▼───────────────────────────────────────────────┐
│ ViewModel 层(4 个)                                         │
│   ScheduleViewModel · WidgetManagementViewModel            │
│   WidgetEditViewModel · JwImportViewModel                   │
└────────────┬───────────────────────────────────────────────┘
             │ suspend 调用 / Flow 订阅
┌────────────▼───────────────────────────────────────────────┐
│ data/  数据层                                               │
│   repository/  ScheduleRepository — 唯一写入口              │
│   dao/         CourseDao · TimeTableDao(Room)               │
│   entity/      CourseEntity · TimeTableEntity               │
│   parser/      文本/文件导入导出(WakeUp/ICS/CSV/HTML…)    │
│   jw/          教务直连:43 个文件,30 个协议 parser         │
│   undo/        UndoManager(单级撤回快照槽)                │
│   diff/        行级 diff(RowKeyDiffer → DiffResult)       │
└──────┬──────────────────────────────┬──────────────────────┘
       │ SQLite                        │ 写后广播
┌──────▼──────────┐          ┌─────────▼────────────────────┐
│ sleepy.db(Room) │          │ widget/  37 个文件            │
│ 2 表 · v6 · 3 条 │          │ 10 个 receiver(5 类 × 2 尺寸)│
│ Migration        │          │ notification/ 提醒 + 流体云   │
└─────────────────┘          │ util/ 19 个工具类支撑全层     │
                             └──────────────────────────────┘
```

各层职责:

| 目录 | 职责 | 规模 |
|---|---|---|
| `data/entity/` `data/dao/` | Room 实体与 DAO,2 张表(courses、time_tables) | `AppDatabase.kt:13` |
| `data/repository/` | 所有写操作的唯一入口;写前拍撤回快照,写后刷桌面组件、重排提醒 | `ScheduleRepository.kt:20` |
| `data/parser/` | 7 种文本/文件格式的解析与导出 | `README.md:166-176` |
| `data/jw/` | 教务协议识别、HTML 解析、导入落库 | `JwParserRegistry.kt:65` |
| `ui/screen/` | 页面:schedule 2、today 1、edit 1、imports 10、manage 1、mine 12、widget 5 个文件 | 目录实测 |
| `ui/component/` | 课表视图、详情弹窗、PillNavigationBar、智能节次编辑器等 | 12 个文件 |
| `ui/theme/` | Default/Spring/Ocean/Peach/Slate 五套预设 + 自定义主题推导 | `ThemePresets.kt:37,119,201,283,365` |
| `widget/` | 桌面组件渲染、绑定存储、尺寸计算、配置与预览 | 37 个文件 + notification/ 2 |
| `util/` | AppPrefs(SharedPreferences)、冲突布局引擎、课程配色、日期周次、更新检查 | 19 个文件 |

util 侧关键工具类,职责以各文件头注释为准:

| 类 | 职责 |
|---|---|
| `ConflictLayoutEngine` | 同日冲突课程聚簇与图层排布,变体 NONE/STACK/FOLD/RAIL(`ConflictLayoutEngine.kt:6,22`) |
| `TimeTableUtils` | `timeJson` 节次时间表解析与查询,默认 12 节制的唯一权威默认值(`TimeTableUtils.kt:10-19, 22-27`) |
| `DateUtils` | 日期/周次计算,不依赖 Android Context(`DateUtils.kt:10-13`) |
| `HolidayManager` | 拉取法定节假日与补班日,App 内判断灰显(`HolidayManager.kt:12-24`) |
| `CourseColorUtil` | 课程底色单一来源:自定义色 → colorless 灰 → 黄金角撒 hue(`CourseColorUtil.kt:9-25`) |
| `PinyinMatcher` | 拼音首字母搜索匹配,零依赖(`PinyinMatcher.kt:5-8`) |
| `AppPrefs` | SharedPreferences 门面,进程内状态同步给 UI(`AppPrefs.kt:18-22`) |
| 其余 | `CourseDisplayUtil`、`WeekRangeOverlap`、`HighRefreshRate`、`UpdateManager`/`UpdateNotifier`、`LocaleHelper`、`FeedbackComposer`、`MarkdownBlocks`、`VersionUtils`、`ConflictDetailReporter`、`HolidayRange`、`UpdateInfo` |

## 单 Activity + Compose

全 app 常驻 UI 入口只有 `MainActivity` 一个,`launchMode="singleTask"`(`AndroidManifest.xml:38`),`configChanges="uiMode"` 让深浅色切换不触发重建。`onCreate` 装 Splash、开 edge-to-edge、处理深链 intent,然后 `setContent` 挂出整棵 Compose 树(`MainActivity.kt:104-139`)。

`Application` 是 `SleepyApp`,手工依赖注入,没有 Hilt/Koin。三个全局依赖全部 `by lazy`:`database`、`repository`、`notificationScheduler`(`SleepyApp.kt:26-30`),任何地方经 `SleepyApp.get()` 取用(`SleepyApp.kt:96-102`)。`onCreate` 预热 SharedPreferences、注册「回前台补流体云」、触发一次桌面组件刷新、排 WorkManager 15 分钟周期任务、后台预取节假日(`SleepyApp.kt:32-67`)。系统切深浅色时 `onConfigurationChanged` 再广播一次全部桌面组件刷新(`SleepyApp.kt:82-94`)。

## 四 Tab 与 overlay 导航

`MainActivity` 内部维护两套状态:当前 Tab 和 overlay 栈。

- **Tab 枚举**:Schedule / Today / Manage / Mine(`MainActivity.kt:171-176`),由 `PillNavigationBar` 呈现,底栏支持贴底和悬浮 Dock 两种形态(`MainActivity.kt:390-472`)。
- **overlay 栈**:12 个二级页枚举(AddCourse、AllTables、EditTable、Theme、General、Holiday、Export、Reminder、About、License、WidgetManagement、WidgetEdit,`MainActivity.kt:178-180`)。栈顶即当前页,`pushOverlay` 进、`popOverlay` 退;整个栈 `rememberSaveable`,旋转后原样恢复(`MainActivity.kt:200-211`)。
- **SaveableStateHolder**:被覆盖或切走的页面离开组合树,每个分支包进稳定 key 的 `SaveableStateProvider`,滚动位置和输入在返回时还原(`MainActivity.kt:239, 289`)。

返回键三层拦截:有 overlay 或编辑会话时只弹一层;其他 Tab 按返回先回课表页;课表页双击退出(2 秒内二按,期间 Toast 提示,`MainActivity.kt:250-278`)。编辑课程会话是例外:`CourseEntity` 装不进 Bundle,旋转恢复时丢弃编辑、退回主 Tab,避免把编辑误恢复成新增(`MainActivity.kt:280-287`)。

四个 Tab 各自的 composable:

| Tab | 入口 | 内容 |
|---|---|---|
| Schedule | `ScheduleScreen`(`MainActivity.kt:490`) | 周视图/卡片双视图(`ViewMode.Full/Cards`,`ScheduleScreen.kt:80-83`),HorizontalPager 翻周 |
| Today | `TodayScreen`(`MainActivity.kt:499`) | 当日课程列表 |
| Manage | `ManagementPage`(`MainActivity.kt:502`) | 导入、建表、加课、导出入口 |
| Mine | `MineScreen`(`MainActivity.kt:513`) | 统计与全部设置入口 |

Schedule 和 Today 共享 `AppRoot` 层创建的同一个 `ScheduleViewModel`(`MainActivity.kt:233`;`TodayScreen.kt:58`),切 Tab 不换数据源。

## 数据流:UI → ViewModel → Repository → Room

```
UI(Compose)
  │  读: viewModel.state.collectAsState()(ScheduleScreen.kt:95)
  │  写: 调 ViewModel 方法
  ▼
ScheduleViewModel(ScheduleViewModel.kt:44)
  │  MutableStateFlow<ScheduleState> 单一状态对象(ScheduleViewModel.kt:48-49)
  │  viewModelScope.launch 调 repo
  ▼
ScheduleRepository(ScheduleRepository.kt:20)
  │  写前 captureForUndo()(ScheduleRepository.kt:33)
  │  写后 onDataChanged():刷全部桌面组件 + 重排提醒(ScheduleRepository.kt:326-334)
  ▼
CourseDao / TimeTableDao → AppDatabase(Room v6)→ SQLite
```

读路径全程响应式。DAO 的 `observeByTable` 返回 `Flow`(`CourseDao.kt:60-63`;`TimeTableDao.kt:35-38`),Repository 包装成 `observeCourses`(`ScheduleRepository.kt:149`),ViewModel collect 进 StateFlow,Compose 侧 `collectAsState` 自动重绘。切表时先 cancel 上一个 collect 协程,防止两条流互写 state(`ScheduleViewModel.kt:54-59, 90-93`)。

写路径全部过 Repository,带两类机制:

- **撤回**:每个写方法先拍全库快照(tables + courses + 默认表 id),用户点撤回时 `restoreLastSnapshot` 回放(`ScheduleRepository.kt:33-56`)。快照槽是进程内单例、单级语义;复合动作(导入 = 建表 + 插课)用 `beginBatch` 只保首个快照(`UndoManager.kt:12-33`)。
- **行级 diff**:编辑保存时草稿与现况喂给 `RowKeyDiffer`,产出 `DiffResult(toInsert/toUpdate/toDelete)` 三列表,Repository `applyDiff` 落库(`DiffResult.kt:1-19`;`ScheduleRepository.kt:281`)。

数据库文件 `sleepy.db`(`AppDatabase.kt:23`),version 6,注册 3 条 Migration(3→4、4→5、5→6,`Migrations.kt:24,33,41`),构造时禁用 `fallbackToDestructiveMigration`——版本升级不得清空用户课表(`AppDatabase.kt:36-37`)。

## 教务适配层(data/jw)

教务直连入口 `JwImportActivity`,流程「学校选择 → WebView 登录抓 HTML → 解析 → 预览 → 落库」(`JwImportActivity.kt:65-73`)。抓取在 WebView 内完成,`JwImportViewModel` 只收 HTML 不做 HTTP(`JwImportViewModel.kt:29-38`)。

- 协议注册:`JwProtocol.kt` 定义全部 type 常量(`JwProtocol.kt:19-194`),`ALL_TYPES` 汇总有序清单(`JwProtocol.kt:210-216`),`JwParserRegistry.FACTORIES` 把 31 个 type 映射到 parser 工厂(`JwParserRegistry.kt:65-97`);`zf` 与 `zf_1` 共用 `JwOldZfParser`(`JwParserRegistry.kt:81-82`)。
- 解析器 30 个具体类,全部继承 `abstract class JwParser(val source: String)`(`JwParser.kt:21`),子类实现 `generateCourseList(): List<JwCourse>` 和置信度。HTML 协议未知时按 `TYPE_PRIORITY` 逐个候选试跑,按置信度和课程数裁决(`JwParserRegistry.kt:28-59, 100-110`)。
- 新增适配:写一个 `JwXxxParser`,在 type 常量、FACTORIES、TYPE_PRIORITY 三处登记。详见[教务直连导入](Jw-Import)。

## AndroidManifest:25 个组件

清单声明 25 个组件:7 个 activity、1 个 activity-alias、14 个 receiver、2 个 service、1 个 provider。权限 12 项(`AndroidManifest.xml:6-19`),含 INTERNET、POST_NOTIFICATIONS、SCHEDULE_EXACT_ALARM、RECEIVE_BOOT_COMPLETED;无定位、无通讯录、无第三方 SDK 声明。

### Activity 7 个 + alias 1 个

| 组件 | 声明位置 | 作用 |
|---|---|---|
| `.MainActivity` | `AndroidManifest.xml:34-45` | launcher 入口,singleTask |
| `.ui.screen.imports.ImportReceiverActivity` | `AndroidManifest.xml:68-72` | 接其他 app 用 ACTION_VIEW 打开的课表文件,读出文本透传给 MainActivity 弹导入预览 |
| `.OpenJsonAlias`(activity-alias) | `AndroidManifest.xml:74-102` | 上一个 Activity 的对外别名,注册 json/text/html/ics/csv/xml 等 10 种 MIME;拆别名避开 singleTask 与 VIEW intent 的 launchMode 冲突 |
| `.ui.screen.imports.JwImportActivity` | `AndroidManifest.xml:251-256` | 教务直连导入(WebView 登录) |
| `.widget.WeekGridPreviewActivity` | `AndroidManifest.xml:259-263` | 桌面组件预览截图 |
| `.widget.WidgetConfigureActivity` | `AndroidManifest.xml:272-278` | 桌面组件配置;`taskAffinity=""` 保证 launcher 的添加流程不被回滚 |
| `.widget.PinWidgetActivity` | `AndroidManifest.xml:281-286` | 透明壳,启动即 `requestPinAppWidget`(`PinWidgetActivity.kt:14-35`) |
| `.widget.WidgetRenderActivity` | `AndroidManifest.xml:289-293` | 渲染桌面组件 bitmap 供截图验证 |

### Receiver 14 个

10 个桌面组件 receiver 响应 `APPWIDGET_UPDATE`:Today / TodaySmall / WeekList / WeekListSmall / WeekView / WeekViewSmall / WeekGrid / WeekGridSmall / TwoDay / TwoDaySmall(`AndroidManifest.xml:105-223`)。5 类桌面组件各带小尺寸变体,清单集中在 `ALL_WIDGET_VARIANTS` 一张表,刷新广播从它派生,加新桌面组件只需登记一条(`WidgetVariantInfo.kt:19-30`)。

另 4 个服务通知链:`BootReceiver` 开机/覆盖安装后重排提醒(监听 `BOOT_COMPLETED` 和 `MY_PACKAGE_REPLACED`,`AndroidManifest.xml:226-233`);`DailyNotifyReceiver` 是每日提醒闹钟的目标(236-238);`BeforeClassScheduleReceiver` 午夜排次日课前提醒(241-243);`BeforeClassNotifyReceiver` 单节课到点通知(246-248)。闹钟经 `AlarmManager` 精确/非精确双路设置(`CourseNotificationScheduler.kt:234-236`)。

### Service 2 个 + Provider 1 个

- `FluidCloudService`:前台服务,`foregroundServiceType="specialUse"`,课前提醒窗口内持续更新进度条样式通知(`AndroidManifest.xml:299-302`;`FluidCloudService.kt:20-23`)。
- `ScrollStripService`:`RemoteViewsService`,内容超出 widget 高度时由它提供可滚动长图条带,带 `BIND_REMOTEVIEWS` 权限(`AndroidManifest.xml:305-308`)。
- `FileProvider`:导出文件分享(`AndroidManifest.xml:47-55`)。

桌面组件刷新双驱动:数据变更时 `WidgetUpdater.notifyDataChanged` 对全部 10 个 receiver 同步广播;WorkManager 每 15 分钟周期刷新(`WidgetUpdater.kt:24, 43, 73`)。

## 相关页面

- [页面与导航](Navigation)
- [教务直连导入](Jw-Import)
- [撤回系统](Undo-System)
- [技术栈](TechStack)

> 源码:`app/build.gradle.kts`、`app/src/main/AndroidManifest.xml`、`MainActivity.kt`、`SleepyApp.kt`、`data/AppDatabase.kt`、`data/Migrations.kt`、`data/repository/ScheduleRepository.kt`、`data/dao/CourseDao.kt`、`data/dao/TimeTableDao.kt`、`data/undo/UndoManager.kt`、`data/diff/RowKeyDiffer.kt`、`data/parser/ScheduleParser.kt`、`data/jw/JwParser.kt`、`data/jw/JwParserRegistry.kt`、`data/jw/JwProtocol.kt`、`data/jw/JwImportViewModel.kt`、`ui/screen/schedule/ScheduleViewModel.kt`、`widget/WidgetUpdater.kt`、`widget/WidgetVariantInfo.kt`、`widget/notification/CourseNotificationScheduler.kt`、`util/ConflictLayoutEngine.kt`、`util/TimeTableUtils.kt`、`util/HolidayManager.kt`、`util/CourseColorUtil.kt`、`util/AppPrefs.kt`(路径相对 `app/src/main/java/com/lingion/sleepy/`)

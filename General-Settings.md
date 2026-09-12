# 通用设置

> 本文基于 v1.0.54。讲「我的 → 通用」页:每个设置项的选项与默认值、改动后影响哪块界面、底层怎么存。读者:想调课表的用户 + 想改设置项的开发者。

入口在「我的」页的「通用」卡片,点开是全屏二级页(`MainActivity.kt:318`)。页面分四段:课程显示、桌面组件、画面、语言 / Language(`GeneralSettingsScreen.kt:153-664`)。

## 组件形态

整页 LazyColumn,间距 16dp,段与段之间有分隔线。设置项落在四种组件上,公共实现集中在 `ui/component/SettingsCards.kt`。

**折叠分组卡 `SettingsCard`**(`SettingsCards.kt:64`)。标题行常驻,右侧一个向下箭头;点击标题行整卡开合,箭头随 `animateFloatAsState` 从 0 度转到 180 度,内容用 `AnimatedVisibility` 做高度加淡入同拍展开。主页显示设置、冲突课程样式、显示星期、桌面组件设置四张卡都是这个形态。展开态跨页保真:离开再回来,哪几张卡开着还在,靠 `rememberSaveable` 配显式 Saver 存展开集合(`GeneralSettingsScreen.kt:91-96`)。

**平铺卡 `SettingsFlatCard` + 行内 SegmentedSwitcher**(`SettingsCards.kt:107`)。纯二选一或三选一的设置不折叠,标题占左,选项做成分段切换器贴在标题行右侧。切换器宽度用 `TextMeasurer` 实测最宽段文字算出,避免 CJK 单字宽陷阱;高度 36dp。课程时间显示、网格卡片副信息、启动默认页、底栏样式用它。

**开关行 `SettingToggleRow`**(`SettingsCards.kt:175`)。标签在左、副标题可选、Material 3 Switch 在右。

**滑杆**。主页显示设置里三根缩放/圆角滑杆左侧带百分比数值,值吸附到 5% 步进: `(it * 20).roundToInt() / 20f`(`GeneralSettingsScreen.kt:209`)。冲突样式的三根参数滑杆按 1dp 步进取整,只在松手(`onValueChangeFinished`)时写盘,拖动中只改界面暂存值(`GeneralSettingsScreen.kt:361`)。

单选项行 `DisplayModeOption`(`SettingsCards.kt:161`)带选中态勾号,用于冲突样式三选一和分栏标准二选一。

## 课程显示段

| 设置项 | 选项 | 默认值 | 键 |
|---|---|---|---|
| 课程时间显示 | 节次(`node`)/ 时间(`time`) | 节次 | `display_mode` |
| 网格卡片副信息 | 教室(`room`)/ 教师(`teacher`)/ 无(`none`) | 教室 | `grid_sub_info` |
| 启动默认页 | 周视图(`full`)/ 网格(`cards`) | 周视图 | `start_view` |
| 课程胶囊统一底色 | 开 / 关 | 关 | `course_colorless` |

- 课程时间显示决定课程时间文案形态:「第 N 节」或「HH:mm–HH:mm」。改完全局生效,含桌面组件。
- 网格卡片副信息控制周视图网格卡课程名下方那行显示什么;左栏已有节次,此处不再重复(`AppPrefs.kt:48`)。
- 启动默认页只影响冷启动进入哪个视图,课表页顶部随时可手动切换,手动切换不回写这个键(`AppPrefs.kt:58`)。
- 课程胶囊统一底色只作用于 App 内课程胶囊,把底色统一为中性色;不影响桌面组件,也不影响设置了自定义颜色的课程。同一张卡在桌面组件段有个镜像项,两者作用域互斥,见下文。

### 主页显示设置(折叠卡)

| 设置项 | 形态 | 范围 / 选项 | 默认值 | 键 |
|---|---|---|---|---|
| 网格视图缩放 | 滑杆(5% 步进) | 70%–130% | 100% | `grid_scale` |
| 周视图缩放 | 滑杆(5% 步进) | 70%–130% | 100% | `week_scale` |
| 卡片圆角 | 滑杆(5% 步进) | 0%–200% | 100% | `grid_corner_ratio` |
| 周视图两栏显示 | 开关 | — | 关 | `week_two_column` |
| └ 分栏标准 | 单选(两栏开启时才出现) | 按天对半分(`days`)/ 按课程数平衡(`balance`) | 按天对半分 | `week_two_column_mode` |
| 隐藏无课日 | 开关 | — | 关 | `week_hide_empty_days` |
| 周视图显示别名 | 开关 | — | 关 | `week_use_alias` |
| 网格视图显示别名 | 开关 | — | 关 | `grid_use_alias` |
| 网格视图表头显示日期 | 开关 | — | 关 | `show_date` |

- 两个缩放系数互相独立,联动项是字号、行高、间距、圆角、内边距整体等比;12 节连堂课表缩到 70% 可一屏放下。只影响 App 内对应视图,不碰桌面组件和列表视图(`AppPrefs.kt:447-449`)。
- 卡片圆角是比例系数,乘基准圆角(网格卡 12dp / 列表外框 16dp):0% 直角,100% 默认,200% 超圆;两个视图共用一个值(`AppPrefs.kt:467-468`)。
- 分栏标准:`days` 前半周左栏、后半周右栏,天数固定;`balance` 逐天放进当前更矮的栏,两栏高度接近,天的位置不固定(`AppPrefs.kt:478-481`)。
- 隐藏无课日在单栏和两栏下都生效,与两栏开关无关(`CourseTableView.kt:801`)。隐藏后按剩余天数平分两栏:6 天 = 3+3,奇数天多的一天落左栏。
- 别名开关只改「展示名」;详情、预览、通知、导出等身份场景永远用原名(`AppPrefs.kt:508`)。周视图、网格场景各一个开关,桌面组件的别名在桌面组件编辑页单独设。
- 表头日期是网格视图列头 + 桌面组件列头共用的开关。

### 冲突课程样式(折叠卡)

同一格子里课程撞车时,网格视图的三种摆法,详见 [冲突课程](Conflict-Courses):

| 样式 | 键值 | 专有参数(键 / 默认 / 量程) |
|---|---|---|
| 叠层偏移 | `stack` | 叠层偏移量 `conflict_stack_inset` / 7dp / 4–20dp |
| 折角揭示 | `fold` | 折角幅度 `conflict_fold_size` / 16dp / 8–28dp |
| 侧边竖轨 | `rail` | 右缘让宽 `conflict_rail_inset` / 7dp / 4–20dp |

默认侧边竖轨。设置卡里只显示当前选中样式对应的滑杆,三个参数各占一个键互不共享(`GeneralSettingsScreen.kt:349-425`)。这组设置只作用于 App 内网格视图,周视图与桌面组件对冲突课走横向分栏,不读这三个键。

### 显示星期(折叠卡)

周一到周日七个开关,多选,默认全开(`visible_days` 默认 `"1,2,3,4,5,6,7"`)。取消勾选的星期在课表页和桌面组件里一起隐藏。至少保留一天:试图关掉最后一天时开关直接不动——写入前有 `n.isNotEmpty()` 守卫(`GeneralSettingsScreen.kt:438`)。

课程显示段末尾还有一个「节假日课程灰显」入口行,点进独立的节假日设置页,本页不管它的内容。

## 桌面组件段

折叠卡「桌面组件设置」三个开关,加一个入口行:

| 设置项 | 选项 | 默认值 | 键 | 作用域 |
|---|---|---|---|---|
| 桌面组件统一课程底色 | 开 / 关 | 关 | `widget_colorless` | 仅桌面组件 |
| 周视图桌面组件分隔线 | 开 / 关 | 开 | `widget_separator` | 仅周视图桌面组件 |
| 桌面组件竖排标点优化 | 开 / 关 | 关 | `vert_punct_replace` | 仅桌面组件 |

统一底色有一条镜像对:App 内的「课程胶囊统一底色」与本卡的「桌面组件统一课程底色」各管一边,互不影响——前者只改 App 内课程胶囊,后者只改桌面组件底色;两者都不碰用户给单门课设置的自定义颜色。设置文案原文即此(`values-zh-rCN/strings.xml:356-358`)。

- 分隔线控制周视图桌面组件里纯文字课程名之间画不画分隔线。
- 竖排标点优化是实验功能:桌面组件课名竖排时,把（）《》等横排符号替换为 Unicode 竖排形态。

「管理桌面组件」入口行点进二级页,列出已放置在桌面的全部桌面组件,可逐个编辑。

## 画面段

| 设置项 | 选项 | 默认值 | 键 |
|---|---|---|---|
| 高刷新率 | 开 / 关 | 开 | `high_refresh_rate` |
| 底栏样式 | 贴底 / 悬浮 | 贴底 | `nav_dock` |

高刷新率开 = 把窗口 preferredDisplayModeId 钉在屏幕最高刷新率,流畅优先;关 = 跟随系统省电调度(`AppPrefs.kt:76`)。拨开关当场生效,走 `HighRefreshRate.apply(activity, on)`,不用重启(`GeneralSettingsScreen.kt:630`)。

底栏样式切换也当场生效:贴底是通栏,悬浮是底部留距的药丸 Dock。状态由 MainActivity 持有下传,底栏与设置页同一真值(`GeneralSettingsScreen.kt:639-641`)。

## 语言

设置页提供 5 个语言选项:`zh-CN` 简体中文(默认)、`zh-TW` 繁體中文、`en` English、`ja` 日本語、`es` Español(`GeneralSettingsScreen.kt:80-86`)。选中项高亮并带勾号。点选即写键 `language`,随后 Activity 立刻 `recreate()` 重建,整页当场换语言(`GeneralSettingsScreen.kt:677`)。

语言切换的底层是 `util/LocaleHelper.kt`。`MainActivity.attachBaseContext` 在每次 Activity 创建时调 `LocaleHelper.wrapDefault`,从 `AppPrefs` 读语言码并包一层 `ContextWrapper` 注入 Locale(`MainActivity.kt:77-79`);`recreate()` 走的正是这条路径。`wrap` 里除了 `setLocale`,还显式 `setLocales(LocaleList)` 和 `setLayoutDirection`,现代 Android 资源解析优先看 LocaleList,只设单一 locale 会在部分路径上被系统语言覆盖(`LocaleHelper.kt:28-58`)。五个语言码与 `Locale` 的映射在 `getLocale`(`LocaleHelper.kt:18-25`),未知码回退系统默认。无论选哪种语言都强制 wrap,所以系统语言永远影响不了 App 内文案(`LocaleHelper.kt:61-69`)。

## 联动效应

改设置后有两类即时生效路径:App 内界面靠 changeBus 重组(见下节),桌面组件靠主动广播。本页 `refreshWidgets()` 内部调 `widget.WidgetUpdater.notifyDataChanged(context)`,在 IO 线程给全部 10 个桌面组件同步推送 RemoteViews(`GeneralSettingsScreen.kt:125`,`WidgetUpdater.kt:96`)。

调用了 `refreshWidgets()` 的设置(桌面组件当场重画):

- 课程时间显示(`GeneralSettingsScreen.kt:169`)
- 网格卡片副信息(`:190`)
- 表头日期(`:320`)
- 显示星期(`:438`)
- 桌面组件统一课程底色(`:541`)
- 周视图桌面组件分隔线(`:552`)
- 桌面组件竖排标点优化(`:563`)

没调的(桌面组件不受影响,靠 changeBus 只重组 App 内视图):

- 主页显示设置整组:两档缩放、卡片圆角、两栏及分栏标准、隐藏无课日、两个别名开关。注释写明这组只影响 App 内,不碰桌面组件与列表视图(`AppPrefs.kt:449`)。
- 冲突课程样式三件套,仅 App 内网格视图,代码注释明说不涉及桌面组件(`GeneralSettingsScreen.kt:325`)。
- 启动默认页,纯 App 内启动偏好(`:454`)。
- 课程胶囊统一底色,App 侧独立,不刷桌面组件(`:471`)。
- 高刷新率、底栏样式、语言各自走 Activity 级即时生效,与桌面组件无关。

通知设置不在本页。「我的 → 提醒」页(`ReminderScreen`)管提醒总开关、每日课表提醒、课前提醒三组子项,对应键 `reminder_master`、`daily_reminder*`、`before_class_*`(`AppPrefs.kt:36-44`)。本页没有任何键会影响通知;唯一沾边的是「显示星期」,它隐藏的是课表页与桌面组件里的星期列,已隐藏天的课前提醒是否触发由提醒管线自己按课程数据判断,不读本页设置。

## 存取机制

全部设置落在 `util/AppPrefs.kt` 这一个单例 object 里,不引 DataStore。存储是单个 SharedPreferences 文件:

```kotlin
private const val FILE = "sleepy_prefs"
```

读写都是 `getSharedPreferences(FILE, MODE_PRIVATE)` + `apply()` 异步落盘(`AppPrefs.kt:23,91-92`)。设置页的 UI 状态用 Compose `mutableStateOf` 同步,改完先更新界面再写磁盘。

即时生效的关键是一条进程内广播:

```kotlin
private val _changeBus = MutableSharedFlow<String>(
    replay = 1, extraBufferCapacity = 16,
    onBufferOverflow = BufferOverflow.DROP_OLDEST
)
val changeBus: Flow<String> = _changeBus.asSharedFlow()
```

(`AppPrefs.kt:29-34`)缩放、圆角、两栏、别名等视图相关键在写入后 `tryEmit` 自己的 key 名。课表页两个视图各有一个 `LaunchedEffect` 订阅 `changeBus`,按 key 过滤命中就递增 `prefVersion` 强制重组:网格视图听 `grid_scale` / `grid_corner_ratio` / `grid_use_alias`(`CourseTableView.kt:147-151`),周视图听 `week_scale` / `grid_corner_ratio` / `week_two_column` / `week_two_column_mode` / `week_hide_empty_days` / `week_use_alias`(`CourseTableView.kt:608-613`)。设计原因写在注释里:主视图在 Compose 里直接读 prefs,没有订阅者就感知不到变化(`AppPrefs.kt:26-28`)。

两个例外走专用通道:冲突簇默认置顶用独立 StateFlow 做内存真相源,写入即同帧重组(`AppPrefs.kt:353-354`);主题色键用 `OnSharedPreferenceChangeListener` 包成 callbackFlow(`AppPrefs.kt:131`)。

## AppPrefs 键名附录

全部 key 按源码顺序抄录(`AppPrefs.kt:35-89`),给开发者查。类型列是实际存进 SharedPreferences 的类型。

| 键 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `dark_mode` | Boolean | — | 旧版深色开关,仅兼容读(`:95-100`) |
| `reminder_master` | Boolean | false | 提醒总开关 |
| `daily_reminder` | Boolean | true | 每日课表提醒子开关 |
| `daily_reminder_time` | String | `"07:00"` | 每日提醒时刻,HH:mm |
| `before_class_enabled` | Boolean | false | 课前提醒开关 |
| `before_class_minutes` | Int | 10 | 提前分钟数 |
| `before_class_banner` | Boolean | true | 课前横幅提醒 |
| `before_class_fluid` | Boolean | false | 流式提醒 |
| `before_class_fluid_fields` | String | `"name,time,room,teacher"` | legacy 多选字段,只读 |
| `before_class_fluid_primary` | String | `"room"` | 流式提醒主字段,name/time/room |
| `theme_key` | String | 主题预设默认 | 主题色键 |
| `language` | String | `"zh-CN"` | 界面语言 |
| `display_mode` | String | `"node"` | node / time |
| `grid_sub_info` | String | `"room"` | room / teacher / none |
| `conflict_style` | String | `"rail"` | stack / fold / rail |
| `conflict_top_inset` | Float | 7 | 旧共用偏移,已停写,仅作迁移源 |
| `conflict_stack_inset` | Float | 7 | 叠层偏移量,4–20dp |
| `conflict_rail_inset` | Float | 7 | 右缘让宽,4–20dp |
| `conflict_fold_size` | Float | 16 | 折角幅度,8–28dp |
| `start_view` | String | `"full"` | full / cards |
| `show_date` | Boolean | false | 表头日期 |
| `visible_days` | String | `"1,2,3,4,5,6,7"` | 可见星期,逗号分隔 |
| `vert_punct_replace` | Boolean | false | 竖排标点替换 |
| `widget_colorless` | Boolean | false | 桌面组件统一底色 |
| `course_colorless` | Boolean | false | App 课程胶囊统一底色 |
| `widget_separator` | Boolean | true | 周视图桌面组件分隔线 |
| `grid_scale` | Float | 1.0 | 网格缩放,0.7–1.3,钳制写入 |
| `week_scale` | Float | 1.0 | 周视图缩放,0.7–1.3 |
| `grid_corner_ratio` | Float | 1.0 | 圆角系数,0.0–2.0 |
| `week_two_column` | Boolean | false | 周视图两栏 |
| `week_two_column_mode` | String | `"days"` | days / balance |
| `week_hide_empty_days` | Boolean | false | 隐藏无课日 |
| `week_use_alias` | Boolean | false | 周视图显示别名 |
| `grid_use_alias` | Boolean | false | 网格视图显示别名 |
| `widget_use_alias` | Boolean | false | 全部桌面组件显示别名(桌面组件编辑页写) |
| `update_check_enabled` | Boolean | true | 启动检查 GitHub releases |
| `high_refresh_rate` | Boolean | true | 钉最高刷新率 |
| `nav_dock` | Boolean | false | 悬浮药丸 Dock,true 为悬浮 |
| `theme_mode` | String | `"system"` | light / dark / system |
| `holiday_grey_holiday` | Boolean | true | 法定节假日灰显 |
| `holiday_grey_weekend` | Boolean | true | 周末灰显 |
| `holiday_style` | String | `"grey"` | grey / strikethrough |
| `holiday_ignore_workday` | Boolean | true | 补班日忽略 |
| `holiday_overrides` | String(JSON) | `"[]"` | 用户自定义节日段 |
| `conflict_default_top` | String(JSON) | `"{}"` | 冲突簇默认置顶图层 |

带量程的键写入时 `require` 校验,越界值直接抛异常(`AppPrefs.kt:284,310`);缩放与圆角读取和写入都 `coerceIn` 钳制回量程(`AppPrefs.kt:452-455`)。

## 相关页面

- [冲突课程](Conflict-Courses)
- [课表页](Schedule-Screen)
- [外观与主题](Appearance)
- [导航](Navigation)

> 源码:`app/src/main/java/com/lingion/sleepy/ui/screen/mine/GeneralSettingsScreen.kt` · `app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt` · `app/src/main/java/com/lingion/sleepy/ui/component/SettingsCards.kt` · `app/src/main/java/com/lingion/sleepy/widget/WidgetUpdater.kt`

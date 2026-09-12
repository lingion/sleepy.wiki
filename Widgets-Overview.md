# Widgets Overview

> 本文基于 v1.0.54。Sleepy 提供五种形态的桌面组件,每种各带一个「· 小」变体,共 10 个 receiver(`AndroidManifest.xml:105-223`)。这页是总览:每个变体放什么内容、走哪条渲染路径、怎么绑定课表、什么时候刷新、设置项动哪里。渲染管线细节见 [桌面组件渲染技术](Widget-Rendering),刷新触发源盘点见 [桌面组件更新触发](Widget-Update-Chain),周系三件的布局规格见 [周系桌面组件](Widget-Week-Family)。

`widget/` 包里另有 4 个通知类 receiver(`BootReceiver`、`DailyNotifyReceiver`、`BeforeClassScheduleReceiver`、`BeforeClassNotifyReceiver`),只管课前提醒,与桌面组件无关,下文不计入。

## 变体矩阵

| 形态 | receiver | 内容一句话 | 最小尺寸 | 最小可调 | 目标格数 |
|---|---|---|---|---|---|
| 今日课程 | `TodayWidgetReceiver` | 当天的课程列表,顶栏可前后翻日期 | 250×180dp | 180×110dp | 4×3 |
| 今日课程 · 小 | `TodaySmallWidgetReceiver` | 同上,压进 2×2 格的紧凑排版 | 110×110dp | 110×110dp | 2×2 |
| 本周课表(列表) | `WeekListWidgetReceiver` | 7 列日列,每天一摞课程胶囊 | 320×200dp | 280×160dp | 5×4 |
| 本周课表(列表) · 小 | `WeekListSmallWidgetReceiver` | 列表布局的小档 | 150×110dp | 150×110dp | 3×2 |
| 本周课表(周视图) | `WeekViewWidgetReceiver` | 列表布局的课程胶囊改主题色单色 | 320×200dp | 280×160dp | 5×4 |
| 本周课表(周视图) · 小 | `WeekViewSmallWidgetReceiver` | 周视图小档,窄容器只画 3 列 | 150×110dp | 150×110dp | 3×2 |
| 本周课表(网格) | `WeekGridWidgetProvider` | 节次 × 星期的完整时间网格 | 250×360dp | 220×260dp | 4×5 |
| 本周课表(网格) · 小 | `WeekGridSmallWidgetProvider` | 网格小档,<150dp 变今日课程的脸 | 110×110dp | 110×110dp | 2×2 |
| 最近两天 | `TwoDayWidgetReceiver` | 今天与明天左右两栏并排 | 320×220dp | 240×140dp | 5×3 |
| 最近两天 · 小 | `TwoDaySmallWidgetReceiver` | 两日内容的小档排版 | 110×110dp | 110×110dp | 2×2 |

尺寸读自 `app/src/main/res/xml/` 下 10 个 `*_widget_info.xml` 的 `minWidth` / `minHeight` / `minResizeWidth` / `minResizeHeight` / `targetCellWidth` / `targetCellHeight`。全部声明 `resizeMode="horizontal|vertical"` 与 `widgetFeatures="reconfigurable"`,桌面长按可调尺寸、可重新编辑。选择器里的预览用各自 info xml 的 `previewImage`,如 `today_widget_info.xml` 指向 `@drawable/widget_preview_today`。10 个 info xml 的 `initialLayout` 都指向 `@layout/widget_bitmap_container`:系统放置组件后、App 首帧推送前,启动器先显示这个单 ImageView 占位布局。

| 形态 | `widget_*_label` 资源 | 选择器显示名 |
|---|---|---|
| 今日课程 | `widget_today_label` / `widget_today_small_label` | 今日课程 / 今日课程 · 小 |
| 本周课表(列表) | `widget_week_list_label` / `widget_week_list_small_label` | 本周课表(列表) / 本周课表(列表)· 小 |
| 本周课表(周视图) | `widget_week_view_label` / `widget_week_view_small_label` | 本周课表(周视图) / 本周课表(周视图)· 小 |
| 本周课表(网格) | `widget_week_grid_label` / `widget_week_grid_small_label` | 本周课表(网格) / 本周课表(网格)· 小 |
| 最近两天 | `widget_twoday_label` / `widget_twoday_small_label` | 最近两天 / 最近两天 · 小 |

变体名就是系统选择器里的中文名,定义在 `values/strings.xml` 的 `widget_*_label` 十条资源,标准版与「· 小」版成对出现,info xml 的 `android:description` 直接引用。

小尺寸变体是继承壳:`TodaySmallWidgetReceiver` 等类只覆写 `variantHint = WidgetVariant.SMALL`(`WidgetVariant.kt` 定义 REGULAR / SMALL 两档),数据加载与渲染全继承基类,`TodaySmallWidgetReceiver.kt` 全文 6 行。渲染器收到 SMALL 后,列表在容器 <150dp 时走纯文本紧凑档,周视图复用全量渲染器只画 3 列,拖大到 150dp 以上自动升回全量排版(`WidgetBitmapRenderers.kt:766`、`:969`)。

10 个变体集中登记在 `ALL_WIDGET_VARIANTS`(`WidgetVariantInfo.kt:19-30`)。这份列表是单一真源:刷新广播逐个 receiver 派发、管理页分组列行、pin 路由表全部从它派生,新增变体只需加一条登记。`WidgetVariantInfoTest` 把契约写死:条目恰好 10 个、receiver 类不重复、每个都带显示名资源、`WidgetUpdater.remoteViewsReceiverClasses` 与列表 1:1 相等,五种形态各配标准 + 小两档。漏登记或漏接线,CI 直接红。

声明层另有 `WidgetInfoXmlContractTest` 锁三层接线:manifest 里注册的每个 receiver 必须带 meta-data 指向一个 `*_widget_info.xml`;每个 info xml 不声明 `android:configure`,添加到桌面不弹白页;每个 info xml 的 `widgetFeatures` 必含 `reconfigurable`。

## 五种形态各是什么

**今日课程(Today)**。当天课程列表,按节次排序,胶囊带课名与教室。顶栏是真实 RemoteViews 视图:日期标题 + 左右三角翻页键 +「回到今天」,三个键各占 40×28dp 热区(`TodayWidget.kt:155-268`)。窄容器装不下时逐级降级:满标题「M/D · 周X」配「回到今天」,缩成两字「今天」,标题去掉星期只留「M/D」,最后隐藏「回到今天」保留翻页键;每档按当前文案真实测量宽度,无固定 dp 阈值,跟随系统字体缩放(`TodayWidget.kt:332-371`)。行几何收在 `TodayRowGeometry` 一处:胶囊高 38dp、行距 10dp、同栏堆叠间距 3dp、顶部内边距 14dp,渲染、内容高度计算、滚动条带切片三处同调(`TodayRowGeometry.kt`)。

**本周课表(列表,WeekList)**。7 列日列,每列上方是「周X + 课程数」的 chip,下面竖排课程胶囊。哪几列出现由通用设置的「显示星期」决定,列数不固定是 7。拖高超出容器时整列内容可滚动。

**本周课表(周视图,WeekView)**。布局与列表版一致,差别只在配色:课程胶囊不用彩色底,统一主题色的 surfaceVariant 底 + onSurfaceVariant 文字,纯主题色方案(`WeekViewWidget.kt:17-21`)。小档窄容器下按「显示星期」设置收窄候选池后只画 3 列,列少每列自然变宽(`WidgetBitmapRenderers.kt:915-981`)。

**本周课表(网格,WeekGrid)**。节次 × 星期二维网格,左侧节次号与时间列,复刻 App 内网格视图;今天列头高亮、今日列整列淡色背景。冲突课与 App 共用 `ConflictLayoutEngine`,冲突区域内的课并排各占 1/N 列宽(`WeekGridWidgetProvider.kt:394-408`)。小档容器 <150dp 时整周数据折算成今日数据,渲染走与「今日课程 · 小」同一条管线,像素级同一张脸(`WeekGridWidgetProvider.kt:126-137`)。

**最近两天(TwoDay)**。今天、明天左右两栏并排,不把第二天堆在底下(`WidgetBitmapRenderers.kt:1139-1142`)。数据加载固定取今天与明天两天,不跟随日期导航。内容超出时整卡可滚动。逐形态细节另见 [今日与两日桌面组件](Widget-Today-TwoDay)。

## 三条渲染路径

10 个变体全部同步推送。代码注释给出的原因一致:旧 Glance 路径靠异步 SessionWorker,OPPO OplusHansManager 会在约 5 秒内冻结进程,RemoteViews 永远生成不出来,桌面卡在加载布局。同步路径 `goAsync()` 续命后立刻在后台画完、`updateAppWidget` 推完,全程落在冻结窗口之前,任何厂商启动器上都可靠(`TodayWidget.kt:22-31`、`RemoteViewsWidgetHelper.kt:14-22`、`WidgetUpdater.kt:21-37`)。

**路径一:后台画 bitmap,静态推送。** 内容装得下的 Today、WeekList、WeekView、TwoDay 走 `RemoteViewsWidgetHelper.renderAndPush`:receiver 在 `onUpdate` / `onAppWidgetOptionsChanged` 里 `goAsync()`,后台线程读数据库、Canvas 画成 ARGB_8888 bitmap、塞进单 ImageView 布局(`widget_bitmap_container`)推送。

**路径二:`RemoteViewsService` 可滚动条带。** Today、TwoDay、WeekList 内容超过容器高度时改走 `pushScrollable`,结构是双层:底层壳图由原渲染器按容器尺寸画(圆角背景 + 首屏),上层 ListView 挂 `ScrollStripService`。条带工厂用同一个渲染函数按内容全展开高度画整张长图,单 child 加 `setViewLayoutHeight` 显式钉行高;行高由服务按位图真实 dp 推给 launcher,launcher 无需自行量测。条带与壳同源,滚动位置 0 的首屏与静态渲染逐像素一致(`ScrollStripService.kt:14-28`)。服务按 `scope` extra 区分三类内容:`SCOPE_TODAY` / `SCOPE_TWODAY` / `SCOPE_WEEKLIST` 各自映射到对应渲染函数(`ScrollStripService.kt:43-45`、`:109-137`)。条带工厂内部两道世代闸:读尺寸前快照一次,渲染完提交前再验一次,期间落了新触发就丢弃本批,launcher 不闪空(`ScrollStripService.kt:98-145`);binder 线程任何异常都退到空白回退行,不向 launcher 抛(`ScrollStripService.kt:73-89`)。

**路径三:WeekGrid 自绘。** 常规档网格不走共享管线,`WeekGridWidgetProvider.renderWidget` 自己读尺寸、自己 `renderBitmap` 画节次 × 日列的完整网格、自己组 RemoteViews 推送(`WeekGridWidgetProvider.kt:85-152`)。画 Canvas 不受 LinearLayout 子控件数量限制,节次 1~9999 都能显示(`WeekGridWidgetProvider.kt:34-41`)。

## 渲染基线

**bitmap 按真实尺寸画。** API 31+ 用 `OPTION_APPWIDGET_SIZES` 拿当前真实尺寸,横竖两份之间靠 `OPTION_APPWIDGET_MIN_WIDTH/HEIGHT`(当前 cell 的宽高下界)解析方向;拿不到 SIZES 时回退 MIN 宽 × MIN 高同源边界,不混拼 MAX(`RemoteViewsWidgetHelper.kt:27-68`、`WidgetSizeCore.kt`)。bitmap 宽高比等于容器宽高比,启动器无论 fitCenter 还是 fitXY 都不拉伸变形。

**渲染完禁止手动 `recycle()`。** `setImageViewBitmap` 把 bitmap 放进 `RemoteViews.mBitmapCache`,经 binder 交给系统 AppWidgetService,大图在系统进程里常以 ashmem 共享方式持有。本进程提前 recycle,启动器渲染时拿到已释放的 native 像素,抛 "trying to use a recycled bitmap",整块回落到「无法加载微件」错误视图。下一轮推送新 RemoteViews 时旧 bitmap 随缓存被 GC,内存峰值受实例数约束(`RemoteViewsWidgetHelper.kt:111-117`、`WeekGridWidgetProvider.kt:147-151`)。

**resize 连发不乱序。** 拖拽改尺寸期间系统连发 `OPTIONS_CHANGED`,每次触发一轮后台渲染,旧尺寸的任务后完成会把新内容覆盖回旧样,且不再有后续更新纠正。每个推送触发点开渲染前 bump 世代号,所有提交点前校验,变了就作废本结果;最后一个触发永远不被更老的完成者反超(`WidgetResizeCore.kt:6-19`)。

**竖排课名带完整截断规则。** 课名先 token 化:CJK 逐字直立,连续拉丁字母数字整组顺时针转 90°,标点按开关替换成竖排形态或逐个旋转。绘制按可用高度逐 token 贪心累加,放不下截断并补省略号(横排 `…` / 竖排 `︙`);极端矮卡连一个字都放不下时,缩放首字字号填满,零溢出(`WeekGridWidgetProvider.kt:456-510`)。全表字号取各卡理想值的最小值,整卡统一,上限不超过表头「周一」字号。

**主题取色与 App 同源。** 配色从 `resolveSchemePublic` 派生,scheme 字段与 App 的 Material 3 scheme 一一对应(surface / primary / onSurface / onSurfaceVariant 等)。主题选「跟随系统」时走 Material You 动态取色(API 31+),取不到降级默认紫;`custom:` 前缀的自定义主题经 `CustomThemeStore` 读种子、调与 App 端同一个 `CustomSchemeDeriver.derive` 派生,主题被删则回落默认;预设主题直接映射(`WidgetContent.kt:72-130`)。深浅色跟随 App 内设置。课程底色经 `CourseColorUtil` 黄金角 HSL 分配,与 App 网格视图同一个入口,同一门课永远同色。

## 空状态与学期外

没有课表时,所有形态居中画「请先创建课表」提示,不渲染空白骨架。学期状态改变内容:学期开始前,周系三个形态照常显示第 1 周课程供预习,网格在时间列角落加「未开学」角标,周系在列头上方加状态行;学期结束后课程清空,居中画「学期已结束」与提示。今日课程与最近两天最严格,学期外一律不展示课程,与 App 今日页同语义(`TodayWidget.kt:547-549`、`WeekListWidget.kt:114-120`、`WeekGridWidgetProvider.kt:229-253`、`:270-278`)。

## 独立绑定

每个桌面组件实例可以绑不同的课表。绑定存 SharedPreferences 文件 `widget_bindings`,键 `app_widget_<widgetId>`;首次添加写入哨兵值 `0L`,含义是「跟随默认课表」(`WidgetBindingCore.kt`、`WidgetConfigureCore.kt`)。渲染时先查绑定,绑定存在且课表还在就用绑定表;没有绑定或课表已删除,回落 `WidgetTableResolver.resolveCurrentTable`。回落的策略与 App 内默认课表一致:默认表且有课优先,否则取课程最多的表,全空则显示「请先创建课表」(`WidgetTableResolver.kt:18-38`)。删除课表不改写绑定条目(惰性失效);实例从桌面移除时 receiver 在 `onDeleted` 里清掉自己的绑定,回收的 widgetId 不会继承前任的绑定。

管理入口在「我的 → 通用 → 管理桌面组件」,列出桌面上已放置的全部实例,按 10 个变体分组。点任一行进编辑页:换绑课表,或切课程名显示别名。课表选择器只列有课的表,空表绑上去只会渲染「请先创建课表」,直接隐藏。改完立即广播刷新。配置与绑定的完整动线见 [桌面组件配置与管理](Widget-Config-Manage)。

桌面长按桌面组件选「调整/编辑」走 `WidgetConfigureActivity`。这条路径有两种行为:首次添加(无绑定记录)不弹任何界面,写哨兵绑定后延迟 600ms 自动返回,规避 ColorOS 等启动器异步处理 configure 结果导致的「拖到桌面直接消失」;绑定已存在时才弹出课表选择界面(`WidgetConfigureActivity.kt:15-62`)。manifest 里这条 activity 声明 `taskAffinity=""`:缺省 affinity 下启动器找不到可并入的 task,configure 记录直接丢弃,启动器收到 CANCELED,添加整体回滚;空 affinity 允许并入调用方 task,首添加的瞬时 finish 不再竞态(`AndroidManifest.xml:266-278`)。

## 刷新机制

刷新总线是 `WidgetUpdater.notifyDataChanged`:对 10 个 receiver 逐一定向广播 `APPWIDGET_UPDATE`,再排一个到下个本地午夜的 WorkManager 单次任务(`WidgetUpdater.kt:96-126`)。触发源覆盖数据与外观变更:课表增删改、导入、切表走 Repository 与 ViewModel 的写路径;主题切换(App 启动、系统深浅色变化、手动换主题)、编辑页改绑定或别名、通用设置改桌面组件项、Mine 页「刷新所有桌面组件」按钮,同样汇到这个函数。

周期层面,`updatePeriodMillis` 在全部 10 个 widget info xml 里都是 `0`。系统限制最低 30 分钟,App 用 WorkManager 每 15 分钟跑一次 `WidgetUpdateWorker` 补上,同时兜住跨天、学期切换这类无人操作的状态变化(`WidgetUpdateWorker.kt:7-11`)。午夜单次任务每次刷新后重新排到 00:00 后,跨 00:00 立刻换新一天;时区跳变会打断这个排定,由下一次任意刷新纠正(`WidgetUpdater.kt:33-36`)。

主题联动的接线有两处:`MainActivity` 的 `onThemeModeChange` 回调在手动换主题时调 `notifyDataChanged`(`MainActivity.kt:124-131`);`SleepyApp.onConfigurationChanged` 对比前后 `uiMode` 夜间位,仅深浅色切换才广播,屏幕旋转等配置变化不触发(`SleepyApp.kt:82-95`)。

## 点按路由

点桌面组件任意位置打开 App。`WidgetRoutes` 把 PendingIntent 的 `requestCode` 定为 widgetId,flags 带 `NEW_TASK | CLEAR_TOP`,落点 `MainActivity`。PendingIntent 按 requestCode 加 intent 匹配键控,共享一个 code 时一个实例的更新会覆盖另一个实例的点击动作;每个实例独立 code 后互不干扰(`WidgetRoutes.kt:7-38`)。可滚动条带用 `setPendingIntentTemplate` 加空填充 Intent 复用同一契约。

今日课程系顶栏的 ‹ › 「回到今天」三个导航键是另一组广播 PendingIntent,requestCode 按 `widgetId * 3 + 序号` 计算,带 widgetId extra 发回自己的 receiver,只重推该实例(`TodayWidget.kt:148-149`、`:253-268`)。WeekGrid · 小复用今日推送管线但不传 receiver 类,天然不带导航区。导航状态读写走 `TodayDateNavStore`,写路径过一把互斥锁串行化:快速连点两个翻页键时,两个广播各自「读全量、改一条、重写全量」,无锁会丢一次翻页;锁保证双 tap 两次推进都落盘(`TodayDateNavStore.kt`)。日期导航的状态存储、跨天自动回今天、±92 天偏移钳制,详见 [桌面组件日期导航](Widget-Date-Nav)。

## 设置影响

以下开关在「我的 → 通用 → 桌面组件设置」卡(`GeneralSettingsScreen.kt:527-560`),改动即时广播刷新;完整清单与交互见 [通用设置](General-Settings)。

| 设置项 | 默认 | 作用 |
|---|---|---|
| 桌面组件统一课程底色 | 关 | 课程卡底色统一为中性灰,用户自定义颜色不受影响 |
| 周视图桌面组件分隔线 | 开 | 周视图桌面组件课程名之间画 1dp 分隔线 |
| 桌面组件竖排标点优化 | 关 | 竖排课名里的（）《》等横排符号替换为竖排形态(实验功能) |
| 课程名显示别名 | 关 | 全部桌面组件显示课程别名,全局一档,编辑页也可切 |

四个开关都是全局一档:渲染器读不到 widgetId,渲染时统一读 `AppPrefs`,不存在按实例区分。列头日期(`showDate`)与显示星期(`visibleDays`)两个通用设置项同样影响桌面组件:网格与周视图桌面组件加载周数据时直接读这两项,显示星期决定画哪几列(`WeekGridWidgetProvider.kt:714-715`、`WidgetBitmapRenderers.kt:1013-1016`)。主题相关的通用设置里,深浅色模式与自定义主题也随上面说的取色同源机制作用到全部 10 个变体。

## 添加与排障

添加入口在系统启动器:长按桌面空白处 → 桌面组件 → 选 Sleepy,再选形态;管理页空态文案也这样指引(`widget_manage_empty` 字符串)。放进桌面后第一次配置由 `WidgetConfigureActivity` 自动完成,无需操作。

需要脚本化添加时走 `PinWidgetActivity`:透明 activity 直接调系统 `requestPinAppWidget` 弹添加确认框。`widget_type` extra 决定添加哪个变体,路由表从 `ALL_WIDGET_VARIANTS` 派生,接受历史短 key(today / weeklist / weekview 系 / weekgrid / twoday)与 receiver 类名全小写两类写法,未知或空值回落网格(`PinWidgetRouting.kt`)。各启动器对 pin 请求行为不一,这条入口保证 10 个变体都有一条不依赖选择器的上桌路径。设备不支持 pin 请求时只记日志,静默结束(`PinWidgetActivity.kt:32-35`)。

常见现象对应的机制:

- 显示「无法加载微件」:bitmap 被提前 recycle 的历史缺陷,v1.0.54 已禁止手动 recycle,出现即升级。
- 拖到桌面瞬间消失:configure 结果竞态的历史缺陷,已用空 taskAffinity 加延迟自动返回修掉。
- 拖大后内容停在旧排版:旧尺寸渲染后完成覆盖新结果的历史缺陷,世代号校验已挡。
- 桌面组件不刷新:按 [桌面组件更新触发](Widget-Update-Chain) 的排查清单走;Mine 页「刷新所有桌面组件」按钮可手动补一次全量广播。

widget 包的关键行为有 JVM 契约测试锁着,改代码前先看测试:声明层 `WidgetInfoXmlContractTest`,pin 路由 `PinWidgetRoutingTest`,点按路由 `WidgetRoutesTest`,可滚动条带 `ScrollStripWholeImageTest`,尺寸选择 `WidgetSizeSelectionTest`,resize 世代 `WidgetResizeCoreTest`,绑定 `WidgetBindingCoreTest`,变体登记 `WidgetVariantInfoTest`。

## 包内文件地图

`app/src/main/java/com/lingion/sleepy/widget/` 下的文件按职责分四层,读代码先对号入座:

- 声明与注册:`WidgetVariant.kt`(REGULAR/SMALL 枚举)、`WidgetVariantInfo.kt`(10 变体单一真源)、`WidgetUpdater.kt`(刷新总线)、`WidgetUpdateWorker.kt`(15 分钟周期)。
- 渲染:`RemoteViewsWidgetHelper.kt`(静态与条带推送入口)、`WidgetBitmapRenderers.kt`(全部 Canvas 绘制函数)、`WidgetSizeCore.kt`(尺寸选择)、`WidgetResizeCore.kt`(世代号)、`WidgetContent.kt`(主题派生与学期状态)、`TodayRowGeometry.kt`(Today 行几何单一真值)。
- 五族 receiver 与渲染器:`TodayWidget.kt`、`WeekListWidget.kt`、`WeekViewWidget.kt`、`TwoDayWidget.kt`、`WeekGridWidgetProvider.kt`、`ScrollStripService.kt`,加五个 `*Small*` 壳。
- 交互与配置:`WidgetRoutes.kt`(点按路由)、`TodayDateNavCore.kt` / `TodayDateNavStore.kt`(日期导航)、`WidgetBindingCore.kt` / `WidgetBindingStore.kt` / `WidgetTableResolver.kt`(绑定)、`WidgetConfigureActivity.kt` / `WidgetConfigureCore.kt` / `WidgetEditCore.kt` / `WidgetEditViewModel.kt`(配置编辑)、`WidgetManagementCore.kt` / `WidgetManagementViewModel.kt`(管理页)、`PinWidgetActivity.kt` / `PinWidgetRouting.kt`(pin 路由)。

## 相关页面

- [桌面组件渲染技术](Widget-Rendering) · 渲染管线、可滚动条带、世代号
- [桌面组件更新触发](Widget-Update-Chain) · 触发路径全景与排查
- [周系桌面组件](Widget-Week-Family) · 列表 / 周视图 / 网格的布局规格
- [今日与两日桌面组件](Widget-Today-TwoDay) · Today 系两款逐形态细节
- [桌面组件配置与管理](Widget-Config-Manage) · 添加动线、绑定存储、拖拽改尺寸
- [桌面组件日期导航](Widget-Date-Nav) · ‹ 日期 › 三键顶栏的行为
- [通用设置](General-Settings) · 设置项完整清单

常见问题速查见 [FAQ](FAQ);grid 网格在 App 内的表现见 [网格视图](Grid-View)。

每个形态的取数口径(学期过滤、显示星期、周次计算)与 App 对应页面共用同一批 Repository 与工具函数,App 内看到的和桌面上一致;差异只在呈现层。

> 源码:`app/src/main/java/com/lingion/sleepy/widget/`(`WidgetVariantInfo.kt`、`WidgetUpdater.kt`、`RemoteViewsWidgetHelper.kt`、`ScrollStripService.kt`、`WeekGridWidgetProvider.kt`、`TodayWidget.kt`、`TodayRowGeometry.kt`、`TodayDateNavStore.kt`、`WidgetRoutes.kt`、`PinWidgetRouting.kt`、`WidgetBindingStore.kt`、`WidgetConfigureActivity.kt`、`WidgetContent.kt`);`app/src/main/AndroidManifest.xml`(receiver 与 activity 声明);`app/src/main/res/xml/*_widget_info.xml`(尺寸);`app/src/test/java/com/lingion/sleepy/widget/`(契约测试)。

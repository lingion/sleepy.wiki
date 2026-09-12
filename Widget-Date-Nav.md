# Widget Date Navigation

> 本文基于 v1.0.54。

今日课程桌面组件顶栏带日期导航:按 ‹ 看前一天,按 › 看后一天,按「回到今天」跳回当天。选中日期按实例记忆,跨天自动作废。选中哪天,卡面就渲染哪天的课程,周次跟着换。

## 适用范围

| 组件 | 日期导航 |
|---|---|
| 今日课程 / 今日课程·小(`TodayWidgetReceiver` / `TodaySmallWidgetReceiver`) | 有 |
| 最近两天 / 最近两天·小(`TwoDayWidgetReceiver` / `TwoDaySmallWidgetReceiver`) | 无,固定渲染今天与明天 |
| 本周网格·小最小档(WeekGrid SMALL 且容器 <150dp) | 无,复用今日渲染管线但不挂导航 |

导航只挂在 Today 系 receiver 上。`pushTodayData` 检查传入的 `receiverClass` 是否为 `TodayWidgetReceiver` 子类,由此决定 `navEnabled`。WeekGrid 最小档传 `null`,渲染同一张脸,顶栏区完全不存在,行为与引入导航之前一致。

## 顶栏实现

内容装得下时走静态形态,布局在 `res/layout/widget_today_nav_static.xml`:

```text
FrameLayout (clipToOutline 裁 20dp 圆角)
├── ImageView #widget_bitmap            卡面位图,头部 24dp 留白
│                                       (renderToday(emptyHeader = true))
└── LinearLayout #widget_today_header   真实视图顶栏,36dp 高
    ├── TextView  #widget_today_nav_title   「M/D · 周X」,13sp 粗体
    ├── ImageView #widget_today_nav_prev    40×28dp,‹ 三角
    ├── LinearLayout spacer(weight=1)
    ├── TextView  #widget_today_nav_today   「回到今天」,11sp,仅导航态可见
    ├── LinearLayout spacer(weight=1)
    └── ImageView #widget_today_nav_next    40×28dp,› 三角
```

标题恒显完整日期。`navTitle()` 把两种状态统一成一种格式 `"M/D · 周X"`,今天也照常写日期,靠右侧动作文字区分状态。位图头部的留白由 `renderToday(emptyHeader = true)` 保证:标题行不画,纵向前进量保留,内容纵坐标与带头模式逐像素一致,真实视图盖上去才不会出现两份标题。顶栏背景取色与卡面位图同一个 scheme,深浅主题、自定义主题都跟着走。

### 点击区为什么用 ImageView

RemoteViews 只能承载系统预置视图。launcher 端 `RemoteViews.apply` 走 `INFLATER_FILTER`,只放行带 `@RemoteView` 注解的类;裸 `android.view.View` 没有该注解,inflate 阶段直接抛异常,桌面报「载入窗口桌面组件时出现问题」。所以透明点击区用 `<ImageView>`(透明背景、尺寸不变)而非裸 `<View>`;同理,弹性间隔用 `LinearLayout` 而不用 `Space`——`Space` 同样没有 `@RemoteView`。`TodayDateNavWiringTest` 断言导航布局禁裸 `<View>` 且点击区必须是白名单类,防回归。

点击区就是视图本身,40×28dp,三键各自挂独立的 broadcast PendingIntent。三角图标用 Canvas Path 画进位图(surfaceVariant 底 + onSurfaceVariant 三角,低对比配色),不依赖系统字体 glyph。卡面其余区域点击打开 App。

### 「回到今天」的档位降级

| 档位(`NavTier`) | 标题 | 动作文字 |
|---|---|---|
| `FULL` | M/D · 周X | 回到今天 |
| `TWO_CHAR` | M/D · 周X | 今天 |
| `SHORT_TITLE` | M/D | 今天 |
| `HIDE_TODAY` | M/D | 隐藏(prev/next 保留) |

档位不查固定 dp 阈值,逐档按真实文案测量:构造 13sp、11sp 的 `Paint`(乘 density 与系统 fontScale),累加 padding 10dp + 标题宽 + margin 4dp + 按钮 40dp×2 + 动作文字及其 margin,与组件实际宽度比较,装得下哪档就显示哪档。处于今天时动作文字 GONE,预算里也不为它留宽度,窄组件上标题得以保留完整星期。真机最窄 148dp 档实测:连「今天」两字都放不下时先去掉星期,再不够才隐藏动作文字;prev/next 是翻页核心,任何档位都不撤。开发调试可用 uiautomator 读 content-desc,顶栏每个元素都带档位与宽度标签。

## 状态机

`TodayDateNavCore` 是纯 JVM 状态核心。每个 appWidgetId 一条记录 `(selectedEpochDay, anchorEpochDay)`:

- 无记录:显示今天。
- anchor 等于今天的 epochDay:处于导航态,显示 selected。
- anchor 已跨天,或异常地指向未来:记录失效,显示今天。

按 ‹ / › 走 `shift`:以当前应显示的日期为基准推进 ±1 天,anchor 刷新为今天。选中偏移钳制在 ±92 天内(`MAX_ABS_OFFSET_DAYS = 92`,约一个学期的浏览范围),连点箭头不会把日期推到离谱位置,周次计算也始终落在合理区间。跨天后基准重置为今天:昨天翻到三天后,今天再按 ›,得到的是明天而不是四天后。

按「回到今天」走 `remove`:删掉该实例的两条记录,回到无导航态。实例之间互相独立,删除组件时 `onDeleted` 只清理自己的记录。渲染取数在 `TodayWidgetReceiver.loadDataSync` 完成,`now` 只取一次,导航目标解析与 isToday 判断共用同一个值,跨午夜渲染不会出现目标算在昨天、状态判在今天。

## 存储

`TodayDateNavStore` 是 SharedPreferences 门面。文件名 `widget_today_nav`,键形如:

```text
today_nav_sel_<widgetId>     选中期 epochDay(Long)
today_nav_anchor_<widgetId>  最近一次翻页时「今天」的 epochDay(Long)
```

键形是稳定契约,有单测锁定。读侧容错:`parseAll` 只认自家前缀、Long 值、数字 id,其余键一律忽略;sel 与 anchor 缺任一条,整条记录作废。写路径过进程内锁:一次写入分「读全量 → 改一条 → clear 后重写全量」三步,快速连按 prev/next 时两个广播并发进入,不加锁会互相覆盖、丢一次翻页。

## 翻页动作流

三个点击区各挂一个 broadcast PendingIntent,action 分别为 `ACTION_PREV_DAY` / `ACTION_NEXT_DAY` / `ACTION_RESET_DAY`,requestCode 为 `widgetId * 3 + 序号`,同一实例三键互不冲突,多实例互不覆盖。`onReceive` 只拦截这三个 action,其余(系统的 APPWIDGET_UPDATE 等)原样交回 `super`,常规刷新不受影响。

`handleNav` 的流程:shift 或 remove 落盘,立即重推该实例。渲染失败保留上一份有效 RemoteViews,只记日志。

## 竖滑滚动

顶栏三键管「看哪天」,竖滑管「看完整天」,两种交互互不掺和:

- 内容装得下(内容高度 ≤ 组件高度):静态形态,顶栏照常,卡面完整。
- 装不下:溢出形态,与最近两天组件同构。底层壳图加顶层 ListView 承载整张内容长图,日期标题画进长图头部,随内容一起滚出视口;此形态没有独立 bar 行,也没有导航键。

溢出形态里滚动由 launcher 原生 ListView 完成,长图单 child 整张、行高显式钉死,渲染细节见[桌面组件渲染技术](Widget-Rendering)。导航只在静态形态可用;内容放不下(组件拖小或某天课太多)时先滚动看全天,想翻日期把它拖大。

## 周次与学期

课程按选中日期取。`week = currentWeek(table.startDate, 选中日)`,按该周过滤课程,按起始节次排序。startDate 先归一到所在周的周一,非周一的开学日期不会造成整周偏移。选中未来某天,看到的是那周那天的课;周数跟着选中日走。学期外(开学前、已结束)直接清空课程列表,组件显示对应状态文案,假期里不会冒出第 1 周的课。

## 刷新保障

桌面组件不依赖系统定时轮询(`updatePeriodMillis = 0`)。WorkManager 每 15 分钟刷一次,另有挂到下一个本地午夜的精准任务,跨 00:00 后立即渲染新的一天;午夜任务由每次刷新重排,链条自续。anchor 跨天失效的判定与这条刷新链配合:夜里没刷成,白天任意一次更新也会把视图拉回今天。

## 相关页面

- [桌面组件渲染技术](Widget-Rendering)
- [周系桌面组件](Widget-Week-Family)

> 源码:`app/src/main/java/com/lingion/sleepy/widget/TodayDateNavCore.kt`(状态机) · `TodayDateNavStore.kt`(持久化) · `TodayWidget.kt`(顶栏、降级与推送管线) · `TwoDayWidget.kt`(最近两天,无导航) · `app/src/main/res/layout/widget_today_nav_static.xml`(顶栏布局)

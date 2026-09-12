# 今日与两日桌面组件

> 一句话 TL;DR:「今日课程」(4×3)与「最近两天」(5×3)两款桌面组件,各带一个 2×2 的「· 小」变体。同步 RemoteViews + Canvas 渲染,数据口径与 app「今日」页同语义;今日组件顶栏有 ‹ 日期 › 三键导航,可翻看 ±92 天内的任意一天。

## 两个组件是什么

| 组件 | 桌面格子 | 最小尺寸 | 可缩至 | 贡献者看到的名称 |
|---|---|---|---|---|
| 今日课程 | 4×3 | 250×180dp | 180×110dp | `今日课程` |
| 今日课程 · 小 | 2×2 | 110×110dp | 110×110dp | `今日课程 · 小` |
| 最近两天 | 5×3 | 320×220dp | 240×140dp | `最近两天` |
| 最近两天 · 小 | 2×2 | 110×110dp | 110×110dp | `最近两天 · 小` |

尺寸声明在 `app/src/main/res/xml/today_widget_info.xml:5-10`、`app/src/main/res/xml/twoday_widget_info.xml:5-10`,小变体在 `app/src/main/res/xml/today_small_widget_info.xml:5-10`、`app/src/main/res/xml/twoday_small_widget_info.xml:5-10`。四个 receiver 注册于 `app/src/main/AndroidManifest.xml:105-128`(Today 系)与 `app/src/main/AndroidManifest.xml:201-224`(TwoDay 系),名称取自 `app/src/main/res/values/strings.xml:3-10`。

「· 小」变体是 6 行的壳类,只覆写 `variantHint = WidgetVariant.SMALL`,渲染与数据全部继承基类(`app/src/main/java/com/lingion/sleepy/widget/TodaySmallWidgetReceiver.kt:3-6`、`app/src/main/java/com/lingion/sleepy/widget/TwoDaySmallWidgetReceiver.kt:3-6`)。渲染入口 `renderToday` / `renderTwoDay` 虽接受 `variant` 参数,当前实现统一走全量排版,紧凑档函数(`renderTodayCompact` / `renderTwoDayCompact`)无生产调用方(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:188-193`、`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1145-1150`)。小变体的实际效果就是同一张脸画在 2×2 格子里。

## Today(今日课程,4×3)

### 布局

```text
┌────────────────────────────────┐
│ 9/12 · 周五            ‹    ›  │ ← 36dp 真实视图顶栏(静态档)
├────────────────────────────────┤
│ ╭────────────────────────────╮ │
│ │ 高等数学                    │ │ ← 38dp 课程胶囊
│ │ 3-4节 · 教3-101             │ │
│ ╰────────────────────────────╯ │ ← 行距 10dp
│ ╭────────────────────────────╮ │
│ │ 大学英语                    │ │
│ ╰────────────────────────────╯ │
└────────────────────────────────┘
```

- 整卡 20dp 圆角背景,内边距 14dp(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:333-337`)。
- 单课胶囊高 38dp、行距 10dp、同栏堆叠间距 3dp、顶/底 pad 14dp、头部前进量 24dp——这组常量的唯一真源是 `TodayRowGeometry`(`app/src/main/java/com/lingion/sleepy/widget/TodayRowGeometry.kt:20-35`),渲染、内容高度、滚动条带三处同调。
- 胶囊内容两行:课程名(加粗)+ 「3-4节 · 教3-101」元信息行;宽度不够时元信息拆成时间/地点两行,逐行省略号(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:72-167`)。显示设置跟随 app:节次/具体时间由「显示模式」决定,widget 场景别名开关生效(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:91-102`、`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:320-324`)。
- 冲突课分栏:同一引擎 `ConflictLayoutEngine.weekLaneRows(courses, timeJson)`,冲突区域一行内并排(栏间浅细竖线),同栏纵向堆叠,行高由最高栏决定(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:420-470`)。引擎内部先对 ownTime 课做节点归一化再按分钟域聚簇(`app/src/main/java/com/lingion/sleepy/util/ConflictLayoutEngine.kt:486-514`)。

### 状态文案

三种提前返回分支,文案均为项目内真实字符串:

- 无课表 → 「请先创建课表」(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:384-389`)
- 学期外 → 「学期未开始」/「学期已结束」+ 「学期范围外,课程仅供参考」(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:391-405`)
- 当日无课 → 「今日无课程」+ 「休息 / 自习 都可以」(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:407-418`)

## TwoDay(最近两天,5×3)

### 布局

```text
┌──────────────────────────────────────────┐
│ 最近两天                                   │ ← 顶部标签
├───────────────────┬──────────────────────┤
│ 今天 9/12          │ 明天 9/13             │ ← 列标题(日期随设置显隐)
│ ╭───────────────╮ │ ╭──────────────────╮ │
│ │ 高等数学       │ │ │ 数据结构          │ │ ← 44dp 胶囊,行距 8dp
│ ╰───────────────╯ │ ╰──────────────────╯ │
│ ╭───────────────╮ │                      │
│ │ 大学英语 …     │ │  无课                │ │
│ ╰───────────────╯ │                      │
└───────────────────┴──────────────────────┘
```

- 顶部标签「最近两天」13sp 加粗 primary 色(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1181-1186`)。
- 左列今天、右列明天并排,列间距 10dp,列间浅细竖线分隔;列标题「今天」/「明天」,旁边日期跟随 app 的 showDate 设置(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1211-1239`、`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1294-1299`)。
- 胶囊最大高 44dp、行距 8dp,冲突分栏与 Today 同一引擎(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1243-1291`)。
- 无课列显示「无课」(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1243-1246`)。空表/学期外文案与 Today 相同分支语义(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1188-1209`)。

TwoDay 没有日期导航:数据恒为「今天 + 明天」,每次加载都取 `LocalDate.now()`(`app/src/main/java/com/lingion/sleepy/widget/TwoDayWidget.kt:95-97`)。

## 内容超出容器:滚动

两款的推送都有一个高度闸门:内容全展开高(由 `todayContentHeightDp` / `twoDayContentHeightDp` 纯计算)不超过容器高就走静态渲染,超过就走可滚动形态(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:420`、`app/src/main/java/com/lingion/sleepy/widget/TwoDayWidget.kt:35-54`)。

可滚动形态 = 壳图 + ListView 条带两层:

- 条带由 `ScrollStripService` 按全展开高度画一张整长图,单 child 一张位图,滚动交给 launcher 原生 ListView 完成(`app/src/main/java/com/lingion/sleepy/widget/ScrollStripService.kt:110-130`)。
- 壳图与条带同源同坐标系,滚动位置 0 与静态渲染逐像素一致(`app/src/main/java/com/lingion/sleepy/widget/RemoteViewsWidgetHelper.kt:120-135`)。
- Today 的 overflow 形态里,日期标题画进长图随内容一起滚,顶栏没有独立按钮行(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:477-500`)。也就是课程多到滚动时,三键导航暂不可用,回到静态形态即恢复。
- resize/连发更新用世代号防乱序:开渲染前 bump、提交前校验,旧尺寸结果直接丢弃(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:52-62`)。

## 日期导航(仅 Today)

### 三键顶栏

静态档顶栏是真实 RemoteViews 视图(bitmap 头部留白防双重标题),布局 `app/src/main/res/layout/widget_today_nav_static.xml:24-78`:

- 标题「M/D · 周X」恒显日期,今日/导航两态格式统一,13sp 加粗(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:271-273`、`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:168-195`)。
- 左右三角按钮各占 40×28dp 视图(视图本身即点击热区),低对比配色:surfaceVariant 圆角底 + onSurfaceVariant 三角(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:496-533`)。
- 中间「回到今天」仅在导航态(看的并非今天)显示;处于今天时隐藏(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:213-217`)。
- 三键各挂独立广播 PendingIntent(action 为 `TODAY_NAV_PREV` / `TODAY_NAV_NEXT` / `TODAY_NAV_RESET`,`requestCode = widgetId * 3 + ordinal` 保证多实例互不干扰),点击走 receiver 内的 `handleNav`,原地翻页重渲染,不打开 app(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:101-130`、`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:253-268`)。

### 状态模型

每个 widgetId 在 SharedPreferences(`widget_today_nav`)里存一对 `(selectedEpochDay, anchorEpochDay)`,纯 JVM 核心在 `TodayDateNavCore`:

- anchor 等于今天 → 显示 selected;anchor 已跨天失效 → 自动回今天(`app/src/main/java/com/lingion/sleepy/widget/TodayDateNavCore.kt:64-69`)。睡前翻到别的日期,第二天组件自动显示新的一天。
- 偏移钳制在 ±92 天(约一学期)内(`app/src/main/java/com/lingion/sleepy/widget/TodayDateNavCore.kt:27`)。
- 「回到今天」= 删除该实例的两条 key,语义等同无状态(`app/src/main/java/com/lingion/sleepy/widget/TodayDateNavStore.kt:44-51`)。
- 写路径过同一把锁串行化,快速连点 ‹› 两次推进都落盘(`app/src/main/java/com/lingion/sleepy/widget/TodayDateNavStore.kt:18-42`)。
- 组件被删除时导航状态、表绑定一并清理(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:87-94`)。

### 窄卡降级

顶栏装不下时逐档降级,共 4 档:`FULL`(满标题 +「回到今天」)→ `TWO_CHAR`(满标题 +「今天」两字)→ `SHORT_TITLE`(标题去星期)→ `HIDE_TODAY`(隐藏「回到今天」,‹› 保留)。每档按当档文案真实测量宽度判定,无固定 dp 阈值,测量跟随系统字体缩放(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:332-371`)。

## 数据口径:哪些课会出现

与 app「今日」页同一套判定,两侧代码可直接对照:

1. 按目标日期的星期几查当天全部课:`repo.getCoursesByDayOnce(table.id, dayOfWeek)`(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:545`;app 侧为 `app/src/main/java/com/lingion/sleepy/ui/screen/today/TodayScreen.kt:69-71`)。
2. 按目标日期算教学周 `currentWeek(startDate, target)`,再 `inWeek(week)` 过滤起止周与单双周(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:543-548`)。
3. 学期外(未开始/已结束)直接空列表,显示状态文案(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:546-548`)。
4. 按 `startNode` 排序;冲突分组与今日页同一 `weekLaneRows` 引擎(`app/src/main/java/com/lingion/sleepy/ui/screen/today/TodayScreen.kt:83-87` 与 `app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:431`)。

目标日期默认今天,导航态取 `TodayDateNavStore.target` 解析出的选中日;渲染全程只取一次 `now`,导航目标与 isToday 判定同源,跨午夜渲染不会口径分裂(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:510-519`)。

TwoDay 侧:今天与明天两列各自按当天星期几查课、各自 `inWeek(week)` 过滤;教学周与学期状态按「今天」计算一次,两列共用(`app/src/main/java/com/lingion/sleepy/widget/TwoDayWidget.kt:110-125`)。

表选择支持每实例绑定:先查 `WidgetTableResolver.resolveBoundTable(widgetId)`,无绑定走 app 当前表(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:538-539`、`app/src/main/java/com/lingion/sleepy/widget/TwoDayWidget.kt:105-106`)。

刷新时机由 app 侧驱动:数据变更时向全部 10 个 receiver 同步广播 `APPWIDGET_UPDATE`;WorkManager 每 15 分钟周期刷新;外加一个排到下一个本地午夜的单次任务保证跨天立即换日(`app/src/main/java/com/lingion/sleepy/widget/WidgetUpdater.kt:41-53`、`app/src/main/java/com/lingion/sleepy/widget/WidgetUpdater.kt:96-126`)。XML 里 `updatePeriodMillis="0"`,不走系统周期(`app/src/main/res/xml/today_widget_info.xml:11`)。

## 进行中高亮与点击行为

- **进行中课程高亮:未实现。** Today/TwoDay 的渲染路径没有任何钟表比较——widget 包内没有 `LocalTime.now()`,`drawCourse` 也不接收时间参数,所有胶囊同一画法(`app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:72-78`)。「临近课程进行中」这个概念目前只存在于提醒侧:OPPO 流体云常驻通知会把临近课程的进度条与上课时间同步(`app/src/main/java/com/lingion/sleepy/widget/notification/FluidCloudService.kt:14-16`),与桌面组件渲染无关。
- **点击课程:打开 app。** 课程画在 bitmap 里,没有按课程的点击区。静态形态整卡挂 PendingIntent 启动 `MainActivity`(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:459-464`、`app/src/main/java/com/lingion/sleepy/widget/RemoteViewsWidgetHelper.kt:97-102`);滚动形态在 ListView 上挂 PendingIntentTemplate,点条带任意位置同样进 app(`app/src/main/java/com/lingion/sleepy/widget/RemoteViewsWidgetHelper.kt:163-168`)。`requestCode = widgetId` 保证多实例点击互不覆盖,flags 为 `NEW_TASK | CLEAR_TOP` 复用已有任务栈(`app/src/main/java/com/lingion/sleepy/widget/WidgetRoutes.kt:30-38`)。
- **导航三键:不打开 app**,只广播给 receiver 原地翻页(见上文)。

## 相关页面

- [桌面组件总览](Widgets-Overview)
- [组件渲染技术](Widget-Rendering)
- [周系桌面组件](Widget-Week-Family)
- [今日页](Today-Screen)

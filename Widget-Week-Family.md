# 周系桌面组件

> 一句话 TL;DR:WeekList / WeekView / WeekGrid 三个桌面组件,各带一个「· 小」变体,共 6 个 receiver,统一走 RemoteViews + Canvas Bitmap 渲染,数据源、表选择、主题色与 app 内「课表」页保持一致。

## 总览

周系桌面组件指布局形态为「整周」的三类桌面组件:

- **WeekList(列表)**:7 列日列,每天一个胶囊堆叠,带课程数 chip + 课程胶囊。app/src/main/res/xml/week_list_widget_info.xml:3-9
- **WeekView(周视图缩略)**:布局与 WeekList 一致,但课程胶囊改为主题色单色方案,不画彩色背景。app/src/main/java/com/lingion/sleepy/widget/WeekViewWidget.kt:17-22
- **WeekGrid(完整时间网格)**:节次 × 日列的二维网格,复刻 app 内的 CardsGridView。app/src/main/res/xml/week_grid_widget_info.xml:3-9

每个变体都有一个「· 小」版本,文件命名形如 `WeekXxxSmallWidgetReceiver.kt`,内容仅为 6 行的变体壳,只标记 SMALL 档,渲染与数据全部继承基类。app/src/main/java/com/lingion/sleepy/widget/WeekListSmallWidgetReceiver.kt:1-6

## 渲染管线

所有 receiver 共用同一条渲染路径:

1. `onUpdate` / `onAppWidgetOptionsChanged` 调 `goAsync()` 拿 `PendingResult`,在 `Dispatchers.Default` 后台线程跑数据加载 + Bitmap 绘制。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:55-78
2. `loadDataSync` 同步拉数据(7 天 × 当天课程),按 `widgetId` 取绑定表,未绑定走当前表。app/src/main/java/com/lingion/sleepy/widget/WeekListWidget.kt:98-128
3. `RemoteViewsWidgetHelper.computeSizeDp` 从 `OPTION_APPWIDGET_SIZES` 读当前真实 dp 尺寸(API 31+),回退到 MIN_W × MIN_H。app/src/main/java/com/lingion/sleepy/widget/RemoteViewsWidgetHelper.kt:35-68
4. `WidgetBitmapRenderers.renderXxx` 把数据画到 `Bitmap`,然后 `awm.updateAppWidget` 推送。
5. 内容装得下走静态路径;超出容器高度时 WeekList 走 `pushScrollable`(壳图 + 可滚动条带,scope=`SCOPE_WEEKLIST`)。app/src/main/java/com/lingion/sleepy/widget/WeekListWidget.kt:38-57

`WeekGrid` 与前两个不同,直接在 `renderWidget` 内部一次跑完整个渲染流程,不经过 `renderAndPush`。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:85-152

## WeekList(5×4,7 日概览)

### 布局参数

xml 元数据声明默认 5 列 4 行格子。app/src/main/res/xml/week_list_widget_info.xml:3-9
最小尺寸 320×200dp,可拖到 280×160dp。

渲染时:

- 外层圆角背景 20dp(`bg` 色),列内圆角 14dp。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:796-841
- 列数随 `AppPrefs.getVisibleDays(context)` 变化,空集时回退全 7 列(防御默认值)。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:786-815
- 列宽 = (内宽 − 列间隙 × (列数−1)) / 列数。
- 今天列背景 = `primaryContainer`,其他列 = `surfaceContainer`。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:836

### 信息密度

每列自上而下:

1. 星期标题(`dayLabels[dayOfWeek]`,12sp,Bold,居中)。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:846-852
2. 课程数 chip:`"${courses.size} 门"`,`surfaceVariant` 底 + `onSurfaceVariant` 字,圆角 50%。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:855-868
3. 课程胶囊列表:每条课一行 16dp 高,圆角 4dp,底色由 `CourseColorUtil.pickCourseColorIntWithGroupRows` 取黄金角 HSL,文字色根据亮度自适应。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:876-902

### 超出容器:可滚动条带

内容总高度由 `weekListContentHeightDp` 计算:取所有显示列的最大列高 = 状态行 + 标题 + chip + (课程数 × 16dp + 间隙)。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:648-667

超出时壳图保留圆角背景 + 首屏内容,滚动条带从 `SCOPE_WEEKLIST` 拉一张整图横切,滚动位置 0 与壳图像素一致。app/src/main/java/com/lingion/sleepy/widget/ScrollStripService.kt:131-145

### SMALL 变体

`WeekListSmallWidgetReceiver` 仅覆写 `variantHint = SMALL`。app/src/main/java/com/lingion/sleepy/widget/WeekListSmallWidgetReceiver.kt:1-6

xml 声明 3×2 格子,最小 150×110dp。app/src/main/res/xml/week_list_small_widget_info.xml:3-9

`renderWeekList` 在 SMALL + 容器 <150dp 时走 `renderWeekListCompact`:无标题、无 chip、无胶囊,纯文本行显示「今天 + 明天」各一条「周X 课名」,最多 2 行居中。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:724-755

行内容由 `weekListCompactTexts` 解析,锚定规则:取今天 + 明天(ISO 周日→周一循环),每天只取首课(数据已按 `startNode` 排序),全无课显示 `R.string.no_course`。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:695-717

用户把 SMALL 拖大到 ≥150dp 时,内部升档回全量排版。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:762-771

## WeekView(5×4,周视图缩略,单色主题色)

### 与 WeekList 的差异

xml 元数据 5×4 格子,最小 320×200dp。app/src/main/res/xml/week_view_widget_info.xml:3-9
布局参数(列宽、列间隙、列数规则、today 高亮)和 WeekList 完全一致。WeekView 注释明确说明「布局完全一致(7 列竖排胶囊),但课程胶囊无彩色填充」。app/src/main/java/com/lingion/sleepy/widget/WeekViewWidget.kt:17-22

差异点在课程行渲染(`renderWeekViewRegular`):

- 课程名走文字 + 最多 2 行换行(`wrapMax2Lines`),不画胶囊底色,不带彩色。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1091-1113
- today 列文字 = `onPrimaryContainer` @ 0xD1 alpha,其他列 = `onSurfaceVariant`。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1103-1107
- 课程间可加分隔线,由 `AppPrefs.isWidgetSeparator` 开关:ON 画 1dp @ 40% 透明线,OFF 走纯 3dp 留白。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1116-1131
- 每列最多显示前 5 门课(`day.courses.take(5)`)。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:1100

也就是说,WeekList 强调「课程一眼辨识」,WeekView 强调「纯净文字,跟随主题」。

### 紧凑档列选取

SMALL + 容器 <150dp 时走 `renderWeekViewCompact`,不复刻 WeekList 的纯文本行,而是复用全量渲染器画更少的列:从「有课池 + 今天」里按距今天距离最近取 3 列。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:915-921 / 981-992

`weekViewCompactColumns` 是纯函数,可注入 `todayDow` 单测。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:915

## WeekGrid(4×5,完整时间网格)

### 布局参数

xml 元数据 4×5 格子,最小 250×360dp,可拖到 220×260dp。app/src/main/res/xml/week_grid_widget_info.xml:3-9
这是唯一一个竖向格子数 > 横向格子数的周系组件,因为网格天然需要纵向空间堆节次。

尺寸解析有自己的实现:API 31+ 走 `OPTION_APPWIDGET_SIZES` 取最大 SizeF;API<31 回退到 MIN_W × MAX_H。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:104-120
注释强调「必须用实际当前尺寸而不是 MAX resize 边界」,否则会触发字扁 / 黑边 bug。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:91-97

### 网格渲染

`renderBitmap` 在 Bitmap 上全量 Canvas 绘制:

- 容器 18dp 圆角。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:223-225
- 节次行 = `bodyTop + gapH + (i-1) × (slotH + gapH)`,列宽按 `(bodyW - timeW - totalGapW) / dayCount` 计算,带下限防 launcher 返极小宽度。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:206-212
- 表头 = 56dp 高,内含角落 + 7 个 day header(今天是 `primaryContainer` 底 + `primary` 字)。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:281-307
- 时间列 = 40dp 宽,画节次号 + 时间标签(节次号 0.40×slotH,字号自适应)。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:313-337

### 课程卡

每张课程卡:

- 底色 = `pickCourseColorIntWithGroupRows` 取色(groupId 同行的课共享一色),透明度 200/255。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:412-419
- 描边 0.5dp,透明度 80。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:422-428
- 课名走 token 化竖排:CJK 直立、Latin run≥2 旋转 90°、标点按设置逐个旋转或替换为 Unicode Vertical Forms 直立。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:643-676
- 全表统一字号(unifiedCharSize),取每卡理想字号最小值,下限 11dp,上限不超过表头 day-name 字号。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:344-377
- 教室 = 卡片底部小字角标,0.62× 字号,半透明 160/255,按卡片宽字符截断 + `…`。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:553-568

### 冲突分栏

冲突课复用 app 的 `ConflictLayoutEngine.gridDayLanes`,横向按起点 / 宽度比例收缩列宽,无冲突课整列宽。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:394-408
这与 WeekList / WeekView 不一样:那两个把每门课堆在单列,WeekGrid 才真正做空间分栏。

### 空状态

无课表 / 学期后 / 全部无课时画中央文案:

- 学期外:`semester_not_started` / `semester_ended` + `today_semester_out_hint`。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:235-243
- 学期内但无课表:`widget_create_schedule` + `widget_open_sleepy`。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:244-252

学期前状态不画空白,直接走正常课程渲染(`BEFORE_START` 时课程仍按第 1 周显示供预习)。app/src/main/java/com/lingion/sleepy/widget/WeekListWidget.kt:118-119

### SMALL 变体

`WeekGridSmallWidgetProvider` 同样只覆写 `variantHint = SMALL`。app/src/main/java/com/lingion/sleepy/widget/WeekGridSmallWidgetProvider.kt:1-6
xml 声明 2×2 格子,最小 110×110dp。app/src/main/res/xml/week_grid_small_widget_info.xml:3-9

SMALL + 容器 <150dp 时不再画「单列网格脸」,直接走 `pushTodayData(WidgetVariant.SMALL)` 渲染今日课表,与「今日课程·小」像素同源同一张脸。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:131-137
数据侧 `weekGridMinimumTodayData` 把 WeekData 转成今日 WidgetData。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:929-941

## 三个小变体差异

| 维度 | WeekList Small | WeekView Small | WeekGrid Small |
|---|---|---|---|
| 触发条件 | SMALL + 容器 <150dp | SMALL + 容器 <150dp | SMALL + 容器 <150dp |
| 渲染路径 | 纯文本行(今天+明天各 1 行) | 复用全量渲染器画 3 列 | 走 `pushTodayData` 渲染今日脸 |
| 数据模型 | WeekData | WeekData(列选取为子集) | WeekData → WidgetData(只取今天) |
| 拖大升档 | ≥150dp 回全量排版 | ≥150dp 回全量排版 | 不存在(直接走今日管线) |

## 与主 app 周视图 / 网格视图的视觉一致性

- **数据来源同源**:三个组件的 `loadDataSync` 都先按 `widgetId` 查绑定表,未绑定走 `WidgetTableResolver.resolveCurrentTable()`,避免与 app 内选中表不同步。app/src/main/java/com/lingion/sleepy/widget/WeekGridWidgetProvider.kt:722-723
- **主题色跟随 app**:`scheme()` 读 `themeKey` + `isDark`,`themeKey="system"` 时走 Material You 动态取色;`custom:` 前缀走用户自定义主题。app/src/main/java/com/lingion/sleepy/widget/WidgetContent.kt:75-82
- **可见星期设置同步**:`AppPrefs.getVisibleDays` 决定渲染列数,设置页 UI 保证至少 1 天。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:786-788
- **周视图缩略与 WeekStrip 同源**:WeekView 是 `CourseTableView.DaySummaryCell` 的 Canvas 复刻,渲染注释明确「复刻 DaySummaryCell」。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:960
- **网格复刻 CardsGridView**:`WeekGridPreviewActivity` 直接调 `ui.component.CardsGridView` 做真 1:1 预览,验证渲染器与 app 网格视图的视觉一致性。app/src/main/java/com/lingion/sleepy/widget/WeekGridPreviewActivity.kt:86-95
- **别名开关**:所有 widget 读 `AppPrefs.isWidgetUseAlias` 决定课名显示别名还是原名。app/src/main/java/com/lingion/sleepy/widget/WidgetBitmapRenderers.kt:783

## tap 路由

点击桌面组件任意区域都触发同一 PendingIntent(由 `WidgetRoutes.tapIntent` 构造),`requestCode = widgetId` 保证多实例互不干扰,启动 `MainActivity`。app/src/main/java/com/lingion/sleepy/widget/WidgetRoutes.kt:35-40

## 相关页面

- [架构总览](Architecture)
- [课表页](Schedule-Screen)
- [周视图](Week-View)
- [网格视图](Grid-View)

# Today Screen

> 本文基于 v1.0.54。TL;DR:今日页固定显示"今天"要上的课——无翻页、无刷新控件,数据随课表自动更新;冲突课横向分栏,点卡片弹详情。

路径锚点相对 `app/src/main/java/com/lingion/sleepy/`,如 `util/DateUtils.kt:35` 指 `app/src/main/java/com/lingion/sleepy/util/DateUtils.kt` 第 35 行。

## 数据口径

今日页只认 `LocalDate.now()`(`ui/screen/today/TodayScreen.kt:61`)。周视图的 `selectedWeek` 不参与,页面没有翻页手势,也没有周次切换控件。

周次每次重组现算:`DateUtils.currentWeek(startDate, today)` 把学期起始日归一到所在周周一,再按天数差除以 7,结果至少为 1(`util/DateUtils.kt:35-43`);归一这步保证周二开学的学期不会整周偏移。无课表时回落 `state.currentWeek`(`ui/screen/today/TodayScreen.kt:63`)。

过滤链分两层:

1. 学期状态判定。`DateUtils.semesterStatus(startDate, maxWeek, today)` 返回 `BEFORE_START / IN_RANGE / AFTER_END`,起始日解析失败按 `IN_RANGE` 处理(`util/DateUtils.kt:20-32`)。学期外直接给空列表,连周次过滤都不走(`ui/screen/today/TodayScreen.kt:64-69`)。
2. 学期内按"星期 + 周次"过滤:`course.day == 今天 && course.inWeek(actualWeek)`。`inWeek` 先查 `[startWeek, endWeek]` 区间,再按 `type` 分派:0 每周、1 单周(`week % 2 == 1`)、2 双周(`week % 2 == 0`)、3 按周次列实际指定的周(`data/entity/CourseEntity.kt:125-134`)。

排序前做一次 ownTime 归一化:每门课过 `normalizeNode(timeJson)`。ownTime 课的 `startNode/step` 落库值可能是表单占位值,归一化按真实起止时间反算等效节点;勾了"非常规节次"的边缘槽位卡(`isIrregularNode`)保持原位不重映射(`data/entity/CourseEntity.kt:163-170`)。随后整列表按 `startNode` 升序排(`ui/screen/today/TodayScreen.kt:71-76`)。

冲突分组走时间域。`ConflictLayoutEngine.weekLaneRows(courses, timeJson)` 在 `timeJson` 非空时按分钟域划分区域:ownTime 课用自身起止时间,常规课用节次真实起止(`effectiveCourseTime` 同一契约);一方时间解析不出来,两课判不相交——宁漏报不误报(`util/ConflictLayoutEngine.kt:89-139`)。时间零交集的 ownTime 课对不会因为落库的占位节点相同被并成假冲突行。课与课的节次区间经传递闭包相连:1-2 节与 2-3 节共享节次即入同一区域,链式共享继续传播(1-2 / 2-3 / 3-4 三课同区域);1-2 节与 3-4 节无共享节次,分属两区域(`util/ConflictLayoutEngine.kt:390-405`)。

## 头卡

头卡是 `TodayHeader`(`ui/screen/today/TodayScreen.kt:177-229`):`surfaceContainer` 底、圆角 16dp、内边距 16dp。

```text
┌──────────────────────────────┐
│ 今天                          │  labelMedium
│ 9月12日  星期六                │  headlineMedium + titleMedium
│                              │
│ [第 2 周]  [4 节课程]          │  chip 行
└──────────────────────────────┘
```

两颗 chip(`Stat`:labelMedium 加 Medium 字重,内边距水平 12dp 垂直 6dp,圆角 12dp,`ui/screen/today/TodayScreen.kt:233-243`):

- 学期内显示"第 N 周",`primaryContainer` 底;学期外这颗换成状态 chip——"学期未开始"或"学期已结束",`secondaryContainer` 底。直接显示"第 1 周"会误导,状态语义优先(`ui/screen/today/TodayScreen.kt:215-222`)。
- 第二颗恒为节次 chip:`todayCourses.size` 为 0 显示"无课",否则"N 节课程",`tertiaryContainer` 底(`ui/screen/today/TodayScreen.kt:223-227`)。

## 列表与冲突分栏

`LazyColumn` 四周 contentPadding 16dp,悬浮 Dock 底栏模式(nav_dock=true)下底部再追加 Dock 总高(`LocalNavExtraBottomPadding`,贴底模式为 0),项间距 16dp(`ui/screen/today/TodayScreen.kt:93-100`)。顺序:头卡 → 空态或 `SectionHead`(标题"今日课程",右侧计数"N 节课") → 课程行。

行分组在 `LazyColumn` 外 `remember(todayCourses, timeJson)` 完成——`LazyListScope` 不是 composable 上下文,分组不能写在 item lambda 里(`ui/screen/today/TodayScreen.kt:83-87`)。课程集或时间表一变,分组整个重算,渲染层无缓存。

每行是一个 `WeekLaneRow`:行内全部课、`courseId → 栏位序号` 映射、总栏数(`util/ConflictLayoutEngine.kt:462-466`)。两种渲染:

- `laneCount == 1`:无冲突,整宽单卡。`item(key = 课程id)`,key 是 Long 型主键。
- `laneCount > 1`:冲突区域一行多栏。`Row` 高度 `IntrinsicSize.Min`,栏间水平间距 6dp,栏与栏之间画 0.5dp 宽竖线(`onSurface` 透明度 0.3,即 `Alpha.hairline`),每栏 `weight(1f)` 均分,同栏多卡纵向堆叠、间距 6dp。key 为 `"conflict-<行首课id>"` 字符串(`ui/screen/today/TodayScreen.kt:111-158`)。

```text
┌───────────────┬───────────────┐
│ 高数 3-4节     │ │ 大学物理 3-4 │   ← 冲突行:2 栏,0.5dp 竖线分隔
└───────────────┴───────────────┘
┌──────────────────────────────┐
│ 英语 5-6节(整宽单卡)           │
└──────────────────────────────┘
```

栏位划分用 `chainGroups` 贪心最大独立集:每轮挑出能并排的最多门课作为一栏,零重叠的课进同一栏,重叠课各占一栏;3 门课分成 2 组就只出 2 栏(`util/ConflictLayoutEngine.kt:351-378`)。行与行之间按行首课 `startNode` 升序穿插(`util/ConflictLayoutEngine.kt:515`)。

key 策略:单课行用课程 Long 主键,冲突行加 `conflict-` 前缀避免与单课行撞 key;同一门课在行结构里只出现一次,删除一门课只影响它所在的行。

## 课程卡视觉规格

`TodayCourseCard`(`ui/screen/today/TodayScreen.kt:305-382`):整卡 `fillMaxWidth`,圆角 16dp,底色取自取色结果,内边距 12dp,内部横排间距 12dp、内容顶端起排。

```text
┌────────────────────────────────┐
│ ┌─ 76dp ─┐                     │
│ │ 3-4节   │ 高等数学            │  titleMedium SemiBold,≤2 行
│ │ 08:00-  │ 张三 · 21B4115      │  bodySmall,"老师 · 教室"
│ │ 09:35   │                     │
│ └────────┘                     │
└────────────────────────────────┘  内边距 12dp,横排间距 12dp
```

- 左列时间槽固定宽 76dp,防止 "10:20-12:45" 这类长串被右列挤压截断。上行节次/时间(titleMedium 加粗,`shortNodeString` 输出 "3-4节" 或 ownTime 的 "18:30-20:55"),下行具体钟点(labelSmall,`maxLines = 1` 加 `softWrap = false`,文字透明度 0.8 即 `Alpha.highContent`)。
- 右列 `weight(1f)`:课名最多 2 行;teacher 或 room 任一非空时,隔 4dp 接 meta 行,两者都在用 " · " 连接,只有一个就只显示那一个。

ownTime 课恒显真实时间:`ownTime` 为真且 `startTime/endTime` 非空就直接输出 "startTime-endTime",否则拿节次去时间表里查 `courseTimeString`(`ui/screen/today/TodayScreen.kt:321-325`)。归一化只改内部节点,卡片上永远给用户看钟点。

取色入口是 `CourseColorUtil.pickCourseColorComposeWithGroupRows`(`ui/screen/today/TodayScreen.kt:312-318`),按 `colorMode` 三态:

- `CUSTOM`(2):直接解析该行自己的 `color` 字段,解析失败回落灰底。
- `AUTO`(1):组色源 hue + 黄金角 137.508° 按行序推进,同门课多节次色相依次错开(`GoldenAngleColor.forRow`,`util/CourseColorUtil.kt:298-304`)。
- `GROUP`(0)及未知值:先看该行 `color` 字段——非空白且非哨兵值(默认紫 `#FF6750A4`)就直接用它(WakeUp 导入的组色存这里);字段空白或哨兵值才按 `stableHue(groupId)` 撒色,整门课一个色(`util/CourseColorUtil.kt:226-235`)。

hue 种子必须是 `groupId` 而非 `course.id`:`groupId` 是课程身份标识,导入/复制后保持稳定;`course.id` 是数据库自增主键,随导入顺序漂移,拿它当种子会让同一门课的多个节次各占一色、三台设备三个色(`util/CourseColorUtil.kt:49-54`)。AUTO/GROUP 模式传入 `groupRows`(今日页内同 `groupId` 的全部行)参与算色;设置里开"无色模式"后,AUTO 统一回落 `surfaceVariant` 灰,GROUP 里没有自定义色的行同样回落——已有自定义色(CUSTOM 手动色、GROUP 组色)不被覆盖(`util/CourseColorUtil.kt:220-235`)。

文字色亮度自适应(`CourseColorUtil.textColorOn`,`util/CourseColorUtil.kt:103-107`):背景按 BT.601 权重(绿 0.587 最重)算亮度,低于 0.5 切白字;否则暗色主题黑字、亮色主题 `onSurface`。用户自定义深色课色上不再出现深字压深底。

## 无课态

`EmptyToday`(`ui/screen/today/TodayScreen.kt:246-302`):`surfaceContainer` 卡,内边距 32dp,`Icons.Outlined.Schedule` 图标 48dp,纵向间距 12dp,按 `semesterStatus` 三分支:

| 状态 | 标题 | 副文案 |
|---|---|---|
| `BEFORE_START` | 学期未开始 | 学期范围外,课程仅供参考 |
| `AFTER_END` | 学期已结束 | 学期范围外,课程仅供参考 |
| `IN_RANGE` 且当天无课 | 今天没有课哦 | 今日无课程 |

头卡的周次 chip 与空态分支同步变化,两处读同一份 `semesterStatus`。

页面没有下拉刷新。数据来自 `ScheduleViewModel` 订阅的 Room Flow,切表、增删改课自动推给 UI(`ui/screen/schedule/ScheduleViewModel.kt:93-97`);今天、周次、学期状态每次重组用系统时间现算。跨过午夜、跨入新学期、改了课表,今日页自己变。

## 详情弹层

点任意课程卡弹出 `CourseDetailSheet`(`ui/component/CourseDetailSheet.kt:62-146`):`ModalBottomSheet`,顶部圆角 28dp,`skipPartiallyExpanded` 直达全高。今日页把 `allCourses` 限为今天的课,冲突判定只在今日范围内找(`ui/screen/today/TodayScreen.kt:163-167`)。内容自上而下:

- 头部:课名(titleLarge,最多 3 行省略),课名空白回落"课程详情"。
- 时间 chip:`nodeString` 输出("第1-2节"或 ownTime 的 "18:30-20:55"),`secondaryContainer` 底、圆角 12dp。
- 明细行(键列固定宽 54dp,bodyMedium):课程(空白显示 "—")、老师(非空才显)、地点(非空才显)、时间——格式"节次 (startWeek-endWeek周)"、备注(非空才显)。
- 默认置顶选择区:渲染条件是双重的——该课落在一个冲突簇(同日 ≥2 门课区间相交),且该簇按 `chainGroups` 分出的图层数 ≥2。单图层意味着所有课本就能并排、没有"谁压谁",选择无意义(`ui/component/CourseDetailSheet.kt:169-171`)。每行一个 RadioButton 对应一个图层,行文本是该图层全部课程名的顿号连接,超长省略;默认无勾选(系统按 `step 降 > startNode 升 > id 升` 自动排),勾选后按簇键 `day:startNode:step` 持久化,再点一次取消。冲突簇、置顶与 N≥3 轮换的完整语义见 [冲突课程](Conflict-Courses)。
- "编辑这节课"按钮:传入 `onEdit` 时显示,主色底、圆角 16dp。

置顶选择的落点在两个宿主不同。今日页调 `CourseDetailSheet` 时没传 `onDefaultTopChanged`,勾选走纯持久化路径,直接写 `AppPrefs`(`ui/component/CourseDetailSheet.kt:206-210`)。课表页传了回调,勾选瞬间同时做三件事:会话级换层(网格同帧刷新)、清掉该簇的临时轮换步数、写 `AppPrefs`(`ui/screen/schedule/ScheduleScreen.kt:305-312`)。

点编辑按钮会先关弹层,再回调 `onEditCourse`。两个宿主都把它接到 `editingCourse` 状态,进入全屏 `AddCourseScreen` 编辑会话(`MainActivity.kt:497`、`MainActivity.kt:500`、`MainActivity.kt:284-286`);课表页顶栏的"手动加课"入口走的是另一条 `pushOverlay(AddCourse)` 通道(`MainActivity.kt:495`)。编辑会话刻意不进 overlay 栈、不做状态保存——`CourseEntity` 无法 Bundle 化,旋转或进程恢复后丢弃整个会话,防止恢复成空表单被当成新课重复添加(`MainActivity.kt:280-283`)。保存成功后 `currentTab` 固定切到课表页:从今日页进编辑,存完落在课表页(`MainActivity.kt:285`)。

## 相关页面

- [课程数据模型](Course-Model)
- [冲突课程](Conflict-Courses)
- [导航](Navigation)

> 源码:`ui/screen/today/TodayScreen.kt` · `ui/component/CourseDetailSheet.kt` · `util/ConflictLayoutEngine.kt` · `util/CourseColorUtil.kt` · `util/DateUtils.kt` · `data/entity/CourseEntity.kt` · `ui/screen/schedule/ScheduleViewModel.kt` · `MainActivity.kt`

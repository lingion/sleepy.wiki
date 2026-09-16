# 工具函数

> 一句话 TL;DR:`app/src/main/java/com/lingion/sleepy/util/` 下 12 个工具类各管一件事——日期周次、节次换算、拼音搜索、课程配色、冲突明细等,这页逐个讲它们做什么、被谁调用、行为细节。

## 总表

| 文件 | 职责 | 主要调用方 |
|---|---|---|
| DateUtils.kt | 日期格式化、学期周次计算、周一归一 | 课表/今日/Widget 共 20 个文件,如 ScheduleScreen.kt、CourseNotificationScheduler.kt |
| TimeTableUtils.kt | timeJson(作息表)解析、节次↔时间换算、作息合并 | CourseEntity、ScheduleRepository、AddCourseScreen、各 Widget 共 23 个文件 |
| PinyinMatcher.kt | 拼音首字母搜索匹配 | SchoolSelectScreen(唯一调用点,详见[拼音搜索](Search-Pinyin)) |
| CourseDisplayUtil.kt | 课程展示名(原名或别名) | CourseTableView、ConflictCard、WeekGridWidgetProvider、WidgetBitmapRenderers |
| CourseColorUtil.kt | 课程底色分配(单一事实来源) | CourseTableView、TodayScreen、ConflictCard、WeekGridWidgetProvider、WidgetBitmapRenderers、WidgetContent、Theme.kt |
| WeekRangeOverlap.kt | 两个周次区间是否有公共上课周 | AddCourseScreen.kt:879 |
| ConflictDetailReporter.kt | 保存加课时生成冲突明细文案 | AddCourseScreen.kt:349 |
| FeedbackComposer.kt | 拼装 GitHub Issue URL 与 mailto 链接 | AboutScreen.kt:84-106 |
| MarkdownBlocks.kt | 更新日志 Markdown 解析为块结构 | UpdateChangelogDialog.kt:170,208 |
| HighRefreshRate.kt | 把窗口刷新率钉到屏幕最高档 | MainActivity.kt:110、GeneralSettingsScreen.kt:630 |
| VersionUtils.kt | 语义化版本号比较 | UpdateManager.kt:50、UpdateInfo.kt:45 |
| LocaleHelper.kt | 应用内语言切换(Context 注入 locale) | MainActivity.kt:78 |

`util/` 目录还有 AppPrefs、HolidayManager、ConflictLayoutEngine、UpdateManager 等文件。HolidayManager 见[节假日系统](Holiday-System),不在本页范围。

## DateUtils:日期与周次

纯 JVM 实现,不依赖 Android Context(`app/src/main/java/com/lingion/sleepy/util/DateUtils.kt:11`),单测方便。

关键行为:

- 标准日期格式 `yyyy-MM-dd`(`DateUtils.kt:15`),完整输出用 `fullDate`(`DateUtils.kt:87`),短格式 `MM-dd`(`DateUtils.kt:83`),假期页用的无前导零 `M/d` 用 `shortDateSlash`(`DateUtils.kt:114-115`,调用见 HolidaySettingsScreen.kt:420)。
- **周一归一**:应用约定学期起始日必须是周一,但历史数据或手填可能是任意日期。`mondayOf` 把日期归到所在周的周一(`DateUtils.kt:56-57`);`normalizeStartDate` 归一字符串并在解析失败时原样返回(`DateUtils.kt:60-65`)。写库前统一走这里——导入确认(ImportSheet.kt:1293)、编辑课表(EditTableScreen.kt:289)、教务导入(JwImportViewModel.kt:609,文件位于 `app/src/main/java/com/lingion/sleepy/data/jw/`)三个入口都调了。
- `currentWeek` 算今天是学期第几周(1-based),学期外钳制到 1(`DateUtils.kt:35-43`)。`semesterStatus` 返回 BEFORE_START / IN_RANGE / AFTER_END 三态,起始日同样先做周一归一,保证与 currentWeek 同一口径(`DateUtils.kt:20-32`)。
- `dateOfWeek` 从「周数 + 星期几」反推具体日期(`DateUtils.kt:68-71`);`chineseDay` 出「周一」到「周日」(`DateUtils.kt:90-99`),多语言场景用 `localizedDay` 读 `R.array.day_names`(`DateUtils.kt:102-111`)。

测试:DateUtilsTest.kt 共 24 个 `@Test`,覆盖周二起始归一、学期边界、归一后 currentWeek 与 semesterStatus 一致性等(`app/src/test/java/com/lingion/sleepy/util/DateUtilsTest.kt:8-153`)。

## TimeTableUtils:节次与作息

管理 `TimeTableEntity.timeJson`,格式为 `[{"node":1,"start":"08:00","end":"08:45"},...]`(`app/src/main/java/com/lingion/sleepy/util/TimeTableUtils.kt:13-17`)。

关键行为:

- `DEFAULT_TIME_JSON` 是 12 节默认作息,是唯一权威默认值(`TimeTableUtils.kt:27-40`)。
- `timeSlotsFor` 把 JSON 转成逐节 TimeSlot 列表供 UI 渲染(`TimeTableUtils.kt:63-78`);`courseTimeString` / `courseTimeParts` 把「第 N 节起共 M 节」换算成「开始-结束」时间,课程自带时间(ownTime)时直接用自带值(`TimeTableUtils.kt:84-101`)。
- `timeToNode` 反方向换算:根据 startTime/endTime 反算等效的(起始节, 节数),起始向下取整,结束停在节次空隙前、绝不跨过空隙吸附到下一节(`TimeTableUtils.kt:120-139`)。
- 非常规时间课(跨午休等)渲染:`timeToFractionalRows` 按真实分钟算出网格内的浮点行坐标(`TimeTableUtils.kt:155-178`);`buildRenderSlotPlan` 在课尾溢进节次空隙时合成渲染期占位节次,占位行权重下限 0.36 行(`TimeTableUtils.kt:190,217-276`)。占位节次只存在于渲染,不写回 timeJson。2026-09-16 起 `placeholderTextFits`/`placeholderExpandedWeight` 提供占位行文字适配检测与展开权重(随行高/缩放联动的纯几何函数);另有 `QqJoin` 构造 QQ 加群拉起链(show_pslcard 群资料卡直拉为主通道,官方加群组件仅在持有 qun.qq.com 生成的 key 时生成)。
- 编辑与合并:`parseTimeSlotRows` / `buildTimeJsonFromRows` 负责 JSON↔行模型互转(`TimeTableUtils.kt:300-329`);`mergeMostComplete` 是「哪个大用哪个」的无损合并,结果节次数 = max(两边声明数, 导入课程实际到达的最大节),任何一方不得压小另一方(`TimeTableUtils.kt:367-390`);`remapCourseNodes` 在作息表变更后把旧课按真实时间重映射到新表节次(`TimeTableUtils.kt:400-419`)。
- 课表外节次:第 0 节、第 -1 节、第 13 节这类边缘节次带 `edge=before/after` 元数据,与标准 1..N 节严格区分(`TimeTableUtils.kt:441,464-478`)。删课后 `reclaimUnusedEdgeNodes` 回收无课引用的边缘节点(`TimeTableUtils.kt:499-508`)。
- `effectiveCourseTime` 是逐卡时间解析契约:非常规时间课直接用自带起止,边缘槽位用槽位默认时间,标准课用 1..N 节次时间(`TimeTableUtils.kt:537-554`)。

测试:TimeTableUtilsEdgeNodeTest.kt 18 个、TimeTableUtilsMergeTest.kt 5 个、EdgeCandidatesTest.kt 6 个 `@Test`,位于 `app/src/test/java/com/lingion/sleepy/util/`。

## PinyinMatcher:拼音首字母搜索

零依赖的拼音首字母匹配器(`app/src/main/java/com/lingion/sleepy/util/PinyinMatcher.kt:6`)。仓库内唯一调用点是学校选择页(SchoolSelectScreen.kt:142)。算法细节、生效范围、性能与测试单独成页,见[拼音搜索](Search-Pinyin)。

## CourseDisplayUtil:课程别名展示名

issue#26 引入的展示名解析(`app/src/main/java/com/lingion/sleepy/util/CourseDisplayUtil.kt:5-13`):别名只改「显示成什么」,不改课程身份。匹配、导出、通知、详情等身份场景直接读 `courseName`,不经此工具。

- `displayName(course, useAlias)`:开关关闭返回原名;开启时返回 trim 后的别名,别名空串回退原名(`CourseDisplayUtil.kt:18-22`)。
- 另有按行混合判断的重载,供周视图两栏等场景(`CourseDisplayUtil.kt:25-26`)。

调用方:网格走 `AppPrefs.isGridUseAlias`(CourseTableView.kt:456),周视图走 `isWeekUseAlias`(CourseTableView.kt:1069),Widget 走 WidgetBitmapRenderers.kt:147。

测试:CourseDisplayUtilTest.kt 6 个 `@Test`。

## CourseColorUtil:课程底色

课程配色的单一事实来源,收敛了原先分散在四个文件里的私有副本(`app/src/main/java/com/lingion/sleepy/util/CourseColorUtil.kt:9-24`)。

取色决策树(所有入口同源,`CourseColorUtil.kt:15-18`):

1. 用户自定义颜色(color 字段非空且非哨兵值)→ 直接用(`CourseColorUtil.kt:63-64`)。哨兵值 `#FF6750A4` 与主题默认紫相同,用户主动选紫色会被误判为「未设置」,代码内 TODO 记录了后续换布尔字段的计划(`CourseColorUtil.kt:33,60-62`)。
2. 「无色」模式开启 → 返回中性灰(`CourseColorUtil.kt:168`)。
3. 否则按黄金角 137.508° 基于 groupId 撒色相,同门课永远同色(`CourseColorUtil.kt:30,53-54,169-172`)。hue 种子用 groupId,因为数据库自增 id 会随导入顺序漂移(`CourseColorUtil.kt:50-52`)。

亮暗主题参数:亮色饱和度 0.55 / 亮度 0.82,暗色 0.40 / 0.28(`CourseColorUtil.kt:36-45`)。Compose 路径入口 `pickCourseColorCompose`(`CourseColorUtil.kt:159-173`),Canvas/Widget 路径入口 `pickCourseColorInt`(`CourseColorUtil.kt:179-193`),两套返回类型共享同一逻辑。

配套能力:

- 文字色自适应:按 BT.601 加权亮度选白字/黑字/主题字,深色自定义课色上文字可读(`CourseColorUtil.kt:83-107`)。
- issue#22 同名课多地点后新增按行 3 态入口 `pickCourseColorComposeWithGroupRows` / `pickCourseColorIntWithGroupRows`:CUSTOM / AUTO / GROUP 三种 colorMode 各自走不同分支,AUTO 模式由同文件 `GoldenAngleColor.forRow` 在组色源基础上按行序号推进黄金角(`CourseColorUtil.kt:209-268,285-320`)。旧的整课取色入口保留给 WidgetContent 等 group 级渲染(`CourseColorUtil.kt:197-199`)。

调用方:CourseTableView、TodayScreen、ConflictCard、WeekGridWidgetProvider、WidgetBitmapRenderers、WidgetContent、Theme.kt、CustomSchemeDeriver.kt(共 8 个文件)。

## WeekRangeOverlap:周次区间交叠

单个顶层函数 `weekRangesOverlap`,判断两门课的周次区间有没有公共上课周(`app/src/main/java/com/lingion/sleepy/util/WeekRangeOverlap.kt:5-22`)。

- 课型参数:0=每周,1=单周,2=双周,3=按周次列实际指定;奇偶按绝对周号判定(`WeekRangeOverlap.kt:4`)。
- 算法:先取两区间交集 [lo, hi],交集为空直接 false;再逐周检查该周是否同时命中两课的奇偶限定,任一周同时命中即相交(`WeekRangeOverlap.kt:9-21`)。

调用方:加课编辑页的冲突预检(AddCourseScreen.kt:879)。ConflictDetailReporter 内部用了同一套奇偶语义(ConflictDetailReporter.kt:139)。

测试:WeekRangeOverlapTest.kt 8 个 `@Test`,覆盖单双周错开、单对单相交、每周对单周等组合(`app/src/test/java/com/lingion/sleepy/util/WeekRangeOverlapTest.kt:11-53`)。

## ConflictDetailReporter:保存时冲突明细

加课保存时不拦截冲突,改为把撞车细节讲给用户(`app/src/main/java/com/lingion/sleepy/util/ConflictDetailReporter.kt:6-9`)。只报新草稿参与的冲突,存量课之间的互撞不报。

- `draftConflictDetails` 输入草稿 + 存量 + 星期名,输出结构化 `ConflictDetail` 列表(和哪门课、星期几、节次交集、公共周),每对(草稿, 存量)至多一条,按存量课节点位置升序(`ConflictDetailReporter.kt:21-28,50-84`)。
- 重叠判定分钟级优先:两课都能解析出真实时间区间就用半开区间相交;任一解析失败回落节点区间判定,数据脏时不静默漏报(`ConflictDetailReporter.kt:102-109`)。ownTime 课比较前先按真实时间反算归一节点,避免按 UI 占位节点漏报(`ConflictDetailReporter.kt:35-36`)。
- `weekText` 输出「第1-16周」「单周 第1-15周」「第5-8周」这类可直接嵌句子的文案,奇偶限定取实际命中的首末周(`ConflictDetailReporter.kt:131-159,171-180`);`formatDetail` 按调用方传入的模板拼行(`ConflictDetailReporter.kt:87-88`)。

调用方:AddCourseScreen.kt:349-351,文案模板由 Composable 里 stringResource 传入,本文件不碰 Android 资源(`ConflictDetailReporter.kt:11-12`)。

测试:ConflictDetailReporterTest.kt 10 个 + ConflictDetailWeekScopeTest.kt 4 个 `@Test`。

## FeedbackComposer:反馈链接拼装

拼装 GitHub 新 Issue URL 和 mailto 链接,关于页用它跳转(`app/src/main/java/com/lingion/sleepy/util/FeedbackComposer.kt:5-8`)。应用不调 GitHub API,只构造 URL 交给系统浏览器或邮件客户端。

- `githubIssueUrl`:参数按 `?template=` → `?title=` → `?body=` 顺序拼,保证 GitHub 优先识别 Issue 模板(`FeedbackComposer.kt:31-46`)。目标仓库硬编码 `lingion/sleepy`(`FeedbackComposer.kt:18`)。
- `mailtoUri`:默认收件邮箱为应用内置的作者反馈邮箱(`FeedbackComposer.kt:19,52-61`)。
- 诊断块只含版本、系统、设备、分辨率、语言、构建类型,不含课表内容等隐私数据;Markdown 特殊字符反斜杠转义防注入,所有用户可控字符串做 URL 编码(`FeedbackComposer.kt:9-12,67-76,98-109`)。

调用方:AboutScreen.kt:84(组装 Diagnostic)、96(GitHub)、106(mailto)。

测试:FeedbackComposerTest.kt 7 个 `@Test`。

## MarkdownBlocks:更新日志渲染

纯 Kotlin 的 Markdown 解析,无 Android/Compose 依赖(`app/src/main/java/com/lingion/sleepy/util/MarkdownBlocks.kt:4`)。取代第三方库:解析出确定的块结构后由 UpdateChangelogDialog 用 Compose 显式排版,视觉效果由本仓库代码决定(`MarkdownBlocks.kt:6-9`)。

- 覆盖 release notes 实际用到的语法:`#` 标题(1-6 级)、`-` 列表、`**粗体**`、`` `代码` ``、`[文字](url)`、普通段落;其余语法按普通文本原样显示(`MarkdownBlocks.kt:11-13`)。
- `parse` 输出 `Block.Heading` / `Block.Bullet` / `Block.Paragraph`,连续列表项合为一组、空行是块边界(`MarkdownBlocks.kt:34-78`)。
- `parseInline` 一趟扫描输出粗体/代码/链接有序 span 列表(`MarkdownBlocks.kt:81-114`)。

调用方:UpdateChangelogDialog.kt:170(块渲染)、208(行内渲染)。

测试:MarkdownBlocksTest.kt 11 个 `@Test`。

## HighRefreshRate:高刷新率

app 不表态时 SurfaceFlinger 默认投 60Hz 票,120Hz 屏上动画只有 60 帧(`app/src/main/java/com/lingion/sleepy/util/HighRefreshRate.kt:9-11`)。

- `apply(activity, enabled)`:开启时在与当前模式同分辨率的档位里挑最高刷新率,用窗口级 `preferredDisplayModeId` 钉住——比 `preferredRefreshRate` 软请求可靠(`HighRefreshRate.kt:19-38`)。只挑同分辨率档位,不为刷率切分辨率(`HighRefreshRate.kt:31`)。
- 关闭时清掉 `preferredDisplayModeId`,交回系统省电调度(`HighRefreshRate.kt:22-27`)。
- 开关状态存于 `AppPrefs.isHighRefresh`(AppPrefs.kt:235)。

调用方:MainActivity.kt:110(启动时应用)、GeneralSettingsScreen.kt:630(设置页开关切换)。依赖 Activity,无 JVM 单测。

## VersionUtils:版本号比较

语义化比较 `v1.2.3`、`1.2.3-debug` 这类 release 名称(`app/src/main/java/com/lingion/sleepy/util/VersionUtils.kt:3`)。剥掉 `v` 前缀后用正则提取全部数字段逐段比较,缺的段补 0(`VersionUtils.kt:5-17`)。

调用方:UpdateManager.kt:50(判断远端版本是否更新)、UpdateInfo.kt:45。

测试:VersionUtilsTest.kt 1 个 `@Test`。

## LocaleHelper:应用内语言切换

不依赖 AppCompat,通过 `createConfigurationContext` 给 Context 注入 locale(`app/src/main/java/com/lingion/sleepy/util/LocaleHelper.kt:10-15`)。

- 支持语言:`zh-CN`、`zh-TW`、`en`、`ja`、`es`,其余回落系统默认(`LocaleHelper.kt:18-25`)。
- `wrap` 除了 setLocale 还显式设 `LocaleList` 和 `layoutDirection`——现代 Android 资源解析优先看 LocaleList,RTL 语言需要方向同步(`LocaleHelper.kt:28-58`);再对部分 OEM ROM 做一次 `updateConfiguration` 强制刷新作为补充手段(`LocaleHelper.kt:45-57`)。
- `wrapDefault` 从 AppPrefs 读当前语言,读不到用 `zh-CN`;无论哪种语言都强制 wrap,防止系统 locale 覆盖(`LocaleHelper.kt:61-69`)。

调用方:MainActivity.kt:78 在 `attachBaseContext` 接入。依赖 Android Context,无 JVM 单测。

## 相关页面

- [架构总览](Architecture)
- [时间槽系统](TimeSlot-System)
- [冲突课程](Conflict-Courses)
- [数据层](Data-Layer)

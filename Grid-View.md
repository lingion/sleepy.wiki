# 网格视图

> 本文基于 v1.0.54。一句话 TL;DR:课表页两种视图里的「网格」——按节次时间轴绝对定位的课程卡片矩阵。这页讲布局规则、卡片规格、点击行为和配色算法,给用户和想改这块代码的贡献者看。

## 入口与切换

课表页顶部的分段切换器在两个视图之间切:`Full`(周视图)和 `Cards`(网格),文案分别是「周视图」和「网格」(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:80`,字符串 `app/src/main/res/values/strings.xml:421-422`)。切换只改会话状态;启动默认由「我的 → 通用 → 启动默认页」控制,存储键 `start_view`,默认 `full`(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:58`)。

网格视图的渲染入口是 `CardsGridView`(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:104`),由 `app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:264` 在 `ViewMode.Cards` 分支调用,传入当周课程、作息表、可见星期(设置里可关掉周末等,`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:60`)和节假日灰显天集合(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:242-254`)。桌面组件「本周课表(网格)」按同一套布局 1:1 复刻(`app/src/main/java/com/lingion/sleepy/widget/WeekGridPreviewActivity.kt:40`)。

## 布局结构

整体是「表头 + 固定高度网格体」两层,装在一个可竖向滚动的 Column 里(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:202-237`):

```text
┌───────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│       │  周一    │  周二   │  周三    │  周四   │  周五    │ ← 表头,当天高亮
├───────┼─────────┼─────────┼─────────┼─────────┼─────────┤
│ 第1节  │         │ ▓▓▓▓▓▓  │         │         │         │
│ 08:00 │         │ ▓ 高数  │         │         │         │ ← 卡片用 offset 定位
│ 第2节  │         │ ▓▓▓▓▓▓  │         │         │         │
│ 09:00 │         │         │         │         │         │
│  ...  │  同一格撞车的课整格交给 ConflictClusterCard          │
└───────┴─────────┴─────────┴─────────┴─────────┴─────────┘
   ↑ 时间栏 68dp        列宽 colW 由剩余宽度均分
```

三个数字定下骨架,全部乘缩放系数(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:160-165`):表头行高 52dp、时间栏宽 68dp、每行高 52+4=56dp。列宽在运行时算:`(maxWidth - 时间栏宽 - 间隙×(天数+1)) / 天数`(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:191`)。时间栏和课程卡放在同一个 Box 里,靠 `Modifier.offset` 定位到各自的 (x, y),滚动天然同步(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:237-259`)。滚动尾部为悬浮 Dock 预留等高空白,最后一节课能滚到 Dock 上方(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:199-200,376`)。

两处特殊定位:自定义时间(ownTime)的课按真实分钟折算成小数行坐标,高度按比例算,保底 0.3 行防止超短课点不到(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:351-357`);连堂课的跨行高度按节次数截到网格剩余行数以内(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:344-345`)。课表存在跨节次空隙的非常规课时,渲染期合成占位行,占位行只显示时间、高度按真实分钟占比(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:128-133`)。

### 整体缩放与圆角

设置里两根滑杆(我的 → 通用,「主页显示设置」卡片):

| 设置 | 键 | 范围 | 默认 |
|---|---|---|---|
| 网格视图缩放 | `grid_scale` | 70%~130% | 100% |
| 卡片圆角 | `grid_corner_ratio` | 0~200% | 100% |

(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:65,67`)。缩放联动字号、行高、间距、圆角、内边距,12 节连堂课表缩到 70% 可以一屏放下(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:153-154`);它只作用于这个视图,周视图有自己的 `week_scale`,桌面组件两边都不吃。圆角是系数乘基准值:课程卡 12dp、表头 16dp,`RoundedCornerShape(12 * scale * cornerRatio).dp`(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:450`)。

## 表头与时间栏

表头单元格(`DayHeadCell`,`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:534`)第一行显示星期,当天用 `primaryContainer` 底色高亮(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:537`)。开了「网格视图表头显示日期」(默认关,`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:393`)后第二行显示日期;否则显示当天课程数——0 门显示「无课」,有课显示「N 门」(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:572`,字符串 `app/src/main/res/values/strings.xml:442,734`)。

时间栏每节一格(`SingleTimeHeadCell`,`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:383`),两行文字:「第N节」加「08:00-09:35」。渲染期合成的占位节次格子换半透明底、不显示节号(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:387-398`)。

占位行高度按真实分钟加权(权重下限 0.36 行保证可见)。2026-09-16 起:文字放不下的窄占位行(如只溢出 5 分钟)自动渲染为纯灰块,点击展开到正好显示完时间文字(下方时间轴同帧微移),再点折叠回按分钟比例的高度;时间文字放得下的长占位行(如午休)照常显示文字。灰置只作用于时间轴左栏的占位卡片本身,课程卡片照常渲染。

## 卡片视觉规格

单课卡片是 `CourseOverlayCard`(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:427`):

- 底色:取色规则见下节;节假日灰显的课在原色上叠 `Alpha.inactive`(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:464`)
- 文字色:按底色亮度自适应——深底白字,浅底用主题 `onSurface`(`app/src/main/java/com/lingion/sleepy/util/CourseColorUtil.kt:103-107`)
- 圆角:12dp × 缩放 × 圆角系数
- 内边距:外 2dp、内 4dp,乘缩放(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:471-477`)
- 课程名:`labelSmall` 改 10sp(乘缩放)、SemiBold、最多 6 行、超长省略(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:483-491`)
- 副信息:一行 9sp 贴卡底,三档「教室 / 教师 / 无」可选,设置项 `grid_sub_info` 默认教室(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:454-461`,`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:48`);副信息为空时课程名整体居中(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:479-493`)
- 卡内不显示节次和时间——左栏时间格已有节次,卡片在网格里的纵向位置本身就编码了节次(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:452-453`)

课程名可以显示别名:「网格视图显示别名」开启且该课填了别名时用别名,否则原名(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:456`,`app/src/main/java/com/lingion/sleepy/util/CourseDisplayUtil.kt:18-24`)。

## 点击课程卡

点卡片弹课程详情 Bottom Sheet:卡片挂 `noRippleClickable`(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:476`)→ `onCourseClick` 抛给 `ScheduleScreen` 记下选中课(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:271`)→ 挂出 `CourseDetailSheet`(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:293`)。弹层内容(`app/src/main/java/com/lingion/sleepy/ui/component/CourseDetailSheet.kt:90-139`):

- 时间胶囊:节次字符串,常规课「第1-2节」,自定义时间课显示自填的「18:30-20:55」(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:295`,`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:137-145`)
- 明细行:课程名 / 老师 / 地点 / 周次范围 / 备注,空字段不显示
- 这门课若处于冲突簇,底部多一节「选择默认置顶课程」单选(`CourseDetailSheet.kt:126`);簇内少于 2 个图层时不显示(`CourseDetailSheet.kt:170`)
- 「编辑这节课」按钮,点击关弹层进编辑页

冲突课格子内部的点击(换层、N≥3 轮换)见[冲突课程](Conflict-Courses)。

## 颜色分配规则

取色的唯一入口是 `CourseColorUtil`,App、桌面组件、今日页共用一份逻辑(`app/src/main/java/com/lingion/sleepy/util/CourseColorUtil.kt:10-23`)。按课程行的 `colorMode` 分三档(`CourseColorUtil.kt:209-237`,`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:173-179`):

1. **CUSTOM(用户手动设色)**:直接用 `color` 字段存的色值
2. **AUTO(同名多地点逐行配色)**:色相 = 组色源色相 + 行序号 × 137.508°,同一门课的不同地点行各有区分度(`CourseColorUtil.kt:298-304`)
3. **GROUP(默认)**:色相由 `stableHue(groupId)` 算出——groupId 的 hash 乘黄金角 137.508° 对 360° 取模(`CourseColorUtil.kt:29-30,53-54`)

「同名课程同色」来自 GROUP 档:色相种子是 groupId(课程身份标识),不用 course.id——数据库自增主键会随导入顺序漂移,拿它当种子,同一门课换个导入顺序就换色(`CourseColorUtil.kt:50-52`)。黄金角把相邻编号课程的色差尽量拉开,注释给的量级是 13 门课最少差约 27°。

饱和度和亮度按主题定两套(`CourseColorUtil.kt:36-45`):亮色主题 S=0.55、L=0.82,柔和粉彩;暗色主题 S=0.40、L=0.28,低饱和。另有独立开关 `course_colorless`,打开后全部课变中性灰 `surfaceVariant`(`CourseColorUtil.kt:168`);手动设过色的课不受它影响(`CourseColorUtil.kt:15-17`)。

## 与周视图的差异

两者数据同源,呈现不同:

| | 网格视图 | 周视图 |
|---|---|---|
| 结构 | 时间轴 × 星期矩阵,卡片按节次绝对定位(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:237`) | 顶部 7 天摘要卡 + 按天竖排清单(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:594-656`) |
| 冲突课 | 同格叠层 / 折角 / 竖轨三样式 | 同一行横向分栏并排(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:963-1023`) |
| 缩放 | `grid_scale` | `week_scale`,独立系数(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:66`) |
| 单卡信息量 | 课程名 + 一行副信息 | 课名 + 教师·教室,更全 |

适用场景:网格一眼看出一天的时间分布和空档,课多、作息规律时最直观;周视图适合课少、想按天读清单,或自定义时间课多、时间轴意义不大的课表。两套缩放互相独立,注释里写明原因:两边最优缩放不一样(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:447`)。

## 相关页面
- [课表页总览](Schedule-Screen)
- [周视图](Week-View)
- [冲突课程](Conflict-Courses)
- [课程详情弹层](Course-Detail-Sheet)

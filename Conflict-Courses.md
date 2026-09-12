# Conflict Courses

> 本文基于 v1.0.54。讲两件事:同一格子里课程撞车时,网格视图怎么把它们摆出来;你怎么控制谁默认显示在最上面。

## 什么是冲突课

两门课在同一天、上课时间重叠,就是冲突课。Sleepy 把互相重叠的课(直接重叠,或经第三门课链式相连)归成一簇(cluster),整簇交给 `ConflictClusterCard` 画在同一个格位里;没撞车的课走原来的单卡路径。簇的锚点固定在主课判定序首位那门课上,切换置顶、临时轮换都不挪簇的位置(`ui/component/CourseTableView.kt:294`)。

聚簇在 `ConflictLayoutEngine.findClusters` 里做,分两个域(`util/ConflictLayoutEngine.kt:71`):

- **分钟域**(课表带 `timeJson` 时,渲染走的就是这条路):按真实时间判断。自定义时间(ownTime)课用自己填的起止时刻,常规课用作息表里节次的真实起止,区间相交才入簇。相邻比较要求双方同域:一方解析得出时间、另一方解析不出(混合域),这对课就判不相交——宁可漏报,不拿节点编号硬比制造假冲突(`ConflictLayoutEngine.kt:122`);两门都解析不出时仍按节点域判定。
- **节点域**(`timeJson` 为空的兼容路径):节次区间 `[startNode, startNode+step-1]` 相交即入簇。1-2 节和 2-3 节算冲突。

簇的成立条件是「两两经传递闭包相连」:1-2 / 2-3 / 3-4 三门课链式相邻,整段归一簇,尽管 1-2 和 3-4 彼此不直接重叠。跨天永不聚簇,单课不成簇(输出只保留 ≥2 门课的簇)。

簇内部再按 `chainGroups` 分**图层**(`ConflictLayoutEngine.kt:351`):反复用区间图贪心(按右端点)挑出互不重叠的课凑成一层,剩下的课继续分。1-3 / 1-4 / 4-6 三门课分两层:{1-3, 4-6} 并排一层,{1-4} 单独一层。渲染时层与层叠放,谁在最前看下文的置顶与轮换规则。

## 谁在最上面:默认序与 hidden 判定

默认层序由主课判定序决定:节数(step)多者优先,节数相同比开始节次(小者在前),再相同比课程 id(`ConflictLayoutEngine.kt:381`)。每层按层内代表课的三元组参与排序。层是整体切换的最小单位,换置顶换的是一整层。

一门课被判为 hidden(零露出),要满足:自己的节次区间减去所有排在前面的课覆盖后的剩余集为空。hidden 课拿当前样式的标记形态;有独占节次的课以真卡露出——唯一例外是 fold 样式:一切非置顶层的课一律判 hidden(见下文折角一节)。两处细节:

- 计算前先按作息表最大节次(maxNode)裁剪,与 UI 实际渲染空间一致,「只有出界尾部独占节次」的课照样算 hidden、拿到可点的标记(`ConflictLayoutEngine.kt:244`)。
- 每次布局现算,引擎零缓存:置顶一变,当帧重排(`ConflictCard.kt:476`)。

## 三种显示样式

入口:我的 → 通用 → 冲突课程样式(`ui/screen/mine/GeneralSettingsScreen.kt:327`)。存储键 `conflict_style`,取值 `stack` / `fold` / `rail`,**默认 `rail`**(`util/AppPrefs.kt:263`)。设置里的三个中文名与语义来自 `values-zh-rCN/strings.xml:339-345`:叠层偏移、折角揭示、侧边竖轨。

| 样式 | 键值 | 视觉 | 专有参数(键 / 默认 / 量程) |
|---|---|---|---|
| 叠层偏移 | `stack` | 顶卡缩小后锚在自身区间左上,下层卡同样缩小、锚自身区间右下,右/下露出一条边带 | 叠层偏移量 `conflict_stack_inset` / 7dp / 4..20dp |
| 折角揭示 | `fold` | 顶卡全尺寸,右上角沿折痕内折出一个小三角(flap 取课色压暗),缺角处露出下层课 | 折角幅度 `conflict_fold_size` / 16dp / 8..28dp |
| 侧边竖轨 | `rail` | 顶卡右缘收窄让出一条竖向宽度,下层卡全宽、按自己真实节位铺,露出部分就是它自己的长度 | 右缘让宽 `conflict_rail_inset` / 7dp / 4..20dp |

### 叠层偏移(stack)

几何规则是「等大双卡左上/右下」(`ui/component/ConflictCard.kt:259`):每张卡尺寸只跟各自的课走,顶卡缩小后锚自己区间的左上,底卡同样缩小、锚自己区间的右下。锚定以课自身区间为准:1-2 节课的「右下」落在 1-2 节范围内,不越到 2-3 节去。一长一短的簇里,短课置顶时长卡的右下边带和下方独占段全可见;切换置顶只换层级、不改大小,多次往返几何恒定。

### 折角揭示(fold)

顶卡右上角剪掉一个 f 见方的三角(f = 折角幅度),flap 填顶课色压暗 28%,翻进来的角保留 6dp 圆角意象(`ConflictCard.kt:115,142`)。fold 样式下**一切非置顶层的课一律收敛成虚线语言**:圆角虚线轮廓画出被遮课的真实占位(段长 4dp、段隙 3dp),虚线是这些课唯一的存在形式,不再渲染裸真卡(`ConflictCard.kt:863`)。虚线框相对真实占位四周内缩 2dp,描边不压邻卡(`ConflictCard.kt:870`)。点折角符号或缺角空白切换层级,命中区随折角幅度同步缩放(`ConflictCard.kt:205`)。起点不齐的两门课也照样折角,错位缺口是折角的固有形态,设置文案「卡片右上折角,提示该格还有下层课程」即此。

置顶的是链组层(多门课零重叠凑成的一层)时,每个可见成员各自带一个 flap,颜色取各自课色,几何跟成员走;单课层置顶维持一个 flap(`ConflictCard.kt:808`)。flap 锚点补偿卡自身 2dp 外边距,与折角剪裁形贴合(`ConflictCard.kt:807`)。置顶态切换到沉底态后,flap 仍然常在、命中区双向挂载,再点一次能切回来,不会出现「点折角反而进了编辑」的死路(`ConflictCard.kt:804,818`)。

命中区不重复叠:经典双课态里有标记本体在场,它已覆盖同一片区域,点谁置顶谁语义更准;只有标记不生成的形态才逐 flap 挂点击区(`ConflictCard.kt:824`)。

### 侧边竖轨(rail)

顶卡右缘收窄 `conflict_rail_inset` 让出竖向宽度,下层卡全宽、按自己真实节位铺设。名字里的「竖轨」沿用了设置文案,实际渲染已统一为课名横排在胶囊卡内(`ConflictCard.kt:885` 注释),命中区复用叠层的「自身区间右下 36dp 见方」语义(`ConflictCard.kt:773`)。默认样式就是它。

命中区只由 hidden 课集生成(点谁置顶谁),沉底的可见真卡整卡可点;代码里还保留一个「全部非顶课」的集合变量,但渲染与命中判定都不再消费它,属遗留死变量(`ConflictCard.kt:889` 注释已过时)。

## 参数互相独立

三个参数各占一个存储键,互不共享(`AppPrefs.kt:53-55`)。设置卡里只显示当前选中样式的那根滑杆:选折角显折角幅度,选叠层显偏移量,选竖轨显右缘让宽(`GeneralSettingsScreen.kt:349-425`)。把偏移量拉到 20dp 再切到竖轨,竖轨按它自己的值走。叠层、竖轨两键首次读取时从旧共用键 `conflict_top_inset` 各迁移一次初值,旧键停写、仅作迁移源;折角幅度键没有迁移逻辑,直接用固定默认值(`AppPrefs.kt:270`)。

滑杆拖动中只改界面上的暂存值,松手(`onValueChangeFinished`)才写进存储,数值取整到 1dp(`GeneralSettingsScreen.kt:361`)。超出量程的写入会被 `require` 拒绝(`AppPrefs.kt:284`)。

## 作用范围:仅 App 内网格视图

这三种样式只作用于课表页的网格视图(`CourseTableView.kt:264`)。设置卡代码注释写明:「仅 App 内网格视图, 不涉及桌面组件, 无需 refreshWidgets」(`GeneralSettingsScreen.kt:325`)。周视图与全部桌面组件走另一条路:用引擎的 `weekLaneRows` / `gridDayLanes` 做**横向分栏**,冲突课并排各占一栏,渲染代码不读这三个样式键(`widget/WidgetBitmapRenderers.kt:431`)。分栏的细节见 [Week-View](Week-View) 与 [Widgets-Overview](Widgets-Overview)。

## 默认置顶

点开冲突课的详情弹窗,底部有一节「选择默认置顶课程」(`ui/component/CourseDetailSheet.kt:124`)。单选框按图层分行,行文本是该层全部课程名(顿号分隔),选中行高亮。**仅簇内 ≥2 个图层才显示这一节**:全部课并排无真重叠的单图层簇没有「谁压谁」,选了也无意义(`CourseDetailSheet.kt:169`)。再点一次已选中的行 = 取消,回退系统默认序(`CourseDetailSheet.kt:203`)。

- 存储:键 `conflict_default_top`,JSON 结构 `{"day:startNode:step": 课程id}`,键为簇键、值为该图层代表课的 id(`AppPrefs.kt:89`)。写入即同步内存 StateFlow,网格同一帧换层,不等异步落盘(`AppPrefs.kt:319`)。
- 簇键:`ConflictLayoutEngine.conflictClusterKey` 统一生成 `"day:startNode:step"`,取簇内主课判定序首课的三元组(`ConflictLayoutEngine.kt:585`)。键不含周次与课表 id:单双周拆开的同簇跨周共享同一条偏好;跨课表由会话态的生命周期隔离。
- 网格读值顺序:会话级 override 优先,没有才回落持久化偏好(`CourseTableView.kt:310`)。

**删课后的残留清理**:删课、删组、覆盖导入、撤销四条写路径之后,`ScheduleRepository` 调 `pruneConflictDefaultTop` 对偏好做全量校验(`data/repository/ScheduleRepository.kt:316`),两条删除规则(`ConflictLayoutEngine.kt:687`):偏好里的课程 id 已不存在 → 删;簇键推算不出任何现存簇(锚课被删或簇解体重排)→ 删。不清理的话,已删课会变成详情弹窗里的幽灵选项。

## 两层切换与 N≥3 轮换

**两图层簇**:点露出的边带、折角或缺角空白,把那一层换到最前面。这是会话级操作(内存 map,不落盘);要设跨会话默认,走详情弹窗的单选框。命中区做了指腹容差:视觉基准 16dp 加 20dp 内延,36dp 见方,且刻意不铺满整卡,否则「点主体编辑顶课」就被挡死(`ConflictCard.kt:174`)。同一处点击在两层簇与三层簇之间分派不同动作:层数到 3 走轮换,不到 3 走置顶交换,判定只看簇的层数(`ConflictCard.kt:792`)。

**三图层及以上**(N≥3),点切换变成**轮换**(`ConflictCard.kt:459`):

- 点露出带 / 折角,轮换步进一位:第 3 层依次转到第二可见位,再点继续,整层序完整重排。
- 右上角出现「+N」气泡,N = 图层数 − 2(三层 +1、四层 +2;按层计不按课数,链组整组算一层;`ConflictLayoutEngine.kt:644`)。点气泡弹窗列出簇内全部课程,点选即把它所在层临时转到最前,叫「换来看」;点已在最前的那层,步数归 0,回基准序。
- 轮换基准序是**置顶感知**的:详情弹窗设过默认置顶,那一层恒排基准首位(`ConflictLayoutEngine.kt:630`)。轮换一整圈(步数整除层数)后轮换序与基准序重合,置顶自动还原,临时轮换从不遮蔽持久化偏好(`ConflictLayoutEngine.kt:664`)。
- 轮换是会话态:翻周、翻页不丢;离开课表页或横竖屏重建 Activity 即重置(`ui/screen/schedule/ScheduleScreen.kt:104`)。详情弹窗里点单选框会顺手清掉该簇的轮换步数,让显式选择立即生效(`ScheduleScreen.kt:309`)。
- 两图层簇不走轮换通道,轮换步数恒为空,点击仍走置顶交换(`ConflictCard.kt:463`)。

### 气泡弹窗

N≥3 簇右上角的「+N」气泡点开是一个 `AlertDialog`,标题「冲突课程」,列出簇内全部课的课名,按当前轮换序(无轮换即基准序)排(`ui/component/ConflictCard.kt:1098`):

- 当前顶层所在层的行用 primaryContainer 底色加对勾;同层的其余成员与层代表同底色(点击按层上移,选中态与操作语义一致),对勾只标层代表。
- 其余行 surfaceContainer 底色。点行即选,无取消按钮,列表超高可滚动(上限 360dp)。
- 弹窗标题与导入预览共用同一个文案资源「冲突课程」(`ConflictCard.kt:1110`)。
- fold 样式下徽标向左偏移一个折角幅度加 4dp,避开折角区(`ConflictCard.kt:904`)。

徽标本体是 14dp 见方的中性浮起圆点(surface 底、onSurface 字、8sp);计数到两位数时换成横向胶囊,宽为高的 1.7 倍(`ConflictCard.kt:121,1066`)。徽标只在 ≥3 图层且确实有课被遮的簇上出现(`ConflictCard.kt:242`),两层簇没有徽标,点击入口就是露出的边带。

## 簇内几何与自定义时间课

ownTime 课(自定义上下课时间)在簇内按真实分钟比例定位:行坐标由 `timeToFractionalRows` 从作息槽位表反算成小数,常规课传整数行即历史行为(`ConflictCard.kt:282`)。簇含占位节次或小数行成员时,行差换算成 dp 走加权映射,与外层网格同一真值,不再按裸行高表达(`ConflictCard.kt:297`)。整簇的锚点取主课判定序首位课的小数行坐标,ownTime 锚课不会被整格吸附抹掉小数偏移(`ui/component/CourseTableView.kt:297`)。

卡高下限 0.3 倍行高:极矮的自定义时间课至少留出可点的高度(`ConflictCard.kt:302`)。

## 卡片外观

冲突簇内的每张真卡:圆角 12dp(与主题 shapes.medium 同源),各带一层 1dp 细描边,描边色由课色自派生(亮色压暗、暗色提亮),保证和自身填充、网格底、相邻课色都有对比(`ConflictCard.kt:127`)。卡内可显示一行副信息(教室或教师),跟随通用设置里的网格子信息开关;课名跟随网格别名开关(`ConflictCard.kt:990`)。节假日按节假日设置灰显或加删除线(`ConflictCard.kt:987`)。课程图例取色按同名同地点分组(groupRows)参与,与单卡路径一致(`ConflictCard.kt:526`)。

## 导入与保存时的冲突明细

**文本导入预览**(入口与模式详见 [Import](Import-Formats)):解析成功后,新草稿逐门对照目标表现有课,同一天 + 周次区间相交 + 节次区间相交即记一条冲突(`ui/screen/imports/ImportSheet.kt:1520`),每门新课至多记一条,取第一门撞上的存量课。预览页给出指标卡(课程数、冲突课程、可无冲突追加);冲突数大于 0 时那张卡换 errorContainer 底色标红,附建议文案与冲突列表,每条格式「新课 ↔ 旧课(星期 节次)」,超出 3 条折叠为一行「还有 N 条冲突未展开」(`ImportSheet.kt:888`)。导入到全新课表(尚无存量课)不算冲突。

**手动加课/编辑保存**:`ConflictDetailReporter` 在保存前算明细,重叠判定优先按真实分钟区间,解析不出才回落节次区间(`util/ConflictDetailReporter.kt:50`)。编辑模式排除同组旧记录,自己不会撞自己(`ui/screen/edit/AddCourseScreen.kt:348`)。只报本次草稿参与的冲突,存量课之间的互撞不报。有冲突先弹「与已有课程时间冲突」明细:星期几、第几节到第几节、哪几周(含单双周限定)、撞哪门课,明细超过 6 条折叠为一行「还有 N 条未展开」。「仍然保存」放行落库,「返回修改」关弹窗不保存(`AddCourseScreen.kt:394`)。

## 相关页面

- [网格视图](Grid-View)
- [周视图](Week-View)
- [课程详情弹层](Course-Detail-Sheet)
- [导入](Import-Formats)

> 源码:`app/src/main/java/com/lingion/sleepy/util/ConflictLayoutEngine.kt`、`app/src/main/java/com/lingion/sleepy/ui/component/ConflictCard.kt`、`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt`、`app/src/main/java/com/lingion/sleepy/ui/screen/mine/GeneralSettingsScreen.kt`、`app/src/main/java/com/lingion/sleepy/ui/component/CourseDetailSheet.kt`、`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt`、`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt`、`app/src/main/java/com/lingion/sleepy/data/repository/ScheduleRepository.kt`、`app/src/main/java/com/lingion/sleepy/util/ConflictDetailReporter.kt`、`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportSheet.kt`、`app/src/main/java/com/lingion/sleepy/ui/screen/edit/AddCourseScreen.kt`

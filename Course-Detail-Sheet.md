# 课程详情弹层

> 一句话 TL;DR:点任何一张课程卡弹出的底部面板——看这门课的老师和地点、给冲突课设默认置顶、一键进编辑。这页讲入口、字段、按钮和编辑回流,给普通用户和想改这块的开发者看。

本文基于 v1.0.54。路径锚点相对 `app/src/main/java/com/lingion/sleepy/`,如 `ui/component/CourseDetailSheet.kt:75` 指 `app/src/main/java/com/lingion/sleepy/ui/component/CourseDetailSheet.kt` 第 75 行。

## 入口

全仓只有两处调用 `CourseDetailSheet`:

- 课表页。周视图和网格视图点课程卡走同一条路:卡片 `onCourseClick` 把课写进 `selectedCourse` 状态(`ui/screen/schedule/ScheduleScreen.kt:261`、`ScheduleScreen.kt:271`),弹层读这个状态决定显隐,状态为 null 时一个像素都不渲染(`CourseDetailSheet.kt:77`)。
- 今日页。课程卡点击同样写 `selectedCourse`(`ui/screen/today/TodayScreen.kt:117`、`TodayScreen.kt:149`),两页共用同一个组件、同一种交互(`TodayScreen.kt:162` 注释)。

没有第三个入口。App 内没有按名字搜课的界面;桌面组件点按只打开主界面,不带课程 id(`widget/WidgetRoutes.kt:37-38`)。另有一条深链通道:`MainActivity.intentForCourse` 带课程 id 启动 App,直接进编辑屏、跳过弹层(`MainActivity.kt:83-88`、`MainActivity.kt:241-243`),仓库内目前没有调用方,是留给外部跳转的口子。

## 面板结构

`ModalBottomSheet`,顶部两角圆角 28dp,`skipPartiallyExpanded` 让它没有半开态——一出来就是全高(`CourseDetailSheet.kt:75`、`CourseDetailSheet.kt:93`)。

```text
┌──────────────────────────────┐
│ 高等数学                      │  头部 titleLarge,最多 3 行省略
│                              │
│ [第3-4节]                    │  时间 chip,secondaryContainer 底
│ 课程  高等数学                │  键列固定宽 54dp
│ 老师  张三                   │  非空才显示
│ 地点  21B4115                │  非空才显示
│ 时间  3-4节 (1-16周)          │  恒显示
│ 备注  带课本                  │  非空才显示
│                              │
│ 选择默认置顶课程              │  仅冲突簇且 ≥2 图层才显示
│ (•) 高等数学                  │
│ ( ) 大学物理                  │
│                              │
│ [        编辑这节课        ]  │  主色按钮
└──────────────────────────────┘
```

头部标题取课名,课名空白回落「课程详情」(`CourseDetailSheet.kt:96-99`);底色 `surfaceContainer`,最多 3 行、超长省略(`CourseDetailSheet.kt:245`、`CourseDetailSheet.kt:250-256`)。

时间 chip 只在宿主传了 `timeString` 时出现(`CourseDetailSheet.kt:108-110`),两个宿主都传 `nodeString` 的输出:常规课是「第3-4节」,自定义时间课是「18:30-20:55」(`data/entity/CourseEntity.kt:137-145`)。

明细行的键列固定宽 54dp,值列占满剩余宽度(`CourseDetailSheet.kt:287`):

| 行 | 显示条件 | 值 |
|---|---|---|
| 课程 | 恒显示 | 课名,空白显示「—」(`CourseDetailSheet.kt:112`) |
| 老师 | 非空(`CourseDetailSheet.kt:113-115`) | `teacher` |
| 地点 | 非空(`CourseDetailSheet.kt:116-118`) | `room` |
| 时间 | 恒显示(`CourseDetailSheet.kt:119`) | `shortNodeString` 加周次区间,模板「%1$s (%2$d-%3$d周)」(`values/strings.xml:533`),如「3-4节 (1-16周)」;`shortNodeString` 对 ownTime 课直接给钟点(`data/entity/CourseEntity.kt:148-157`) |
| 备注 | 非空(`CourseDetailSheet.kt:120-122`) | `note` |

行文案出自 `values/strings.xml:221-225`。课程别名(`alias`)不出现在弹层里——弹层一律读 `courseName`。

## 冲突簇与默认置顶

弹层在打开时现算一次聚簇:取同一天的全部课程,宿主传了 `timeJson` 就先做 ownTime 归一化、按真实分钟判重叠,再找包含当前课且课数 ≥2 的簇(`CourseDetailSheet.kt:82-88`)。没进簇,置顶区整个不出现。

进了簇还有第二道门槛:按 `chainGroups` 分出的图层至少 2 层才渲染选择区(`CourseDetailSheet.kt:169-170`)。全部课本来就并排放得下、没有「谁压谁」,此时提供置顶选择无意义,故收窄到真分层才启用。

单选区每行对应一个图层,行文本是该层全部课程名的顿号连接,超长一行省略(`CourseDetailSheet.kt:190-193`、`CourseDetailSheet.kt:226-232`)。默认无勾选——系统按主课判定序自动排层;勾选后按簇键持久化,再点一次已选中的行等于取消,回到系统默认(`CourseDetailSheet.kt:195`、`CourseDetailSheet.kt:203`)。勾选的落点在两个宿主不同:

- 课表页传了 `onDefaultTopChanged` 回调,勾选瞬间做三件事:会话级换层(网格同帧刷新)、清掉该簇的临时轮换步数、写 `AppPrefs`(`ui/screen/schedule/ScheduleScreen.kt:305-312`)。
- 今日页没传回调,勾选只走持久化路径,直接写 `AppPrefs`(`CourseDetailSheet.kt:206-210`)。

选中态订阅 `AppPrefs.conflictDefaultTopFlow`,在别处改了偏好,弹层里的勾选跟着刷新(`CourseDetailSheet.kt:173-174`)。簇键公式、存储结构与删课后的残留清理见 [冲突课程](Conflict-Courses)。

## 按钮:只有编辑

弹层里只有一个按钮——「编辑这节课」(`values/strings.xml:219`),主色底、主题大圆角,且只在宿主传了 `onEdit` 时显示(`CourseDetailSheet.kt:132-141`);两个宿主都传了。

删除按钮在弹层里没有。删除入口在编辑屏内部——「删除课程」按钮、确认弹窗与 `groupId` 整组删除的完整动线见 [课程编辑器](Add-Course) 的「删除」一节。

撤回入口同样不在弹层,在课表页顶栏:有可撤回快照时才显示的撤回按钮(`ScheduleScreen.kt:422-429`),点一次退回最近一次改动(`ui/screen/schedule/ScheduleViewModel.kt:254-258`)。粒度与快照时机见 [撤回系统](Undo-System)。

## 与编辑屏的回流

点「编辑这节课」的完整路径:

1. 弹层先关自己(清 `selectedCourse`),再回调 `onEditCourse(course)`(`ScheduleScreen.kt:301-304`、`TodayScreen.kt:169-172`)。
2. 两个宿主的回调都接到 `MainActivity` 的 `editingCourse` 状态(`MainActivity.kt:497`、`MainActivity.kt:500`),该状态非空时全屏替换为 `AddCourseScreen`(`MainActivity.kt:284-286`)。
3. 编辑屏按 `groupId` 拉回同组全部课程,按「时间(节次/起止) + 周次 + 单双周 + 地点 + 老师」特征分组回填成多个时段卡——同名多地点、同节次不同周次都各自成卡(`AddCourseScreen.kt:246-292`、`AddCourseScreen.kt:725-728`)。
4. 保存时草稿继承原 `groupId`,走 `RowKeyDiffer` 行级 diff 后 `applyDiff` 落库,只动该组内的行,不波及同表其他课程(`AddCourseScreen.kt:335-336`、`AddCourseScreen.kt:357-363`)。草稿和存量课有时间重叠,先弹「与已有课程时间冲突」明细,「仍然保存」放行、「返回修改」不落库(`AddCourseScreen.kt:394-424`)。
5. `onSaved` 回到 `MainActivity`:关编辑屏、清 `editingCourse`、`currentTab` 固定切到课表页(`MainActivity.kt:285`)。从今日页进编辑,存完落在课表页。

两个值得知道的边界:

- 编辑会话刻意不进 overlay 导航栈、不做状态保存。`CourseEntity` 无法 Bundle 化,恢复进空表单会被当成新课重复添加,所以旋转或进程恢复时整个会话安全丢弃(`MainActivity.kt:280-283`)。
- 系统返回键在编辑会话中走独立拦截:退编辑屏,不触发主页面的双击退出(`MainActivity.kt:250-257`)。

## 手势与可访问性

- 关闭:点遮罩或下拉,走 `onDismissRequest`(`CourseDetailSheet.kt:91`);`skipPartiallyExpanded` 意味着没有中间停顿位,下拉一次直接收走。
- 置顶单选:整个行可点。行用 `selectable` + `Role.RadioButton` 包住,内部 `RadioButton` 的点击设为 null 由行接管——无障碍服务读到一个带单选角色的整行,指腹也不用瞄准那颗小圆点(`CourseDetailSheet.kt:179`、`CourseDetailSheet.kt:197-213`、`CourseDetailSheet.kt:218-220`)。
- 文本截断有上限:头部课名最多 3 行,图层行文本最多 1 行,都省略号收尾,长课名不会把弹层撑爆(`CourseDetailSheet.kt:250-256`、`CourseDetailSheet.kt:226-232`)。
- 入口卡片的点击用 `noRippleClickable`,无涟漪;今日页卡片、课表页顶栏按钮同款(`ui/screen/today/TodayScreen.kt:332`、`ScheduleScreen.kt:558`)。

## 相关页面

- [今日页](Today-Screen)
- [课程编辑器](Add-Course)
- [课表主页](Schedule-Screen)
- [冲突课程](Conflict-Courses)
- [撤回系统](Undo-System)

> 源码:`ui/component/CourseDetailSheet.kt` · `ui/screen/schedule/ScheduleScreen.kt` · `ui/screen/today/TodayScreen.kt` · `ui/screen/edit/AddCourseScreen.kt` · `MainActivity.kt` · `data/entity/CourseEntity.kt` · `data/repository/ScheduleRepository.kt` · `widget/WidgetRoutes.kt`

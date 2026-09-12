# Manage Screen

> 本文基于 v1.0.54。这页讲「课表管理」Tab 长什么样、五张卡分别做什么、新建/导入之后的去向,以及它跟「我的」页重复入口的关系。

## 页面结构

底部导航的「课表管理」打开就是这页。整体是 LazyColumn 垂直列表(`app/src/main/java/com/lingion/sleepy/ui/screen/manage/ManagementPage.kt:74-79`),上到下分三块:

- 页头标题「课表管理」(`ManagementPage.kt:82-86`)
- 当前课表摘要卡(可选)
- 五张管理卡竖排

底栏与今日页同款;悬浮 Dock 模式(nav_dock=true)下滚动区 `contentPadding.bottom` 额外让出 Dock 总高,内容能滚到屏幕边缘自然滑出,贴底模式该值为 0(`ManagementPage.kt:71-78`)。

## 当前课表摘要卡

`state.currentTable` 非空才显示(`ManagementPage.kt:90-117`)。字段三行:

- 小标题「当前课表」(`R.string.manage_current_table`)
- 课表名,加粗 titleLarge
- 一行 meta:`开始日期: yyyy-MM-dd  |  第N周  |  M门课`,由 `table_info` 字符串模板拼接(`values/strings.xml:47`)

`state.currentTable` 为空时整个 item 不渲染,五张管理卡直接跟在页头后面——也就是首装的真空态。`table_info` 用的周是 `state.currentWeek`,由 `DateUtils.currentWeek(startDate)` 从开学周一推算(`util/DateUtils.kt:35-43`),与翻页用的 `selectedWeek` 无关,摘要卡永远显示「现在」是第几周。

## 五张管理卡

卡片组件 `ManageCard` 是统一的 `Row + 圆角 surfaceContainer 背景 + 44dp primaryContainer 图标方块`(`ManagementPage.kt:171-203`)。

| # | 图标 | 标题 | 副标题 | 触发 |
|---|------|------|--------|------|
| 1 | `Icons.Outlined.FileUpload` | 导入课表 | 从文件 / 文本 / CSV 导入课表 | 弹 `ImportSheet` 底部表单 |
| 2 | `Icons.Outlined.AutoAwesome` | 新建课表 | 创建一张空白课表,手动添加课程 | 建空表 + 跳编辑页 |
| 3 | `Icons.Outlined.Add` | 手动添加课程 | 直接添加一门课程到当前课表 | 推 `OverlayScreen.AddCourse` |
| 4 | `Icons.Outlined.Edit` | 编辑当前课表 | 编辑当前课表名称、日期、节次时间 | 推 `OverlayScreen.EditTable` |
| 5 | `Icons.Outlined.Share` | 导出当前课表 | 以原生格式 / WakeUp JSON / ICS / 文本分享 | 推 `OverlayScreen.Export` |

行为实现在 `MainActivity.kt:508` 的 `ManagementPage(...)` 构造里:

- 卡 1 `onClick = { showImportSheet = true }`(`ManagementPage.kt:126`)→ 弹本地 `ImportSheet`(`ManagementPage.kt:157-168`);表单里再点「教务直连」会调 `onJwImportRequested` 拉起 `JwImportActivity`
- 卡 2 `onCreateNewTableRequested = onCreateNewTable` → 走 `MainActivity.kt:411-417` 的协程分支
- 卡 3 / 4 / 5 → `pushOverlay(OverlayScreen.AddCourse / EditTable / Export)`,在 `MainActivity` 路由到对应 Screen

## 新建课表的动线

走 `onCreateNewTable`(`MainActivity.kt:411-417`):

1. 读当前选中课表 id(`previousId`)
2. `mainVm.createEmptyTable(commitSelection = false)` 插一张空表 → 拿到 `newId`
3. 把 `previousId` 记到 `previousDefaultTableId`、`newId` 记到 `pendingNewTableId`、`editTableId` 设为 `newId`,再 `pushOverlay(OverlayScreen.EditTable)`

`createEmptyTable(commitSelection = false)` 的关键点(`ScheduleViewModel.kt:171-207`):**不切选中**,只在 DB 里插一行带自动命名(`默认1`/`默认2`…) 的空表,首页仍显示老课表。也就是说,从用户视角看「新建课表」是**建空表 + 直接进编辑页**,老课表不受影响。

编辑页(`EditTableScreen`)的「返回键丢弃语义」,由 `pendingNewTableId` 驱动:

- 顶栏返回箭头 / 系统返回键 → `if (pendingNewTableId != null) onDiscardPending() else onBack()`(`EditTableScreen.kt:141-143`);`onDiscardPending` 调 `mainVm.discardNewTable(discardId, fallback)`,把刚才那张空表从 DB 删掉并把选中态退回 `previousDefaultTableId`(`ScheduleViewModel.kt:227-241` + `MainActivity.kt:302-306`)
- 保存 → `onSaved()`,清空 `pendingNewTableId` / `previousDefaultTableId`,正常 pop overlay
- 删除按钮在 `pendingNewTableId != null` 时**不渲染**(`EditTableScreen.kt:312`),因为整张表是新建的、未保存过,退出即丢,不需要再给「删除」按钮

结论:在编辑页里只要没点「保存课表设置」,按返回,那张新建的空白课表都不会留在 DB 里。这条行为在[课表编辑屏](Edit-Table)和[导航](Navigation)里有更细的展开。

## 导入成功后的停留行为

导入完成后,**留在管理页,摘要卡就地刷新**。具体走法:

- `ImportSheet` 调 `applyImportPreview(..., onImported = onImported)`(`ImportSheet.kt:1284-1319` 等分支)
- `onImported` 回调在 `MainActivity.kt:511` 是空 `{}` —— 注释直接写「留在管理页, 摘要卡就地刷新」
- 用户感知到的反馈只有底部 `Snackbar`「导入成功」一条(`ImportSheet.kt:357-362`),`SnackbarHost` 嵌在 `ImportSheet` 的 sheet 底部(`ImportSheet.kt:352-355`)
- sheet 本身不主动关闭(代码里唯一的 `onDismiss()` 调用在「教务直连」分支,`ImportSheet.kt:226`)——用户下拉关闭,管理页的 `state` 走 `collectAsState` 实时跟随,摘要卡自动重渲染

两种例外情况会改变 sheet 行为,但都不离开管理页:

- `pendingImportText != null`(外部 App 分享课表文本进来)→ 进管理页时 `autoShowImportSheet = true`,sheet 自动弹出(`MainActivity.kt:507-508` + `ImportSheet.kt:130-143`)
- 「导入第一张课表」按钮在首页空态触发 → 切到管理页 Tab 同时 `autoShowImportOnceState = true`,本次进管理页也自动弹 sheet(`MainActivity.kt:494` + `:506-508`)

## 与「我的」页的入口重复

「我的」Tab 里的入口(`MineScreen.kt:115-125`):

- 所有课表(`Icons.Outlined.Edit`) → `OverlayScreen.AllTables`
- 导出课表(`Icons.Outlined.Share`) → `OverlayScreen.Export`
- 提醒、外观、通用、关于 …

「课表管理」Tab 里的入口(`ManagementPage.kt:122-151`):

- 编辑当前课表(`Icons.Outlined.Edit`) → `OverlayScreen.EditTable`
- 导出当前课表(`Icons.Outlined.Share`) → `OverlayScreen.Export`

重复入口:

| 行为 | 管理页 | 我的页 | 差异 |
|------|--------|--------|------|
| 导出课表 | 导出当前课表 | 导出课表 | 两者都进同一个 `Export` Screen,没差别 |
| 编辑课表 | 编辑当前课表(直跳当前表) | 所有课表(列表 + 每张可点) | 管理页省一步;「我的」走 `AllTablesScreen`(`AllTablesScreen.kt:49`)可看到所有课表、切换当前表、复制副本、逐张进编辑屏 |

此外,**首页(课表页)** 也有导入/加课的入口:`EmptyState` 两个按钮(「导入第一张课表」「手动创建第一张课表」)、`NoCourseState` 的「手动添加课程」按钮(`ScheduleScreen.kt:117-142` + `:571-613`)。点「导入第一张课表」是 `onGoImport` 切到管理页并自动弹 ImportSheet,跟直接进管理页点卡 1 是同一终点。

## 相关页面

- [导入格式全解](Import-Formats)
- [课表编辑屏](Edit-Table)
- [我的页](Mine-Screen)
- [导航](Navigation)
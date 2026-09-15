# 桌面组件配置与管理

> 一句话 TL;DR:Sleepy 有 13 个固定尺寸桌面组件变体,每个实例可以单独绑定一张课表、单独改名显示。这页讲怎么添加、怎么在应用内找到并修改它们,绑定存在哪里,以及拖拽改尺寸时应用做了什么。给普通用户和想改这块代码的贡献者看。

## 两条配置路径

同一个编辑界面有两条进入方式:

| 路径 | 触发方式 | 走的代码 |
|---|---|---|
| 桌面长按组件 → 编辑 | 系统启动器调起 `WidgetConfigureActivity` | `app/src/main/java/com/lingion/sleepy/widget/WidgetConfigureActivity.kt:29` |
| 应用内管理页 → 点某一行 | 我的页 → 通用设置 → 「管理桌面组件」 | `app/src/main/java/com/lingion/sleepy/ui/screen/mine/GeneralSettingsScreen.kt:574` |

两条路最终都落在 `WidgetEditScreen`。区别只在入口检查:桌面路径要先判断这个组件是不是第一次添加(见下文 configure 流程),应用内路径列出的本来就都是已放置的实例。

Sleepy 注册了 10 个桌面组件变体:今日课程、本周课表(列表)、本周课表(网格)、本周课表(周视图)、最近两天,各有一个「普通」和一个「小」版本。这张清单定义在 `ALL_WIDGET_VARIANTS`,管理页和刷新广播共用它(`app/src/main/java/com/lingion/sleepy/widget/WidgetVariantInfo.kt:19-30`)。

## 添加时的 configure 流程

把组件拖到桌面时,启动器会按 Android 规范调起 configure Activity。Sleepy 对首次添加做了特殊处理:不弹任何界面。

逻辑分两支,判断标准只有一条——这个 widgetId 在存储里有没有记录(`app/src/main/java/com/lingion/sleepy/widget/WidgetConfigureCore.kt:33`):

- **首次添加**(无记录):写入一个哨兵值 `0L`,含义是「跟随默认课表」,然后延迟 600ms 再返回 OK。全程无 UI、不查数据库(`app/src/main/java/com/lingion/sleepy/widget/WidgetConfigureActivity.kt:54-62`)。延迟是给启动器留处理返回结果的时间——部分第三方启动器处理 configure 回调是异步的,立即退出会让整个添加动作被回滚,组件从桌面上直接消失。哨兵值定义为 `FIRST_ADD_BINDING = 0L`(`app/src/main/java/com/lingion/sleepy/widget/WidgetConfigureCore.kt:24`)。
- **再次进入**(已有哨兵或真实绑定):显示 `WidgetEditScreen`,让用户换绑课表(`app/src/main/java/com/lingion/sleepy/widget/WidgetConfigureActivity.kt:64-83`)。

所以实际体验是:拖组件上桌面,立刻显示默认课表,零配置。想改绑哪张表,再长按组件进编辑,或走应用内管理页。

这个 Activity 在 manifest 里声明为 `taskAffinity=""` 并 `excludeFromRecents`(`app/src/main/AndroidManifest.xml:272-278`)——空 affinity 让它并入启动器自己的任务栈,避免启动器按应用默认 affinity 找不到可并入的任务而丢弃这次启动。

## 应用内管理页

入口在「我的 → 通用设置」里的「管理桌面组件」行(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/GeneralSettingsScreen.kt:574`,文案见 `app/src/main/res/values/strings.xml:455`)。页面标题就是「管理桌面组件」。

页面的行为:

- 每个已放置的组件实例占一行,先按变体顺序、再按 widgetId 排序(`app/src/main/java/com/lingion/sleepy/widget/WidgetManagementCore.kt:25-37`)。
- 每行显示两行文字:组件名称(如「今日课程 · 小」)+ 当前绑定的课表名。没绑过或绑定的表已删除时,第二行显示「默认(跟随当前课表)」(`app/src/main/java/com/lingion/sleepy/ui/screen/widget/WidgetManagementScreen.kt:123-135`,文案 `app/src/main/res/values/strings.xml:451`)。
- 点一行进入该实例的编辑屏(`app/src/main/java/com/lingion/sleepy/MainActivity.kt:362-367`)。
- 一个组件都没放时,显示引导文案「暂未在桌面添加 Sleepy 桌面组件。长按桌面空白处 → 桌面组件 → 选 Sleepy 即可添加。」(`app/src/main/java/com/lingion/sleepy/ui/screen/widget/WidgetManagementScreen.kt:79-92`,文案 `app/src/main/res/values/strings.xml:454`)。添加动作只能由系统桌面完成,应用内没有「添加组件」按钮。

列表数据来自 `WidgetManagementViewModel`:它对 10 个变体逐个调 `AppWidgetManager.getAppWidgetIds` 枚举系统里真实存在的 widgetId,这是已放置组件的唯一可信来源(`app/src/main/java/com/lingion/sleepy/widget/WidgetManagementViewModel.kt:61-65`);课表名用一次 Room 查询批量取回,逐个 id 再查绑定(`app/src/main/java/com/lingion/sleepy/widget/WidgetManagementViewModel.kt:53-68`)。把组件从桌面删掉后,重新打开管理页,对应行就没了。

## 组件编辑屏

编辑屏标题「编辑桌面组件」,内容按「节」组织(`app/src/main/java/com/lingion/sleepy/ui/screen/widget/WidgetEditScreen.kt:51`)。每节实现 `WidgetEditSection` 接口,新增一节 = 加一个文件 + 在列表里加一项,编辑屏本身不用改(`app/src/main/java/com/lingion/sleepy/ui/screen/widget/WidgetEditSection.kt:24-41`)。当前有两节。

### 呈现的课表

第一节改这个组件实例绑定哪张课表。第一行固定是「默认(跟随当前课表)」,选它等于清除绑定;下面列出应用里所有非空课表,点选即绑(`app/src/main/java/com/lingion/sleepy/ui/screen/widget/WidgetEditScheduleSection.kt:53-65`)。

空课表不出现。绑定一张没有任何课程的表只会让组件渲染「请先创建课表」,所以筛选器直接把它们藏掉(`app/src/main/java/com/lingion/sleepy/widget/WidgetEditCore.kt:29-32`)。

选中态是一块 `primaryContainer` 色块加对勾图标,全项目统一这个样式(`app/src/main/java/com/lingion/sleepy/ui/screen/widget/WidgetEditScheduleSection.kt:76-95`)。

选完立即生效:ViewModel 写入绑定存储,然后广播一次全量刷新,桌面上所有 Sleepy 组件重读数据重画(`app/src/main/java/com/lingion/sleepy/widget/WidgetEditViewModel.kt:93-100`)。

### 课程名显示

第二节是「原名 / 别名」二选一(`app/src/main/java/com/lingion/sleepy/ui/screen/widget/WidgetEditAliasSection.kt:53-64`,文案 `app/src/main/res/values/strings.xml:354-355`)。开关值存 `AppPrefs` 的 `widget_use_alias` 键(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:74`)。

这一档是全局的:所有桌面组件共享同一个开关,改一处,全部组件跟着变(`app/src/main/java/com/lingion/sleepy/widget/WidgetEditViewModel.kt:76-78`)。原因是渲染器在画图时读的是全局偏好,没有 per-widget 的课程名配置。别的显示开关(colorless、分隔符等)也是同样的全局先例。

## 绑定存储:WidgetBindingStore

每个组件实例的绑定存在应用私有的 SharedPreferences 文件 `widget_bindings` 里(`app/src/main/java/com/lingion/sleepy/widget/WidgetBindingCore.kt:14`)。键的形状:

```text
app_widget_<widgetId>  →  Long(tableId)
```

例如 `app_widget_3 = 2` 表示系统 widgetId 为 3 的那个组件绑定 id 为 2 的课表。前缀常量和拼键逻辑在 `app/src/main/java/com/lingion/sleepy/widget/WidgetBindingCore.kt:11-16`,读取时会忽略所有不带这个前缀的键(`app/src/main/java/com/lingion/sleepy/widget/WidgetBindingCore.kt:19-23`)。

三个特殊语义:

- **`0L` = 跟随默认**。首次添加写入的哨兵值。渲染端把它当作「没绑定」处理——Room 自增 id 从 1 开始,不存在 id 为 0 的表(`app/src/main/java/com/lingion/sleepy/widget/WidgetConfigureCore.kt:18-24`)。
- **懒失效**。绑定指向的课表被删掉时,存储条目不改写。渲染时 `resolveBoundTable` 查不到那张表就返回 null,组件回退到 `resolveCurrentTable()` 选表(`app/src/main/java/com/lingion/sleepy/widget/WidgetTableResolver.kt:52-56`)。回退策略:优先取有课的默认表,否则取课程最多的表,全空则显示「请先创建课表」(`app/src/main/java/com/lingion/sleepy/widget/WidgetTableResolver.kt:26-37`)。
- **随删随清**。组件实例从桌面移除时,接收器的 `onDeleted` 回调删掉自己的绑定条目、导航状态和世代号,防止 widgetId 被系统回收复用后继承旧配置(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:88-93`)。

渲染期的完整取表顺序就一行:`resolveBoundTable(widgetId) ?: resolveCurrentTable()`(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:537-539`)。

## 调整组件尺寸

尺寸本身是系统桌面的事:长按组件拖边框,应用拦不到。应用要做的是跟住——拖拽期间系统会连发 `OPTIONS_CHANGED`,每次都要按新尺寸重画一次。

难点在时序。渲染在后台跑,旧尺寸和新尺寸的任务可能乱序完成:旧尺寸的图后画完,把新内容覆盖回去,而之后不会再有更新来纠正,组件就永久卡在旧画面上。Sleepy 用世代号解决,核心在 `WidgetResizeCore`(`app/src/main/java/com/lingion/sleepy/widget/WidgetResizeCore.kt:20-39`):

1. 每个渲染触发点(定时更新、尺寸变化、导航点击)开工前调 `bump(id)` 拿一个世代号(`app/src/main/java/com/lingion/sleepy/widget/TodayWidget.kt:54-56`)。
2. 提交画面之前调 `isStale(id, gen)` 校验——世代号变了,说明渲染期间又落了新触发,这份结果作废,由新触发的任务提交(`app/src/main/java/com/lingion/sleepy/widget/WidgetResizeCore.kt:31-33`)。

长图滚动分支(今日/两日/列表组件)同样过这道闸,渲染前后各验一次,过期就直接丢弃(`app/src/main/java/com/lingion/sleepy/widget/ScrollStripService.kt:100-102`、`app/src/main/java/com/lingion/sleepy/widget/ScrollStripService.kt:141-144`)。世代号按 widgetId 独立计数,实例删除时清理(`app/src/main/java/com/lingion/sleepy/widget/WidgetResizeCore.kt:35-37`)。

拿到真实尺寸这一步也有讲究:API 31+ 的 `OPTION_APPWIDGET_SIZES` 在横竖双向组件上会同时给竖放和横放两组尺寸,选错方向会把内容拉变形。`WidgetSizeCore` 用摆放时系统给的 cell 提示(`OPTION_APPWIDGET_MIN_WIDTH/HEIGHT`)解析当前方向,再挑贴合的那一组(`app/src/main/java/com/lingion/sleepy/widget/WidgetSizeCore.kt:10-19`)。

## 相关页面

- [桌面组件总览](Widgets-Overview)
- [今日与两日组件](Widget-Today-TwoDay)
- [周系组件](Widget-Week-Family)
- [组件更新触发](Widget-Update-Chain)

# 流体云提醒

> 一句话 TL;DR:课前提醒窗口内,Sleepy 用一个前台服务持续更新一条带进度条的常驻通知,在华为「流体云」、小米/OPPO「超级岛」等系统界面上呈现为可展开的课程实时卡片。这页讲它的呈现形态、服务与权限、生命周期和开关位置,给用户和贡献者看。

## 它是什么、长什么样

「流体云」「实况窗」「超级岛」是各家手机系统对 Android 常驻进行中通知(promoted ongoing notification)的叫法。Sleepy 侧只做一件事:发一条标准的 Android 通知,并请求系统把它升级为进行中通知,具体渲染成胶囊还是卡片由厂商系统决定。应用内说明原文:「具体是否显示为流体云/超级岛由手机系统、通知权限和厂商服务资格决定」(`app/src/main/res/values/strings.xml:588`)。

这条通知的内容来自当前课程:

- 标题是课程名,正文是「上课时间 · 教室 · 老师」用 `  ·  ` 拼接的预览行(`app/src/main/java/com/lingion/sleepy/widget/notification/FluidCloudService.kt:96-100` 和 `FluidCloudService.kt:123`)
- 主体样式是 `NotificationCompat.ProgressStyle`,进度从 0% 走到 100%,对应「提前 N 分钟」到「上课」这段时间,不分段(`FluidCloudService.kt:102-106`)
- 进度算法:已过时间除以提醒窗口总时长,百分比钳制在 0–100(`FluidCloudService.kt:85-89`)
- 通知颜色跟随 app 当前主题的主色,支持 Material You 动态取色,深浅色分开计算(`FluidCloudService.kt:108-117`,派色函数在 `app/src/main/java/com/lingion/sleepy/widget/WidgetContent.kt:82`)
- 副文本显示教室,类别 `CATEGORY_PROGRESS`,设为静默、常驻、仅提醒一次——每 15 秒重发一次通知不会响铃或振动(`FluidCloudService.kt:125-130`)
- 点通知打开 app 主界面(`FluidCloudService.kt:132-139`)

## 前台服务与权限

载体是一个前台服务 `FluidCloudService`,在 manifest 里声明为 `specialUse` 类型(`app/src/main/AndroidManifest.xml:299-302`)。相关的权限声明:

- `FOREGROUND_SERVICE` 和 `FOREGROUND_SERVICE_SPECIAL_USE`(`AndroidManifest.xml:14-15`)
- `POST_PROMOTED_NOTIFICATIONS`——请求系统把这条通知提升为「推广的进行中通知」(超级岛/实况窗的入口),(`AndroidManifest.xml:13`)
- `POST_NOTIFICATIONS`(`AndroidManifest.xml:12`)

代码里有两个对应的 API 调用:`setRequestPromotedOngoing(true)` 请求升级(`FluidCloudService.kt:131`),`setShortCriticalText(primaryText.take(7))` 提供胶囊里最多 7 个字的短文本(`FluidCloudService.kt:140`)。

胶囊短文本显示什么由「胶囊主显示内容」设置决定:课程名称 / 上课时间 / 上课地点,默认显示地点(`FluidCloudService.kt:90-95`;默认值定义在 `app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:207-208`)。

## 生命周期

服务由 `startForegroundService` 启动,`onStartCommand` 里读取课程名、教室、老师、时间和两个时间戳 `notifyEpoch`(开始提醒时刻)、`classEpoch`(上课时刻)(`FluidCloudService.kt:42-48`)。

正常路径:立即发一次进度通知,然后用主线程 `Handler` 每 15 秒重发(`UPDATE_INTERVAL_MS = 15_000L`,`FluidCloudService.kt:171`),直到当前时间越过 `classEpoch`,再 `stopForeground(STOP_FOREGROUND_REMOVE)` 加 `stopSelf()`(`FluidCloudService.kt:30-40` 和 `77-82`)。胶囊文字保持静态,动的是进度条(类注释,`FluidCloudService.kt:17-20`)。

异常窗口路径:如果启动时窗口已过期(上课时间已过),服务先用一条最小占位通知调 `startForeground()` 履行契约,随即取消通知并停止自己。占位是必须的——Android 12+ 上 `startForegroundService` 启动的服务不调 `startForeground()` 会抛 `ForegroundServiceDidNotStartInTimeException`(`FluidCloudService.kt:56-75`)。无效参数(时间戳为零或倒挂)会被纠正成「立即过期」走同一路径(`FluidCloudService.kt:50-54`)。

服务返回 `START_NOT_STICKY`,被系统杀掉后不自动重启,靠下一节的补起机制恢复(`FluidCloudService.kt:74` 和 `82`)。`onDestroy` 清掉 Handler 回调(`FluidCloudService.kt:163-166`)。

## 触发时机

课前进度通知有两条启动路径、四个触发时机:

主路径是闹钟。每天 00:05 一个调度闹钟为当天每节课排「提前 N 分钟」的精确闹钟(`app/src/main/java/com/lingion/sleepy/widget/notification/CourseNotificationScheduler.kt:142-158` 和 `164-239`)。闹钟触发 `BeforeClassNotifyReceiver`,它发现流体云开关开着且 SDK ≥ 26 时,直接启动 `FluidCloudService` 然后返回(`CourseNotificationScheduler.kt:475-486`)。

补起路径是 `ensureActiveFluidCloud()`(`CourseNotificationScheduler.kt:248-296`):不依赖闹钟踩点,只要「现在」落在任一节课的课前窗口内,就计算精确窗口并启动服务。它在三个时机被调用——

- 排课定时任务 `scheduleAll()` 末尾(`CourseNotificationScheduler.kt:74`)
- app 回到前台时(`app/src/main/java/com/lingion/sleepy/SleepyApp.kt:47-55`)
- WorkManager 每 15 分钟的周期任务里(`app/src/main/java/com/lingion/sleepy/widget/WidgetUpdateWorker.kt:20`)

重启或覆盖安装后由 `BootReceiver` 重新调度全部提醒,间接恢复流体云(`CourseNotificationScheduler.kt:517-526`)。

## 与普通通知的关系

课前提醒有三个通知渠道:每日课程提醒、课前提醒、流体云 / 超级岛(`CourseNotificationScheduler.kt:43-45`;渠道名与描述见 `app/src/main/res/values/strings.xml:593-598`)。流体云渠道 `sleepy_fluid_v2` 以 `IMPORTANCE_HIGH` 创建(`CourseNotificationScheduler.kt:312-316`)。

流体云通知和普通课前通知共用同一个通知 ID `NOTIFY_BEFORE_CLASS_BASE = 2000`(`CourseNotificationScheduler.kt:54`)。共存关系是这样的:

- 流体云开 + SDK ≥ 26:接收器启动服务后直接返回,不发自己的通知;服务用 ID 2000 接管这条通知位。效果是替代,不并存(`CourseNotificationScheduler.kt:475-486`)
- 流体云开 + SDK < 26:走普通通知降级路径,发到流体云渠道,常驻不可侧滑,优先级压低(`CourseNotificationScheduler.kt:489-501`)
- 流体云关 + 横幅提醒开:发一次性普通通知到「课前提醒」渠道,可点掉,高优先级(`CourseNotificationScheduler.kt:498` 和 `505-510`)
- 两个开关都关:什么都不发(`CourseNotificationScheduler.kt:451`)

横幅提醒和流体云是设置页里两个独立的开关(`app/src/main/res/values/strings.xml:578-581`),但流体云开启时(SDK ≥ 26)横幅的文本通知不发,同一时刻只存在一条课前通知。

## 开关在哪

入口:我的 → 提醒设置页。开关行标题「流体云 / 超级岛」,副标题「在支持的小米、OPPO 手机上显示实时课程卡片」,默认关闭(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/ReminderScreen.kt:388-397`;默认值 `AppPrefs.kt:194-195`)。

开关下面还有一个「胶囊主显示内容」下拉,只在流体云开启时出现,四个选项:课程名称 / 上课时间 / 上课地点 / 任课老师(`ReminderScreen.kt:398-429`;文案 `strings.xml:582-587`)。它控制胶囊短文本(见上)和降级通知的正文拼接(`CourseNotificationScheduler.kt:452-458`)。

注意:流体云是课前提醒的子功能,总开关「课前提醒」关闭时流体云不生效(`CourseNotificationScheduler.kt:250-251`)。

## 非支持设备上的行为

代码路径对设备厂商没有任何判断。所有 SDK ≥ 26 的设备走同一条前台服务路径,发同一条 ProgressStyle 常驻通知;支持进行中通知升级的系统渲染成流体云/超级岛/实况窗,不支持的系统把它当普通常驻通知显示在通知栏。这正是应用内那句「由手机系统、通知权限和厂商服务资格决定」的含义(`strings.xml:588`)。

权限层面还有一个区分:前台服务里的 `startForeground()` 本身不需要 `POST_NOTIFICATIONS` 运行时权限,所以通知权限被拒时服务路径仍能挂出常驻通知;API < 26 的降级 `notify()` 路径则先查权限,被拒就静默跳过(`FluidCloudService.kt:143-156`)。

## 测试与验证

单元测试目录里没有针对 `FluidCloudService` 的测试(grep `app/src/test/` 无引用,未确认有等价间接覆盖)。验证走 debug 构建专属的 `DebugImportReceiver`,提供四个入口(`app/src/debug/java/com/lingion/sleepy/debug/DebugImportReceiver.kt`):

- `test_before_class`:用「高等数学 14:00 A101」假数据直接启动服务,窗口 2 分钟(`DebugImportReceiver.kt:93-110`)
- `add_soonest_course`:建一张测试课表并插入一节「现在 + N 分钟」上课的自定义时间课,用于端到端触发完整调度链(`DebugImportReceiver.kt:123-166`)
- `clear_fluid_notification`:发一个已过期窗口给服务,让它走自停路径清掉常驻通知(`DebugImportReceiver.kt:77-90`)
- `schedule_before_class_now`:立即跑一次当天课前闹钟排程(`DebugImportReceiver.kt:113-120`)

这些组件只进 debug APK,release 构建不含(`AndroidManifest.xml:295-296` 注释)。

## 相关页面

- [Notifications](Notifications)
- [Mine-Screen](Mine-Screen)
- [Architecture](Architecture)
- [FAQ](FAQ)

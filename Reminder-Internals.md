# 提醒内部实现

> 一句话 TL;DR:提醒系统的机器房。AlarmManager 怎么排、四个 Receiver 各被什么触发、已排通知怎么清理、流体云前台服务靠什么循环。写给想改这块代码的贡献者;只想配置开关,看 [通知与提醒](Notifications)。

本文基于 v1.0.54,路径相对仓库根。`CourseNotificationScheduler.kt` 指 `app/src/main/java/com/lingion/sleepy/widget/notification/CourseNotificationScheduler.kt`,下同。

## 调度全景

单一入口是 `CourseNotificationScheduler.scheduleAll()`(`CourseNotificationScheduler.kt:57`)。每次调用按固定顺序走:建渠道、全量取消、按开关重排每日提醒和课前提醒、最后做一次流体云状态检查(57-77 行)。整段跑在 IO 协程里,「先取消后重排」的顺序不被打散,查库不占主线程(`CourseNotificationScheduler.kt:62`)。

```text
scheduleAll()
  ├─ createChannels()                 三渠道,幂等
  ├─ cancelAll()                      取消全部已排闹钟
  ├─ master 关? ──是──> 结束
  ├─ 每日提醒开? ──是──> scheduleDaily()
  └─ 课前提醒开? ──是──> scheduleBeforeClassDaily()
                       └──> ensureActiveFluidCloud()
```

谁会调它:

| 触发源 | 位置 |
|---|---|
| 开机、应用被覆盖更新 | `BootReceiver`,`CourseNotificationScheduler.kt:517-526` |
| 课表数据任何增删改(含导入、撤销) | `ScheduleRepository.onDataChanged`,`app/src/main/java/com/lingion/sleepy/data/repository/ScheduleRepository.kt:326-334` |
| 提醒设置页的几乎每个开关 | `app/src/main/java/com/lingion/sleepy/ui/screen/mine/ReminderScreen.kt:99,109,124,139,249,320,384,395,442,491` |
| 提前分钟输入框,500ms debounce 后 | `ReminderScreen.kt:91-100` |
| 关闭主开关(只取消,不重排) | `ReminderScreen.kt:144-151` |

## 闹钟调度模型

系统里同时存在三种闹钟。

每日提醒是一条重复闹钟:触发点取今天的目标时刻,已过就顺延到明天,间隔 `AlarmManager.INTERVAL_DAY`(`CourseNotificationScheduler.kt:133-137`)。解析用户存的 "HH:mm" 前先钳制:小时收进 0-23、分钟收进 0-59,解析失败回落 7:00,坏配置不会变成 `DateTimeException` 崩溃(`CourseNotificationScheduler.kt:125-127`)。

课前提醒靠一条每天 00:05 的重复调度闹钟(`CourseNotificationScheduler.kt:147,152`)。它在午夜后把当天每节课逐个排成独立闹钟,排完还会立刻补一次当天的排布,应对午夜后才打开 app 的场景(`CourseNotificationScheduler.kt:155-157`)。

每节课的闹钟是单次精确闹钟。Android 12(S)以上先问 `alarmManager.canScheduleExactAlarms()`(`CourseNotificationScheduler.kt:233`):答「可以」,走 `setExactAndAllowWhileIdle(RTC_WAKEUP)`(236 行);答「不行」,降级成非精确的 `set()`(234 行)。重复闹钟在同一判定下分别选 `setRepeating` 或 `setInexactRepeating`(`CourseNotificationScheduler.kt:328-334`)。manifest 同时声明了 `SCHEDULE_EXACT_ALARM` 和 `USE_EXACT_ALARM` 两把权限(`app/src/main/AndroidManifest.xml:16-17`),降级路径保留着,系统在哪个 ROM 收走哪一把,调度都不崩。

已过期的闹钟直接跳过:`notifyTime <= now` 的课不排(`CourseNotificationScheduler.kt:213-215`)。

闹钟的身份靠 request code 区分:每日提醒 1、00:05 调度器 2、单节课 = 100 + courseId(`CourseNotificationScheduler.kt:48-50`)。`PendingIntent` 匹配只看 request code 和目标组件,extras 不参与,所以取消是「遍历数据库现存课程 id,逐个 cancel」(`CourseNotificationScheduler.kt:88-98,112-118`)。通知 id 只有两个:每日摘要 1001,课前横幅与流体云共用 2000(`CourseNotificationScheduler.kt:53-54`)。两者抢同一个通知槽位,流体云起来就顶掉横幅。

## Receiver 一览

manifest 里提醒相关的 receiver 声明只有四个(`app/src/main/AndroidManifest.xml:225-248`):

| Receiver | 被什么触发 | 干什么 | exported |
|---|---|---|---|
| `BootReceiver` | 系统广播 `BOOT_COMPLETED` / `MY_PACKAGE_REPLACED` | 提醒主开关开着就 `scheduleAll()` 全量重排(`CourseNotificationScheduler.kt:517-526`) | true(`AndroidManifest.xml:226-233`) |
| `BeforeClassScheduleReceiver` | 自己排的 00:05 闹钟 | 调 `scheduleTodayBeforeClassAlarms()`(`CourseNotificationScheduler.kt:419-426`) | false(`AndroidManifest.xml:241-243`) |
| `DailyNotifyReceiver` | 自己排的每日闹钟 | 发当日课程摘要(`CourseNotificationScheduler.kt:347-355`) | false(`AndroidManifest.xml:236-238`) |
| `BeforeClassNotifyReceiver` | 自己排的每节课闹钟 | 发横幅,或拉起流体云服务(`CourseNotificationScheduler.kt:432-511`) | true(`AndroidManifest.xml:246-248`) |

时间变更没有专门的入口:全仓库搜不到 `TIME_SET` / `TIMEZONE_CHANGED` 监听,manifest 的 intent-filter 里也只有开机与覆盖安装两个系统广播(`AndroidManifest.xml:229-232`)。手动改时间或换时区后,闹钟要等到下一个收敛点才重新排上:每天 00:05 的调度闹钟、任何一次课表或设置变更、开机重排,都是收敛点。

发通知前的权限检查做了两层。`onReceive` 先查一次 `POST_NOTIFICATIONS`(`CourseNotificationScheduler.kt:349,435,530-532`);实际 post 发生在 IO 协程里,窗口期内权限可能被用户撤掉,所以 post 前再内联查一次,拒绝就静默跳过(`CourseNotificationScheduler.kt:404-412,503-510`)。

## 通知渠道与分层

三个渠道,每次 `scheduleAll` 都幂等重建,Android 8.0 以下跳过(`CourseNotificationScheduler.kt:58,299-317`):

| 渠道 id | 显示名 | importance |
|---|---|---|
| `sleepy_daily` | 每日课程提醒 | DEFAULT(`CourseNotificationScheduler.kt:302-306`) |
| `sleepy_before_class` | 课前提醒 | HIGH(`CourseNotificationScheduler.kt:307-311`) |
| `sleepy_fluid_v2` | 流体云 / 超级岛 | HIGH(`CourseNotificationScheduler.kt:312-316`) |

显示名与描述取自 `app/src/main/res/values/strings.xml:593-598`。

课前提醒那一刻,代码按流体云开关分两条路:开,且 SDK ≥ 26,`startForegroundService` 交给 `FluidCloudService`,然后 return(`CourseNotificationScheduler.kt:475-486`);否则发一条普通通知,落点渠道跟着开关走:流体云开走 `sleepy_fluid_v2`、关走 `sleepy_before_class`,priority 相应取 LOW 或 HIGH(`CourseNotificationScheduler.kt:489-498`)。横幅和流体云都关,这一刻什么都不发(450-451 行)。

## 排课口径:「有课」怎么算

调度前要过五道判定,任何一道不满足,这门课就不排:

1. 选课表。`WidgetTableResolver.resolveCurrentTable()`:默认表且有课优先,其次取课程数最多的表,一张表都没有则整条提醒链停摆(`app/src/main/java/com/lingion/sleepy/widget/WidgetTableResolver.kt:18-38`;调用点 `CourseNotificationScheduler.kt:172,336-338`)。
2. 学期门。`DateUtils.semesterStatus` 必须返回 `IN_RANGE`,课前闹钟(`CourseNotificationScheduler.kt:178`)、流体云(`CourseNotificationScheduler.kt:258`)、每日摘要(`CourseNotificationScheduler.kt:373-374`)三处都查。学期开始前和结束后一律当作「没课」;startDate 解析失败按 `IN_RANGE` 处理(`app/src/main/java/com/lingion/sleepy/util/DateUtils.kt:20-32`)。
3. 周次门。`currentWeek` 按 startDate 所在周一算 1-based 周数,最小钳到 1(`DateUtils.kt:35-44`);再过 `CourseEntity.inWeek`:type 0 每周、1 单周、2 双周、3 按周次列表,区间外直接 false(`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:125-134`)。
4. 星期门。`todayDayOfWeek` 取今天,只查当天的课(`DateUtils.kt:46-50`;查询 `CourseNotificationScheduler.kt:176`)。
5. 上课时间。课程 `ownTime` 且 `startTime` 非空用自定义时间,否则拿 `startNode` 去 timeJson 节点表查(`CourseNotificationScheduler.kt:191-194,540-545`)。解析出的时或分超出 0-23 / 0-59,这门课跳过,不让一颗坏数据炸掉整批(`CourseNotificationScheduler.kt:203-205`)。

通知时间 = 上课时刻减去提前分钟数(默认 10,`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:180-181`)。每日摘要的文案取当天课程按 `startNode` 排序后的第一节,没课或学期外发「今天没有课程」(`CourseNotificationScheduler.kt:374-391`;文案 `res/values/strings.xml:600-603`)。

## 清理与重排

三个清理口:

- 关主开关。只写 `reminder_master=false` 加 `cancelAll()`,子开关原样保留,重开不丢配置(`ReminderScreen.kt:144-151`)。`cancelAll` 取消两条重复闹钟,再查库遍历全部课程 id 逐个取消课程级闹钟(`CourseNotificationScheduler.kt:79-99`)。
- 删课表。外键 CASCADE 删掉课程后,这些 id 已查不到,靠 `cancelAll` 的「现存课程」枚举够不着。所以删表前先捕获该表全部课程 id,删完对这批孤儿 id 显式取消闹钟(`ScheduleRepository.kt:123-135`;调用约定写在 `CourseNotificationScheduler.kt:101-110`)。漏了这步,当天已排的课前闹钟会在点继续响。
- 数据变更。增删改课程、导入、撤销,全部走 `onDataChanged`:刷全部桌面组件,提醒开着就 `scheduleAll()` 重排(`ScheduleRepository.kt:326-334`)。改时间、改课、换课表之后,已排闹钟跟着新数据走。

进程启动时还有一小步:直接 cancel 掉 id 2000 的残留通知(`app/src/main/java/com/lingion/sleepy/SleepyApp.kt:35-36`)。

## 流体云前台服务

载体是 `FluidCloudService`,manifest 声明 `foregroundServiceType="specialUse"`(`AndroidManifest.xml:299-302`)。它不做调度,只负责「让那条通知活到上课」:主线程 Handler 每 15 秒重发一次通知推进进度条,到 `classEpoch`(上课时刻)就 `stopForeground(REMOVE)` 自停(`app/src/main/java/com/lingion/sleepy/widget/notification/FluidCloudService.kt:30-40,171`)。

`onStartCommand` 里有两个防御:

- extras 里的 `notifyEpoch`/`classEpoch` 非法(非正、或窗口倒挂)时,钳成 now / now+1,不让坏数据把进度算成负数(`FluidCloudService.kt:50-54`)。
- 窗口已过期的启动,也要先 `startForeground` 发一条最小占位通知再取消、自停。`startForegroundService` 启动的服务不在时限内调 `startForeground`,Android 12+ 会抛 `ForegroundServiceDidNotStartInTimeException`(`FluidCloudService.kt:56-75`)。

返回值是 `START_NOT_STICKY`(`FluidCloudService.kt:74,82`):进程被杀服务不自动复活,复活交给下文的状态检查路径。

通知本身(`FluidCloudService.kt:85-161`):

- 进度 = 已过时间 ÷ 窗口总时长,钳在 0-100(87-89 行);`NotificationCompat.ProgressStyle` + `setStyledByProgress(true)`,不分段(102-106 行)。
- 通知色跟随 app 当前主题主色,复用桌面组件渲染侧的 `resolveSchemePublic`,深浅色分开算,支持 Material You 动态取色(108-117 行)。
- `setRequestPromotedOngoing(true)`(131 行)向系统请求升级为进行中通知,这是厂商「流体云」「超级岛」的入口;对应权限 `POST_PROMOTED_NOTIFICATIONS`(`AndroidManifest.xml:13`)。渲染成胶囊还是岛,由厂商系统决定。
- `setSilent` + `setOnlyAlertOnce`,15 秒一次的重发不响铃不振动(128-130 行);类别 `CATEGORY_PROGRESS`,副文本是教室,胶囊短文案取用户选的主字段截 7 字(125-127,140 行;主字段默认 room,`AppPrefs.kt:207-208`)。
- 通知 id 与课前横幅同槽(2000);SDK ≥ 26 走 `startForeground`,本身不需要 `POST_NOTIFICATIONS` 运行时权限,API < 26 的直发分支才查权限(143-155 行)。

## 回前台与周期检查

闹钟只负责「那一秒」。错过那一秒(进程被杀、Doze 推迟、用户在窗口内才打开 app),还有一条状态驱动的路径把流体云补起来:`ensureActiveFluidCloud()`(`CourseNotificationScheduler.kt:248-296`)。它不依赖任何计时,直接算「现在」是否落在今天某节课的 `[上课-提前分钟, 上课]` 窗口内,是就拉起服务(273 行)。三道开关(主开关、课前提醒、流体云)全开才继续(250-251 行)。

调用时机:

- app 回前台。`ProcessLifecycleOwner` 的 `onStart` 里触发(`SleepyApp.kt:47-55`)。
- 每次 `scheduleAll` 的末尾,即启动、开机、任何数据变更之后(`CourseNotificationScheduler.kt:74`)。
- WorkManager 周期任务,每 15 分钟一次(`app/src/main/java/com/lingion/sleepy/widget/WidgetUpdateWorker.kt:17-22`;周期注册 `app/src/main/java/com/lingion/sleepy/widget/WidgetUpdater.kt:43,73-85`,挂载点 `SleepyApp.kt:62`)。进程被强杀后,这是唯一还能自主醒来的驱动。

## 权限清单

| 权限 | 用途 | 声明位置 |
|---|---|---|
| `POST_NOTIFICATIONS` | Android 13+ 发通知,主开关打开时运行时申请(`ReminderScreen.kt:102-126`),Receiver 发送前二次校验 | `AndroidManifest.xml:12` |
| `POST_PROMOTED_NOTIFICATIONS` | 请求厂商把通知升级为流体云/超级岛进行中通知 | `AndroidManifest.xml:13` |
| `FOREGROUND_SERVICE` | 前台服务 | `AndroidManifest.xml:14` |
| `FOREGROUND_SERVICE_SPECIAL_USE` | `FluidCloudService` 的 `specialUse` 类型 | `AndroidManifest.xml:15` |
| `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` | 精确闹钟;运行时以 `canScheduleExactAlarms()` 为准,未授予降级非精确 | `AndroidManifest.xml:16-17` |
| `RECEIVE_BOOT_COMPLETED` | 开机重排 | `AndroidManifest.xml:18` |
| `WAKE_LOCK` | 闹钟唤醒 | `AndroidManifest.xml:19` |

## 测试覆盖

调度数学里最脆的部分(学期边界)有单测锁着:`app/src/test/java/com/lingion/sleepy/util/DateUtilsTest.kt` 共 24 个用例,11 个直接打 `semesterStatus`(学期前、学期首日、最后一周、越界第一天、非法 startDate 回落、非周一 startDate 归一),这就是第 2 道学期门所依赖的判定。

调度器、Receiver、前台服务本身没有 JVM 单测:`app/src/test/` 全目录搜不到 `CourseNotificationScheduler`、`FluidCloudService`、`BeforeClass` 的任何引用,这三块绑死在 `AlarmManager` / `BroadcastReceiver` / `Service` 上,单测拉不起来。端到端验证走 debug 构建专属的手工通道(`app/src/debug/java/com/lingion/sleepy/debug/DebugImportReceiver.kt`):

- `SCHEDULE_NOW` 广播立即触发一次当天排布(16-29 行)。
- `test_before_class` 直接拉起 `FluidCloudService`,给一个 2 分钟窗口看进度条(93-110 行)。
- `add_soonest_course` 现建一张测试表插一节「N 分钟后上课」的 ownTime 课,端到端走真调度(123-166 行)。
- 用已过期窗口启动服务来清掉残留通知(77-90 行)。
- `BeforeClassNotifyReceiver` 认 `debug_force_fluid` extra,可强制走流体云分支(`CourseNotificationScheduler.kt:449`)。

这些入口只存在于 debug 源集,release APK 完全不含(`AndroidManifest.xml:295-296`)。

## 相关页面

- [通知与提醒](Notifications)
- [流体云提醒](Fluid-Cloud)
- [数据层](Data-Layer)
- [测试](Testing)

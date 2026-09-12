# 术语表

> TL;DR:wiki 各页反复出现的领域词一览,每条一行定义加一个代码锚点,定义以代码为准。按字母/拼音排序。

## A-C

**edge node(边缘节次)**
节次编号 0、-1、N+1 这类落在标准 1..N 之外的槽位,在 timeJson 里带 `edge=` 元数据,与标准节点严格区分(`app/src/main/java/com/lingion/sleepy/util/TimeTableUtils.kt:464`)。

**冲突簇(conflict cluster)**
同一天里节次区间两两经传递闭包相连(直接或间接共享节次)的一组课程(`app/src/main/java/com/lingion/sleepy/util/ConflictLayoutEngine.kt:6-7`)。

## D-F

**单周/双周(type=1/2)**
周次类型的奇偶开关:1 = 单周(第 1/3/5 周),2 = 双周(第 2/4/6 周),奇偶按绝对周号判定(`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:129-130`)。

**节点域/时间域聚簇**
冲突布局的两种分簇依据:timeJson 非空时按 ownTime 课的真实分钟区间聚簇(时间域),否则按节次编号聚簇(节点域);脏 ownTime 课的占位节点号不会把时间零交集的课假并成簇(`app/src/main/java/com/lingion/sleepy/util/ConflictLayoutEngine.kt:61-64`、`ConflictLayoutEngine.kt:117-118`)。

## G-J

**jw(教务导入)**
`data/jw` 包整体:各校教务系统的协议类型、parser、WebView 登录与学校注册表,基于 dIT8Zv/WakeupSchedule_BUPT 的协议常量简化而来(`app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:5-17`)。

**教务协议 type**
schools.json 里每所学校的协议标识:`qz`(强智,含 qz_crazy/qz_br/qz_with_node/qz_old 等变体)、`zf`/`zf_1`/`zf_new`(正方三变体)、`urp`/`urp_new`、`wisedu`(金智直连)、`cqu`(重庆大学门户)、`pku`、`cf`(青果)等;parser 注册表按 ALL_TYPES 列表顺序路由(`app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:20-49`、`JwProtocol.kt:210-217`)。

## L-N

**流体云 / 实况窗 / 超级岛**
各家手机系统对 Android 进行中通知的叫法;Sleepy 侧只发一条带进度条的常驻通知(FluidCloudService 前台服务每 15 秒推进进度),渲染成胶囊还是卡片由厂商系统决定(`app/src/main/java/com/lingion/sleepy/widget/notification/FluidCloudService.kt:15-21`、`app/src/main/res/values/strings.xml:588`)。

**maxWeek(学期总周数)**
课表实体的学期总周数,默认 20,超出即学期结束(`app/src/main/java/com/lingion/sleepy/data/entity/TimeTableEntity.kt:20-21`)。

**nodesPerDay(一天节数)**
课表实体字段「一天的节次数」,默认 12(`app/src/main/java/com/lingion/sleepy/data/entity/TimeTableEntity.kt:23-24`)。

## O-S

**ownTime(自定义时间)**
课程字段:true 表示 startTime/endTime 由用户设置而非节次表;与 isIrregularTime 永远同值,保留它为兼容 WakeUp 旧数据库(`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:96-100`)。

**isIrregularNode(非常规节次)**
逐卡标志:本卡绑定边缘节次槽位;timeJson 是真理源,此标志是保存时按实际编号回填的行级回写,防漂移(`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:102-106`)。

**isIrregularTime(非常规时间)**
逐卡标志:本卡勾选「非常规时间」,startTime/endTime 为该卡覆盖值,不受槽位默认时间窗口约束(`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:108-112`)。

**sleepy-v1**
Sleepy 原生导入导出格式:行式竖线分列,magic 行 `#sleepy-v1` 加 T(表)/N(作息)/Nd(预设)/C(课程)/z(校验) 五类行,C 行恒 10 列,可选第 11 列为课程别名(`app/src/main/java/com/lingion/sleepy/data/parser/SleepyNativeFormat.kt:11`)。

## T-W

**timeJson(节次时间表)**
每节课起止时间的 JSON 数组,形如 `[{"node":1,"start":"08:00","end":"08:45"},…]`;默认值是 12 节制常量 DEFAULT_TIME_JSON,它是 timeJson 的唯一权威默认值(`app/src/main/java/com/lingion/sleepy/util/TimeTableUtils.kt:12-14`、`TimeTableUtils.kt:27`)。

**timeToNode(时间反算节次)**
把 startTime/endTime 反算成等效 (startNode, step) 的纯函数:起点向下取整到最近的节,结束时间停在节次空隙前的那一节,绝不跨空隙吸附到下一节(`app/src/main/java/com/lingion/sleepy/util/TimeTableUtils.kt:108-120`)。

**WakeUp 分享文本**
WakeUp 课程表 app 的分享 JSON,外层形如 `{"name":"…","startDate":"…","courseDetailJson":"<URL 编码 JSON>"}`;解析端先剥「【来自Sleepy】」前缀再判别(`app/src/main/java/com/lingion/sleepy/data/parser/ScheduleParser.kt:227-232`、`ScheduleParser.kt:107-109`)。

**wisedu(金智教务直连)**
教务协议 type 之一:金智 Wisedu jwapp 微应用平台,JSON API 直连而非 HTML 解析(`app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:37-38`)。

**周次区间重叠(weekRangesOverlap)**
判断两个周次区间(含单双周类型)是否有公共上课周的纯函数,判定规则与 `CourseEntity.inWeek` 一致(`app/src/main/java/com/lingion/sleepy/util/WeekRangeOverlap.kt:5-6`)。

## X-Z

**学期起始日(startDate)**
课表实体的学期开始日期,`yyyy-MM-dd`;写库前统一归一到所在周的周一(`app/src/main/java/com/lingion/sleepy/data/entity/TimeTableEntity.kt:17-18`、`app/src/main/java/com/lingion/sleepy/util/DateUtils.kt:59-61`)。

**学期状态(semesterStatus)**
BEFORE_START / IN_RANGE / AFTER_END 三态,由 startDate 归一后的周一和 maxWeek 算出(`app/src/main/java/com/lingion/sleepy/util/DateUtils.kt:18-32`)。

**行课周**
一门课真正上课的周集合:`startWeek..endWeek` 区间再叠加周次类型过滤,由 `inWeek(week)` 判定(`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:124-134`)。

**周次(week)**
学期第几周,1-based;由 startDate 所在周的周一起算,`days / 7 + 1`,学期外钳制到 1(`app/src/main/java/com/lingion/sleepy/util/DateUtils.kt:35-43`)。

**周次类型(type)**
课程字段四态:0=每周,1=单周,2=双周,3=按周次列实际指定的周;解析器在类型列缺失或不明时默认填 3 而非 0,避免把单次实验课误标成每周都上(`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:69-74`)。

**节次(node/period)**
一天内的课时槽位编号;课程带 `startNode`(1-based 起始节)和 `step`(持续节数,如 2 节连上),渲染时按课表的 timeJson 换算成钟点(`app/src/main/java/com/lingion/sleepy/data/entity/CourseEntity.kt:57-61`)。

**智慧节次(SmartPeriodConfig)**
节次表的自动模式:用户给定每节时长、总节数、第一节开始时间和课间模板,各节起止时间按公式推导,存为课表的 smartConfigJson,空串表示走手动 timeJson 模式(`app/src/main/java/com/lingion/sleepy/data/entity/SmartPeriodConfig.kt:6-29`、`app/src/main/java/com/lingion/sleepy/data/entity/TimeTableEntity.kt:38-39`)。

## 相关页面

- [课程模型](Course-Model)
- [时间槽系统](TimeSlot-System)
- [冲突课程](Conflict-Courses)
- [导入格式](Import-Formats)

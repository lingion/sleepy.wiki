# Import

> 本文基于 v1.0.54。导入系统的完整行为:三个入口、内容嗅探规则、预览对话框、五种应用模式、外部打开接收。

导入任何课表都先解析、先预览、由你选应用模式,然后才写库。没有静默覆盖。入口在底栏「课表管理」→「导入课表」弹出的 `ImportSheet`。

## 三个入口

### 教务直连

选学校 → WebView 登录 → 自动抓课表 → 走同一个预览对话框。登录、抓取、协议识别的细节见 [Jw-Import](Jw-Import)。入口行在导入弹窗第一行(`ImportSheet.kt:222`)。

### 粘贴课表文本

点「粘贴课表文本」展开输入框,粘贴内容,点「预览导入」。文本走 `ScheduleParser.parse()` 嗅探分派,解析成功就弹预览(`ImportSheet.kt:231-287`)。适用场景:WakeUp 分享文本、教务页面复制的表格、AI 从截图转出的纯文本。

手上只有课表截图时,点格式列表里「纯文本」一行的 ⓘ 详情,里面有一段可一键复制的 AI 转换 Prompt。发给任意识图 AI,把截图转成规定格式的纯文本,再粘回来(`ImportSheet.kt:669-733`)。

### 从文件导入

调系统文档 picker(`ActivityResultContracts.OpenDocument`),传入 MIME 数组 `application/json / text/plain / text/csv / text/html / */*` 过滤(`ImportSheet.kt:295`)。带 `*/*` 是刻意的:ROM 报 MIME 不准时文件仍可选到,内容嗅探反正不依赖 MIME。读出的文本同样进预览对话框。

`file://` URI 在 Android 7+ 直接 `openInputStream` 会因 Scoped Storage 报 EACCES。`ImportReceiverActivity` 对这种 URI 先把文件复制进 `cacheDir` 再读,读完即删;`content://` URI(SAF picker 授权过的)直接读(`ImportReceiverActivity.kt:41-56`)。

## 内容嗅探:按内容分派,与 MIME 无关

`ScheduleParser.parse()` 读内容开头做判别,文件扩展名和 MIME 都不看(`ScheduleParser.kt:97-130`)。分派前先做两步预处理:全角字符归一(`１－２`→`1-2`、`～`→`~`,`ScheduleParser.kt:191-208`),再提取 `<<<SLEEPY-BEGIN>>>` 标识,标识之间才是课表数据,标识外的 AI 开场白全部丢弃(`ScheduleParser.kt:173-188`)。

实际分支顺序(与代码一致,前者优先):

| 顺序 | 格式 | 嗅探特征 |
|---|---|---|
| 0 | 更新版本 sleepy-v2+ | magic 行 `#sleepy-vN` 且 N>1 → 报错「请升级 Sleepy 后导入」,拒绝静默尽力解析(`ScheduleParser.kt:113-114`) |
| 1 | sleepy-v1 | 行首锚定 magic `#sleepy-v1`,容忍引用前缀与全角井号,须在前 32 个非空行内(`SleepyNativeFormat.kt:23-43`) |
| 2 | Excel Frameset HTML | `<frameset>` + Excel meta 或 `.files/sheetNNN.html` 引用 → 报错并指引改存 CSV(`ScheduleParser.kt:144-164`) |
| 3 | WakeUp 分享文本 | 含 `"courseDetailJson"` 字段(URL-encoded JSON)(`ScheduleParser.kt:120`) |
| 4 | WakeUp JSON | 以 `{` 开头且含 `"courses"` 或 `"tableInfo"`(`ScheduleParser.kt:121`) |
| 5 | ICS | 以 `BEGIN:VCALENDAR` 或 `BEGIN:VEVENT` 开头(`ScheduleParser.kt:122`) |
| 6 | HTML | 以 `<!doctype` / `<?xml` / `<html` / `<body` / `<table` / `<div` / `<section` / `<article` 开头(BOM 先剥掉)(`ScheduleParser.kt:124,132-137`) |
| 7 | CSV | 首行含逗号,且含「课程/course/name」加「教师类或星期/周次类」表头(`ScheduleParser.kt:216-224`) |
| 8 | 纯文本 fallback | 以上全不中 → 一行一课解析,支持制表符/空格/全角逗号分隔、Markdown 表格行与加粗剥离、`周一/Monday` 星期、区间反写自动排序(`ScheduleParser.kt:795-897`) |

WakeUp JSON 路径同时收割节次时间表:`tableInfo.time`(Sleepy 自家导出)或 `tableInfo.timeList`(WakeUp 原生数组)逐条转换(`ScheduleParser.kt:299-321`)。节次数取「作息声明」与「课程实际到达最大节」的较大者,13 节的课表不会被缺省 10 节压掉(`ScheduleParser.kt:276-292`)。

ICS 路径支持两类来源:WakeUp 导出(DESCRIPTION 带「第X - Y节」,双周课拆成多条短事件)与 Sleepy 自家导出(`INTERVAL=2` 表达单双周);学期锚点取最早 DTSTART 所在周的周一(`ScheduleParser.kt:396-572`)。东北大学等教务的 ICS 导出没有节次描述,解析器从全部事件的 (DTSTART, DTEND) 形态反推教学时间块,再整表重建节次时间表(`ScheduleParser.kt:656-729`)。

CSV 表头逐列模糊匹配,中英文列名都认:「课程名/课程/名称/course/name」「教师/老师/teacher」「教室/位置/地点/room/position」「星期/周几/day」「节次」单列或「开始节数+结束节数」两列、「周次/周数/weeks/week」「类型」「备注」。周次列支持 `2-16`、`2-5,7-9,11-14` 多区间、`11,13,15` 离散周、单值 `5`,每个区间展开为一条课程记录;带引号转义的标准 CSV 也解析(`ScheduleParser.kt:934-1048`)。CSV/纯文本的行带「开始时间+结束时间」列时,该节次的真实作息直接收进节次表(`ScheduleParser.kt:998-1007`)。

HTML 路径抽取全部 `<table>`,先找含「课程/course/name」的表头行按列解析;找不到表头就把单元格拍平成文本行退回纯文本逻辑(`ScheduleParser.kt:1158-1298`)。

与导出的往返:[Export](Export) 的四种格式(WakeUp JSON `.json`、WakeUp 分享文本、ICS `.ics`、sleepy-v1 `.sleepy`)全部能被上表对应分支读回,导出→再导入的课程数与字段一致性由 `ExportImportRoundTripTest` 锁定。

### 各格式最小示例

WakeUp 分享文本(WakeUp 或 Sleepy 的「分享」输出,前缀文案后面是 JSON):

```text
【来自Sleepy】
课程分享：

{"name":"2026春","startDate":"2026-02-23","courseDetailJson":"%5B%7B%22name%22...%5D"}
```

`courseDetailJson` 是 URL-encoded 的课程数组;JSON 里直接给 `"courses":[...]` 数组的简化版也收(`ScheduleParser.kt:240-268`)。

纯文本,一行一课,制表符或空格分隔,字段顺序固定:

```text
课程名 教师 教室 星期 节次 周次 类型(可省)
高数   张三 A101  1    1-2  1-16 0
英语   李四 B202  周二  3-4  1-16单
```

星期列接受 `1`-`7`、`周一`、`Monday`;节次与周次接受 `1-2` 区间(反写自动排序)或单值;第 7 列类型省略时按「按周次」处理(`ScheduleParser.kt:795-897`)。课程行前面可以混排作息行(如 `第1节 08:00-09:35`),导入即得到真实节次时间(`ScheduleParser.kt:780-783`)。

sleepy-v1 是 Sleepy 原生格式,行式竖线分列,行类型字母紧贴内容(`T表名`,不是 `T|表名`),以 magic 行开头:

```text
#sleepy-v1
T2026春|2026-02-23|20|12|n=2
Nd
C高等数学A|1|1-2|1-16|张三|A101||||
C大学英语|2|3-4|1-15单|李四|B202||||影视班
z|chk=crc32:1a2b3c4d
```

T 行声明表名、开学周一、总周数、每日节次,末列可带 `n=<课程行计数>`(计数不符只加警告);`Nd` 一行折叠 12 节冻结预设,非预设时逐节写 `N节号|开始|结束`;C 行恒 10 列,依次是课名、星期、节次(`S-E`)、周次、教师、教室、颜色、备注、上课时间、组 token,可选第 11 列为课程别名;z 行是 CRC32 校验,写法 `z|chk=crc32:<8 位小写 hex>`(示例值,以实际计算为准;`SleepyNativeFormat.kt:8-13`)。

## 导入预览

解析成功即弹 `ImportPreviewDialog`。各区块自上而下(`ImportSheet.kt:776-1069`):

- **目标表提示**:标题下显示「目标课表:{名字}」;当前没有课表时显示「(将作为新课表创建)」(`ImportSheet.kt:787-803`)。
- **统计胶囊**:「导入课程」恒显示;已存在课表时再加两枚:「冲突课程」(数量大于 0 用 errorContainer 红底,为 0 用 secondaryContainer)与「可追加」(导入数减冲突数,tertiaryContainer 底)(`ImportSheet.kt:807-834`)。
- **基本信息**:解析出的表名、开学日期;有目标表时给一条建议文案,无冲突提示可直接追加,有冲突提示数量并建议导入为新课表(`ImportSheet.kt:835-854`)。
- **同名多地点警告**:同一 groupId 的课程出现 2 个以上不同地点时列出,最多 5 条,超出显示余数。这类课导入后按独立节次展示,不阻塞导入(`ImportSheet.kt:855-887,1249-1260`)。
- **冲突明细**:每条「新课 ↔ 旧课(星期 节次)」,最多 3 条,超出显示余数。冲突判定 = 同一天 + 周区间重叠 + 节次区间重叠(`ImportSheet.kt:888-917,1520-1528`)。
- **未识别行**:有行解析失败时红底列出,最多 3 条原文,明确告诉你哪些被跳过,不静默丢(`ImportSheet.kt:918-954`)。
- **表级提示**:sleepy-v1 的整表性问题(课程行计数与声明不符、节次被钳制等),最多 4 条(`ImportSheet.kt:955-986`)。

选「导入为新课表」「追加为新课表」或「覆盖当前」后,再弹一层确认框:改表名(仅前两种模式显示)、选开学日期、编辑节次时间表(`ImportSheet.kt:1100-1223`)。表名只在这两种「新建表」模式下出现;覆盖当前表沿用你正在用的表名,不强迫改名。节次编辑器手动/自动两种模式:手动逐节改起止时间;自动给总节数和首节开始时间,自动推算其余。切到自动模式时,初值从解析结果播种,总节数取解析出的行数、首节开始取第一行的开始时间,避免被 08:00/45min 的默认值瞬间覆盖(`ImportSheet.kt:1122-1129`)。确认前做三道校验:开学日期非空、格式为 `yyyy-MM-dd`、每行起止时间合法且开始早于结束(`ImportSheet.kt:1186-1212`)。开学日期落库前再归一到周一(`ImportSheet.kt:1293`)。

确认框里的节次表初值 = 老表作息与导入作息的无损合并(`TimeTableUtils.mergeMostComplete`),你手改后以你改的为准(`ImportSheet.kt:384-391`)。

### 五种应用模式

当前没有课表时,对话框只给「导入为新课表」一个按钮(`ImportSheet.kt:991-1000`)。有课表时给五个:

| 模式 | 枚举值 | 行为 |
|---|---|---|
| 仅追加无冲突 | `AppendNonConflict` | 剔除所有与现有课冲突的导入课后写入当前表;三层闸门只拦「因这条候选而新超 2 层」的课,原表已有的超层天不连坐;写入后把老表作息与导入作息逐节合并、拓到导入课程到达的最大节。全部冲突时报「全部冲突」(`ImportSheet.kt:1348-1393`) |
| 导入为新课表 | `ImportAsNew` | 新建课表(重名自动加序号),全部导入课落进去,并设为当前表;超层天只提示不拦截(`ImportSheet.kt:1321-1346`) |
| 追加为新课表 | `AppendAsNew` | 当前表原课全量 + 导入的非冲突课,合并成一张新表,由你命名,并设为当前表;三层闸门只拦新增冲突,原表已有超层不算恶化(`ImportSheet.kt:1395-1449`) |
| 追加冲突课表 | `AppendAll` | 导入课连冲突一起进当前表,形成同格多层;冲突与层数全部放行,超层天仅提示(`ImportSheet.kt:1451-1483`) |
| ⚠ 覆盖当前(谨慎) | `ReplaceCurrent` | 当前表的表名/开学日期/节次表被确认框的值替换,课程全部换成导入课;超层天仅提示(`ImportSheet.kt:1295-1319`) |

按钮排布:前两枚(仅追加/导入为新课表)一行,中间两枚(追加冲突课表/追加为新课表)一行,「覆盖当前」整行铺底;两个危险动作用 errorContainer 红底与普通按钮区分(`ImportSheet.kt:1001-1061`)。

`AppendNonConflict` 与 `AppendAll` 不经确认框直接执行,它们写的是当前表,表名和日期沿用现有值;其余三种先过确认框(`ImportSheet.kt:397-468`)。

写库时的几条通用规则,五种模式共用:

- 确认框里填的开学日期落库前归一到所在周一(`ImportSheet.kt:1293`)。
- sleepy-v1 来源的课程自带权威 groupId,落库绕过再分配,分区关系原样保留;其他格式来源由仓库层按课名重新分区(`ImportSheet.kt:1307-1311,1333-1338`)。
- 写入当前表的两种追加模式(`AppendNonConflict`/`AppendAll`)都会做节次无损延伸:老表作息与导入作息逐节取并集,节次数拓到导入课程实际到达的最大节;导入源 13 节、老表 10 节时,老表被拓到 13 节(`ImportSheet.kt:1379-1392,1469-1481`)。
- 新建表重名时自动加序号:`高数` 存在则新表叫 `高数2`,再撞就继续递增(`ImportSheet.kt:1530-1537`)。
- 确认框点「确认导入」即落库,之后停在原处弹「导入成功」,不跳转任何带「保存」按钮的页面(`ImportSheet.kt:444-458,356-362`)。

## 从其他应用打开

在文件管理器、邮件附件或其他课表 App 里点「打开方式」选 Sleepy,文件直接进导入预览。注册面是一个 activity-alias `.OpenJsonAlias`,指向 `ImportReceiverActivity`(`AndroidManifest.xml:74-102`):

- action:`android.intent.action.VIEW`;category:`DEFAULT` + `BROWSABLE`(浏览器和邮件客户端才候选得到)
- scheme:`content` + `file`
- MIME 共 10 个:`application/json`、`text/plain`、`text/html`、`application/xhtml+xml`、`text/calendar`、`text/x-vcalendar`、`text/csv`、`text/comma-separated-values`、`text/xml`、`application/xml`

`ImportReceiverActivity` 读出 URI 全文,挂到 `MainActivity.pendingImportText`,再转发 `MainActivity`;`ImportSheet` 读到非空即清空该字段并自动走粘贴路径弹预览(`ImportReceiverActivity.kt:26-78`、`ImportSheet.kt:125-144`)。读失败时静默退回主界面,不弹错误对话框。

**为什么不注册二进制类型**(`application/octet-stream`、`application/pdf`、`application/zip`、`image/*` 等):接收端用 `readText()` 全量读入内存,二进制大文件直接 OOM;且 `content://` URI 没有 `pathPattern` 可匹配的文件名,注册这些类型只会让 Sleepy 出现在一切文件的「打开方式」里,收益为零、崩溃风险为实(`AndroidManifest.xml:65-66` 注释、`ManifestExternalOpenFilterTest.kt:118-135` 断言锁死)。MIME 注册面本身由 `ManifestExternalOpenFilterTest` 对照 Manifest 源文件回归。

## 兼容承诺

解析端按「宽容读取、明确上报」写:

- WakeUp JSON 字段名带回退(`name`/`courseName`、`position`/`room`),JSON 配置 `ignoreUnknownKeys + isLenient`,多余字段不炸(`ScheduleParser.kt:30,344-351,379-383`)。
- sleepy-v1 的第 11 列(课程别名)缺列或空值按空串收,旧版 v1 文件零破坏可读(`SleepyNativeParser.kt:389-390`,`SleepyNativeAliasTest.kt:12`)。
- 类型列遇到未知值按「按周次」处理而非「每周」,避免把单次实验课误标成全年每周(`ScheduleParser.kt:1124-1133`)。
- 解析失败的行与越界钳制全部通过预览对话框的「未识别行」「提示」区上报,给你看,不静默丢。
- 由更新版本 Sleepy 导出的文件(v2+)收到明确报错和升级指引,拒绝静默尽力解析(`ScheduleParser.kt:113-114`)。

历史版本 Sleepy 导出的四种格式文件,在新版本上照常导入;导出→导入往返由 `ExportImportRoundTripTest` 等测试逐格式锁定。

## 撤回

一次导入不管写多少张表、多少门课,整体是单个撤回单元:`applyImportPreview` 全程包在 `UndoManager.beginBatch()` / `endBatch()` 里,任何分支提前返回也会退出批边界。顶栏撤回一次,回到导入前的状态,详见 [Undo](Undo-System)(`ImportSheet.kt:1288-1291,1485-1488`)。

## 相关页面

- [导出](Export)
- [教务直连导入](Jw-Import)
- [撤回](Undo-System)
- [多课表管理](Manage-Screen)

> 源码:`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportSheet.kt` · `app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportReceiverActivity.kt` · `app/src/main/java/com/lingion/sleepy/data/parser/ScheduleParser.kt` · `app/src/main/java/com/lingion/sleepy/data/parser/SleepyNativeFormat.kt` · `app/src/main/AndroidManifest.xml` · `app/src/test/java/com/lingion/sleepy/ManifestExternalOpenFilterTest.kt`

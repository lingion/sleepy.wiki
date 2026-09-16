# 教务解析器架构

> 一句话 TL;DR:教务导入的解析层长什么样——一个 9 字段中间模型、一张 type→parser 注册表、两层错误加一套失败诊断。给想写新解析器或排查"导入 0 门课"的开发者看。

本文基于 v1.0.54(versionCode 58)。

## 数据流

```text
WebView 登录/抓取 (JwWebViewLoginScreen)
    │  页面 outerHTML,或页内 fetch 拿到的 JSON
    ▼
JwImportViewModel.parseHtml  (data/jw/JwImportViewModel.kt:78)
    │
    ├─ type 已知 ──▶ JwParserRegistry.parserFor ──▶ 对应 Jw*Parser
    │                  (app/src/main/java/com/lingion/sleepy/data/jw/JwParserRegistry.kt:110)
    └─ type 为空 ──▶ JwParserRegistry.selectBest 跑全部候选裁决
                       (JwParserRegistry.kt:127)
    │
    ▼  List<JwCourse>
JwImportViewModel.toCourseEntities  (JwImportViewModel.kt:567)
    │
    ▼  List<CourseEntity>
Room 落库
```

进入 `parseHtml` 前,`JwImportActivity` 先定 effectiveType:学校声明的 type 优先,没有就从 URL/HTML 检测(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwImportActivity.kt:270`)。

## JwParser:三个方法的契约

源码:`app/src/main/java/com/lingion/sleepy/data/jw/JwParser.kt:21`

```kotlin
abstract class JwParser(val source: String) {
    abstract fun generateCourseList(): List<JwCourse>
    open fun confidence(): Int = 0
    open fun matchedFeatures(): List<String> = emptyList()
}
```

输入就是一个字符串 `source`。多数 parser 吃 HTML;JSON 系协议(如 EAMS5)吃 WebView 内 fetch 回来的 JSON 文本,`JwEams5Parser` 的 KDoc 直接写明"source 不是 HTML"(`app/src/main/java/com/lingion/sleepy/data/jw/JwEams5Parser.kt:15`)。输出统一为 `List<JwCourse>`,空列表代表"没解析出课"。

两个可选覆写:

| 方法 | 语义 | 分档 |
|---|---|---|
| `confidence()` | 基于源文本静态特征的命中置信度 | 唯一锚点(Table1/kbtable/kbxx/datagrid)80..100;单元格级锚点(font[title=老师])50..79;仅靠解析结果反推 0..49(`JwParser.kt:29`) |
| `matchedFeatures()` | 实际命中的锚点列表,供诊断输出 | 默认空(`JwParser.kt:47`) |

`confidence()` 有两条硬规矩:不许调 `generateCourseList`(避免 N+1),只看静态特征(`JwParser.kt:38`)。优先级裁决发生在 Registry 层,parser 自己不感知协议上下文。

举两个实现的样子。强智:`#kbtable` + 老师/教室/周次三件套命中 = 100,`kbtable`+`kbcontent` = 70,仅 `kbtable` = 30(`app/src/main/java/com/lingion/sleepy/data/jw/JwQzParser.kt:163`)。正方新版:`zftal-ui-` 或 `"kbList"` = 100,`kblist_table` = 80,`kbtable`/`kbgrid` = 70(`app/src/main/java/com/lingion/sleepy/data/jw/JwNewZfParser.kt:742`)。

## Registry:注册、查找、裁决

源码:`app/src/main/java/com/lingion/sleepy/data/jw/JwParserRegistry.kt:9`。协议 type 常量、显示名、大类都定义在 `JwProtocol`(`app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:17`),`ALL_TYPES` 共 31 个协议值(`app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:210`)。

两张表:

- `FACTORIES`:type → parser 工厂,31 项(`JwParserRegistry.kt:65`)。注意 `zf` 与 `zf_1` 共用 `JwOldZfParser`,靠构造参数区分(`JwParserRegistry.kt:81`)。
- `TYPE_PRIORITY`:并列裁决时的优先级,30 项,数字越小越优先,反映"协议特征越独特越不容易误抢"(`JwParserRegistry.kt:28`)。`whut` 在 `FACTORIES` 里但不在 `TYPE_PRIORITY` 里,所以它只能被学校声明的 type 显式派发到,不参加全候选裁决。

查找有两条路:

1. 显式分发 `parserFor(type, html)`:查表即得,表里没有抛 `IllegalArgumentException("协议 $type 暂不支持")`(`JwParserRegistry.kt:110`)。
2. 全候选裁决 `selectBest(html, declaredType)`:type 未知时把 30 个候选全部实例化并各跑一次 `generateCourseList`(含 0 课情形,`JwParserRegistry.kt:124`),然后按四条规则裁决(`JwParserRegistry.kt:159`):
   - declaredType 对应 parser 出了 >0 门课 → 强制用它,用户选校信号压过通用置信度;该 parser 0 门课则回退通用规则,避免选错协议变成永远 0 门的死路;
   - 有 confidence ≥ 80 且 >0 门的候选 → 取 confidence 最高;
   - 其余 → 课程数最多,并列看 confidence,再并列按 TYPE_PRIORITY;
   - 全 0 门 → 返回空列表。

每次尝试都会记一条 `ParserAttempt` 快照(parserName、type、courseCount、confidence、matchedFeatures、exception,`JwParserRegistry.kt:15`),异常信息只留类名加 60 字以内的 message,禁止塞 HTML 全文。`JwImportViewModel` 把这批快照存进 `lastAttempts`,留给诊断用(`JwImportViewModel.kt:71`)。

规模感:`app/src/main/assets/schools.json` 当前 340 所学校、31 种 type(逐 type 分布见[学校库](Schools-Registry)的「协议分布」表),前三名是 zf_new(122 所)、qz(67 所)、chaoxing(43 所)。

## JwCourse:中间模型

源码:`app/src/main/java/com/lingion/sleepy/data/jw/JwCourse.kt:12`。9 个字段:

| 字段 | 类型 | 语义 |
|---|---|---|
| `name` | String | 课程名 |
| `room` | String | 教室,默认空串 |
| `teacher` | String | 教师,默认空串 |
| `day` | Int | 星期 1..7 |
| `startNode` / `endNode` | Int | 起止节次 |
| `startWeek` / `endWeek` | Int | 起止周 |
| `type` | Int | 0=每周 1=单周 2=双周(`JwCourse.kt:21`) |

这个结构是 WakeUp `Course` 数据类的精简复刻,字段名与原版一致,方便 parser 子类直接产出(`JwCourse.kt:6`)。

它和 Room 实体之间隔一次转换:`JwImportViewModel.toCourseEntities`(`JwImportViewModel.kt:567`)。转换里做三件事:节次跨度换算 `step = endNode - startNode + 1`(`JwImportViewModel.kt:569`)、空课程名落成"未命名"(`JwImportViewModel.kt:574`)、day 钳制到 1..7。`groupId` 此处先填空串,入库前按课程名归组、同名课共享一个 UUID(`JwImportViewModel.kt:628`)。颜色也在这层给默认值,parser 不管配色——`JwParser` 的 KDoc 写明去掉了 Context 依赖,颜色生成放 ViewModel 层(`JwParser.kt:14`)。

## 错误的两层

**Parser 层:`JwParseException`**(`JwParserRegistry.kt:197`)。携带 `attempts` 快照列表往上抛。典型例子:强智页面缺 `#kbtable` 时,`JwQzParser` 抛它并带上 `NO_TABLE_CONTAINER_MARKER` 标记,用来区分"协议选错"和"课表页为空"(`JwQzParser.kt:107`)。`JwImportViewModel.parseHtmlStatic` 捕获普通异常后统一包成 `JwParseException` 再抛(`JwImportViewModel.kt:238`)。

**WebView fetch 桥层:`FetchError`**(`app/src/main/java/com/lingion/sleepy/data/jw/JwFetchError.kt:14`)。页内注入的 fetch JS 把错误分成四类,sealed class 加 when 穷尽,漏分支编译期报错(`JwFetchError.kt:11`):

| FetchErrorKind | 场景 | 用户文案 |
|---|---|---|
| `SessionExpired` | 拿到登录页 HTML / 302 CAS / JSON.parse 抛异常 | 重新登录 |
| `ParseFailed` | 有数据但 parser 出 0 门,响应又非登录页 | 可能未到课表页 |
| `Network` | fetch reject / HTTP 4xx 5xx | 网络异常 |
| `Empty` | 响应明确声明本学期无课 | 切换学期 |

`userMessage` 直接映射 `R.string.jw_fetch_*` 四个字符串资源(`JwFetchError.kt:31`)。跨 WebView 边界靠 `JwFetchError.toJson`/`fromJson` 序列化(`JwFetchError.kt:45`,`:60`)。

## 诊断:JwParseDiagnostics 抓什么

parser 出 0 门课时,用户看到的那句中文提示来自 `JwParseDiagnostics.classify`(`app/src/main/java/com/lingion/sleepy/data/jw/JwParseDiagnostics.kt:83`)。它对原始 HTML 做页面级嗅探,产出 7 类结论(`JwParseDiagnostics.kt:22`):

| Category | 判定依据 |
|---|---|
| `SESSION_EXPIRED` | 7 组登录指纹:logout 跳转、csrfToken、"请输入密码"类文案、验证码、CAS、`__VIEWSTATE` 等(`JwParseDiagnostics.kt:90`) |
| `EMPTY_SEMESTER` | 页面文本含"暂无课表"/"本学期无课"/"未排课"等 9 条可信空声明(`JwParseDiagnostics.kt:126`) |
| `NO_TABLE_CONTAINER` | 10 个课表容器锚点(Table1/kbtable/kbList/dateList/datagrid…)全缺失(`JwParseDiagnostics.kt:145`) |
| `HEADER_NO_NODE` | 有容器但找不到"第 X 节"逐节行头,纯 JSON 协议豁免(`JwParseDiagnostics.kt:173`) |
| `IMAGE_OR_EMPTY_CELLS` | 表格内 `<img>` ≥ 2 或长 alt 图片,图片课表识别不了(`JwParseDiagnostics.kt:188`) |
| `WRONG_PROTOCOL` | 学校声明的 type 期望的容器族与页面实际容器对不上(`JwParseDiagnostics.kt:203`) |
| `UNKNOWN_EMPTY` | 以上都不中,带上前 5 个诊断特征原样反馈(`JwParseDiagnostics.kt:229`) |

一个细节:老正方 `.aspx` 的会话失效惯用 HTTP 200 加一段 `window.parent.location.href='logout.aspx'` 脚本,跳转前的 HTML 仍带完整 `Table1` 骨架,常规打分永远漏报。所以 `LOGOUT_REDIRECT` 做成单条即判的硬指纹,整段 script 体只含这一句赋值才命中,菜单退出按钮的 onclick 不会误伤(`JwParseDiagnostics.kt:75`)。

隐私是硬约束:绝不把学号、姓名、Cookie、token、完整 HTML 写进 userMessage 或日志,只输出用户能看懂、开发者能定位的指纹片段(`JwParseDiagnostics.kt:16`)。

调用点在 `JwImportActivity`:解析 0 门课时先 `classify` 拿精确分类,再经 `DiagMapper` 映射文案(`JwImportActivity.kt:285`,`:402`)。

## parity 是什么

parity 指单/双周。`JwParity.adjustedRange(startWeek, endWeek, parity)` 做端点修正:单周起点须奇数、双周起点须偶数,不对就抬一位;修正后起点超过终点(如 `"6-6(单)"` 修正成 7,6 倒挂),把终点一并抬到起点,让课落回首个合法周(`app/src/main/java/com/lingion/sleepy/data/jw/JwParity.kt:21`)。

它存在的原因是各校周次串形态太杂:同一个"1-16 单周"可能写成 `1-16周(单)`、`1-16单`、位图 `101010…`。Zju、Ustc、Seu、Neu 四个 parser 加上 Eams5 的 print-data 路径都用这一个实现(`app/src/main/java/com/lingion/sleepy/data/jw/JwZjuParser.kt:52`,`app/src/main/java/com/lingion/sleepy/data/jw/JwUstcParser.kt:52`,`app/src/main/java/com/lingion/sleepy/data/jw/JwSeuParser.kt:132`,`app/src/main/java/com/lingion/sleepy/data/jw/JwNeuParser.kt:71`,`JwEams5Parser.kt:372`);Scu 的单双周修正走自己的 `extractParity` 实现,不经 JwParity。JSON 库也分两派:`JwNewZfParser` 用 org.json(`JwNewZfParser.kt:3`),`JwEams5Parser` 用 kotlinx.serialization(`JwEams5Parser.kt:3`)。

## 三个代表解析器

### JwQzParser(强智系,HTML 网格)

源码:`app/src/main/java/com/lingion/sleepy/data/jw/JwQzParser.kt:19`。jsoup 解析 `#kbtable` 节点,遍历 tr/td,从 `font` 的 `title` 属性取字段:`title="老师"`(或"教师",JSNU/UPC/CSUFT 等校用后者,`JwQzParser.kt:40`)、`title="教室"`、`title="周次(节次)"`。同格多门课用 `-----` 分隔,逐段拆(`JwQzParser.kt:141`)。

节次有个隐含假设:一行 = 两大节中的固定两小节,`node = nodeCount * 2 - 1`、`endNode = node + 1`(`JwQzParser.kt:34`)。子类通过覆写 `tableName` 适配变体,如 crazy 版用 `kbcontent1`(`app/src/main/java/com/lingion/sleepy/data/jw/JwQzCrazyParser.kt:12`)。

### JwNewZfParser(正方新版,JSON 优先)

源码:`app/src/main/java/com/lingion/sleepy/data/jw/JwNewZfParser.kt:28`。策略是三级:

1. 从 HTML 里抠内嵌 JSON。标记按证据强度排:`"kbList"` > `"xskbcx_json"` > `"kbxx"`(`JwNewZfParser.kt:51`)。键匹配很严:命中后要求紧跟冒号和 `{`/`[` 才认,专防 URL 子串(如 `/kbcx/xskbcx_cxXsgrkb.html`)造成假 JSON(`JwNewZfParser.kt:86`)。移动端响应常裹在 `{Msg,code,data:[{kbList:[…]}]}` 里,递归下钻最多 4 层找数组(`JwNewZfParser.kt:229`)。字段里带 `teaxms`/`jxcdmcs`/`jcdm2`/`zcs` 任一即整条跳过——那是青果(cf)的数据,防串味(`JwNewZfParser.kt:175`)。
2. JSON 抠不出,转 HTML 表格,容器按五档优先级试:`#table1`+`td.festival` → `#kbgrid_table_0` → `#kblist_table` → `kbtable`/`kbgrid` 系列 → 借 `JwQzParser` 的逻辑(`JwNewZfParser.kt:427`,`:733`)。
3. 周次串 `parseWeekStr` 兼容范围串、位图(`11111111111100000` 每位一周)、逗号列表、显式单双后缀(`JwNewZfParser.kt:344`)。

### JwEams5Parser(金智 EAMS5,纯 JSON)

源码:`app/src/main/java/com/lingion/sleepy/data/jw/JwEams5Parser.kt:81`。没有 HTML。WebView 登录后注入 fetch JS 分三段拿数据:先 GET course-table 页取 studentId,再 GET lessons 拿 lessonIds,最后 POST schedule-table/datum 拿完整课表(`JwEams5Parser.kt:19`)。合工大(HFUT)形态与安徽大学(AHU)形态不同:HFUT 是 `result.lessonList[] + result.scheduleList[]` 双层,课程名要靠 lessonId 查表(`JwEams5Parser.kt:107`);AHU 优先走 `studentTableVms[0].activities[]`,`weekday`/`startUnit`/`endUnit` 直接给定(`JwEams5Parser.kt:93`)。

HFUT 的接口只给绝对时间(HHmm)不给节次号,parser 按典型上午 5 节布局表推断 startNode/endNode,推不出再用 periods 字段补救(`JwEams5Parser.kt:66`,`:396`)。

### 抓取方式怎么选

实际的 fetch/outerHTML 分派硬编码在 `JwWebViewLoginScreen` 的抓取入口 if 链里(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwWebViewLoginScreen.kt:244-336`),语义与纯函数 `JwFetchProtocol.pick` 描述的一致:学校 type 显式声明 > URL 路径指纹(含 WebVPN 的 `/http/<hex>/` 重写形态);返回 null 就走 outerHTML(`app/src/main/java/com/lingion/sleepy/data/jw/JwFetchProtocol.kt:13`)。fetch 目前 4 种:WISEDU、ZF_NEW、QZ、QZ_IEAS(`JwFetchProtocol.kt:9`)。强智默认不强推 fetch,只有 `enableFetch=true` 的学校才走(`JwFetchProtocol.kt:25`)。注意 `JwFetchProtocol.pick` 本身目前没有被 main 源码接线,仅测试消费——改抓取分派要看 LoginScreen 那条 if 链,别只改这里。

## 新增解析器的最小实现面

以现有代码为准,最少动 4 处:

1. `JwProtocol` 加 `TYPE_XX` 常量,并在 `displayName`、`category` 两个 when 里补分支(`JwProtocol.kt:222`,`:256`),漏了会落进 else 分支显示原始字符串。
2. 写 `JwXxParser : JwParser`,实现 `generateCourseList()`。建议顺手覆写 `confidence()` 和 `matchedFeatures()`:不覆写的 parser 置信度恒 0,在 selectBest 的"confidence ≥ 80"规则里永远排不上,只能靠课程数决胜。
3. `JwParserRegistry.FACTORIES` 加工厂入口(`JwParserRegistry.kt:65`)。想让它在 type 未知时被自动尝试,再往 `TYPE_PRIORITY` 加一行——数字按特征独特度排,越独特越小(`JwParserRegistry.kt:28`)。
4. `app/src/main/assets/schools.json` 加学校条目(字段说明见 [学校库](Schools-Registry))。

协议要走 WebView 页内 fetch 的,另加三件:`JwFetchProtocol.pick` 补分支(`JwFetchProtocol.kt:14`)、登录屏里写 fetch JS(参照 `EAMS5_FETCH_JS`,`app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwWebViewLoginScreen.kt:1192`)、错误回传走 `FetchError` 四类桥协议。

不管哪条路,fixture 测试跟着 parser 走,样例 HTML/JSON 存 `app/src/test/` 对应目录。选校、登录、抓帧的完整流程见 [教务系统导入总览](Jw-Import) 与 [WebView 登录与抓取](Jw-WebView)。

## 相关页面

- [教务系统导入总览](Jw-Import)
- [WebView 登录与抓取](Jw-WebView)
- [适配新学校](Adapt-New-School)
- [课程数据模型](Course-Model)

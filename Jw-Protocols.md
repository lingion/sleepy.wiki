# Jw Protocols

> 本文基于 v1.0.54。
> 一句话 TL;DR:Sleepy 支持的全部教务协议——31 种 type、30 个 parser 类(zf/zf_1 共用 JwOldZfParser)、每种怎么识别、怎么抓数据、怎么接新的。

## 全貌

教务协议的单一事实源是 `JwProtocol.kt` 里的 TYPE 常量(`app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:19`)。v1.0.54 共定义 34 个常量,其中 `help`/`login`/`maintain` 是 UI 标记(login 显示「特殊登录(v1 暂不支持)」),不对应 parser。剩下 31 种全部可路由,`JwProtocol.ALL_TYPES` 按识别优先级列出(`JwProtocol.kt:210`),`JwParserRegistryTest` 把 31 这个数字钉死在测试里(`app/src/test/java/com/lingion/sleepy/data/jw/JwParserRegistryTest.kt:33`)。

31 种中 29 种出现在学校目录 `app/src/main/assets/schools.json` 的 337 个条目里。`qz_crazy` 和 `hniu` 有 parser、暂无目录条目。每种协议最终产出同一种中间结构 `JwCourse`(九字段:name/day/startNode/endNode/startWeek/endWeek/type/teacher/room,`JwCourse.kt:12`),周次 type 统一语义:0=每周、1=单周、2=双周。

## 协议矩阵

type 到 parser 的映射只看 `JwParserRegistry` 的 FACTORIES 表(`app/src/main/java/com/lingion/sleepy/data/jw/JwParserRegistry.kt:65`)。学校数从 schools.json 统计(v1.0.54)。

| type | parser 类 | 识别特征 | 学校数 |
|---|---|---|---|
| `zf` | JwOldZfParser(type=0) | HTML 表格 `#Table1`,`default2.aspx`/`xskbcx.aspx` 时代老正方 | 13 |
| `zf_1` | JwOldZfParser(type=1) | 同 zf,单元格无 `<a>` 链接、空格分隔、周次带花括号 | 1 |
| `zf_new` | JwNewZfParser | jwglxt 新版,内嵌 kbList JSON 或三种 HTML 表格变体 | 79 |
| `urp` | JwUrpParser | `displayTag` HTML 表格 + `day_node` 网格变体 | 4 |
| `urp_new` | JwNewUrpParser | JS 渲染页面,API JSON,`classWeek` 20 位位图 | 5 |
| `qz` | JwQzParser | `#kbtable` HTML 网格,`title="老师"/"教室"/"周次(节次)"` 属性 | 36 |
| `qz_crazy` | JwQzCrazyParser | 同 qz,单元格 class 为 `kbcontent1` | 0 |
| `qz_br` | JwQzBrParser | 同 qz,课名按第一个 `<br>` 截断(不走 `<font>`) | 3 |
| `qz_with_node` | JwQzWithNodeParser | 同 qz,周次文本自带节次段(三种形态) | 3 |
| `qz_old` | JwOldQzParser | 老强智,单元格无 title 属性,靠时间串含 `[周节]` 定位 | 1 |
| `qz_ieas` | JwQzIeasParser | `/ieas2.1/kbcx/queryGrkb` 返回 HTML 表格,iEAS 网络版 | 1 |
| `qz_app` | JwQzAppParser | 移动 SPA 的 JSON API,`token` 请求头,一次回一周 | 1 |
| `cf` | JwChengFangParser | 页面内嵌 `var kbxx = [{kcmc,teaxms,jcdm2,zcs},…]` | 4 |
| `pku` | JwPekingParser | `table.datagrid` 11 列行式表格 | 1 |
| `bnuz` | JwBnuzParser | `#table1` 网格,`<span>` 后按 `<br>` 分段 | 1 |
| `hnust` | JwHnustParser | `#kbtable` 内隐藏 div,div id 前段=大节序号 | 3 |
| `hniu` | JwHniuparser | 老正方 Table1 变体,委托 JwOldZfParser | 0 |
| `wisedu` | JwWiseduParser | jwapp 微应用 `xskcb.do` JSON,`SKZC` 位图周次 | 8 |
| `whut` | JwWhutParser | 继承 JwWiseduParser,节次 DM 到物理节次有映射 | 1 |
| `classic_eams` | JwClassicEamsParser | 页面内嵌 `new TaskActivity(...)` JS 块,DOM 表格是空壳 | 7 |
| `eams5` | JwEams5Parser | WebView fetch 三段拿 JSON,supwisdom 新版 | 3 |
| `cqu` | JwCquParser | 自建门户 REST + Bearer token,`classTimetableVOList` | 1 |
| `seu` | JwSeuParser | JSON 数组,字段集 `{KCM,SKJS,JASMC,SKXQ,KSJC,JSJC,ZCMC}` | 1 |
| `zju` | JwZjuParser | `kbList` 数组,`kcb` 字段是 `\n` 分隔的拼接串 | 1 |
| `ustc` | JwUstcParser | `x.studentTableVm.activities[]`,`weeksStr` 完整周次串 | 1 |
| `scu` | JwScuParser | `x.dateList[0].selectCourseList[].timeAndPlaceList[]` | 1 |
| `neu` | JwNeuParser | 强智新版 mobile JSON,`x.datas.arrangedList[]` | 1 |
| `bjtu` | JwBjtuParser | AA 平台双端点 HTML,`table.table` 行首格带 `[HH:MM-HH:MM]` | 1 |
| `ucas` | JwUcasParser | 三路径:详情页 HTML / 位图 JSON / 网格 HTML | 1 |
| `chaoxing` | JwChaoxingParser | 超星 REST,单节粒度行,同课连续节合并 | 1 |
| `boya_pp` | JwBoyaPpParser | `/pp/` 研究生平台,逐周 `byStudent` 排课行 | 1 |

## 三种抓取通道

HTML 协议(qz/zf/urp/cf/pku/bnuz/hnust/qz_ieas/classic_eams/bjtu)走 WebView 抓页面 outerHTML,交给对应 parser 用 Jsoup 解析。JSON 协议(wisedu/whut/neu/cqu/eams5/zju/ustc/scu/seu/chaoxing/boya_pp/qz_app/ucas JSON 路径)在登录后的 WebView 会话内注入 fetch JS,拿接口响应回传 Kotlin 解析——JS 只做 fetch 和透传,字段解码全部落在 Kotlin parser 侧(`JwQzAppParser.kt:28`)。seu 还支持用户直接粘 JSON。

fetch 与 outerHTML 的切换语义由纯函数 `JwFetchProtocol.pick` 描述(学校 type 显式声明优先,type 没命中时看 URL 路径指纹含 WebVPN 重写形态,返回 null 走 outerHTML,`app/src/main/java/com/lingion/sleepy/data/jw/JwFetchProtocol.kt:11`);实际分派是 `JwWebViewLoginScreen.kt:244-336` 的 if 链,`pick` 目前未被 main 源码接线(详见 [WebView 登录与抓取](Jw-WebView))。

## 主流通用协议族

### 正方(zf / zf_1 / zf_new)

老版正方是 aspx 时代的 `#Table1` HTML 表格:节次行头「第N节」(数字或中文数字,合并行头如「第N-M节」按首段解析),课程格内 `课程名<br>属性词<br>{第N-M周}[|单周|双周]<br>老师<br>教室`,同格多门课用连续 `<br>` 分隔(`JwOldZfParser.kt:1`)。zf_1 变体无 `<a>` 链接、空格分隔、周次带花括号,同一个 parser 换 type 参数。

zf_new 是 jwglxt 版(SpringMVC/Vue)。数据两种落位:嵌在 `<script>` 里的 kbList JSON(marker 收紧为 `kbList` > `xskbcx_json` > `kbxx`),或渲染好的 HTML 表格(三种容器变体)。节次串 `jc` 支持 `1-2` 范围、`0102` 补零、`3-4,6-7` 多段;周次 `zcd` 剥 `{}` 和「第」,枚举 `(单)(单周)(双)(双周)` 显式标记。元素含 `teaxms`/`jxcdmcs` 等青果字段即跳过,防止误吞(`JwNewZfParser.kt:1`)。79 所,数量第一。

### 强智(qz 六变体 + qz_app + qz_ieas)

强智基础版解析 `#kbtable` 网格:遍历 tr/td,用 `title="老师"`/`title="教室"`/`title="周次(节次)"` 三个属性提数据,同格多课用 `-----` 分隔(`JwQzParser.kt:1`)。变体差异极小:qz_crazy 只改单元格 class 为 `kbcontent1`,qz_br 只改课名截断符为 `<br>`,qz_with_node 增加周次文本里的节次段解析(三种形态按空格/方括号拆),qz_old 是无 title 属性的老 IE 版,时间串靠 `[` + `]` + `周` + `节` 四要素定位、恒 type=0。

qz_ieas 独立成 type:`/ieas2.1/kbcx/queryGrkb` 返回 HTML 表格(非 JSON),优先读行的 data-* 字段,缺失时回退五列文本(课名/教师/教室/周次/时间),`JwQzIeasParser.kt:1`。

qz_app 见下面特化链。

### URP(urp / urp_new)

老 URP 两条路:`displayTag` 或 `table table-striped table-bordered` 的行式 HTML 表格,表头为课程名/教师/星期/节次/周次/教学楼/教室/节数;以及 `td[id='day_node']` + `div.class_div` 的网格变体,先试网格、空则回落表格(`JwUrpParser.kt:1`)。

urp_new 的课表页由 JS 渲染,数据从后端 API 拿 JSON 注入:`dateList[].selectCourseList[].timeAndPlaceList[]`,`classWeek` 是 20 位 0/1 串,第 i 位=第 i 周上课(`JwNewUrpParser.kt:1`)。

### 金智系(wisedu / whut / classic_eams / eams5)

wisedu 直连 jwapp 微应用:`POST /jwapp/sys/wdkb/modules/xskcb/xskcb.do`(body 只带学年学期代码),响应 `datas.xskcb.rows[]`。字段 KCM/SKJS/JASMC/SKXQ/KSJC/JSJC/SKZC,其中 SKZC 是周次位图,第 i 位(0 起)='1' 表示第 i+1 周上课。多时段课按行展开,不连续周次拆成连续段,整体等差 step=2 的周次压缩成单/双周 type(`JwWiseduParser.kt:1`)。

whut 继承 JwWiseduParser,改两处:取数微应用优先 `cxxszhxqkb.do`;节次 DM 与物理节次错位(DM 序列 6/7/13 缺位,DM 8→物理 6、9→7、14→11),`SECTION_DM_TO_NODE` 映射表修正,表外 DM 原值直通(`JwWhutParser.kt:26`)。

classic_eams 是经典金智/树维 EAMS(`courseTableForStd!courseTable.action`)。课表数据在页面内嵌 JS 块里:`new TaskActivity(教师ID, 教师名, 课号, 课名, roomId, 教室, 周次位图, …)` 加 `index = D*unitCount+P` 定位;HTML 表格 `#manualArrangeCourseTable` 是空壳,JS 端渲染,DOM 里没数据。周次位图下标 0 是占位符、下标 i=1 即第 i 周;unitCount 各校不一(12/13/11),从页面抠,禁写死(`JwClassicEamsParser.kt:1`)。参数切分用带引号/括号深度的状态机,课名含逗号也不碎。

eams5 是 supwisdom 新版。WebView 登录后 fetch 三段:course-table 页拿 studentId(HTML 内嵌 studentId 有六种写法,`Eams5PathPrefix.kt:14` 还负责推断 `/eams5-student` 与 `/student` 两种部署前缀),lessons 接口拿 lessonIds,最后 POST schedule-table/datum 拿全量 JSON;安大/矿大北京形态走 print-data 端点,activities 自带 `weekIndexes`/`startUnit`/`endUnit`(`JwEams5Parser.kt:1`)。

## 特化协议(单校特例链)

### UCAS

国科大选课系统,一个 parser 吃三条数据路径(`JwUcasParser.kt:1`):

1. HTML 详情路径(权威):`/course/personSchedule` 网格页每课链到 `/course/coursetime/<courseId>` 详情页。详情页按「上课时间/上课地点/上课周次」三行一组,周次是顿号枚举。详情站 xkcts.ucas.ac.cn:8443 跨源且免登录,WebView fetch 会被 CORS 拦,所以走原生 HTTP 直抓:`UcasDetailFetch.enrich` 把网格 HTML 逐课补详情、拼组合源,单页失败跳过、全失败返回原 HTML(`UcasDetailFetch.kt:19`),parser 再回退 1-16 周占位。
2. JSON 路径:`selectedCourse.json` + 每课 `{courseId}.json` 的 `courseTimeList[]`,`courseWeek` 是整数位图(低位=第 1 周),`courseTime` 高位 12 bit 是节次位图、低位段查表得星期。
3. HTML 网格路径(回退):服务端渲染页直接读 `a[href*=/course/coursetime/]`。

识别双指纹:JSON 形态 `courseTimeList` + `selectedCourse` 同现给 95,HTML 形态「个人课表」标题 + `/course/coursetime/` 链接给 90(`JwUcasParser.kt:247`)。

SEP SSO(sep.ucas.ac.cn)有单独的请求拦截器:该域鉴权 filter 对带 `X-Requested-With` 头的请求回 401 JSON,而 Android WebView 对每个请求强制加这个头。`SepXrwRequestInterceptor` 拦截该域 GET,用 HttpURLConnection 重发且不带此头,302 逐跳跟随、每跳同步 Set-Cookie,出域跳转交回 WebView 原生跟随(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/SepXrwRequestInterceptor.kt:35`)。

### NEU

东北大学强智新版 mobile JSON:`/jwapp/sys/homeapp/api/home/student/getMyScheduleDetail.do`,路径 `x.datas.arrangedList[]`。`weeksAndTeachers` 是「周数串/老师[主讲]」混合串,按 `/` 拆末段剥标记;`titleDetail[0]` 是汇总,`titleDetail[1..]` 是「周数串 教室」;实验课(`[实]` 前缀)教师从 titleDetail 取、地点取 placeName。周次串自带单/双标记(「1-16双周」「3-15周(单)」),parser 保留 type=1/2 并做端点修正(`JwNeuParser.kt:1`)。

### CQU

重庆大学自建统一门户 my.cqu.edu.cn,REST + Bearer token。WebView 登录统一身份认证后从 localStorage 取 `cqu_edu_ACCESS_TOKEN`,fetch 四个接口:session/info-detail 拿当前学期、session/info/{termId} 拿学期起始日、time-pattern 拿节次时间、POST my-table-detail 拿课表(`JwProtocol.kt:39`)。课表行字段 courseName/weekDay/periodFormat/teachingWeek,`teachingWeek` 位图与金智 SKZC 同一套压缩规则;军训类 `wholeWeekOccupy=true` 照常按 periodFormat 出节次段(`JwCquParser.kt:1`)。2026-06 起登录需动态验证码双因素,人工在 WebView 里登录不受影响。

### BJTU

北交大教学支撑平台(aa.bjtu.edu.cn),自研 Django 系,CAS 验证码登录走 WebView。课表是 WebView 会话内同源 fetch 两个端点:stuschedule(本学期)与 courseselecttask/schedule(选课任务全学期),两段 HTML 用 `<!--sleepy-bjtu-doc:-->` 标记拼成一个 source,段间独立解析取课程数多者,单端点失败不拖垮另一个(`JwBjtuParser.kt:34`)。页面是 `table.table`,行首格 `第N节 [HH:MM-HH:MM]`(节次时间从行首抽,权威),周次文法 `第A-B周`/`第2,4,6周`/`第X周` 加单/双奇偶后缀,后缀信息不剥(`JwProtocol.kt:86`)。

### qz_app(强智移动端)

强智移动教务 SPA(`/dist/#/login` 单页应用)。登录态是 sessionStorage 里的 JWT,请求带 `token` 头。课表 POST `{ApiUrl}/student/curriculum?week=N`,端点一次只回一周:data 恒单元素,courses 只列该周出现的课(classWeek 仍是全学期位图)。抓取侧先 GET `/dist/serverconfig.json`(免鉴权)发现 ApiUrl 前缀(各校部署不同,禁硬编码),再取 teachingWeek 周数列表、并行逐周拉取合并成 `{"weeks":[…]}` 组合源;parser 遍历全部周元素,完全相同的行只展开一次——只抓当前周会让仅在后几周出现的课整门丢失(`JwQzAppParser.kt:1`)。`classTime` 是紧凑编码:首位=星期、后四位=起止节各两位补零,`"10304"` = 周一 3-4 节;`classWeek` 是 `1-4,6-19` 区间串,带洞拆连续段、等差 2 压缩单双周。

### 其余单校 JSON 族

zju(浙大)、ustc(中科大)、scu(川大)、seu(东南)、chaoxing(吉林工商学院等超星部署)、boya_pp(燕山大学研究生等博雅 SaaS)各自独立 type,共同点是 WebView fetch/粘 JSON 拿数据、Kotlin 解码。周次表达各家不同:zju 用 `dsz` 字段(0=单/1=双/2=全)+ `kcb` 拼接串;ustc 的 `weeksStr` 一次性给完整串;chaoxing 和 boya_pp 按单节粒度返回行,同课同槽连续节合并成一条,boya_pp 还必须按 weekEnd 逐周抓(不带 whichWeek 只回不完整子集,`JwBoyaPpParser.kt:1`)。

## 单双周与 JwParity

四个 JSON parser(seu/zju/ustc/neu)加 eams5 的 print-data 路径共用 `JwParity.adjustedRange` 做周次端点修正:单周起点须奇数、双周起点须偶数;修正后超出 endWeek 时把 end 一并抬到 start,避免 `6-6(单)` 产出 (7,6) 倒挂区间把课挤到错误周(`app/src/main/java/com/lingion/sleepy/data/jw/JwParity.kt:10`;scu 的单双周修正走自己的 `extractParity`)。`JwParityTest` 锁住端点相等、离散周逐段两类场景。

## 新协议怎么接

> 解析器基类契约、confidence 分档的原理与 fixture 测试细节见[教务解析器架构](Jw-Parsers)的「新增解析器的最小实现面」,这里只列接线清单。

**Parser。** 继承 `JwParser(source)`,实现三个方法(`app/src/main/java/com/lingion/sleepy/data/jw/JwParser.kt:21`):

```kotlin
abstract fun generateCourseList(): List<JwCourse>   // 解析主入口
open fun confidence(): Int = 0                      // 0..100 静态锚点置信度,不调 generateCourseList
open fun matchedFeatures(): List<String> = emptyList() // 命中的 HTML/JSON 锚点,诊断用
```

confidence 分档:命中协议族唯一锚点(Table1/kbtable/kbxx/datagrid 等)给 80..100,单元格级常见锚点给 50..79,仅靠解析结果反推给 0..49。

**注册。** 四处:JwProtocol.kt 加 TYPE 常量、displayName、category;把常量加进 `ALL_TYPES` 列表;JwParserRegistry 的 FACTORIES 加 type 到构造器的映射;TYPE_PRIORITY 加优先级数字——特征越窄越独特,数字越小(`JwParserRegistry.kt:28`)。

**路由。** schools.json 条目的 `type` 字段决定导入时用哪个 parser。条目就四个必填字段(`app/src/main/assets/schools.json`):

```json
{
  "sortKey": "A",
  "name": "安徽大学",
  "url": "https://jw.ahu.edu.cn/student/for-std/course-table",
  "type": "eams5"
}
```

用户粘 URL 且目录没有该校时,判型链接手:`detectProtocolFromUrl` 按 URL 锚点判型(`JwImportViewModel.kt:309`),URL 层不中再走 `detectProtocolFromHtml` 的页面级锚点,都不中返回 null 走全量裁决。常用 URL 锚点(小写匹配,CAS/authserver 登录页一律不设指纹):

| URL 锚点 | 判为 |
|---|---|
| `/jwapp/` | wisedu |
| `jxglstu` / `/for-std/` / `/eams5-student` | eams5 |
| `jwglxt` / `/xtgl` / `/kbcx/` / `xskbcx_cx` | zf_new |
| `default2.aspx` / `xskbcx.aspx` | zf |
| `/jsxsd/` / `logon.do` / `verifycode.servlet` | qz |
| `/ieas2.1` / `jwxt.buaa.edu.cn` | qz_ieas |
| `xkaction.do` / `actiontype=6` | urp |
| `thissemestercurriculum` / `ajaxstudentschedule` | urp_new |
| `/xsgrkbcx` / `/new/xskb` | cf |
| `/xsd/pkgl/` / `querykbforgrdb` | chaoxing |
| `xkgo.ucas.ac.cn` + `/course/personschedule` | ucas |
| `my.cqu.edu.cn` | cqu |
| `kdjw.hnust` / `xxjw.hnust` / `jwgl.nepu` | hnust |
| `elective.pku` / `iaaa.pku` | pku |
| `es.bnuz` | bnuz |

WebVPN 重写路径(`/webvpn/<host>/`、`/http/<hex>/`、hex-host.webvpn.)下 host 段不可见,只保留路径级锚点判断。新协议要往这条链加自己的锚点。

**裁决。** type 未声明时 `JwParserRegistry.selectBest` 跑全部 30 个候选(TYPE_PRIORITY 表 30 项;whut 在 FACTORIES 有工厂但不在优先级表,只能被显式 type 派发):用户已选校(declaredType)且解析出课则强制用之;否则取 confidence ≥ 80 且有课的最高者;再否则课程数最大、并列按优先级。每个候选的 ParserAttempt 快照(课程数/置信度/命中锚点/异常)留给诊断页(`JwParserRegistry.kt:127`)。

**fetch 协议。** 需要 WebView 内拿 JSON 的,在 JwWebViewLoginScreen 写一段 FETCH_JS:只做 fetch 和透传,经 `__sleepyBridge.onWiseduResult({ok,data,periods})` 桥回 Kotlin,字段解码一律放 Kotlin parser 侧。改 WebView 内 JS 正则的,同一条规则会同时存在于 JS 和 Kotlin 两侧,必须过对应的 `*WebViewContractTest`(如 `JwNeuWebViewContractTest`),保证两边写的是同一条规则(CONTRIBUTING.md:39)。

**fixture 测试。** 两层:

- `src/test/resources/jw_fixtures/` 下手写脱敏样本 + 同名 `*.expected.json`(courses 数组九字段,顺序敏感)。`JwParserFixtureTest` 逐一核对,任何字段不符修 parser、禁改 expected 迎合现状(`app/src/test/java/com/lingion/sleepy/data/jw/JwParserFixtureTest.kt:11`)。
- `src/test/resources/jw/fixtures/` 放真实采集包脱敏样本(ucas/qz_app/neu/bjtu 等 17 个协议目录),各 parser 自己的 `Jw*ParserTest` 消费,用真实数据锁行为,如 JwWiseduParserTest 用哈工程真实课表断言 34 行展开 46 条 JwCourse、单周压缩到 11-17(type=1)(`JwWiseduParserTest.kt:10`)。

## 适配新学校检查单

同族变体(比如又一个强智部署)只改 schools.json:加条目、标对 type,再带一份该校真实页面/接口的 fixture。不同构才立新 type,按上一节五步走。

提交前(CONTRIBUTING.md:43 起):

1. 解析规则要能对上真实页面,用适配采集器抓的 `sleepy-adapt.zip` 包做依据,说明页面上哪个元素对应哪条规则。
2. 参考了他人教务/课表开源项目的,PR 里列出参考仓库(应用内「关于 → 开源许可」页会致谢)。
3. 每所学校带 fixture 测试;解析规则改动先写失败的测试再修(红→绿)。
4. 跑 `./gradlew test`,确认新增行为有测试锁定、原有测试全绿。

## 相关页面

- [教务导入](Jw-Import) — 选校、WebView 登录、导入确认的完整用户流程
- [导入](Import-Formats) — 7 种导入格式与自动识别规则
- [课程模型](Course-Model) — JwCourse 落库后的字段语义
- [快速上手](Quick-Start) — 导入第一张课表

> 源码:`app/src/main/java/com/lingion/sleepy/data/jw/` 下 `JwProtocol.kt` · `JwParserRegistry.kt` · `JwParser.kt` · `JwCourse.kt` · `JwParity.kt` · `JwFetchProtocol.kt` · `Eams5PathPrefix.kt` · `UcasDetailFetch.kt` · 各 `Jw*Parser.kt`;`app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwWebViewLoginScreen.kt` · `SepXrwRequestInterceptor.kt`;`app/src/main/assets/schools.json`;测试 `app/src/test/java/com/lingion/sleepy/data/jw/` 与 `app/src/test/resources/jw_fixtures/` · `app/src/test/resources/jw/fixtures/`

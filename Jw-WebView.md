# WebView 登录与抓取

> 本文基于 v1.0.54。教务导入的内嵌 WebView 如何工作:用户在真实教务页面登录,Sleepy 只监听、拦截、注入 JS 抓课表。给想理解或贡献这段代码的开发者,也给关心「账号密码去了哪」的用户。

## 登录发生在哪

流程一句话:选学校 → WebView 打开学校教务 URL → 用户自己输账号密码和验证码 → 导航到课表页 → 点「导入此页」→ 抓数据 → 预览确认入库(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwWebViewLoginScreen.kt:85`)。

登录表单由教务网站自己渲染。App 侧不读输入框、不保存账号密码,整个登录只发生在 WebView 与学校服务器之间。底部提示栏写明动线:「完成登录后」「导航到「个人课表」页，再点右侧按钮」,按钮文案「导入此页」(`app/src/main/res/values/strings.xml:512-514`)。

顶部栏三个动作:返回、桌面/手机 UA 切换、刷新。物理返回键优先让 WebView 后退,退无可退才退出页面(`JwWebViewLoginScreen.kt:174-178`)。

## WebView 配置

创建期要点(`JwWebViewLoginScreen.kt:418-465`):

- `javaScriptEnabled` + `domStorageEnabled`:多数教务是 SPA,不开跑不起来(427-430)
- `MIXED_CONTENT_ALWAYS_ALLOW`:部分教务混挂 http 资源(433)
- `addJavascriptInterface(WiseduBridge, "__sleepyBridge")`:抓取结果的回传通道(426)
- 页面 console 转发进 Logcat,现场排查靠它(451-454)

### 桌面 UA 开关

部分门户(国科大 SEP 等)在手机 UA 下不显示「个人课表」入口。顶栏电脑图标一键切到 Chrome 121 / Windows 10 桌面 UA——字符串里没有 Android 与 iPhone 词汇,门户因此下发桌面布局(`JwWebViewLoginScreen.kt:71-74,199-218`)。

UA 只在 WebView 创建期可靠生效,切换的实现是销毁重建:`key(recreateKey)` 让 Compose 丢弃旧实例再建新的(415,438-443)。CookieManager 是全局单例,重建不丢登录态(413)。当前已是桌面 UA 时图标变成手机,点了换回。

### 自签证书豁免

部分高校教务用私有 CA。SSL 错误的放行范围收得很窄:`SslBypassRegistry` 只对「与学校 URL 同注册域」的 host 放行,其余一律 cancel(中间人防护)(`JwWebViewLoginScreen.kt:1546-1569`;`JwWebViewClientBuilder.kt:105-115`)。注册域用启发式取末两段;edu.cn 这类多段公共后缀取末三段(`JwWebViewLoginScreen.kt:1547-1562`)。

## 请求拦截器

`shouldInterceptRequest` 跑在 Chromium 后台线程。在这里触碰 `view.settings`、`view.url` 等 main-thread-only API 会直接 RuntimeException。架构用两条规则规避:

1. 工厂期(主线程)一次性把 userAgent、CookieManager、schoolHost 捕获进 `JwInterceptorContext`,回调体内只读这些不可变值(`JwWebViewClientBuilder.kt:49-56`;`JwRequestInterceptor.kt:66-70`)。
2. 拦截器按学校装配,通用 client 不感知协议特例;新协议等于新 interceptor class 加 builder 里一行装配(`JwWebViewClientBuilder.kt:66-75`)。

线程契约由源码扫描测试锁定(`app/src/test/java/com/lingion/sleepy/ui/screen/imports/JwWebViewCallbackThreadAffinenessTest.kt`)。

调用方式:`JwWebViewClientImpl.shouldInterceptRequest` 顺序遍历拦截器,第一个 `handles()` 返回 true 的接手;全部不命中返回 null,交回 WebView 原生处理(`JwWebViewClientBuilder.kt:91-103`)。`handles()` 每个资源请求都会被调,必须低开销(`JwRequestInterceptor.kt:33-39`)。目前装配表只有一条规则:school.url 含 `ucas.ac.cn` 时挂 `SepXrwRequestInterceptor`(`JwWebViewClientBuilder.kt:66-77`)。

### XRW 头剥离代理(国科大 SEP)

场景:sep.ucas.ac.cn 的鉴权 filter 对任何带 `X-Requested-With` 头的请求返回 401 JSON(`{"code":401,"msg":"未登录或会话已过期","toUrl":"/"}`),无此头时返回 302 跳登录页。Android WebView 对每个请求(含顶层导航)强制加 `X-Requested-With: <包名>`,chromium 硬编码,公开 API 无法移除。结果:App 内登录后看到一串 JSON 正文;桌面浏览器没有这个头,正常拿 302(`SepXrwRequestInterceptor.kt:14-21`)。

解法是代理。拦截范围是 host 级:sep.ucas.ac.cn 的全部 GET(POST 登录端点实测与该头无关,放行原生),用 HttpURLConnection 手动重发且不带该头(`SepXrwRequestInterceptor.kt:22-25,168-169`)。

请求头策略(`SepXrwRequestInterceptor.kt:68-78,158-165`):

- WebView 原始头照抄,只跳过六个键:x-requested-with(根因头)、accept-encoding(会禁用透明 gzip)、cookie、host、content-length、connection(代理自管)
- Cookie 不抄原始值,按 URL 从 CookieManager 取
- User-Agent 缺省时补工厂期捕获的 UA
- Referer 等其余头原样透传

302 处理分两种(`SepXrwRequestInterceptor.kt:87-101`):

- 目标仍在 sep.ucas.ac.cn:逐跳跟随,上限 5 跳(149-152)
- 目标出域(带 ticket 跳向选课系统):自己构造一个 302 响应交回 WebView 原生跟随——下游域不检查该头(96-97,130-135)

每跳的 Set-Cookie 手动写回 WebView cookie 库;拦截响应里的 Set-Cookie,WebView 不会自理(107-116)。

纯函数部分(shouldProxy / contentTypeParts / resolveRedirect)有 JVM 单测;网络执行体由源码扫描测试锁不变量(`app/src/test/java/com/lingion/sleepy/ui/screen/imports/SepXrwRequestInterceptorTest.kt`、同目录 `SepXrwStripInterceptorContractTest.kt`)。

## 抓取分派:三条路径

点「导入此页」后按协议走三条互斥路径(`JwWebViewLoginScreen.kt:244-336`):

```text
点「导入此页」
  ├─ JSON 型协议(type 分派) → 注入 fetch JS → __sleepyBridge 回调 JSON
  ├─ zf_new(路径指纹)      → 注入 ZF_NEW_FETCH_JS → kbList JSON
  └─ 其余 HTML 型           → frame capture(DFS 抓 outerHTML)→ JVM 选帧 → HTML
```

| 路径 | 适用协议 | 产物 |
|---|---|---|
| fetch JS 注入 | 金智(wisedu)、东北大学、重大门户、武理、超星、博雅、强智移动教务(qz_app)、北交大、EAMS5 系 | 页面上下文里 fetch JSON,桥回调 |
| zf_new 注入 | 新版正方(/jwglxt/、/kbcx/、WebVPN /http/<hex>/) | fetch kbList JSON |
| frame capture | 老正方、强智、URP 等 HTML 型教务 | 全部可达 frame 的 outerHTML |

所有 fetch JS 共用一条回传通道:JS 调 `window.__sleepyBridge.onWiseduResult(json)`,Kotlin 端 post 到主线程再交给 Compose(`JwWebViewLoginScreen.kt:1533-1540`)。payload 形如 `{ok:true,data:...}` 或 `{ok:false,err:...}`,部分协议附带 periods(节次时间)与 startDate(开学日)。

fetch 注入统一带 20 秒超时闸:evaluateJavascript 无内建超时,教务宕机时桥回调永远不来,用户会卡在「正在抓取」。20 秒无回调即报「抓取超时：教务服务器长时间无响应，请检查网络后重试」(`JwWebViewLoginScreen.kt:69,157-172`;`strings.xml:515`)。

URL 判型规则(显式 type 优先,路径指纹次之,含 WebVPN 十六进制重写形态)写在纯 JVM 函数 `JwFetchProtocol.pick()` 里,四种 FetchKind,由 `app/src/test/java/com/lingion/sleepy/data/jw/JwFetchProtocolTest.kt` 锁行为(`app/src/main/java/com/lingion/sleepy/data/jw/JwFetchProtocol.kt:9-38`);注意这个 pick 目前没有被 main 源码接线,上面 244-336 的 if 链才是实际分派,pick 只是同一语义的可测描述。

### 各协议 fetch JS 做什么

每段 JS 的结构一致:域名/路径守卫(没登录就给明确文案)→ 同源 fetch(credentials:'include')→ 嗅探登录失效 → 桥回调。差异在接口序列,常量全部在 `JwWebViewLoginScreen.kt` 内:

- wisedu 金智(522-647):GET wdkb 微应用入口初始化会话 → dqxnxq.do 拿学期 → xskcb.do 拿课表。学期优先读用户在页面实际选中的值(select / active 节点 / HEU 的 data-elem 展示文本),接口标记的当前学期排最后
- 东北大学(655-722):currentUser → 校区 → getMyScheduleDetail.do,响应里的 arrangedList 交解析器
- 重大门户(740-807):localStorage 取 Bearer token → session/info-detail → my-table-detail(学号从页面 DOM 抽)→ time-pattern 拿节次
- 武理(1081-1164):先切本科生角色,主通道 cxxszhxqkb.do,老通道 cxxskcb.do 回退;节次 DM→物理节映射表现场构建
- 超星(825-876):getMenuList → queryKbForGrdb(无参,服务端按会话返回本人数据)→ getZclistByXnxq
- 博雅(972-1079):term 列表 → setting/current 拿节次 → 按 whichWeek 逐周并行抓全学期
- 强智移动教务(888-970):先 GET serverconfig.json 发现 ApiUrl(各校部署前缀不同,禁硬编码),再带 sessionStorage 的 token 逐周 POST 课表
- 北交大(1454-1527):同源 fetch 双端点拼组合源,节次时间从表格行首格抽
- EAMS5 系(1192-1269)与安大变体(1303-1428):course-table 页挖 studentId → POST schedule-table/datum;安大走 GET print-data

接口字段含义属于解析层,见 [教务解析器架构](Jw-Parsers)。

### zf_new 的 JS 注入

`ZF_NEW_FETCH_JS` 专治新版正方(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwZfNewFetchJs.kt:18-157`)。要点:

1. 路径指纹三形态:`/jwglxt/`(老版与 WebVPN)、`/kbcx/`(新版裸前缀)、`/http/<hex>/`(WebVPN 改写);接口前缀据此推导,新版为空串(31-40)
2. gnmkdm 参数从 URL 抄,缺省 N2151(49)
3. 学期 (xnm, xqm) 三级解析:URL 参数 → 页面 #xnm/#xqm 下拉 → fetch 课表首页解析 option(51-99)
4. POST `/kbcx/xskbcx_cxXsgrkb.html`,表单 xnm/xqm/kzlx=ck(114-119)
5. 响应嗅探:kbList 存在即成功;login_slogin + csrftoken + 密码框特征同时出现判会话过期;非 JSON 也按会话过期报(122-127)
6. kbList 在响应里的位置不固定,深度受限递归搜索(≤5 层)(128-149)
7. 回调带 `format:'zf_new'` 标记,`JwImportViewModel.parseZfNewBridgeResult` 按标记拆包(145-149;`app/src/main/java/com/lingion/sleepy/data/jw/JwImportViewModel.kt:213-233`)

### frame capture:iframe 内页面捕获

HTML 型教务的课表常在内层 frame 里,顶层 HTML 只有 frameset 骨架。抓取 JS 以 DFS 遍历全部 frame + iframe(深度上限 8),每个可达 frame 记录 outerHTML、路径、深度;跨域 frame 读不到内容,记 blocked 域名(`JwWebViewLoginScreen.kt:1579-1619`,以参数 8 调用于 1624)。

决策全部在 JVM 层做,JS 只搬运数据(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwWebViewFrameCapture.kt:9-14`):

- 候选:每个 frame 独立扫 8 个锚点(Table1 / blacktab / kbtable / kbgrid_table_0 / kblist_table / kbList / kbxx / timetable,与各解析器的容器选择器对应),命中者按「锚点数降序 → 深度降序 → DOM 顺序」排序取第一(120-134,239-250)
- 登录页判定:17 条登录指纹(覆盖 zf / qz / zf_new / cf / pku / bnuz / urp_new / CAS 与三条通用中文文案)打分,≥2 分判 SESSION_EXPIRED;"__viewstate" 与密码框是同族对,同时出现合并计分(155-191)
- logout-redirect 硬指纹单条即判,先于锚点——跳转前的 HTML 仍含课表骨架,锚点会误报成功(184,201-206)
- 全部 frame 无锚点时:登录指纹 > 跨域 blocked > WRONG_PAGE(318-359)
- 国科大特例:课表页用通用 bootstrap class,无锚点;以「<title>个人课表 + /course/coursetime/ 链接」双指纹识别(296-316)

结果分 8 种 FrameCaptureStatus(OK / EMPTY_SEMESTER / WRONG_PAGE / CROSS_DOMAIN_IFRAME_BLOCKED / CONTAINER_EMPTY_AFTER_DELAY / SESSION_EXPIRED / IFRAME_NAV_PENDING / UNKNOWN,15-32),错误态各自映射用户文案(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwImportActivity.kt:329-343`);0 门课的诊断分类文案映射在 `DiagMapper`(JwImportActivity.kt:402 起)。

页面没加载完怎么办:`captureWithRetry` 对「空壳 iframe」「延迟渲染容器」按 1500ms 间隔重试至多 3 次,判据(加载中文案、kbgrid 无 kbcontent 等)在 `RenderReadinessChecker`(`JwWebViewLoginScreen.kt:1648-1680`;`JwWebViewFrameCapture.kt:440-481`)。

### 一个例外:原生 HTTP 补抓

国科大课程格链到跨源详情站(xkcts.ucas.ac.cn:8443),页面上下文里 fetch 会被 CORS 拦。详情页免登录,由原生 HTTP 逐课直抓补全周次/教室,失败回退原 HTML(`app/src/main/java/com/lingion/sleepy/data/jw/UcasDetailFetch.kt:19`;`JwImportActivity.kt:279-281`)。

## 会话 cookie 的保存与复用

Sleepy 不自建 cookie 存储。登录态全部留在系统 WebView 的 CookieManager——App 级全局单例,跨页面、跨 WebView 实例共享(`JwRequestInterceptor.kt:59`)。

由此得到的实际体验:

- UA 切换销毁重建 WebView,登录态不丢(`JwWebViewLoginScreen.kt:413`)
- SEP 代理回程的每一跳 Set-Cookie 写回同一个 cookie 库(`SepXrwRequestInterceptor.kt:107-116`)
- 二次导入免登录:再次进教务导入,只要学校侧会话没过期,WebView 带着旧 cookie 直接落到课表页,导航到位点「导入此页」即可;会话过期会得到明确提示(各 fetch JS 的 401 / 登录页嗅探),重新登录即可
- App 源码中没有清除 cookie 的调用(removeAllCookies / removeSessionCookies 均未出现),登录态只在教务服务器侧过期

## 抓到之后

onHtmlCaptured 回调进 Activity:协议已知直接用,空则按 HTML / URL 组合探测(`JwImportViewModel.detectProtocol`);解析出课程后进配置确认页,periods 与开学日预填进节次表,用户核对后才落库(`JwImportActivity.kt:267-328`)。0 门课走诊断分类选精确文案(284-298)。

## 相关页面

- [教务系统导入总览](Jw-Import)
- [教务解析器架构](Jw-Parsers)
- [适配新学校](Adapt-New-School)
- [架构总览](Architecture)

# Jw Import

> 本文基于 v1.0.54。教务直连怎么从「选学校」走到「课表出现在 App 里」:学校目录、拼音搜索、协议类型、WebView 登录、抓取解析、落库,一页讲完。普通用户看动线,开发者看代码入口。

## 整体动线

教务直连由 `JwImportActivity` 承载,内部是一个三阶段状态机(app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwImportActivity.kt:389-393):

```text
选学校 → WebView 里登录教务 → 导航到「个人课表」页 → 点「导入此页」
      → 解析出课程 → 确认页(课数/开学日期/课表名/节次时间) → 落库并设为默认课表
```

三个阶段各做什么:

- **SelectSchool**(JwImportActivity.kt:244-258):渲染 `SchoolSelectScreen`,选中带教务 URL 的学校后进入下一阶段。
- **WebViewLogin**(JwImportActivity.kt:260-346):内嵌 WebView 打开学校教务入口,用户自己登录、自己导航到课表页,点底部按钮抓取。抓到的 HTML/JSON 回调后先确定协议类型再解析;解析出 0 课时走诊断分类给精确文案(JwImportActivity.kt:284-299)。
- **ConfigureConfirm**(JwImportActivity.kt:122-241):一个确认对话框,显示「N 门课程」、开学日期、课表名(默认「教务导入 - 学校名」,可改,strings.xml:665)和节次时间编辑器。JSON 类协议抓到的节次时间与学期起始日会自动预填(JwImportActivity.kt:305-318)。点「确认导入」后调 `importAsNewTable` 落库,成功即退出。

阶段切换时每个分支包在独立 key 的 `SaveableStateProvider` 里,从 WebView 返回学校列表,滚动位置和搜索词原样恢复(JwImportActivity.kt:90-94)。入口:底栏「课表管理」→「导入课表」,弹窗第一行「教务直连」(`ImportSheet.kt:221-228`,文案 strings.xml:75)。

全文学校与协议数字均实测自 `schools.json`(python3 逐条计数)。

## 学校目录与搜索

### 目录数据

学校列表来自 `app/src/main/assets/schools.json`,实测 340 条,每条都带教务 URL。字段定义在 `JwSchoolInfo`(app/src/main/java/com/lingion/sleepy/data/jw/JwSchoolInfo.kt:13-22):`sortKey`(首字母)、`name`、`url`、`type`(协议类型)、`status`、`aliases`(英文简称)、`sortKeyFull`(完整拼音,预生成)。解析在 `JwImportViewModel.parseSchoolsJson`,键名以 `_` 开头的元数据块会被跳过(app/src/main/java/com/lingion/sleepy/data/jw/JwImportViewModel.kt:145-176)。

当前 338 条 status=supported,2 条 grad_supported(新疆大学研究生 yjspy 平台、燕山大学研究生博雅平台)。代码支持 pending(待适配)、grad_pending、legacy 三种徽章(SchoolSelectScreen.kt:470-508),暂时没有这类条目。只有 supported 且有 URL 的学校可以点进(SchoolSelectScreen.kt:417)。340 条全部带教务 URL,没有待适配占位。

两个特殊条目:北京邮电大学的「新教务(VPN)」「新教务(WebVPN)」,sortKey 是 `*`,排在 A 组之前(schools.json 实测),给必须走学校 VPN 才能进教务的场合用。

### 拼音搜索

搜索框提示语:「支持拼音首字母 / 学校英文简称 (如 hrbeu)」(strings.xml:478)。匹配逻辑在 `PinyinMatcher`(app/src/main/java/com/lingion/sleepy/util/PinyinMatcher.kt:45-52),三级:

1. 学校名直接包含搜索词;
2. 别名(`aliases`,如 ahu、pku)包含;
3. 拼音首字母串包含。首字母串由内置的约 1500 常用汉字映射表生成(PinyinMatcher.kt:54-55),按 Unicode 码点 0x4E00-0x9FA5 直接下标查数组(PinyinMatcher.kt:10-21),零第三方依赖。

别名完全等于搜索词的学校排最前(SchoolSelectScreen.kt:143)。列表无搜索时按 `sortKeyFull` 完整拼音字典序排列、按首字母分组(同首字母内 ha < hai < hang 严格有序,排序键生成见 SchoolSelectScreen.kt:88-97),右侧字母索引栏支持点击和滑动跳转(SchoolSelectScreen.kt:84-115, 353-411)。实测分 18 个字母组(A B C D F G H J L M N Q S T W X Y Z)加 1 个 `★` 组。索引栏按手指在栏上的纵向位置换算成字母序号,滑到哪亮到哪(SchoolSelectScreen.kt:366-385)。

搜索不认全拼:输「gongcheng」出不来哈工程,输「gcgc」或「hrbeu」能出来,匹配走的是首字母串,没建全拼索引(PinyinMatcher.kt:29-43)。

### 直接输 URL

搜索框认得出 URL:带 `http(s)://` 前缀、裸域名、IP 地址三种形态都行(SchoolSelectScreen.kt:64-70),此时顶部出现「直接用此 URL 登录」行(strings.xml:527)。没写协议头的自动补 `https://`(SchoolSelectScreen.kt:72-75)。两条分支:

- URL 的注册域与目录某条目相同,直接映射到该条目,显示「匹配学校:xx」(SchoolSelectScreen.kt:251-253;app/src/main/java/com/lingion/sleepy/data/jw/SchoolDomainMatch.kt:63-74)。注册域取域名末两段,`edu.cn` 这类多段后缀取末三段(SchoolDomainMatch.kt:24-37),同一学校的教务域名和子站会落到同一条目。这样拿到的是权威教务 URL 和协议 type,避免在门户页抓出 0 课。WebVPN 重写过的 host(路径带 `/webvpn/` 或 host 是 `webvpn.` 开头)看不到原域名,不参与映射(SchoolDomainMatch.kt:52-57)。
- 没有匹配条目,就建一个「自定义教务」条目,type 先按 URL 特征检测:`/jwglxt/` 判新版正方、`/jsxsd/` 判强智、`/jwapp/` 判金智、`default2.aspx` 判老正方,几十条锚点按序匹配(JwImportViewModel.kt:309-426),命中即进对应协议;检测不到留空、留给解析阶段盲判(SchoolSelectScreen.kt:258-265)。

## 协议类型:31 种

`type` 字段就是协议 ID。schools.json 里实测出现 31 种;解析器注册表 `JwParserRegistry.FACTORIES` 注册了 31 个工厂(app/src/main/java/com/lingion/sleepy/data/jw/JwParserRegistry.kt:65-97)。逐 type 的学校数分布以[学校库](Schools-Registry)的「协议分布」表为准(同一份 schools.json 实测计数),大类规模:正方系 136 所、强智系 76 所、超星 43 所、金智系 43 所、URP 11 所,余下为青果/湖南科大/EAMS5 与单校自建协议(`yethan`、`xju_post` 为 2026-09 新增)。

几个代表(type 常量定义见 app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:19-194):

- **zf / zf_new**:正方教务老版(`default2.aspx` 页面)与新版(`/jwglxt/` 路径),新版占 79 校,是最大的一族。
- **qz 系**:强智教务的多个变体。`qz` 走 `/jsxsd/` HTML 网格;`qz_ieas` 是 iEAS 网络版(`/ieas2.1/`);`qz_app` 是移动端 SPA,课表在带 token 头的 JSON API 里,API 前缀先从免鉴权的 `serverconfig.json` 发现,禁止写死(JwProtocol.kt:66-80)。
- **eams5**:金智 supwisdom 新版(supwisdom EAMS5),WebView 内三段 fetch 拿课表 JSON(JwProtocol.kt:98-104)。
- **urp / urp_new**:老 URP(xkAction.do)与新 URP(URPNova,SM3 加密资源)。
- **单校自建**:协议只有一所学校在用的,如 `cqu`(重庆大学门户 REST + Bearer token,JwProtocol.kt:44-55)、`boya_pp`(燕山大学研究生博雅平台,逐周抓取)、`ucas`(国科大选课系统)。

协议显示名(UI 里学校行下方那行小字)由 `JwProtocol.displayName` 给出(JwProtocol.kt:222-254),如「强智教务」「正方教务」「金智教务(直连)」。

### 类型判定与解析分发

判定两层(JwImportViewModel.kt:131-136):URL 锚点链(如 `/jwglxt/` 判 zf_new、`/jwapp/` 判 wisedu,JwImportViewModel.kt:309-426)+ HTML 页面特征(如 `__VIEWSTATE` 判 zf、`zftal-ui-` 判 zf_new,JwImportViewModel.kt:432-511)。CAS 统一认证页和 WebVPN 路径重写形态都有专门分支,不会误判。

解析分发在 `JwParserRegistry`:type 已知走 `parserFor` 直接派(JwParserRegistry.kt:110-112);type 为空(自定义 URL)时走 `selectBest` 全候选裁决(30 个候选,规则细节见[教务解析器架构](Jw-Parsers))。每次尝试都留快照,供失败诊断用。

## 登录与抓取

### 登录方式

登录全部在 WebView 里人工完成:输账号、密码、验证码,过 CAS 或统一身份认证。App 不经手凭据,也不在 ViewModel 里发登录请求(JwImportViewModel.kt:33-36);代码里没有任何读取登录表单、存储账号的路径,抓取回调拿到的只有课表数据(HTML/JSON)。FAQ 里那句话在代码上站得住:「整个流程账号密码不进 Sleepy 任何持久化层」(FAQ.md:39)。会话靠系统的 `CookieManager` 全局单例维持(JwWebViewClientBuilder.kt:54),切桌面 UA 重建 WebView 时 cookie 仍在,登录态不丢(JwWebViewLoginScreen.kt:412-413)。

登录页顶栏从左到右:返回、学校名和协议名、UA 切换、刷新。四个动作都核实过:

- **桌面 UA 开关**:当前是手机版时图标显示电脑(点了切桌面),当前是桌面版时图标显示手机(点了切回)(JwWebViewLoginScreen.kt:209-217)。桌面态用 Chrome 121 / Windows 10 UA,不带 Android 词汇,门户才会发桌面版布局(JwWebViewLoginScreen.kt:71-74)。给手机 UA 下不显示「个人课表」入口的门户用(典型:国科大 SEP)。切换 = 销毁重建 WebView,因为 UA 只在创建期生效,改完不重建等于没改(JwWebViewLoginScreen.kt:412-415)。
- **刷新**:重载当前页(JwWebViewLoginScreen.kt:219-227)。验证码看不清、页面卡住时用。
- **进度条**:页面加载中顶部显示 3dp 线性进度条,加载完消失(JwWebViewLoginScreen.kt:379-395)。
- **返回**:系统返回键优先让 WebView 后退,退无可退才退出登录页(JwWebViewLoginScreen.kt:174-178)。

**SSL 豁免**:只对学校 URL 的注册域(含子域)放行自签/私有 CA 证书,部分高校教务确实用私有 CA;其余域的 SSL 错误一律取消,防中间人(JwWebViewClientBuilder.kt:105-113, 豁免域判定 JwWebViewLoginScreen.kt:1546-1569)。

### 两条抓取路线

登录页底栏常驻一行提示:「完成登录后,导航到『个人课表』页,再点右侧按钮」(strings.xml:512-513),右边是「导入此页」按钮(strings.xml:514)。点下先弹 Snackbar「正在抓取课表…」(JwWebViewLoginScreen.kt:253),按协议走两条路线之一(JwWebViewLoginScreen.kt:244-358):

**HTML 路线**(zf/qz/urp/cf 等老协议):注入 JS,DFS 递归遍历 frame/iframe 抓 `outerHTML`,深度上限 8(JwWebViewLoginScreen.kt:1579-1625);跨域 iframe 读不了内容,记为 blocked 并给专门文案。空壳或内容未渲染完时按 1500ms 间隔重试,至多 3 次(JwWebViewLoginScreen.kt:1647-1648)。抓取结果按状态分类返回:成功、登录过期、跨域受阻、容器一直空、当前页不是课表页,各自有对应文案(JwWebViewLoginScreen.kt:346-356)。

**fetch 路线**(课表藏在 JSON API 的协议):wisedu、neu、cqu、whut、chaoxing、boya_pp、qz_app、bjtu、eams5 各有专属 fetch JS,在 WebView 会话内同源请求接口,结果经 `addJavascriptInterface` 注册的 `__sleepyBridge` 回传 Kotlin(JwWebViewLoginScreen.kt:426, 254-333)。每个协议的接口链不同:wisedu 先取学期再拿课表;cqu 从 localStorage 取 Bearer token;qz_app 先请求免鉴权的 `serverconfig.json` 发现各校不同的 API 前缀,再逐周拉全学期。zf_new 按 type 或当前 URL 特征分流到 fetch(JwWebViewLoginScreen.kt:326-333)。注入 20 秒无回调即报「抓取超时:教务服务器长时间无响应」:`evaluateJavascript` 没有内建超时,教务宕机时回调永远不来,这个闸保证不无限转圈(JwWebViewLoginScreen.kt:69, 157-172;文案 strings.xml:515)。

**旋转和返回不丢流程。** `JwImportActivity` 自己接管横竖屏与深浅色切换(`AndroidManifest.xml:253` 的 `configChanges="orientation|screenSize|uiMode"`),转屏不重建,WebView 和登录状态原样保留,不用重登。

请求层还有一个拦截器链:国科大 SEP 域剥掉 `X-Requested-With` 头修 401(JwWebViewClientBuilder.kt:66-77),以后新协议遇到同类问题加一个 interceptor 类就行。

## 失败诊断

解析出 0 课时,`JwParseDiagnostics.classify` 按页面特征分 7 类给文案(JwImportActivity.kt:432-440):会话过期、找不到课表容器、缺逐节行头、图片课表、本学期无课、协议标注不符、未知(strings.xml:489-495)。国科大学生停在校门 SEP 门户页时另有专门指引:「登录后在应用列表里点『选课系统』,进入课表页后再点导入」(strings.xml:485,JwWebViewLoginScreen.kt:340-345)。

**校外访问不了。** 一批学校的教务域名只在校园网内可解析或可访问(东北大学、浙大、东南、华南理工、合工大、中南、湖南大学、人民大学等二十余所,清单在 JwImportActivity.kt:443-472)。这些学校抓出 0 课时,错误信息末尾会附一句「该校教务系统仅校内可访问。若在校外,请先连接校园网或 VPN 后再试」。强智系学校另有专门提示:长时间加载不出多为会话被踢或校外网络限制,重新登录或换网络(JwImportActivity.kt:473-479)。遇到这类提示,连上学校 VPN(或用选校页里的北邮式 VPN 专用条目)再试;仍失败按 FAQ 的采集流程抓数据给维护者。

## 导入前确认

解析成功后弹「导入前确认」对话框(JwImportActivity.kt:130-241),标题下先报「N 门课程」。三个可动的东西:

- **开学日期**:标签「第一周从哪天开始」,必填,格式 YYYY-MM-DD,不对就红字报「日期格式应为YYYY-MM-DD」(JwImportActivity.kt:154-160, 187-190;strings.xml:101, 205)。JSON 类协议(boya_pp/cqu/chaoxing)能从接口拿到第一周周一,自动预填;本地推断的默认值是 9 月(2 月)第一个周一,开学早于 9 月 1 日的学期手动改一下(JwImportActivity.kt:315-318,JwImportViewModel.kt:642-651)。
- **课表名称**:预填「教务导入 - 学校名」(strings.xml:665),可改,留空沿用预填(JwImportActivity.kt:110-115, 212-214)。
- **节次时间**:每节课的上、下课时间。抓到作息的协议(wisedu 系、cqu、bjtu、boya_pp)按接口返回预填,抓不到的留空手填(JwImportActivity.kt:303-314)。编辑器有「手动模式 / 自动模式」两个 Tab:手动逐节填时间,自动按「智慧节次」三个参数推导(TimeSlotEditor.kt:43-46)。校验不过不放行:空时间报「第 N 节时间不能为空」,开始晚于结束报「时间无效」(JwImportActivity.kt:191-202)。

点「确认导入」走 `importAsNewTable`:建新表、插课、设为默认课表,单事务完成,失败整体回滚(JwImportViewModel.kt:592-636)。成功提示「成功导入 N 门课程」,自动关页(strings.xml:503)。教务直连每次都建新表,想合并进现有表走文件导入的合并模式。

## 落库细节

**解析期去重**发生在 parser 里。典型是 qz_app:课表接口一次只回一周,fetch JS 逐周拉全学期,同一行课会在每周响应里重复出现——整行 JSON 完全相同的只展开一次,字段有任何差异的行全部保留、不猜并集(app/src/main/java/com/lingion/sleepy/data/jw/JwQzAppParser.kt:62-65)。北交大 parser 对周次段做 `distinct`(app/src/main/java/com/lingion/sleepy/data/jw/JwBjtuParser.kt:162-163)。

**落库时**由 `importAsNewTable` 完成(app/src/main/java/com/lingion/sleepy/data/jw/JwImportViewModel.kt:592-636):

- 转实体时做边界修正:星期钳到 1-7、起始节/起始周下限 1、节次步数取 endNode-startNode+1(JwImportViewModel.kt:567-586);
- 同名课程共享一个随机 `groupId`,编辑时整组联动(JwImportViewModel.kt:627-631);
- 建表和插课包在单个 Room 事务里,中途失败整体回滚,不留空课表(JwImportViewModel.kt:601-603);
- 新课表自动设为默认,桌面组件直接展示(JwImportViewModel.kt:618-622)。

教务直连每次导入都新建课表,不写旧表。想把两份课表合并、或导入时覆盖现有表,用文件导入的合并模式,见[文本导入](Text-Import)。

想给自己的学校加协议适配,步骤见[新学校适配指南](Adapt-New-School)。

## 相关页面

- [WebView 登录与抓取](Jw-WebView)
- [教务解析器架构](Jw-Parsers)
- [学校库](Schools-Registry)
- [导入格式全解](Import-Formats)

> 源码:`app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwImportActivity.kt` · `app/src/main/java/com/lingion/sleepy/ui/screen/imports/SchoolSelectScreen.kt` · `app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwWebViewLoginScreen.kt` · `app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwWebViewClientBuilder.kt` · `app/src/main/java/com/lingion/sleepy/data/jw/JwImportViewModel.kt` · `app/src/main/java/com/lingion/sleepy/data/jw/SchoolDomainMatch.kt` · `app/src/main/java/com/lingion/sleepy/data/jw/JwSchoolInfo.kt` · `app/src/main/java/com/lingion/sleepy/data/jw/JwParserRegistry.kt` · `app/src/main/java/com/lingion/sleepy/util/PinyinMatcher.kt` · `app/src/main/assets/schools.json`

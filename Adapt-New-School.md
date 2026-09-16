# 新学校适配指南

> 一句话 TL;DR:让你的学校支持教务直连,普通用户交一个采集包就完事,开发者可以自己写 parser 提 PR。两条路这页都讲,重点在开发者路径的完整工序。

本文基于 v1.0.54(versionCode 58)。

## 两条路,选一条

**用户路径**:下载采集工具,双击,登录教务,点一个按钮,把 zip 交上去。之后维护者照包写适配,有 `sleepy-adapt.zip` 通常 1-2 天内完成(.github/ISSUE_TEMPLATE/school_adaptation.yml:11)。全程不需要编程知识。

**开发者路径**:自己拿采集包分析协议,写 parser、登记学校条目、补 fixture 测试,提 PR 合入 main。

两条路从同一个采集包开始。

## 采集包

完整采集教程在仓库里:docs/adapt-kit/README.md。要点如下。

**工具采集(推荐)**。仓库 `sleepy-collector` 采集器是 Go 写的命令行工具,当前 v1.2,基于 chromedp 在 CDP 层捕获浏览器网络请求,先于页面加载,没有"粘贴晚了"的缺口。`dist/` 里放着四个平台的预编译二进制(Windows、macOS Intel、macOS Apple 芯片、Linux),从 raw.githubusercontent.com 直链下载(docs/adapt-kit/README.md:31-36)。

操作:双击运行 → 输入教务网址 → 正常登录(验证码、扫码都行)→ 进课表页,把能勾的复选框、能展开的栏目全部勾上展开 → 点页面右下角绿色按钮「✓ 课表没问题,一键采集打包」。产物是下载目录里的 `sleepy-adapt-XXXXXX.zip`。账号下有多个课表页(本学期、下学期、补退选、重修)就每页各打一个包,别合并。

**F12 脚本(备选)**。机房电脑不让运行下载程序时,用 docs/adapt-kit/collect.js(604 行,v3.0):登录教务 → F12 控制台粘贴脚本 → 点面板上的「生成采集包」按钮。单文件上限 2MB,整包上限 20MB,卡着 GitHub 附件 25MB 的边设计的(docs/adapt-kit/collect.js:29-30)。

**手动采集(最后手段)**。脚本也被拦时,登录页和课表页各 `Ctrl+S` 存一份 HTML,配一两张课表完整截图。

隐私边界固定:密码框内容、Cookie 值、验证码图片不写入包内。页面和接口数据里可能嵌着你的姓名学号,提交前建议解压搜一遍,搜到改成 XXX,不影响适配(docs/adapt-kit/README.md:177-184)。

包内按目录组织(docs/adapt-kit/README.md:239-249):

| 目录 | 内容 |
|---|---|
| `1-dom/` | 每个页面、每个 iframe 的完整 DOM |
| `2-inline/` | 页面内联 script / style 源码 |
| `3-res/` | 页面加载过的所有 HTML/CSS/JS/JSON 原文 |
| `4-net-live/` | 每个网络请求的请求体 + 响应体 |
| `4-detail-nav/` | 跨来源课程详情页的 DOM |
| `4-net-replay/` | 已发出 POST 数据接口的重放响应 |
| `5-storage/` | localStorage / sessionStorage |
| `6-logs/` | 完整网络日志、URL 清单、collection-summary.json |

渲染 DOM、接口响应、请求记录三路互为备份:一路拿不到,另外两路通常够写解析器(docs/adapt-kit/README.md:251)。

## 判断协议

写代码前先回答:已有协议族能不能接住你学校。当前 schools.json 有 340 条学校条目,31 种 type 在用;JwParserRegistry 可路由 31 种协议常量(app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:210-216)。量最大的两家:zf_new(正方新版)122 校,qz(强智)67 校。

判型入口是 `JwImportViewModel.detectProtocol(html, url)`:URL 路径指纹优先,HTML 锚点其次(app/src/main/java/com/lingion/sleepy/data/jw/JwImportViewModel.kt:130-135)。URL 带 `/jwglxt/` 大概率正方新版,带 `/jsxsd/` 大概率强智。判型逻辑本体在 JwProtocol 与 `detectProtocolFromUrlImpl`,别在 PR 里另造一套。

已有协议族能接:只在 schools.json 加一条 type,跳到「加条目」一节。接不住:写新 parser,继续往下。

## 写 parser

解析层的整体结构见[教务解析器架构](Jw-Parsers)。动手清单:

1. 新建 `app/src/main/java/com/lingion/sleepy/data/jw/JwXxxParser.kt`,继承 `JwParser`,实现 `generateCourseList(): List<JwCourse>`(app/src/main/java/com/lingion/sleepy/data/jw/JwParser.kt:21-26)。九字段中间模型:name / day / startNode / endNode / startWeek / endWeek / type / teacher / room。
2. 覆盖 `confidence()`(0..100)和 `matchedFeatures()`(JwParser.kt:41-47)。协议族唯一锚点(如 Table1、kbtable、kbxx)给 80-100,单元格级锚点给 50-79。type 为空时 Registry 跑全部候选按这两个数裁决(JwParserRegistry.kt:127)。
3. JwProtocol.kt 加 `TYPE_XXX` 常量、displayName、category;`JwParserRegistry.FACTORIES` 登记工厂(app/src/main/java/com/lingion/sleepy/data/jw/JwParserRegistry.kt:65),`TYPE_PRIORITY` 给优先级(JwParserRegistry.kt:28)。优先级反映误抢风险:协议特征越窄越靠前。
4. 接口型协议(课表在 JSON 接口里而非 HTML 里)要多做一步:在 JwWebViewLoginScreen 写 `*_FETCH_JS` 注入脚本,以用户登录态在 WebView 内 fetch 接口。现有常量从 app/src/main/java/com/lingion/sleepy/ui/screen/imports/JwWebViewLoginScreen.kt:522 起,分发在 :256-331。改了 WebView 内 JS 正则的,必须同步通过对应的 `*WebViewContractTest`(如 JwNeuWebViewContractTest、HfutPortalEams5WebViewContractTest),这类测试保证注入 JS 和 Kotlin 两侧写的是同一条解析规则(CONTRIBUTING.md:39)。

解析规则的依据是你的采集包加真实页面。提交时说明页面上哪个元素对应哪条规则(CONTRIBUTING.md:47)。仓库里两份完整协议方案文档可当范本:docs/HEU_JWGL_IMPORT.md(金智 jwapp,教务字段到 CourseEntity 的映射表在 :28-39)、docs/YSU_BOYA_PP_IMPORT.md(博雅研究生平台,含逐周抓取陷阱与 DOM 逐格交叉验证记录)。

## schools.json 加条目

`app/src/main/assets/schools.json` 是顶层 JSON 数组,每条长这样:

```json
{
  "sortKey": "Y",
  "name": "燕山大学",
  "url": "https://cer.ysu.edu.cn/authserver/login?service=...",
  "type": "boya_pp",
  "status": "grad_supported",
  "aliases": ["ysu", "ysu.edu.cn", "yanshandaxue", "cer.ysu.edu.cn"],
  "sortKeyFull": "yanshandaxue"
}
```

字段语义(app/src/main/java/com/lingion/sleepy/data/jw/JwSchoolInfo.kt:8-23):`sortKey` 拼音首字母,列表分组用;`sortKeyFull` 完整拼音,组内排序用;`aliases` 进搜索匹配(app/src/main/java/com/lingion/sleepy/ui/screen/imports/SchoolSelectScreen.kt:142-143);`status` 五种取值:supported / pending / grad_supported / grad_pending / legacy(JwSchoolInfo.kt:33-39)。研究生平台学校用 grad_supported,燕山大学是目前唯一一条非 supported 状态的条目。

加完条目必须同步复制:

```bash
cp app/src/main/assets/schools.json app/src/test/resources/jw/schools.json
```

测试 fixture 与主资产 1:1,这是 JwNewSchoolsTest 的硬约束(app/src/test/java/com/lingion/sleepy/data/jw/JwNewSchoolsTest.kt:156-160)。

三道一致性闸拦坏条目(app/src/test/java/com/lingion/sleepy/data/jw/SchoolsJsonConsistencyTest.kt:31-67):type 必须是 JwProtocol 已声明常量;必须能被 Registry 路由到 parser;URL 非空、displayName 和 category 不缺。另有一道闸:私网地址(RFC1918)和已出售域名永不再入清单(app/src/test/java/com/lingion/sleepy/data/jw/Schools179CrossValidationTest.kt:38-56)。填 URL 前确认校外可达,否则用户 WebView 永久转圈。

## fixture 测试,红→绿

规则:解析规则改动必须先有失败的测试再修(CONTRIBUTING.md:49)。

fixture 有两个根目录。老根 `app/src/test/resources/jw_fixtures/`,git 跟踪 488 个文件,JwParserFixtureTest 消费其中 63 个手写脱敏样本逐一核对九字段契约(app/src/test/java/com/lingion/sleepy/data/jw/JwParserFixtureTest.kt:11、239)。新根 `app/src/test/resources/jw/fixtures/` 按协议名分目录(boya_pp、qz_app、neu 等 16 个协议目录,另有 adversarial),新协议放这里,比如 JwBoyaPpParserTest 读 `jw/fixtures/boya_pp/ysu-2026-2027-1.json`(app/src/test/java/com/lingion/sleepy/data/jw/JwBoyaPpParserTest.kt:21)。

做法:

1. 从采集包裁一段真实数据,姓名学号打码,存进 `fixtures/你的协议/`
2. 手写同名 `.expected.json`,courses 数组列期望九字段;顺序敏感,禁止改写 expected 迎合现状(JwParserFixtureTest.kt:14-15)
3. 新建 `JwXxxParserTest`,逐条断言
4. 跑到绿

范本:JwBoyaPpParserTest 用 56 行真实数据裁剪的 fixture 断言 18 个课块(docs/YSU_BOYA_PP_IMPORT.md:117)。

合并前跑全量:

```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug
```

(CONTRIBUTING.md:35-37)

## 致谢:复用开源实现必须列出来

规则原文:凡参考了他人维护的教务/课表开源项目(无论参考了解析思路还是直接复用规则),都会在 App 内「关于 → 开源许可」页致谢;提 PR 时请列出你参考过的仓库,作者会核对补全(CONTRIBUTING.md:48)。

致谢页(LicenseScreen)按两类组织:跨校普适项目 9 张单卡(app/src/main/java/com/lingion/sleepy/ui/screen/mine/LicenseScreen.kt:313-356),例如 WakeupSchedule_BUPT,强智全家族、老版正方、URP、青果等解析器的上游;按学校 36 张可展开卡(LicenseScreen.kt:359),每校列出该校参考过的全部学生维护项目。页面导语是真实文案「本应用部分教务导入适配参考了以下开源项目的公开实现,在此一并致谢」(app/src/main/res/values/strings.xml:650)。

源码内也要留痕。范例:JwParser 的 KDoc 写明设计来自 dIT8Zv/WakeupSchedule_BUPT(Apache-2.0)并附原文件链接(JwParser.kt:8-9)。

## 提 PR

1. 从 main 拉分支,命名 `adapt/<school-slug>-<topic>`(CONTRIBUTING.md:30)
2. 一个分支一个主题,小步 commit,格式如 `feat(jw): <subject>`
3. PR 描述写清动机与行为变化,注明 fixture 与解析依据(.github/PULL_REQUEST_TEMPLATE.md:18)
4. 关联 issue 用 `ref #N`,不要写 `Fixes #N`,由维护者合并后统一关闭(CONTRIBUTING.md:41)
5. 勾掉模板两条 checklist:testDebugUnitTest 全绿、lintDebug 无新增错误(.github/PULL_REQUEST_TEMPLATE.md:20-21)

用户路径的终点是开 issue:用 school_adaptation.yml 模板,填学校全名和教务网址,把 zip 拖进正文;也可以发邮件到 App 关于页公布的适配邮箱,两种方式处理速度一样(docs/adapt-kit/README.md:153-165)。维护者不索取账号密码、验证码或任何个人身份信息(llms.txt:139-147)。

适配合入后,你的学校会出现在下个版本的更新说明里(docs/adapt-kit/README.md:253)。

## 相关页面

- [教务解析器架构](Jw-Parsers)
- [学校库](Schools-Registry)
- [WebView 登录与抓取](Jw-WebView)
- [教务系统导入总览](Jw-Import)

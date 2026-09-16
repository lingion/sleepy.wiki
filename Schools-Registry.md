# 学校库 schools.json

> 一句话 TL;DR:`app/src/main/assets/schools.json` 是教务直连导入的学校目录,340 所学校、31 种教务协议。这页讲字段含义、协议分布、搜索框里输入 URL 后的域名匹配,以及怎么让新学校进这张表。

## 文件结构

schools.json 共 1592 行,顶层是一个 JSON 数组,每个元素一所学校:

```json
{
  "sortKey": "A",
  "name": "安徽大学",
  "url": "https://jw.ahu.edu.cn/student/for-std/course-table",
  "type": "eams5",
  "aliases": ["ahu"],
  "sortKeyFull": "anhuidaxue"
}
```
(app/src/main/assets/schools.json:2-10)

| 字段 | 含义 |
|---|---|
| sortKey | 拼音首字母,列表分组的依据。绝大多数是单个字母;2 条北邮 VPN 条目用 `*`,UI 里会落进 `★` 组 |
| name | 学校名,用户可见 |
| url | 教务入口,WebView 直接打开这个地址 |
| type | 协议类型,对应 `JwProtocol` 里的常量 |
| status | 支持状态,缺省按 `supported` 处理 |
| aliases | 搜索别名:英文缩写(`hrbeu`)、域名(`ysu.edu.cn`)、拼音全拼都可以放 |
| sortKeyFull | 完整拼音,同一字母组内的排序键,由 pypinyin 预生成 |

字段语义的权威定义在数据类 `app/src/main/java/com/lingion/sleepy/data/jw/JwSchoolInfo.kt:13`。340 条全部带 `url` 和 `type`,点行即可进登录流程。`status` 全表只显式出现一次:新疆大学与燕山大学标 `grad_supported`,因为走的是研究生平台(新疆大学走 yjspy Gwork 族, 燕山大学走博雅 PP)。

### status 取值

五种状态定义于 `app/src/main/java/com/lingion/sleepy/data/jw/JwSchoolInfo.kt:34`:

| 值 | 意义 | 列表里可点? |
|---|---|---|
| `supported` | 本科教务已支持 | 可点 |
| `grad_supported` | 研究生教务已支持 | 可点 |
| `pending` | 待适配 | 不可点,点行弹适配申请提示 |
| `grad_pending` | 研究生待适配 | 不可点 |
| `legacy` | 旧条目 | 不可点 |

判定逻辑:`isSupported` 只认前两种(`app/src/main/java/com/lingion/sleepy/data/jw/JwSchoolInfo.kt:24`);JSON 里 `status` 缺失或写错值,解析时一律回落 `supported`(`app/src/main/java/com/lingion/sleepy/data/jw/JwImportViewModel.kt:161`)。所以老条目不写 `status` 也没关系。

另一个预留字段是 `enableFetch`,数据类里有(`app/src/main/java/com/lingion/sleepy/data/jw/JwSchoolInfo.kt:22`),决定该校是否在 WebView 里走 fetch 抓取;当前 340 条都没写它,全部走默认值 `false`。

## 协议分布

31 种 `type` 的实测分布(统计脚本遍历全表得出):

| type | 所数 | UI 显示名 |
|---|---|---|
| `zf_new` | 122 | 正方教务 |
| `qz` | 67 | 强智教务 |
| `chaoxing` | 43 | 超星 |
| `wisedu` | 26 | 金智教务(直连) |
| `classic_eams` | 17 | 金智教务(经典 EAMS) |
| `zf` | 13 | 正方教务 |
| `cf` | 11 | 青果教务 |
| `urp` | 6 | URP 教务 |
| `urp_new` | 5 | URP 教务 |
| `eams5` | 3 | 合工大教务 (EAMS5) |
| `qz_br` | 3 | 强智教务 |
| `hnust` | 3 | 湖南科大教务 |
| `qz_with_node` | 3 | 强智教务 |
| 其余 18 种各 1 所 | 18 | 见 `app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:222` |

18 种单条协议是:`pku`、`qz_ieas`、`bjtu`、`bnuz`、`qz_app`、`chaoxing`、`cqu`、`neu`、`seu`、`zf_1`、`qz_old`、`scu`、`whut`、`boya_pp`、`zju`、`ucas`、`ustc`、`yethan`。其中 `yethan`(西南交通大学)与 `xju_post`(新疆大学研究生)是 2026-09 新增协议族;`xju_post` 与 `pku` 等单校协议并列,`chaoxing`/`qz_app` 等已超 1 所的不在此列。几个大数:正方系(`zf`/`zf_1`/`zf_new`)合计 136 所,强智系(`qz` 全家族)合计 76 所,两家占了过半。

显示名由 `app/src/main/java/com/lingion/sleepy/data/jw/JwProtocol.kt:222` 统一给出,列表行的副标题就是「显示名 · 域名」(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/SchoolSelectScreen.kt:453`)。协议常量表里还有 `hniu`、`qz_crazy` 两种,目录暂无条目。

## 域名匹配 SchoolDomainMatch

搜索框的提示文案是「搜索学校或输入教务系统 URL…」(app/src/main/res/values-zh-rCN/strings.xml:491 `search_school_url`)。输入长得像 URL 时(`looksLikeUrl`,`app/src/main/java/com/lingion/sleepy/ui/screen/imports/SchoolSelectScreen.kt:64`),列表上方会多出一行「直接用此 URL 登录」。点它之前,先问目录认不认这个域名,这一步就是 `app/src/main/java/com/lingion/sleepy/data/jw/SchoolDomainMatch.kt:63`:

1. `hostOf` 抽出 host,剥掉 scheme、端口、路径(SchoolDomainMatch.kt:40-49)。
2. WebVPN 重写形态(路径里带 `/webvpn/` 或 host 以 `webvpn.` 开头)直接放弃——原 host 已经看不见了(SchoolDomainMatch.kt:52-57)。
3. `registrableDomain` 算注册域:普通域名取末两段;`cn/hk/uk/tw/jp` 结尾且倒数第二段是 `edu/ac/gov/org` 时取末三段,所以 `one.hfut.edu.cn` 算出 `hfut.edu.cn`(SchoolDomainMatch.kt:24-37)。
4. 返回目录里第一个「isSupported 且有 url 且注册域相同」的条目(SchoolDomainMatch.kt:70-73)。

命中后,用户拿到的就是目录里的权威 URL 和协议 `type`,UI 会显示「匹配学校:XX大学」;没命中则建一个「自定义教务」条目,`type` 交给 HTML 层判型(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/SchoolSelectScreen.kt:248`)。同注册域有多条目录条目时取拼音序第一条——目录本身按拼音排,这个顺序是稳定的(SchoolDomainMatch.kt:69)。这段逻辑有独立单测锁行为,包括 HFUT 门户映射、WebVPN 排除、未知域返回 null(app/src/test/java/com/lingion/sleepy/data/jw/SchoolDomainMatchTest.kt)。

## PARSERS_NOTICE.json 的作用

`app/src/main/assets/PARSERS_NOTICE.json` 是随包分发的协议致谢声明:schools.json 的解析算法与学校 URL 表基于 dIT8Zv/WakeupSchedule_BUPT(WakeUp 课程表的北邮分支)修改,原仓库 Apache License 2.0,声明里逐个列出改过的文件(app/src/main/assets/PARSERS_NOTICE.json:2-17)。

App 代码不读这个文件,它只服务于许可证合规。用户能看到的致谢在关于页,数据来自 `app/src/main/java/com/lingion/sleepy/ui/screen/mine/LicenseScreen.kt:313`,并有 `app/src/test/java/com/lingion/sleepy/AboutLicenseAttributionTest.kt:40` 锁住五种语言的致谢文案,漏写一条致谢测试就会红。

## 谁在消费这个文件

加载链只有一条:`app/src/main/java/com/lingion/sleepy/data/jw/JwImportViewModel.kt:50` 从 assets 读入,`parseSchoolsJson` 解析(JwImportViewModel.kt:145-176)。解析器有两个容错约定:键名以 `_` 开头的对象视为元数据块,整条跳过(JwImportViewModel.kt:150-151);`status` 未知值回落 `supported`。

`app/src/main/java/com/lingion/sleepy/ui/screen/imports/SchoolSelectScreen.kt:124` 把列表变成选校页:

- 搜索走 `PinyinMatcher.match`,同时比学校名、sortKey、aliases 三个来源(app/src/main/java/com/lingion/sleepy/util/PinyinMatcher.kt:45);别名与搜索词精确相等的学校排最前(SchoolSelectScreen.kt:143)。所以输 `hrbeu` 能直达哈工程。
- 无搜索词时按 `sortKey` 首字母分组、组内按 `sortKeyFull` 完整拼音排序(SchoolSelectScreen.kt:88-115),右侧字母索引条支持点击和滑动(SchoolSelectScreen.kt:307-323)。
- 行是否可点由 `isSupported && hasUrl` 决定(SchoolSelectScreen.kt:419);非 supported 状态渲染灰色 badge(「待适配」「研究生」等,SchoolSelectScreen.kt:470)。

三组单测把这张表钉死,改表必跑:

| 测试 | 锁什么 |
|---|---|
| `app/src/test/java/com/lingion/sleepy/data/jw/SchoolsJsonConsistencyTest.kt:17` | 每条 `type` 必须是 `JwProtocol` 已声明常量,且能被 `JwParserRegistry` 路由到 parser |
| `app/src/test/java/com/lingion/sleepy/data/jw/Schools179CrossValidationTest.kt:171` | 总数钉在 340(:179);禁 RFC1918 私网地址(:45);多所学校条目钉在采集验证过的 host 上 |
| `app/src/test/java/com/lingion/sleepy/data/jw/JwNewSchoolsTest.kt:13` | 要求 `app/src/test/resources/jw/schools.json` 副本与主资产一致,不同步会报错并提示 cp 命令 |

## 提交新学校

让学校进这张表的入口是公开的采集手册 [docs/adapt-kit/README.md](https://github.com/lingion/sleepy/blob/main/docs/adapt-kit/README.md)(同目录的 [collect.js](https://github.com/lingion/sleepy/blob/main/docs/adapt-kit/collect.js) 是免安装的备选脚本)。流程:

1. 按手册下载 sleepy-collector(Windows/macOS/Linux 四个平台的直链在手册第 1 节),登录教务系统后一键打包成 `sleepy-adapt-*.zip`。
2. 提交:发邮件到手册里给的邮箱,或用 [School Adaptation Request](https://github.com/lingion/sleepy/issues/new?template=school_adaptation.yml) issue 模板附上 zip。手册承诺有采集包的适配通常 1-2 天完成(.github/ISSUE_TEMPLATE/school_adaptation.yml:11)。
3. 剩下的写 parser、加条目、跑一致性测试都由维护者完成。新条目进表时必须同时更新测试副本并让 340 的总数断言跟着涨,否则 CI 挂。

手册第 4 节写明了采集包里有什么:课表数据、页面 HTML、教务代码文件;拿不到密码和验证码,姓名学号建议提交前自查替换。

## 相关页面

- [教务直连导入](Jw-Import)
- [数据层](Data-Layer)
- [参与贡献](Contributing)
- [架构总览](Architecture)

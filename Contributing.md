# Contributing

> TL;DR:怎么给 Sleepy 报 issue、提 PR、做翻译、做新学校适配,以及社区共守的规矩。想先把 App 跑起来看效果,从[快速上手](Quick-Start)开始。仓库根的 [CONTRIBUTING.md](https://github.com/lingion/sleepy/blob/main/CONTRIBUTING.md) 是本文的速览版,以仓库内版本为准。

本文基于 v1.0.54。项目交流以中文为主,英文亦可。

## 四种贡献方式

- **报 issue**:bug、功能建议、新学校请求。用 issue 模板提交,细节见下文[报 issue](#报-issue)一节。
- **提 PR**:改代码、修 bug。分支、commit、测试的规矩见下文[代码协作规矩](#代码协作规矩)。
- **翻译**:界面多语言相关的工作见[国际化](I18n)。
- **新学校适配**:让更多学校的教务直连可用。先读[教务解析器架构](Jw-Parsers)和[学校库](Schools-Registry),流程指南在[适配新学校](Adapt-New-School),提交时有额外要求,见下文专门一节。

## 开发环境

```bash
git clone https://github.com/lingion/sleepy.git
cd sleepy
./gradlew :app:testDebugUnitTest   # 先跑一遍全量单测,确认基线全绿
```

- Android Studio 打开即可开发;命令行构建用 `./gradlew`。
- 改代码前先跑通测试基线;提交前确认自己新增的行为有测试锁定。
- 产品怎么用(装 APK、导课表)见[快速上手](Quick-Start);构建与技术栈细节见[技术栈与构建](TechStack)。

## 报 issue

用 issue 模板(Bug Report / Feature Request / School Adaptation),不要开空白 issue。

- 写清四项:机型、Android 版本、学校、复现步骤。
- 教务直连问题:附上用适配采集器(`docs/adapt-kit/README.md`)抓的 `sleepy-adapt-*.zip` 包,定位会快很多。
- 采集包含教务数据,属于个人信息,附上前先脱敏,见下文[行为准则](#行为准则)。

## 代码协作规矩

1. 从 `main` 拉分支,命名:
   - 新功能 `feat/<scope>-<topic>`
   - 修 bug `fix/<scope>-<topic>` 或 `fix/issue-<N>-<topic>`
   - 教务适配 `adapt/<school-slug>-<topic>`
2. 一个分支一个主题;小步 commit,格式 `<type>(<scope>): <subject>`,`<type>` ∈ {feat, fix, refactor, docs, test, chore, perf, build}。
3. 合并前测试全绿:

   ```bash
   ./gradlew :app:testDebugUnitTest
   ./gradlew :app:lintDebug
   ```

4. PR 描述写清动机和行为变化;关联 issue 用 `ref #N`,不用 `Fixes #N`——issue 由维护者合并后统一关闭。

### 契约测试纪律

改了行为,必须同步动对应的测试。这是合并前测试全绿能成立的前提,具体落在三处:

- 普通代码:提交前确认新增的行为有测试锁定,没有测试的行为不进主干。
- 教务解析:解析规则改动必须先写一个失败的测试,再改代码让它通过(红→绿);每所学校带 fixture 测试。
- WebView 内 JS 正则:改动必须同步通过对应的 `*WebViewContractTest`(如 `JwNeuWebViewContractTest`、`HfutPortalEams5WebViewContractTest`)。同一条解析规则会同时出现在网页注入的 JS 和 Kotlin 两侧,两边写得不一致,页面表现和导入结果就对不上——contract 测试保证「两边写的是同一条规则」。

测试体系全貌见[测试体系](Testing)。

### Commit 身份

- 用本人邮箱提交,遵守上面的 commit 格式。
- commit 尾注不加 AI 署名(如 `Co-Authored-By: ...`),保持历史干净。

## 新学校适配的额外要求

新增或修改学校适配有额外的三条:

1. **调研归档**:解析规则要能对上真实页面。你的采集包(`sleepy-adapt.zip`)就是最好的依据;提交时说明页面上哪个元素对应哪条解析规则。
2. **致谢**:凡参考了他人维护的教务/课表开源项目——参考解析思路或直接复用规则都算——会在 App 内「关于 → 开源许可」页致谢。提 PR 时列出你参考过的仓库,作者会核对补全。
3. **测试**:每所学校带 fixture 测试;红→绿流程同上。

## 行为准则

适用于本仓库全部社区空间:issue、Pull Request、Discussion。改编自 Contributor Covenant 2.0。

期望的行为:

- 对事不对人:讨论代码、协议、方案,不评价贡献者本人。
- 适配方案有分歧时摆事实——抓包、页面结构、测试结果——不比嗓门。
- 代码被指出问题就修;指出别人问题时给出可操作的改进。
- 误了事就认:道歉、修正、翻篇。

不可接受的行为:人身攻击、嘲讽、阴阳怪气;骚扰他人(公开或私信);未经同意公开他人私人信息(真实姓名、学号、邮箱、课表等);发布与项目无关的广告引流。教务数据属于个人信息,issue 附采集包先脱敏,维护者发现未脱敏附件会代为处理。

遇到违反准则的行为,按 CODE_OF_CONDUCT.md 写明的渠道私下联系维护者,投诉会被及时、公正处理,举报人隐私受保护。本仓库由个人维护,执行措施的最终解释权在维护者。

## 安全问题

**不要用公开 issue 报告安全漏洞。**只有最新发布的版本接收安全修复,先升级到最新版再报告。

报告渠道写在 SECURITY.md:邮件或 GitHub 的私下报告漏洞功能。报告里包含三项:影响的版本、复现步骤、影响评估。收到后会确认;个人项目,回复时间不承诺固定时限。

重点关注的攻击面:

- 导入解析路径的文件处理(外部打开 JSON/HTML/日历/CSV/XML 等 10 种 MIME、分享接收)。
- WebView 教务直连的 JS 注入与凭据处理(Cookie 不出设备)。
- 导出文件中的个人信息泄漏。

## License

仓库采用 GNU General Public License v3(GPL-3.0)。你可以自由运行、修改、再分发本项目;分发修改版时,整体必须同样以 GPL-3.0 发布并保留许可声明。对贡献者的含义:提交的代码与项目其余部分一体按 GPL-3.0 授权给所有下游用户,衍生作品继续沿用同一许可。

## 相关页面

- [快速上手](Quick-Start)
- [技术栈与构建](TechStack)
- [教务解析器架构](Jw-Parsers)
- [适配新学校](Adapt-New-School)
- [测试体系](Testing)

> 参考:CONTRIBUTING.md、CODE_OF_CONDUCT.md、SECURITY.md

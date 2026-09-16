# 关于页

> TL;DR:「我的」页底部的「关于」入口打开本页:看版本、手动检查更新、找作者和源码链接、提反馈,以及进入「开源许可与致谢」二级页。

## 入口与页面结构

入口在「我的」页的设置列表里,标签是「关于」(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/MineScreen.kt:125`),页面标题文案是「关于」(`app/src/main/res/values/strings.xml:610`)。

页面从上到下依次是一排信息卡(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AboutScreen.kt:240-490`):

1. 版本信息
2. 获取更新(手动检查 + 一键下载)
3. 作者
4. 开源地址
5. 反馈与建议
6. QQ 交流群(点击复制群号并拉起 QQ:mqqapi 群资料卡直拉 → show_pslg 备选 → TIM/QQ 首页 → 浏览器加群页兜底;群号始终同时复制到剪贴板)
7. 开源声明(进入二级页)
8. 自动检查更新开关

## 版本号显示

页面顶部应用名下方显示 `v{VERSION_NAME}`(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AboutScreen.kt:232`)。「版本信息」卡里显示完整细节「版本 %1$s(构建 %2$d)」,分别来自 `BuildConfig.VERSION_NAME` 和 `BuildConfig.VERSION_CODE`(`AboutScreen.kt:256`、`app/src/main/res/values/strings.xml:612`)。当前构建是 versionCode 58 / versionName 1.0.54,debug 构建在版本名后追加 `-debug`(`app/build.gradle.kts:16-17`、`app/build.gradle.kts:27`)。

更新检查时用 `VersionUtils.compare` 做语义比较:剥掉 `v` 前缀,按数字段逐位比较,所以 `v1.2.3` 和 `1.2.3-debug` 都能比(`app/src/main/java/com/lingion/sleepy/util/VersionUtils.kt:5-17`)。

## 更新检查与一键更新

检查更新调 `UpdateManager.fetchUpdateInfo`,先请求 GitHub API 的 `releases/latest`,失败后回退镜像页并从页面里提取 tag(`app/src/main/java/com/lingion/sleepy/util/UpdateManager.kt:21-23`、`UpdateManager.kt:45-48`)。下载时按设备 ABI 选资产:`app-arm64-v8a-release.apk` / `app-armeabi-v7a-release.apk` / `app-x86_64-release.apk`(`UpdateManager.kt:25-29`)。选好版本后走下载 → 安装,下载中可取消(`AboutScreen.kt:136-161`)。

「获取更新」卡的说明文案原文:「GitHub 主站不可用时,自动回退镜像下载」(`app/src/main/res/values/strings.xml:614`)。

冷启动时的自动检查由 `UpdateNotifier` 负责:同一进程只查一次,结果不写盘,用户关闭开关时不发请求(`app/src/main/java/com/lingion/sleepy/util/UpdateNotifier.kt:23-33`)。查到新版时,关于页整页底色刷一层主题色,顶部出现横幅「新版 %1$s 可用,点此查看」,点击跳 Releases tag 页(`AboutScreen.kt:194-216`、`app/src/main/res/values/strings.xml:656`);关掉「自动检查更新」开关后高亮和横幅一起消失(`AboutScreen.kt:457-490`)。

## 作者、开源地址与反馈

- 作者卡:显示「Lingion」,外链按钮打开 `https://github.com/lingion`(`app/src/main/res/values/strings.xml:630`、`AboutScreen.kt:331`)。
- 开源地址卡:显示 `github.com/lingion/sleepy`,外链按钮打开仓库主页(`app/src/main/res/values/strings.xml:632`、`AboutScreen.kt:369`)。

反馈有两条路,都在「反馈与建议」卡里:

- GitHub Issue:由 `FeedbackComposer.githubIssueUrl` 拼新 Issue 链接,预填标题、正文和 `bug_report.yml` 模板(`AboutScreen.kt:95-103`、`app/src/main/java/com/lingion/sleepy/util/FeedbackComposer.kt:31-46`)。
- 邮件:mailto 链接发到应用内置的作者反馈邮箱(地址在 App 关于页内展示),没有邮件应用时提示改用 GitHub Issue(`AboutScreen.kt:105-116`、`FeedbackComposer.kt:25`、`app/src/main/res/values/strings.xml:639`)。

两条路都会附诊断信息,只包含版本、系统版本、品牌型号、分辨率、语言、构建类型这几项,不含课表内容(`FeedbackComposer.kt:16-18`、`AboutScreen.kt:84-93`)。

## 开源许可与致谢二级页

关于页只留一行「开源声明」入口(标题 + 副题「开源许可与致谢」),正文全在独立的 `LicenseScreen` 里(`AboutScreen.kt:426-453`、`app/src/main/res/values/strings.xml:640`)。

`LicenseScreen` 从上到下分五段(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/LicenseScreen.kt:88-209`):

1. 许可证区块:说明源代码基于 GNU GPL v3.0 发布(`app/src/main/res/values/strings.xml:648`)。
2. 贡献者区块:直接向本项目提交并合入代码的开发者,当前收录 1 人(jim139129,NEU 教务导入修复)(`LicenseScreen.kt:105-120`、`LicenseScreen.kt:521-526`)。
3. 教务适配致谢导语:折叠卡,默认收起,展开后是 `about_license_body` 全文(`LicenseScreen.kt:122-163`、`app/src/main/res/values/strings.xml:641`)。
4. 跨校普适项目:9 张固定卡,不可展开,含 WakeUp 课程表、WakeupSchedule_BUPT、时光课程表 cqu.js、FlowCourse 等(`LicenseScreen.kt:313-350`)。
5. 按学校致谢:每所学校一张卡,当前 38 校,默认收起,点开后列出该校参考的全部学生维护 GitHub 项目(`LicenseScreen.kt:359-512`)。

每校卡的展开/收起状态存在 `mutableStateMapOf` 里,进出页面不重置(`LicenseScreen.kt:56`、`LicenseScreen.kt:63`)。

## 相关页面

- [我的页](Mine-Screen)
- [贡献指南](Contributing)
- [项目文档](Project-Docs)
- [版本历史](Version-History)

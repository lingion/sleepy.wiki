# 我的页

> 本文基于 v1.0.54。TL;DR:「我的」是设置中枢——一张统计卡、六个设置入口、一个桌面组件刷新按钮;版本信息和检查更新在「关于」二级页里。

路径锚点相对 `app/src/main/java/com/lingion/sleepy/`,如 `ui/screen/mine/MineScreen.kt:115` 指该文件第 115 行;资源文件写全路径。

## 页面结构

整页是一个 `LazyColumn`,四周 contentPadding 16dp,悬浮 Dock 底栏模式(nav_dock=true)下底部再追加 Dock 总高(`LocalNavExtraBottomPadding`,与今日页同款,贴底模式为 0),项间距 16dp(`ui/screen/mine/MineScreen.kt:74-79`)。从上到下四个块:

```text
┌──────────────────────────────┐
│ 我的                          │ headlineMedium
│ 管理你的课表与设置             │ bodyMedium
│                              │
│  课表数   |   课程数   |  当前周 │ StatsCard
│                              │
│ ▸ 所有课表                    │
│ ▸ 导出课表                    │
│ ▸ 提醒                        │ 设置卡(六项)
│ ▸ 外观与主题                  │
│ ▸ 通用                        │
│ ▸ 关于                        │
│                              │
│ [ ↻ 刷新所有桌面组件 ]           │ FilledTonalButton
└──────────────────────────────┘
```

标题「我的」取自 `tab_mine`,副标题「管理你的课表与设置」取自 `mine_subtitle`(`app/src/main/res/values/strings.xml:17,295`,渲染在 `ui/screen/mine/MineScreen.kt:82-96`)。Snackbar 挂在页面底部居中(`ui/screen/mine/MineScreen.kt:147`)。

## 统计卡

三格横排,中间用竖分隔线隔开(`ui/screen/mine/MineScreen.kt:152-164`):

- 课表数 = `state.tables.size`
- 课程数 = 按 `courseName` 去重后的数量——当前课表里的同名课(同门课多个节次/地点)只算一门(`ui/screen/mine/MineScreen.kt:101-102`)
- 当前周 = `state.currentWeek`(`ui/screen/mine/MineScreen.kt:103`)

数字用 headlineMedium 加粗、主题色;标签用 labelSmall(`ui/screen/mine/MineScreen.kt:168-174`)。

## 设置入口

六项在一张 `surfaceContainer` 卡片里纵向排列(`ui/screen/mine/MineScreen.kt:107-127`),顺序固定:所有课表、导出课表、提醒、外观与主题、通用、关于。每行左侧是 40dp 圆角图标底(`primaryContainer`),整行无涟漪点击(`ui/screen/mine/MineScreen.kt:178-189`);行间分隔线左侧缩进 72dp,与文字左缘平齐(`ui/screen/mine/MineScreen.kt:195`)。

点击全部走 MainActivity 的 overlay 栈——压入对应二级页,返回键一次只弹一层(`MainActivity.kt:513-520`、`MainActivity.kt:193-196`,枚举见 `MainActivity.kt:178-179`):

- **所有课表**(`all_tables`,strings.xml:50):多课表管理。
- **导出课表**(`mine_export`,strings.xml:298):备份与分享,见[导出课表](Export)。
- **提醒**(`reminder_title`,strings.xml:566):课前通知,见[通知与提醒](Notifications)。
- **外观与主题**(`mine_appearance`,strings.xml:677):主题模式、配色、字体,见[外观与主题](Appearance)。
- **通用**(`mine_general`,strings.xml:678):启动视图、课程胶囊底色等,见[通用设置](General-Settings)。**节假日设置在这里面**——「通用」页内有一行「节假日课程灰显」,点入节假日二级页(`ui/screen/mine/GeneralSettingsScreen.kt:503-510`,strings.xml:394),机制见[节假日系统](Holiday-System)。
- **关于**(`about_title`,strings.xml:610):版本信息、检查更新、反馈,见下节与[关于页与致谢](About-Page)。

## 刷新所有桌面组件

设置卡下方是一个全宽 `FilledTonalButton`,文案「刷新所有桌面组件」(`ui/screen/mine/MineScreen.kt:130-144`)。点击调用 `WidgetUpdater.notifyDataChanged(context)` 通知全部桌面组件重建数据,完成后 Snackbar 提示「已刷新全部桌面组件」(`ui/screen/mine/MineScreen.kt:134-135`,strings.xml:296-297)。桌面组件不跟手刷新时,先点它。详见[桌面组件总览](Widgets-Overview)。

## 版本信息与检查更新

「关于」页顶部居中显示应用名和 `v${BuildConfig.VERSION_NAME}`(当前 1.0.54,构建 58,`ui/screen/mine/AboutScreen.kt:226-235`、`app/build.gradle.kts:16-17`);下方「版本信息」卡展示「版本 1.0.54(构建 58)」(`ui/screen/mine/AboutScreen.kt:250-259`,strings.xml:611-612)。

检查更新的入口是「关于」页的「获取更新」按钮(`ui/screen/mine/AboutScreen.kt:290-301`):

- 点击后调 `UpdateManager.fetchUpdateInfo` 拉取 GitHub Releases 信息,按钮期间显示「正在检查更新…」(`ui/screen/mine/AboutScreen.kt:118-134`,strings.xml:613-615)。
- 已是最新:Snackbar「当前已是最新版本 v%1$s」(`ui/screen/mine/AboutScreen.kt:163-173`)。
- 有新版:弹出更新日志对话框,可直接下载 APK(带进度、可取消、失败可重试,GitHub 主站不可用时自动回退镜像),下载完发起安装(`ui/screen/mine/AboutScreen.kt:136-161`、`ui/screen/mine/AboutScreen.kt:496-506`,strings.xml:614)。
- 冷启动自动检查到新版时,「关于」页顶部出横幅、整页底色轻刷主题色;点横幅跳 Releases 对应 tag 页(`ui/screen/mine/AboutScreen.kt:194-215`、`ui/screen/mine/AboutScreen.kt:524-557`)。这行为可在页内「自动检查更新」开关里关掉,关闭后冷启动不再请求远端(`ui/screen/mine/AboutScreen.kt:457-490`,strings.xml:654-655)。

更新机制细节见[应用内更新](Update-System)。

## 相关页面

- [导航与底栏](Navigation)
- [外观与主题](Appearance)
- [通用设置](General-Settings)
- [关于页与致谢](About-Page)

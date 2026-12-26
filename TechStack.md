# 系统要求与安装包

> 确认系统版本，选择适合设备的安装包。

## 系统要求

Android 版支持 Android 8.0 及以上系统。液态玻璃的完整折射需要 Android 13 或更新版本。[官网下载](https://sleepy.is-my.app/download/) · [Android Releases](https://github.com/lingion/sleepy/releases)

iOS 版独立发布，中国大陆及其他地区均通过 App Store 安装与更新。最低系统和可用功能以商店页面和所装版本为准。[中国大陆区 App Store](https://apps.apple.com/cn/app/sleepy-%E8%AF%BE%E7%A8%8B%E8%A1%A8/id6827001840) · [其他地区 App Store](https://apps.apple.com/app/id6827001840) · [iOS 项目](https://github.com/lingion/sleepy-ios)

## 安装包选择

| 包类型 | 适用情况 |
|---|---|
| arm64-v8a | 64 位 ARM 设备 |
| armeabi-v7a | 32 位 ARM 设备 |
| x86_64 | 64 位 x86 设备或相应模拟器 |
| universal | 包含多种架构，不确定设备类型时优先选择 |

以该版本实际提供的安装包为准。不清楚设备架构时，选择 universal 可减少选错的情况。

## 正式包与测试包

正式包和测试包可能分开安装、各自保存数据。一个包中看不到另一个包的课表时，先核对安装来源与应用版本。

切换渠道、卸载或清除数据前，先导出[迁移备份](Backup-Migration)，并确认文件已保存。

## 无法安装或更新

确认系统版本和安装包类型匹配，文件下载完整，并按系统提示允许安装。覆盖安装失败时，核对包的来源和签名是否一致。

不要为解决覆盖安装问题直接卸载有数据的应用；先完成备份，再处理安装。应用内下载失败时，也可到 Releases 手动获取。

## 相关页面

- [参与贡献](Contributing)
- [反馈前的功能核对](Testing)
- [应用功能概览](Architecture)

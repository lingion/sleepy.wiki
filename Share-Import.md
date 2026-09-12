# 外部打开与分享接收

> 一句话 TL;DR:这页讲外部 app(文件管理器、邮件、其他课表 app)打开课表文件时 Sleepy 怎么接收、怎么识别格式、落到哪个页面,给普通用户和想复现这条接收路径的开发者看。本文基于 v1.0.54。

在别的 app 里点开一个 `.json` 或 `.ics` 课表文件,选 Sleepy,Sleepy 启动后自动弹「导入预览」,确认后落库。中间没有手动粘贴这一步。

## intent-filter 注册了什么

注册面是一个 `activity-alias`,名字叫 `.OpenJsonAlias`,指向 `ImportReceiverActivity`:

```xml
<activity-alias
    android:name=".OpenJsonAlias"
    android:targetActivity=".ui.screen.imports.ImportReceiverActivity"
    android:exported="true" ...>
    <intent-filter android:label="@string/app_name">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="content" />
        <data android:scheme="file" />
        ...
    </intent-filter>
</activity-alias>
```

要点(`app/src/main/AndroidManifest.xml:74-102`):

- 唯一注册的 action 是 `android.intent.action.VIEW`。`ACTION_SEND` 和 `PROCESS_TEXT` 没有注册——别的 app 点「分享」按钮走 SEND 的分享面板不会出现 Sleepy,得用「打开方式」路径。
- scheme 覆盖 `content` 和 `file` 两种。`content` 是 Scoped Storage 主路径;`file` 服务老文件管理器直传。
- MIME 共 10 个(全量清单与二进制禁注册的完整理由见[导入格式全解](Import-Formats)的「从其他应用打开」,`app/src/main/AndroidManifest.xml:86-100`)。文件管理器把 `.html` / `.ics` / `.csv` 报成对应 MIME 时,Sleepy 才会出现在「打开方式」候选里。

这套注册面有回归测试锁着。`ManifestExternalOpenFilterTest` 纯 JVM 解析 manifest XML,逐条断言 MIME 必须在、二进制必须不在、scheme 和 category 必须齐(`app/src/test/java/com/lingion/sleepy/ManifestExternalOpenFilterTest.kt:66-136`)。改 intent-filter 前先跑它。

这条注册面因 issue #6 而扩:文件管理器点 `.html` 无反应,根因是最早只注册了 `application/json` + `text/plain`(`app/src/test/java/com/lingion/sleepy/ManifestExternalOpenFilterTest.kt:11-15`)。

## 文件进来后:ImportReceiverActivity

`ImportReceiverActivity` 没有界面,只做四步(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportReceiverActivity.kt:28-78`):

1. 拿 `intent.data`,空则走静默失败。
2. 读 URI 内容。`file://` URI 在 Android 7+ 直接 `openInputStream` 会 EACCES,先复制到 `cacheDir` 再读,读完即删临时文件;`content://` URI 直接 `contentResolver.openInputStream`(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportReceiverActivity.kt:41-57`)。
3. 读出空文本 → 报 `empty`,同样静默失败。
4. 文本挂到 `MainActivity.pendingImportText`,再发一个 Intent 转投 `MainActivity`(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportReceiverActivity.kt:63-71`)。

单独拆一个 Activity 有原因:MainActivity 是 `singleTask` 启动模式,如果它自己声明 VIEW intent-filter,会撞 launchMode 边界问题(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportReceiverActivity.kt:23`)。alias 机制让「打开方式」列表里显示的仍是 Sleepy 的名字和图标。

解析或读取出错时,`finishWithError` 跳回 MainActivity 主界面,不弹任何对话框(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportReceiverActivity.kt:80-91`)。用户看到的只是「打开了 app 但没动静」,不弹错。

## 格式识别:按内容嗅探,MIME 无关

文本到达后走 `ScheduleParser.parse()`。分派按文件内容判断,与 MIME 无关——manifest 只负责把文件送进来(`app/src/main/AndroidManifest.xml:62-64`)。九个分支的完整分派表(顺序、嗅探特征、解析入口)见[导入格式全解](Import-Formats)的内容嗅探一节(`app/src/main/java/com/lingion/sleepy/data/parser/ScheduleParser.kt:109-129`)。与本页相关的两条:

- ICS 有专门分支识别东北大学的 `NEU_Wisedu2Wakeup` 导出(靠 `PRODID` 行),按教学块模型重建节次,不走通用逐事件收割(`app/src/main/java/com/lingion/sleepy/data/parser/ScheduleParser.kt:420-426`)。
- 所有格式的解析结果统一为 `ParseResult`:表名、开始日期、课程列表、节次时间表、丢弃行、表级警告(`app/src/main/java/com/lingion/sleepy/data/parser/ScheduleParser.kt:1307-1323`)。

## 导出的都能再导入

Sleepy 自己的四种导出全部能被这条接收路径吃回去:

- WakeUp 兼容 JSON:`ScheduleExporter.exportWakeUpJson()`,字段 schema 与解析端对称(`app/src/main/java/com/lingion/sleepy/data/parser/ScheduleExporter.kt:26-58`)。
- WakeUp 分享文本:`exportWakeUpShareText()`,带 `【来自Sleepy】` 前缀;解析端遇到前缀会剥掉再判别(`app/src/main/java/com/lingion/sleepy/data/parser/ScheduleExporter.kt:61-89`、`ScheduleParser.kt:105-107`)。
- ICS:`exportIcs()`,DESCRIPTION 写「第X - Y节」,解析端据此还原精确节次,不再按钟点估算(`app/src/main/java/com/lingion/sleepy/data/parser/ScheduleExporter.kt:156-163`)。
- sleepy-v1 文本:`SleepyNativeExporter.exportFile()` / `exportShareText()`,magic 行 `#sleepy-v1`(`app/src/main/java/com/lingion/sleepy/data/parser/SleepyNativeExporter.kt:14`、`49`)。

所以「导出 JSON 发给同学 → 同学用 Sleepy 打开 → 一键导入」走完一遍,节次时间表和单双周信息没丢。

## 导入后落到哪个页面

文本到达 `MainActivity` 后依次经过:

1. `AppRoot` 的 `LaunchedEffect(pendingImportText)` 把当前 tab 切到 Manage(课表管理)(`app/src/main/java/com/lingion/sleepy/MainActivity.kt:244-246`)。
2. 管理页挂载 `ImportSheet` 时读 `autoShowImportSheet = autoOnce || pendingImportText != null`,自动展开导入弹窗(`app/src/main/java/com/lingion/sleepy/MainActivity.kt:508`、`app/src/main/java/com/lingion/sleepy/ui/screen/manage/ManagementPage.kt:158`)。
3. `ImportSheet` 内部的 `LaunchedEffect(pendingImportText)` 取走文本(读完即清空),调 `buildImportPreview()` 走 `ScheduleParser.parse()`,算冲突清单,弹「导入预览」对话框(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportSheet.kt:130-144`、`1225-1275`)。
4. 预览对话框给五种应用模式:覆盖当前课表 / 创建新课表 / 仅追加不冲突 / 追加为新课表 / 连冲突一起追加(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportSheet.kt:747-755`)。
5. 「确认导入」是唯一写库点,整个导入包在一个撤回批次里,可一次撤回(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportSheet.kt:447-449`、`1290`)。
6. 落库后留在管理页,snackbar 提示「导入成功」,摘要卡就地刷新(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportSheet.kt:358-363`、`app/src/main/java/com/lingion/sleepy/MainActivity.kt:509-511`)。

弹窗、五种模式的细节见 [导入格式全解](Import-Formats)。

## 安全边界

外部文件当纯数据对待,这条接收路径上没有代码执行点:

- 解析全程是「字符串 → `CourseEntity` 数据类」的转换。HTML 用正则剥标签、只解码五个实体(`&nbsp;` `&amp;` `&lt;` `&gt;` `&quot;`)抽表格文本,不经过 WebView,不加载外部资源(`app/src/main/java/com/lingion/sleepy/data/parser/ScheduleParser.kt:1176-1203`)。
- JSON 走 kotlinx.serialization 的 lenient 配置,`ignoreUnknownKeys = true`,未知字段直接忽略(`app/src/main/java/com/lingion/sleepy/data/parser/ScheduleParser.kt:30`)。
- 二进制 MIME 不注册,从入口挡掉「把 APK 当文本读进内存」的路径(`app/src/main/AndroidManifest.xml:65-66`)。
- `file://` 路径的临时副本读完即删,不留外部文件内容在缓存(`app/src/main/java/com/lingion/sleepy/ui/screen/imports/ImportReceiverActivity.kt:45-53`)。
- 导入内容只写本 app 的 Room 数据库,不触发网络请求、不申请额外权限。
- 预览先行:写库前用户看得到课程数、冲突数、目标表名,取消则什么都不发生。解析抛异常只记录日志,页面回到主界面,不崩溃。

## 相关页面

- [导入格式全解](Import-Formats)
- [文本导入](Text-Import)
- [导出课表](Export)
- [教务系统导入总览](Jw-Import)

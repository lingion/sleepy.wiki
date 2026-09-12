# Export

> 本文基于 v1.0.54。导出系统把一张课表写成四种格式:WakeUp 兼容 JSON、分享文本、ICS 日历、sleepy-native v1。文件型格式落 `Download/Sleepy/`,纯文本走系统分享面板。

## 四种格式一览

| 格式 | 用途 | 落地形态 |
|---|---|---|
| WakeUp 兼容 JSON | 完整课表结构,WakeUp 等同类 App 可直接导入 | 文件 + 系统分享面板 |
| 分享文本 | 短文本,粘进聊天工具直接发 | 纯文本,只走分享面板,不落盘 |
| ICS 日历 | 标准 iCalendar,导入系统日历 / Google / Apple Calendar | 文件 + 系统分享面板 |
| sleepy-native v1 | 完整备份,体积最小,推荐换机迁移 | 文件 + 系统分享面板 |

界面文案取自导出页字符串资源(app/src/main/res/values/strings.xml:202-203、306-311)。JSON「可被 WakeUp 课表等同类 App 直接导入」的承诺出自 README(README.md:207-214)。

## 入口

三处入口,背后是同一套导出实现:

1. **管理页第 5 张卡**「导出当前课表」。管理页固定五张卡,顺序为导入、新建、手动添加、编辑、导出,导出卡在最后(app/src/main/java/com/lingion/sleepy/ui/screen/manage/ManagementPage.kt:119-151)。
2. **我的页**「导出课表」设置项(app/src/main/java/com/lingion/sleepy/ui/screen/mine/MineScreen.kt:117)。
3. **课表页顶栏分享按钮**,弹出 ShareScheduleSheet,复用导出页的条目视觉与导出函数(app/src/main/java/com/lingion/sleepy/ui/component/ShareScheduleSheet.kt:36-41)。

前两个入口都压在 overlay 栈的 `OverlayScreen.Export` 上(app/src/main/java/com/lingion/sleepy/MainActivity.kt:334-337、508、518)。

## 先选课表,再导出

导出页顶部是一张信息卡,显示表名、「N 门课程 · 开学 YYYY-MM-DD」。点卡片弹出课表选择对话框:

- 对话框列出全部课表,当前主页课表带「当前课表」徽标,选中项用 primaryContainer 底色加对勾高亮(app/src/main/java/com/lingion/sleepy/ui/screen/mine/ExportScreen.kt:269-328)。
- 默认导出主页当前课表;在弹窗里选过一次后就固定为所选表,主页再切课表不跟着变。
- 选表只影响导出,不改主页当前课表,也不动桌面组件跟随的表(ExportScreen.kt:92-96)。
- 导非当前表时,课程列表按需加载一次(ExportScreen.kt:100-110)。

没有任何课表时,整页居中显示「暂无可导出的课表」,四个格式条目不渲染(ExportScreen.kt:138-143,strings.xml:302)。

点任一格式立即导出,没有二次确认。

## 文件落盘

文件名模板 `sleepy_<表名>_<时间戳>.<扩展名>`,时间戳格式 `yyyyMMdd_HHmmss`,精确到秒(ExportScreen.kt:199、233、251、380-381)。三个扩展名对应三种格式:`.json`、`.ics`、`.sleepy`。

写盘路径按系统版本分流(ExportScreen.kt:394-401):

- **API 29+(Android 10 及以上)**:走 MediaStore,把文件插进公共 Downloads 的 `Sleepy/` 子目录,先以 IS_PENDING 状态写入、写完转正。不需要申请存储权限(ExportScreen.kt:423-451)。
- **API 26-28**:MediaStore.Downloads 这族 API 到 29 才存在,旧系统把文件写进应用 cache 的 `exports/` 目录,再经 FileProvider 生成 content:// Uri 交给分享面板(ExportScreen.kt:453-468)。

写盘成功后同时发生两件事:系统分享面板弹出,Snack 显示「已保存到 Download/Sleepy/<文件名>」(ExportScreen.kt:408-417,strings.xml:313)。这条 Snack 两条路径都弹——Android 8/9 上文件实际在应用 cache,提示文案照旧。写盘失败 Snack「导出失败,请重试」(strings.xml:315)。分享文本不落盘,只拉起分享面板,Snack「已调起分享面板」(ExportScreen.kt:471-484,strings.xml:314)。

`.sleepy` 文件的 MIME 标成 `text/plain`(ExportScreen.kt:252)。

## WakeUp 兼容 JSON

顶层四个字段(app/src/main/java/com/lingion/sleepy/data/parser/ScheduleExporter.kt:44-55):

```json
{
    "name": "表名",
    "startDate": "2026-03-02",
    "tableInfo": {
        "name": "表名",
        "startDate": "2026-03-02",
        "maxWeek": 20,
        "nodesPerDay": 12,
        "time": "[{\"node\":1,\"start\":\"08:00\",\"end\":\"08:45\"}]"
    },
    "courses": []
}
```

`time` 就是应用内部作息 JSON 原文。每个课程对象 10 个字段:`name / teacher / position / day / startNode / step / startWeek / endWeek / type / color`(ScheduleExporter.kt:29-41)。`type` 取值 0 每周、1 单周、2 双周、3 指定周次(单双周判定见 ScheduleExporter.kt:107-110)。输出带 4 空格缩进的 pretty-print(ScheduleExporter.kt:20-23)。`tableInfo.time` 原样往返,13 节课表的作息不会缩水(app/src/test/java/com/lingion/sleepy/data/parser/ExportNodesRoundTripTest.kt:52-60)。

## 分享文本

结构 = 固定前缀 + URL 编码 JSON(ScheduleExporter.kt:61-89):

```
【来自Sleepy】
课程分享：

{"name": "表名", "startDate": "2026-03-02", "courseDetailJson": "%5B%0A%7B%22name%22..."}
```

前缀三行写死为 `【来自Sleepy】\n课程分享：\n\n`。`courseDetailJson` 的值是一个 URL 编码(UTF-8)后的 JSON 数组,解码后就是上面 JSON 格式里 `courses` 数组的同款 10 字段课程对象。

别的 App 能不能解析这条文本?README 只给 JSON 挂了「可被 WakeUp 课表等同类 App 直接导入」的承诺;分享文本一行只写「短文本格式(URL 编码 JSON),可粘贴到任何聊天工具」(README.md:209-210),没承诺 WakeUp 原版能直接吃 `【来自Sleepy】` 开头的文本。反向没问题:WakeUp 的分享文本(`【来自WakeUp课程表】` 开头)是 Sleepy 的七种导入格式之一(README.md:169)。Sleepy 解析端不挑前缀,从第一个 `{` 开始读 JSON,所以自家分享文本粘回来也能导(ScheduleParser.kt:104-107、229-233)。

## ICS 日历

标准 iCalendar 2.0 文本,`BEGIN:VCALENDAR` 后头五行:`VERSION:2.0`、`PRODID:-//Sleepy//课程表//ZH`、`CALSCALE:GREGORIAN`、`METHOD:PUBLISH`、`X-WR-CALNAME:<表名>`(ScheduleExporter.kt:94-99)。每门课一个 VEVENT:

- 开学日先归一到周一再推算日期,保证 `day=1` 恒对应周一(ScheduleExporter.kt:101-104)。
- 重复规则 `RRULE:FREQ=WEEKLY;BYDAY=MO…SU`,单双周课加 `INTERVAL=2`,结束写 `UNTIL=<末周日期>T235959Z`(ScheduleExporter.kt:135-153)。
- 单双周课的起止周奇偶对不上、一个实际发生周都没有时,整门课跳过,不生成错误事件(ScheduleExporter.kt:107-114)。
- 上课时间:开了自定义时间的课用自身时间,其余按节次表反查第 startNode 节开始、第 startNode+step-1 节结束(ScheduleExporter.kt:122-130)。
- `DESCRIPTION` 写「第X - Y节」加教室、教师,靠它恢复节次,导入端不用按钟点反估(ScheduleExporter.kt:156-163)。
- `SUMMARY` / `LOCATION` 做转义:反斜杠、逗号、分号、换行(ScheduleExporter.kt:170-171)。

## sleepy-native v1

Sleepy 自己的格式,纯文本、行式竖线分列。文件形态长这样(形状示意,chk 值以实际计算为准):

```
#sleepy-v1
T软件工程2026春|2026-03-02|20|12|n=2
Nd
C高等数学A|1|1-2|1-16|张三|A101|1|||
C数据结构|2|3-4|2-16双|王五|C302|#388E3C|||
z|chk=crc32:xxxxxxxx
```

行族五种(app/src/main/java/com/lingion/sleepy/data/parser/SleepyNativeExporter.kt:40-86):

| 行 | 内容 |
|---|---|
| `#sleepy-v1` | magic 行,`v` 后的数字就是格式版本号 |
| `T` | 表头:表名、开学日(归一到周一)、最大周数、每天节数、`n=<课程行计数>` |
| `Nd` 或 `N<节号>` | 作息。`Nd` 一行折叠 12 节冻结预设;不等于预设时逐节写 `N<节号>\|HH:mm\|HH:mm` |
| `C` | 课程行,恒 10 列,可选第 11 列 |
| `z` | `z\|chk=crc32:<8 位小写 hex>`,文件形态必有 |

C 行 10 列依次为:课名、星期(1-7,周一=1)、节次(`S-E`)、周次(`S-E` / `S-E单` / `S-E双` / `S-E定`)、教师、教室、颜色、备注、自定义时间(`HH:mm-HH:mm` 或空)、分组 token(SleepyNativeExporter.kt:125-146)。颜色四写法:调色板 9 色走索引 1-9、普通色 `#RRGGBB`、带透明度 `#AARRGGBB`、空 = 自动色(app/src/main/java/com/lingion/sleepy/data/parser/SleepyNativeFormat.kt:93-137)。字段内 8 个保留字符(`\ | " ` 换行 ` 制表符 < { (`)做反斜杠转义(SleepyNativeFormat.kt:48-87)。第 11 列 = 课程别名,只在非空时写,文件形状与旧文件完全一致(SleepyNativeExporter.kt:141-144)。

节次时间覆盖边缘槽位:`Nd` 折叠的冻结预设从第 1 节 08:00-08:45 一直排到第 12 节 21:45-22:30,晚课槽位包含在内(SleepyNativeFormat.kt:236-249)。作息与预设逐值一致才写 `Nd`;稀疏作息(比如只声明第 1、12、13 节三个锚点)逐节写 N 行,节号原样保留。导入端每天节数取 T 行声明,未声明时取 max(12, N 行最大节号),课程到达 13 节就承认 13 节(app/src/main/java/com/lingion/sleepy/data/parser/SleepyNativeParser.kt:187-188)。

版本字段的处理:导入只认 v1;magic 显示 v2 及以上直接拒绝,报「文件由新版 Sleepy 导出(vN),请升级 Sleepy 后导入」,不做静默有损导入(app/src/main/java/com/lingion/sleepy/data/parser/ScheduleParser.kt:112-114)。magic 识别宽容:前 32 个非空行内命中即可,容忍全角井号、引用/空白前缀、尾随标点、大小写(SleepyNativeFormat.kt:23-43)。

`z|chk` 校验覆盖 magic 行到 z 行之前的全部字节,校验不符只加警告「文件可能被截断或修改」,不拒导入(SleepyNativeParser.kt:157-176)。分享形态没有 chk,改用 `<<<SLEEPY-BEGIN>>>` / `<<<SLEEPY-END>>>` 包裹,前缀同样是 `【来自Sleepy】`(SleepyNativeExporter.kt:28-38)。导出页的 sleepy-native 条目走文件形态(带 chk,落 Downloads);课表页顶栏分享弹窗的同名条目走分享形态(ExportScreen.kt:243-263,ShareScheduleSheet.kt:130-148)。

### 往返无损靠什么锁住

单元测试矩阵在 app/src/test/java/com/lingion/sleepy/data/parser/ 下:

| 测试 | 锁什么 |
|---|---|
| `SleepyNativeExporterTest` | 字段级往返(10 门课示例逐字段断言)、字节级往返 `export(parse(export(T))) == export(T)`、同名异组强制 token、Nd 折叠、chk、调色板 |
| `ExportImportRoundTripTest` | WakeUp 分享文本 / JSON / ICS 三路导出后用 ScheduleParser 回读,课程数与字段一致 |
| `ExportNodesRoundTripTest` | 13 节课表(稀疏作息锚点 1/12/13)三种格式往返后 nodesPerDay 仍是 13,timeJson 不缩水 |
| `WakeUpShareNodesLosslessTest` / `ParseNodesLosslessTest` | 没有作息块时,nodesPerDay 取课程实际到达的最大节 |
| `SleepyNativeAliasTest` | 第 11 列别名可选,缺列按空处理,旧文件零破坏 |
| `SleepyNativeFormatTest` / `SleepyNativeParserTest` | magic 识别、转义往返、调色板、周次五形态、三态处置 |
| `SleepyNativeDispatchTest` | 原生格式与其他六路判别互不劫持的回归矩阵 |

## 格式演进:只增不删

老格式永远能导、也能导回来,这条纪律在代码里的落点:

- 导入侧 7 种格式全保留,README 写明「旧版 WakeUp 分享文本仍可继续导入」(README.md:216)。
- sleepy-v1 加新字段只走可选列。课程别名(issue #26)作为第 11 列加入,导出仅在非空时写,导入读到就取、缺列给空,注释明确「向后兼容既有 v1 文件,零破坏」(SleepyNativeParser.kt:389)。
- 解析器只加宽容不收窄:老文本格式的裸作息行(无 TIME 标识、混排在课程行前面)仍然识别(ScheduleParser.kt:802、822);WakeUp JSON 同时接受带 `courseDetailJson` 的分享形态和直接带 `courses` 数组的简化形态(ScheduleParser.kt:229-243)。
- 版本向上留闸门:v2+ 文件明确报错请升级,拒绝「尽力导入但丢掉新字段」的静默降级(ScheduleParser.kt:112-114)。

## 相关页面

- [管理页](Manage-Screen) — 导出卡片所在页,含导入五卡布局
- [我的页](Mine-Screen) — 「导出课表」设置项入口
- [导入格式全解](Import-Formats) — 导出的另一端:七种格式怎么被识别和解析

> 源码:app/src/main/java/com/lingion/sleepy/data/parser/ScheduleExporter.kt · SleepyNativeExporter.kt · SleepyNativeFormat.kt · SleepyNativeParser.kt;app/src/main/java/com/lingion/sleepy/ui/screen/mine/ExportScreen.kt;app/src/main/java/com/lingion/sleepy/ui/component/ShareScheduleSheet.kt

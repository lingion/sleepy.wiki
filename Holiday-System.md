# 节假日系统

> 本文基于 v1.0.54。一句话 TL;DR:这页讲 Sleepy 怎么把法定节假日和周末的课程变灰——数据从哪来、灰显怎么判定、补班日怎么豁免、怎么自己改日期。给用户查设置,给贡献者改代码。

## 数据从哪来

没有内置节假日 JSON。数据走网络:

```text
GET https://unpkg.com/holiday-calendar/data/CN/{year}.json
```

返回长这样(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:15-16`):

```json
{"year":2025,"region":"CN","dates":[{"date":"2025-01-01","name":"元旦","type":"public_holiday"}]}
```

上游数据仓库是 gitcode.com/zy-mayong/publicHoliday,MIT 协议(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:18`)。设置页「数据源」一行展示的就是 `unpkg.com/holiday-calendar · CN`(`app/src/main/res/values/strings.xml:384`)。

取数走三级缓存:内存 → 磁盘 → 网络(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:104-117`)。磁盘缓存写进 `sleepy_prefs` 这个 SharedPreferences,key 为 `holiday_entries_{year}`,外加一个 `_loaded` 标记(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:44-47`)。拉成功一次就落盘,进程重启仍有效;空年份也算已缓存,避免每次启动都重复请求(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:51-52`)。网络失败不落盘,失败标记只在内存里,下次调用会再试(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:111-115`)。请求超时连接和读取各 5 秒,User-Agent 是 `Sleepy/holiday`(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:32-33`、`136`)。

App 冷启动时后台预取当前年和明年两年的数据(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:192-195`,调用点在 `app/src/main/java/com/lingion/sleepy/SleepyApp.kt:63-65`)。设置页数据源卡行尾的刷新图标强制绕过内存和磁盘缓存重新拉(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:123-127`);加载期间图标位换成 18dp 转圈占位,行高不动(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:236-253`)。

设置页可以翻年份,范围 2005 到 2049,越界按钮置灰(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:82-83`、`190-207`)。这个范围只限制 UI,数据源那边没有对应约束。

## 灰显怎么判定

### 三个开关

全部默认开启(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:538-539`、`546-547`、`563-564`),文案取自项目字符串(`app/src/main/res/values/strings.xml:379-401`):

| 开关 | 副标题 | 作用 |
|---|---|---|
| 法定节假日课程灰显 | 法定节假日(如国庆、春节)当天的课程显示为灰色 | 节假日当天灰 |
| 周末课程灰显 | 自动将周六、周日的课程显示为灰色 | 周末灰 |
| 忽略补班日 | 开启周末灰显时,补班的周六、周日不灰显 | 补班豁免 |

### 判定流程

入口是 `shouldGrey(ctx, date)`(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:80-96`):取该年网络条目,与用户覆盖段合并,拆成节假日集合和补班日集合,交给纯函数 `decideGrey`(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:202-219`)。规则三行:

1. 节假日灰显开,且日期在节假日集合 → 灰。
2. 周末灰显开,且是周六或周日(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:75-77`):补班豁免开着且该日在补班日集合 → 不灰;否则灰。
3. 其余一律不灰。

补班日集合只在「周末灰显」和「忽略补班日」同时开启时才参与判定(`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt:85-87`)。任何一个关掉,补班的周末就跟普通周末一样灰。

顺带说清一个边界:周末灰显是纯本地判定,不需要任何数据。节假日灰显依赖该年数据拉到或已有缓存,没网又没缓存时那部分不灰,周末照常灰。两条路径都在 `decideGrey` 里,互不牵连。

### 灰显长什么样

样式两档:「灰色」和「灰色加删除线」(`app/src/main/res/values/strings.xml:398-399`),存为字符串 `"grey"` / `"strikethrough"`,默认 `"grey"`(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:554-555`),`setHolidayStyle` 用 require 拒绝其他值(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:557-558`)。灰色的实现是色块和文字都叠 `SleepyTheme.Alpha.inactive` 透明度(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:464-465`);选删除线则在此基础上给课程名加 `LineThrough`(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:466-467`)。

课表页里所有课程呈现位置都吃这套:网格课卡、日期表头、分栏视图、卡片视图(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:224`、`330`、`369`、`534-539`、`865`),冲突簇整簇跟着灰(`app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt:307-331`,取色在 `app/src/main/java/com/lingion/sleepy/ui/component/ConflictCard.kt:534`、`985-988`)。

计算时机:每次翻到一周,对周一到周日逐天调 `shouldGrey`,命中进 `greyDays` 集合,随开学日期和翻页重算(`app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt:242-254`)。

## 用户自定义

### 段模型

节假日以「段」为单位管理。`HolidayRange` 含名称、起止日期、类型和 `sourceKey`(`app/src/main/java/com/lingion/sleepy/util/HolidayRange.kt:10-18`)。类型三种:`public_holiday`(法定节假日)、`transfer_workday`(补班日)、`removed`(哨兵,表示「删掉某个网络段」,`app/src/main/java/com/lingion/sleepy/util/HolidayRange.kt:23`)。

网络返回的是逐日条目,展示前先聚合:名称和类型相同且日期连续的合并成一段(`app/src/main/java/com/lingion/sleepy/util/HolidayRange.kt:38-50`)。国庆七天在列表里是一行「10/1 – 10/7」。

### 覆盖机制

用户段和网络段在 `mergeSegments` 里合并(`app/src/main/java/com/lingion/sleepy/util/HolidayRange.kt:63-83`),`sourceKey` 是挂接点,格式 `"holiday:<首日>"` 或 `"workday:<首日>"`:

- 编辑网络段:保存时按该键整段替换(`app/src/main/java/com/lingion/sleepy/util/HolidayRange.kt:70-74`,键的生成在 `app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:407-415`)。
- 删除网络段:写一条 `type=removed` 的覆盖挂上去,原段从列表消失,进「已删除」区块(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:116-129`);点「恢复」移除这条覆盖,网络段回来(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:131-135`)。
- 纯新增:`sourceKey` 为 null,直接追加,添加时预填当年 1 月 1 日(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:359-377`)。

同一个 `sourceKey` 被覆盖两次,后保存的赢(`app/src/main/java/com/lingion/sleepy/util/HolidayRange.kt:71-74`)。覆盖变化后页面基于已缓存的网络数据即时重合并,不重新走网络(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:324`)。

列表里的标记:自定义段带「自定义」badge,补班段带「补班」badge(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:455-476`,文案 `app/src/main/res/values/strings.xml:393`、`413`)。行点击进编辑弹窗,弹窗有开始日期、结束日期、名称、类型四个输入项;编辑态弹窗带「删除」按钮,恢复入口统一收敛到列表页的「已删除」区块,弹窗内不重复放(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:599-612`)。编辑弹窗校验起止日期,结束早于开始就禁用保存,提示「日期无效或结束早于开始」(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:549-551`、`592-598`)。

设置页下半段把合并结果分成最多三个区块,有内容才渲染(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:326-357`):

1. **法定节假日**:`type=public_holiday` 的生效段。
2. **补班日**:`type=transfer_workday` 的生效段。
3. **已删除**:被 `removed` 覆盖挂住的网络段,行尾一枚「恢复」按钮(`secondaryContainer` 色块),点击移除覆盖、网络段回到上面区块(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:484-527`)。区块空时不出现。

两个数据区块共用同一张列表卡,每行从左到右是名称(没填名称退化为起始日期)、「自定义」badge(仅用户段)、补班 badge、起止日期——单日 `M/d`,跨日 `M/d – M/d`(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:417-423`,日期格式化在 `app/src/main/java/com/lingion/sleepy/util/DateUtils.kt:113-115`)。区块列表下方是全宽的「添加自定义日期」按钮(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt:359-377`)。

### 存储

覆盖段以 JSON 存在 SharedPreferences 的 `KEY_HOLIDAY_OVERRIDES`,由 `HolidayRangeOps.encodeOverrides` / `decodeOverrides` 编解码(`app/src/main/java/com/lingion/sleepy/util/HolidayRange.kt:100-135`,`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:573-577`)。读取容错逐条进行:坏行跳过、`start > end` 跳过、类型不在白名单跳过;整个 JSON 坏掉就返回空列表,不会崩(`app/src/main/java/com/lingion/sleepy/util/HolidayRange.kt:117-135`)。

## 与今日页、桌面组件、提醒的联动

现状是:没有联动。灰显只在课表页生效。

- 今日页:`app/src/main/java/com/lingion/sleepy/ui/screen/today/TodayScreen.kt` 不引用 `HolidayManager` / `shouldGrey`。
- 桌面组件:`app/src/main/java/com/lingion/sleepy/widget/` 全目录无节假日引用。
- 提醒:课前提醒与流体云(`app/src/main/java/com/lingion/sleepy/widget/notification/CourseNotificationScheduler.kt`、`FluidCloudService.kt`)不读节假日数据,法定假日照常推送。

想清静,得去提醒设置里手动处理。数据预取挂在 App 启动,失败静默(`app/src/main/java/com/lingion/sleepy/SleepyApp.kt:63-65`),不拖慢启动。

入口在「我的」→ 通用设置 →「节假日课程灰显」行(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/GeneralSettingsScreen.kt:495-518`),经 MainActivity overlay 压栈进入二级页(`app/src/main/java/com/lingion/sleepy/MainActivity.kt:320`、`330`)。二级页标题「节假日与补班日」(`app/src/main/res/values/strings.xml:382`),按「法定节假日」「补班日」两个区块列段(`app/src/main/res/values/strings.xml:391-392`),数据获取失败会在数据源卡底部提示「节假日和补班日数据获取失败,请检查网络后重试」(`app/src/main/res/values/strings.xml:385`)。

## 测试

两套单测都在 `app/src/test/java/com/lingion/sleepy/util/`,跑 `./gradlew test` 验证:

- `HolidayManagerTest.kt`,6 个用例:四个开关组合(节假日开关、周末开关、补班豁免、普通工作日不误灰)+ JSON 解析的排序与坏行容错。
- `HolidayRangeTest.kt`,12 个用例:段聚合(连续合并、断档拆分、空列表)、`sourceKey` 替换与删除、补班键只杀补班段、同键二次覆盖后者赢、逐日展开、JSON 往返、垃圾输入容错、id 唯一性。

## 相关页面

- [课表页总览](Schedule-Screen)
- [周视图](Week-View)
- [网格视图](Grid-View)
- [桌面组件总览](Widgets-Overview)

> 源码:`app/src/main/java/com/lingion/sleepy/util/HolidayManager.kt` · `app/src/main/java/com/lingion/sleepy/util/HolidayRange.kt` · `app/src/main/java/com/lingion/sleepy/ui/screen/mine/HolidaySettingsScreen.kt` · `app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt` · `app/src/main/java/com/lingion/sleepy/ui/screen/schedule/ScheduleScreen.kt` · `app/src/main/java/com/lingion/sleepy/ui/component/CourseTableView.kt` · `app/src/main/java/com/lingion/sleepy/ui/component/ConflictCard.kt`

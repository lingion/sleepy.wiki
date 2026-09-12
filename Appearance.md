# 外观与主题

> 一句话 TL;DR:Sleepy 的主题系统怎么用:5 套预设、Material You 动态取色、自定义主题编辑器,以及主题色如何传导到课程色和桌面组件。给想换配色的用户和想改主题代码的贡献者。

## 入口与页面结构

入口在「我的」页,条目名「外观与主题」(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/MineScreen.kt:121`)。页面从上到下三块:分组头「主题色彩」、主题卡片网格、深浅模式三态分段控件(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:111-195`)。课程显示、桌面组件相关的设置已迁去通用设置页,这一页只管颜色(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:64`)。

主题选择持久化在 SharedPreferences 的 `theme_key`(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:45`),自定义主题的 key 带 `custom:` 前缀加 UUID(`app/src/main/java/com/lingion/sleepy/ui/theme/ThemePresets.kt:34`)。卡片选中态只用底色层级和对勾表达,无描边(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:240-241`)。

## 主题预设清单

5 套静态预设,外加 1 套特殊的「跟随系统」(`app/src/main/java/com/lingion/sleepy/ui/theme/ThemePresets.kt:8`):

| 名称 | key | 风格 |
|------|-----|------|
| 淡紫 | `default` | 默认色 |
| 春绿 | `spring` | 抹茶/植物 |
| 海蓝 | `ocean` | 沉静冷调 |
| 蜜桃粉 | `peach` | 暖橙 |
| 石板灰 | `slate` | 中性冷淡 |

名字来自字符串资源 `theme_name_default` 至 `theme_name_slate`(`app/src/main/res/values/strings.xml:657-661`),清单本体是 `ThemePresets.all`(`app/src/main/java/com/lingion/sleepy/ui/theme/ThemePresets.kt:372`)。

每套预设携带 light/dark 一对完整的 `WakeUpColorScheme`,每个 scheme 30 个颜色角色:primary/secondary/tertiary 三族各 4 个、background 与 surfaceContainer 五档等表面系 11 个、outline 系 3 个、error 族 4 个(`app/src/main/java/com/lingion/sleepy/ui/theme/Theme.kt:39-75`)。取值来自 Material 3 官方 tonal palette 推荐值(`app/src/main/java/com/lingion/sleepy/ui/theme/ThemePresets.kt:10`)。

预设卡上摆三个色块,对应该主题的 primary/secondary/tertiary;取 light 还是 dark 按当前页面深浅判定,判据是背景红通道是否小于 0.5(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:262-266`)。

## 深浅模式

外观模式是三选一的分段控件:深浅色跟随系统 / 浅色 / 深色,文案在 `theme_mode_system`、`theme_mode_light`、`theme_mode_dark`(`app/src/main/res/values/strings.xml:681-683`),取值存 `theme_mode`(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:79-81`)。

实际判定在 `isDarkMode`:dark 返回 true,light 返回 false,system 跟随系统传入值;旧版本的布尔开关 `KEY_DARK` 在没有三态记录时仍然生效(`app/src/main/java/com/lingion/sleepy/util/AppPrefs.kt:95-105`)。MainActivity 每次把这个值喂给 `SleepyThemeProvider` 的 `darkTheme` 参数(`app/src/main/java/com/lingion/sleepy/MainActivity.kt:115-121`)。

系统栏图标跟着深浅联动。`enableEdgeToEdge` 是一次性 API,主题深浅一变就重调 `SystemBarStyle`,避免浅色页面配出一排白色状态栏图标(`app/src/main/java/com/lingion/sleepy/ui/theme/Theme.kt:526-541`)。

## 跟随系统(Material You 动态取色)

网格上方第一张卡是「跟随系统」,描述「Material You 动态取色(Android 12+)」(`app/src/main/res/values/strings.xml:417-418`)。选中后 themeKey 写入 `system`(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:120`)。

App 端在 Android 12(API 31)及以上走 `dynamicDarkColorScheme` / `dynamicLightColorScheme`,壁纸换色即跟随;低版本降级默认淡紫(`app/src/main/java/com/lingion/sleepy/ui/theme/Theme.kt:397,450-455`)。动态 scheme 的 30 个角色逐个抄进 `WakeUpColorScheme`,课程色探针退回固定的一对值(`app/src/main/java/com/lingion/sleepy/ui/theme/Theme.kt:456-489`)。

## 自定义主题

### 存什么

存储在 SharedPreferences,文件名和键都叫 `custom_themes`,内容是一个 JSON 数组(`app/src/main/java/com/lingion/sleepy/data/CustomThemeStore.kt:49-53`)。不进 Room,文件头注释给出的理由是「主题配置不是结构化业务数据」(`app/src/main/java/com/lingion/sleepy/data/CustomThemeStore.kt:17`)。

每个主题存 8 个字段(`app/src/main/java/com/lingion/sleepy/data/CustomThemeStore.kt:23-37`):

| 字段 | 含义 |
|------|------|
| `id` | UUID,唯一键 |
| `name` | 显示名,默认「主题 N」(`app/src/main/res/values/strings.xml:687`) |
| `primary` | 主交互色种子,`#RRGGBB` |
| `secondary` | 次级强调种子 |
| `tertiary` | 第三强调种子 |
| `surfaceHue` | 表面中性色色相,0-360 |
| `surfaceChroma` | 表面饱和度倾向,推荐 4-12 |
| `createdAt` | 创建时间戳 |

只存种子,最终颜色一概不存。深浅两套 scheme 由派生引擎同源生成,同一份 surfaceHue/surfaceChroma 在两种模式下各自成立(`app/src/main/java/com/lingion/sleepy/data/CustomThemeStore.kt:11-21`)。

解析带容错:整段 JSON 损坏返回空列表,缺 id 的坏行跳过,缺 surfaceHue 等可选字段落到默认值紫相 265、chroma 8(`app/src/main/java/com/lingion/sleepy/data/CustomThemeStore.kt:44-46,81-108`)。

### 编辑器能改什么

网格末尾的虚线圆圈加号是「新建主题」入口,固定排在整个网格最后(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:129-135,291-304`)。加号卡是 96dp 高的透明点击区,中心画 40dp 虚线圆圈(`PathEffect.dashPathEffect`,6dp 实线 5dp 空),描边 1.5dp 取 `onSurface`(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:291-334`)。网格单元顺序固定:5 张预设卡 → 自定义主题卡 → 加号,`chunked(2)` 分两列,列间行间 12dp,单数行末补等宽空位(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:130-164`)。已有主题卡右侧的铅笔图标进微调(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:373-380`)。

编辑器三个动作(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/CustomThemeEditorScreen.kt:156-177`):

- **随机生成**:三个种子色相均匀随机,primary 给高饱和(S 0.70 / V 0.55),表面 chroma 在 4-12 间随机(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/CustomThemeEditorScreen.kt:438-450`)。不合适再点一次。
- **选主色生成整套**:选一个主色,secondary 取色相 +40°、tertiary 取 -40°(M3 邻近色,同氛围内拉开间隔避开互补色刺眼),表面色相跟主色走,chroma 回 8(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/CustomThemeEditorScreen.kt:276-282`)。
- **逐角色手选**:展开后四个槽位独立设色。

四个槽位与影响范围(`app/src/main/res/values/strings.xml:694-701`):

| 槽位 | 影响范围 |
|------|----------|
| 主交互色 | 按钮、选中态、当前周胶囊、链接色 |
| 次级强调 | 芯片、次级容器底色 |
| 第三强调 | 节次 chip 等点缀 |
| 表面中性色 | 背景与卡片底色倾向 |

表面中性色选完只取色相,饱和度钳回 4-12(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/CustomThemeEditorScreen.kt:269-274`)。预览是一张迷你课表:顶栏条、第 8 周胶囊、「高等数学 教一 302」课程卡,用草稿实时派生渲染,深浅跟随当前页面(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/CustomThemeEditorScreen.kt:371-433`)。

改动只进内存草稿,点「保存」才落盘(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/CustomThemeEditorScreen.kt:64-65`)。保存时草稿 id 为空则生成 UUID,经 `onSaved` 回调写入 `CustomThemeStore`,同 id 原位替换(`app/src/main/java/com/lingion/sleepy/data/CustomThemeStore.kt:111-114`)。返回键或返回图标直接弃稿,什么都不写;编辑器自带 `BackHandler`,系统返回手势先关编辑器回外观页,不会把整个外观页弹掉(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/CustomThemeEditorScreen.kt:81-84`)。删除入口只在微调既有主题时出现,先弹确认框;删掉的若正是当前应用主题,themeKey 写回 `default` 并刷新桌面组件(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:213-220`)。确认框文案:「删除后使用该主题的页面与桌面组件将回落到默认主题『淡紫』。」(`app/src/main/res/values/strings.xml:706`)

### 派生算法

`CustomSchemeDeriver` 用色相旋转模板法,纯 JVM 实现(`app/src/main/java/com/lingion/sleepy/ui/theme/CustomSchemeDeriver.kt:8-32`),五步:

1. 结构基底取默认模板 LightScheme/DarkScheme,深浅各一套。
2. 有色相的角色族(primary/secondary/tertiary 及各自 container)保留模板角色的 S/V(饱和度/明度),只把色相 H 换成种子色相(`app/src/main/java/com/lingion/sleepy/ui/theme/CustomSchemeDeriver.kt:96-101`)。模板角色本身近中性(S < 0.02)时直接照抄,色相替换对它无意义。
3. 表面族(background/surface/surfaceContainer 五档/outline 系等)拿模板的明度 V,色相与饱和度换成 surfaceHue/surfaceChroma;chroma 上限 48,超过就不再"中性"(`app/src/main/java/com/lingion/sleepy/ui/theme/CustomSchemeDeriver.kt:104-107,35`)。
4. error 族与 scrim 是语义色,固定照抄模板(`app/src/main/java/com/lingion/sleepy/ui/theme/CustomSchemeDeriver.kt:82-85`)。
5. onPrimary/onSecondary/onTertiary 按派生底色亮度自适应:加权亮度低于 0.5 配白字,否则黑字(`app/src/main/java/com/lingion/sleepy/ui/theme/CustomSchemeDeriver.kt:110-111`)。

HSV 转换是纯 Kotlin 手写。`android.graphics.Color` 的 HSV 方法在 JVM 单测里是 stub(全返 0),仓库又没有 Robolectric,引擎必须绕开它(`app/src/main/java/com/lingion/sleepy/ui/theme/CustomSchemeDeriver.kt:28-30`)。种子 hex 解析失败或无色相时,回落到模板同角色的色相(`app/src/main/java/com/lingion/sleepy/ui/theme/CustomSchemeDeriver.kt:116-125`)。

App 与 widget 调同一个派生函数。自定义主题 id 读不到(已删)时双端一致回落默认淡紫,App 端拿一份固定种子硬派生出这套默认 scheme(`app/src/main/java/com/lingion/sleepy/ui/theme/Theme.kt:398-406`)。

## 主题如何影响课程色与桌面组件

### 课程色

课程底色有独立的一套逻辑,默认不走主题调色板:`CourseColorUtil` 按 groupId 的哈希乘黄金角 137.508° 撒色相,同门课永远同色(`app/src/main/java/com/lingion/sleepy/util/CourseColorUtil.kt:29-54`)。决策树三层:用户手动设过色直接用;勾了 colorless 用中性灰;其余黄金角(`app/src/main/java/com/lingion/sleepy/util/CourseColorUtil.kt:15-18`)。

主题从这里进两个口:

- colorless 灰底取自 `WakeUpColorScheme.surfaceVariant`,换主题灰底跟着变(`app/src/main/java/com/lingion/sleepy/util/CourseColorUtil.kt:157-158`)。
- 饱和度/亮度档位由明暗探针决定。探针读 `CoursePalette.primary` 的亮度,亮色 0xFFEADDFF、暗色 0xFF4F378B(`app/src/main/java/com/lingion/sleepy/ui/theme/Theme.kt:159-170`);亮色模式课程色 S=0.55 / L=0.82,暗色模式 S=0.40 / L=0.28(`app/src/main/java/com/lingion/sleepy/util/CourseColorUtil.kt:35-45,170-172`)。

### 桌面组件

widget 渲染统一走 `resolveSchemePublic`,三分支与 App 端同构:system 在 API 31+ 走动态取色;`custom:` 前缀读 CustomThemeStore 后调同一个 `CustomSchemeDeriver`;其余按预设 key 取 light/dark(`app/src/main/java/com/lingion/sleepy/widget/WidgetContent.kt:82-130`)。课前提醒通知的配色也复用它(`app/src/main/java/com/lingion/sleepy/widget/notification/FluidCloudService.kt:109-113`)。

外观页里任何一次选主题或切深浅,立即触发 `WidgetUpdater.notifyDataChanged` 刷桌面组件,不等下一次周期刷新(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:85-89`)。编辑既有自定义主题后,若它正被应用,保存动作同样触发刷新(`app/src/main/java/com/lingion/sleepy/ui/screen/mine/AppearanceScreen.kt:210-212`)。

## 相关页面

- [我的页](Mine-Screen)
- [今日页](Today-Screen)
- [技术栈与构建](TechStack)

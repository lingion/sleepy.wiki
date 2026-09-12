# 拼音搜索

> 一句话 TL;DR:学校选择页支持拼音首字母搜校——输「ahdx」能搜到「安徽大学」。这页讲匹配算法怎么实现、在哪个搜索框生效、性能与测试。

## 在哪生效

仓库内只有一个搜索框用拼音匹配:**学校选择页**(教务直连导入的第一步)。它列出 assets/schools.json 里的 185 所学校(`app/src/main/assets/schools.json`),顶部搜索框输入时实时过滤:

```kotlin
// app/src/main/java/com/lingion/sleepy/ui/screen/imports/SchoolSelectScreen.kt:142
val matched = schools.filter { PinyinMatcher.match(it.name, it.sortKey, query, it.aliases) }
```

课程搜索、其他列表没有接拼音匹配——`PinyinMatcher` 在 `app/src/main/java` 下的调用点仅 SchoolSelectScreen 一处(grep 全仓确认)。

匹配四路并查,命中任一即通过(`app/src/main/java/com/lingion/sleepy/util/PinyinMatcher.kt:45-52`):

1. 名称原文包含查询词(大小写不敏感);
2. 任一别名(aliases)包含查询词;
3. 名称转拼音首字母串后包含查询词。

schools.json 里 49/185 条目带 aliases(`app/src/main/assets/schools.json` 实测统计),别名既有拼音类(`"ahu"`)也有域名类(`"lyu.edu.cn"`,见 JwNewSchoolsTest.kt:44-52 的临沂大学用例)。别名命中优先排序:完全等于查询词的别名条目排最前(SchoolSelectScreen.kt:143)。

## 算法:首字母,非全拼

`PinyinMatcher` 是零依赖的轻量实现(`app/src/main/java/com/lingion/sleepy/util/PinyinMatcher.kt:6`),只做**拼音首字母**,不做全拼:

- 内置一张精选常用汉字首字母表 `BASIC_MAP`,约 1500 个常用字到 A-Z 的映射(`PinyinMatcher.kt:54-310`,实测 1490 条去重前条目);首次访问时 lazy 构建成 20902 长度的数组,按 Unicode 区 `0x4E00..0x9FA5` 索引(`PinyinMatcher.kt:10-21`)。
- `firstLetterOf`:字符不在 CJK 基本区(`'一'..'鿿'`)返回 null,否则查表(`PinyinMatcher.kt:23-27`)。
- `namePinyinShort` 把名称串成一个首字母串:ASCII 字母和数字原样保留并转小写;汉字查表取首字母;表外字符跳过(`PinyinMatcher.kt:29-43`)。另有单字符 sortKey 前置拼接的逻辑(`PinyinMatcher.kt:31-33`)。
- `match` 先走名称/别名的原文包含,最后把 `namePinyinShort(name, sortKey)` 与查询词做包含比较(`PinyinMatcher.kt:45-52`)。

效果示例:「安徽大学」→ `ahdx`,查询 `ahdx` 命中;查询 `anhui` 靠 aliases 里的 `"ahu"` 类拼音缩写或名称原文不命中——全拼匹配走的是另一条数据通道:`sortKeyFull` 字段(pypinyin 预生成的全拼,如 `haerbingongchengdaxue`)只用于**无搜索时的字母分组排序**,不参与搜索过滤(SchoolSelectScreen.kt:83-114)。

## 性能

- 汉字表是 `by lazy` 单次构建,构建成本只在首次搜索时付一次(`PinyinMatcher.kt:10`)。
- 过滤是 O(学校数 × 名称长) 的线性扫描,185 条数据量下逐条转首字母串再 `contains`,每帧输入都能即时完成(SchoolSelectScreen.kt:138-145,`remember(schools, query)` 缓存过滤结果)。
- 无字典文件加载、无网络、无第三方库——整张表就编在 `PinyinMatcher.kt` 源码里。

## 局限

- 表只覆盖常用字。生僻字校名(如部分学院名用字)查不到首字母,该字会被跳过,对应位置不出首字母(`PinyinMatcher.kt:38-39`)。
- 多音字按表内登记的首字母匹配,一字只登记一个字母(如「重」登记为 C,`PinyinMatcher.kt:81`)。
- 只支持首字母,不支持全拼搜索;全拼数据(sortKeyFull)仅用于排序分组。

## 测试

`PinyinMatcher` 自身没有专属单测文件(app/src/test 下 grep 无引用)。相关数据质量由 schools.json 的数据契约测试保证:

- JwBatch985AClassAdoptionTest.kt:97-109 校验 5 所高校的 `sortKeyFull` 必须等于 pinyin 全拼(如「北京理工大学」= `beijingligongdaxue`);
- JwNewSchoolsTest.kt:44-52 校验临沂大学条目的 aliases 必须包含 `lyu`、`lyu.edu.cn`、`linyidaxue`,保证拼音和域名两条搜索路径可用。

## 相关页面

- [学校注册表](Schools-Registry)
- [教务导入](Jw-Import)
- [工具函数](Utilities)

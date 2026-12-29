# 决策与证据日志

本文件记录**为什么这么做**，以及支撑每条结论的可复核证据。凡涉及夹具的结构性事实，
均由 `tests/harness.test.js` 自动断言钉住，不靠人工记忆。

> **条目数口径**：本文各条记录的是**当时**的实测状态；当前数字一律以 `index.json` 为准。
> 2026-12-15 刷新并深度清洗后为 **80 条 / 镜像 79 文件 / 夹具 12 份**，见文末 **D15**；
> 2026-12-29 再次刷新仍为 **80 条 / 镜像 79 文件 / 夹具 12 份**，仅两个上游源升版，见 **D16**。
> D15 同时移除了历史调研文档（冗余策略、CN_SXJ 移植矩阵）、一次性冗余分析脚本与旧订阅流水线；
> 旧条目里对它们的提及只作决策史料，现存文件与命令以 D15 和 `AGENTS.md` 为准。

---

## D1 测试台用 jsdom，而不用 linkedom / cheerio

上游源的选择器大量写成 `table.itg.gltm > tbody > tr`、`table.itg.glte > tbody > tr`，
而页面的 HTML 源码里 `<table>`/`<tr>` 之间**未必显式写出 `<tbody>`**。

宿主侧真实实现是 Dart `package:html`，它执行完整的 HTML5 树构造算法，会**按规范隐式插入 `<tbody>`**。
所以测试台也必须用同样实现该算法的引擎，否则选择器直接命中 0 行，测试会变成假绿。

- 选择：`jsdom`（实现 HTML5 解析算法）
- 排除：`linkedom`（宽松解析，tbody 行为不一致）
- 断言：`tests/harness.test.js` → "jsdom 按 HTML5 规则隐式补 tbody"

## D2 oracle = 「承载画廊链接的行数」，不是总行数

初始版本我把「总行数 == 解析条数」当报警等式，结果 10 个变体全红。逐项推导后发现两个陷阱：

| 变体 | 行容器 | 总行数 | 表头行 | **承载画廊链接的行** |
|---|---|---|---|---|
| E/Ex Minimal | `table.itg.gltm > tbody > tr` | 26 | 1（`TH×6`） | **25** |
| E/Ex MinimalPlus | `table.itg.gltm > tbody > tr` | 26 | 1 | **25** |
| E/Ex Compat | `table.itg.gltc > tbody > tr` | 26 | 1（`TH×4`） | **25** |
| E/Ex Extended | `table.itg.glte > tbody > tr` | 25 | 0 | **25** |
| E/Ex Thumbnail | `div.gl1t` | 25 | 0 | **25** |

两个陷阱：

1. **表头行**：Minimal/Compat 的 tbody 首行是 `<tr>` 表头，所以 `总行数 = 画廊数 + 1`。
2. **嵌套表格**：用 `t.querySelectorAll('tbody > tr')` 会连单元格里嵌套表格的行一起数到
   （Extended 因此被误量成 105/110 行）；只有**直接子代**选择器 `table.itg.glte > tbody > tr`
   才是真实条目行 = 25。这条差异已由测试钉住。

结论：报警等式改为
**「承载画廊链接的行数 == 解析成功条数」**，即 `countGalleryRows()` 与 `res.comics.length` 相等。
这个 oracle 还具备自校准能力——站点改版后链接行本身会变化，而硬编码常量不会。

## D3 CN_SXJ 的列表解析测试是**死测试**，没有可继承的 oracle

`app/src/test/java/com/hippo/ehviewer/client/parser/` 下 3 个测试类共引用 13 个夹具，
其中 **11 个指向磁盘上不存在的文件**：

```
GalleryListParserTest.java  → GalleryListParserTest{E,Ex}{Minimal,MinimalPlus,Compat,Extended,Thumbnail}.GalleryTopListEX.html   ×10  不存在
GalleryPageParserTest.java  → GalleryPageParserTest.GalleryTopListEX.html                                                         ×1   不存在
GalleryPageApiParserTest.java → GalleryPageApiParserTest.json                                                                     ✓ 存在
TorrentParserTest.java        → torrentList.html                                                                                   ✓ 存在
```

被引用的名字里带**两个点**（`.<名字>.GalleryTopListEX.html`）。全仓扫描
`app/src/test/resources` 下匹配 `*.*.html` 的文件数 = **0**；精确 `Test-Path` 其中任一名字 = `False`。

因此 `GalleryListParserTest` 会在 `Okio.source(null)` 处抛 NPE —— **它从未真正执行过**。
连带后果：磁盘上那 10 个变体夹具 + `GalleryPageParserTest.html` **不被任何测试引用**。

这直接决定了本项目的做法：**oracle 必须自建**（见 D2），不能沿用上游断言。
`GalleryListParserTest.java:79` 的 `assertEquals(25, ...)` 仍是一条独立旁证——它与我方
按链接行统计出的 25 恰好一致，两条互不依赖的证据同时指向 25，可信。

## D4 核心缺陷：逐行 `catch(e) {}` 把改版变成静默的 0 条

上游源在列表解析的四个模式里各自包了空的 `catch`：

```
sources/upstream/ehentai.js:298-299   compact 模式
sources/upstream/ehentai.js:321-323   thumbnail 模式
sources/upstream/ehentai.js:350-352   extended 模式
sources/upstream/ehentai.js:376-378   minimal 模式
```

后果：站点改版 → 选择器失配 → 每行抛异常被吞 → **返回 0 条，且不报错**，
用户只看到"空列表"，你没有任何信号。这是"抗改版"要解决的**第一性问题**。

本项目的应对分两层：
1. **测试层（已落地）**：把「链接行数 == 解析条数」做成断言，静默丢失立刻变红（D2）。
2. **代码层（Phase 3）**：解析路径改为可上报「跳过几行、首个原因是什么」。
   见 `AGENTS.md` §2.3 —— 在本仓库禁止新增静默 `catch`。

## D5 基线锁定

`sources/ehentai.js` 初始内容 = `sources/upstream/ehentai.js`，**SHA256 一致**（已验证）。
在动任何解析逻辑前，44 条测试全绿，即"上游行为"是被记录的起点；
之后每一处优化都能用 `git diff sources/` 精确对照。

## D6 宿主私有伪头

上游把 `'http_client': 'dart:io'` 当请求头传给 `Network.get` / `Network.sendRequest`
（`sources/upstream/ehentai.js:1337, 1351` 原文注释：*"The server is uncomfortable with the default client"*）。
这不是 HTTP 头，而是**只在特定宿主生效的私有约定**。测试台会把它记进
`diagnostics.hostPrivateHeaders`，供 Phase 3 断言"不得散落在业务逻辑中"（`AGENTS.md` §2.4）。

## D7 授权状态未决（阻塞公开发布）

`venera-app/venera-configs` **没有许可证文件**（`LICENSE` → HTTP 404），README 亦未声明授权。
按默认著作权规则 = 保留所有权利，因此 `ehentai.js` 的再分发性未决。
在此之前仓库维持 `private: true` + `UNLICENSED`。详见 `NOTICE.md`。

## D8 夹具只读

33 个夹具是站点某时刻的静态抓取副本（总 2.6 MB），是判据的唯一真相来源。
需要新样本时**新增**文件，永不覆盖旧文件（`AGENTS.md` §2.1）。

## D9 ⚠️ 列表夹具停在 2019 年——本套测试对"今天的站点"没有证据力

按夹具内的日期字符串统计（`\b(19|20)\d{2}-\d{2}-\d{2}\b` 的年份极值）：

| 夹具 | 条目日期范围 |
|---|---|
| `GalleryListParserTest{E,Ex}{Minimal,MinimalPlus,Compat,Extended,Thumbnail}` ×10 | **2017 – 2019** |
| `GalleryListParserNew3` | 2007 – 2023 |
| `test` | 2021 |
| `GalleryListUploader` | 2021 |
| `GalleryTopListEX` | 2021 |
| `GalleryDetail` | 2024 |
| `TopListGallary` | 2024 |
| `FavoritesListParser` | 2007 – 2024 |
| `newPage` | 2022 – 2023 |
| `torrentList` | **2026** |

结论必须说清楚：**44 条测试全绿，只证明"能解析 2019 年的列表布局"**，
它不能证明上游源能解析今天的列表页。这些夹具的价值有两个边界：

1. **能挡住回归**：任何改动若破坏 2019 布局的兼容性，会立刻变红。这是真实保护。
2. **挡不住改版**：站点若在 2019 年之后改过列表 DOM，本套测试**不会**知道 ——
   因为样本本身就是旧的，解析器在那个成功路径上依然是绿的。

因此 Phase 1.5（见 README 阶段计划）的优先级高于继续堆测试：
**先补"当前站点"的样本**，否则整套报警器是装在旧世界里的。
捕获当前样本的做法：用 App 或 `harness/capture` 拉一次真实页面并按日期冻结成新夹具
（**新增**文件，不覆盖旧样本），然后让 oracle 同时覆盖新旧两代布局。

## D10 覆盖登记必须是显式声明，不能扫描测试源码

`npm run audit` 最初用「测试源码里是否出现该夹具名」判断覆盖，产生两类假阳性：

- **前缀包含**：`GalleryListParserTestEMinimal` ⊂ `GalleryListParserTestEMinimalPlus`；
- **通用词**：`test` 是 `test.html` 的 basename，几乎出现在每个测试文件里，于是被判成"已断言"。

改为 `harness/fixtures.js` 里的 `COVERAGE` 显式登记（`parse` / `structural`），
审计表与真实覆盖一一对应。**不要**把这段改回文本扫描。

## D11 宿主运行时契约（已逐条本地核验）

上游没有可用的离线测试手段，所以本项目的测试台必须自己复刻宿主契约。
下列事实均已在本机 `Venera-Next` 源码里核实，不是转述。

### 全局对象

宿主**只注入两个全局**：`sendMessage` 与 `appVersion`；其余全部由 `assets/init.js`（1533 行）
用 `sendMessage({method:...})` 拼装。源脚本真正能用的是：

`Network.*`、`Convert.*`、`HtmlDocument`、`UI.*`、`APP.*`、`Image`、`log`、`console`、
`setTimeout`、`setInterval`、`compute`、`createUuid`、`randomInt`、`randomDouble`、
`setClipboard`、`getClipboard`、`fetch` + 4 个数据构造器。

**不存在**（用了就是静默失败）：`http_get`、`http`、`html`、`document`、`localStorage`、
`base64`、`crypto`、`setting`、`toast`、`sleep`、`GM_*`、`require`、`import`。

### 三个"魔法头"

它们不是 HTTP 头，是宿主内部约定（已核验）：

| 伪头 | 语义 | 证据 |
|---|---|---|
| `cache-time` | `no` 绕过缓存 / `long` 长缓存 | `lib/network/cache.dart:92-105,151` |
| `prevent-parallel` | `'true'` 时串行化请求 | `lib/network/app_dio.dart:205-209` |
| `http_client` | `'dart:io'` 换底层客户端 | `lib/foundation/js_engine.dart:283` |

`harness/runtime.js` 的 `HOST_MAGIC_HEADERS` 会把它们记进 `diagnostics.hostPrivateHeaders`，
供后续断言"不得散落在业务逻辑中"（`AGENTS.md` §2.4）。

### 脚本无法控制的两件事

- **重定向**：硬编码 `limited(5)`，脚本无法改。
- **超时**：硬编码 15s，脚本无法设。
  重试由宿主做且次数有限（读路径最多 2 次额外重试；图片 5 次但需 `onLoadFailed` 配合）。

### JS 引擎 = QuickJS-NG，语法下界 ES2022

`init.js` 自身在每次引擎初始化时整体求值，且使用了 `??`、`?.`、类字段、`async/await`
→ 可确证下界为 **ES2022**。`import`/`export`/`require`/顶层 `await` 明确不可用。

**这构成本项目的一个真实陷阱**：Node 24 比 QuickJS-NG 宽松，用 ES2023+ 特性会「测试绿、App 挂」。
因此 `tests/source-repo.test.js` 有专门的 **ES2022 静态守卫**（禁 `findLast`/`toSorted`/`Object.groupBy`/
`Promise.withResolvers`/`structuredClone`/ESM 语法等）。新增代码前先看那条测试。

### HTML 解析面

Dart `package:html` 0.15.7，仅 **CSS 选择器**（无 XPath、**无 `getAttribute`**），
元素在 Dart 侧以整数句柄存放、同时打开的文档上限 8。

已知宿主缺陷：**`HtmlNode.toElement()` 是死接口** —— `init.js:986` 发 `node_toElement`，
而 `js_engine.dart:467` 收的是 `node_to_element` → 永不匹配 → `:486` 直接 `return null`。
但 `doc/api/js.zh.md:70` 仍把它列为可用 API。**本项目的源脚本不得使用 `toElement()`。**

### 导入失败的两个坑

1. **`minAppVersion` 省略 = 导入失败**：`init.js:1152` 基类默认 `""`
   → `parser.dart:205` 用 `""` 调 `compareSemVer`
   → `parser.dart:31` 的 `int.parse("")` 抛 `FormatException`，
   而报错信息**完全不指向该字段**。已由 `tests/source-repo.test.js` 断言非空。
2. **`sendMessage` 的 dispatch 没有 `default` 分支**（`js_engine.dart:179-263`）：
   拼错任何 API 名都不会报错，只会静默拿到 `null`。
   → 这就是本仓库必须坚持"**响亮失败**"（`harness/runtime.js` 未匹配路由即抛错）的根本原因。

### index.json 规范（本仓库 `index.json` 即按此写）

- **JSON 数组**，不是对象。
- 条目必填 `key` / `name` / `version`；`key` 须匹配 `^\w+$`；
  `version` 须匹配 `^\d+\.\d+\.\d+(?:[.\-].+)?$`。
- `url` 优先于 `fileName`，二者取其一；`description` 可选。
- **相对路径基准 = 跟随重定向后的最终响应 URL**，即 `response.realUri`
  （`source_import.dart:99`、`source_repositories.dart:213` 均为 `response.realUri.toString()`）。
- 版本比较是**自研 `compareSemVer`**（`parser.dart:24`）：前 3 段按整数比，第 4 段只特判字面量
  `"hotfix"`，否则按字典序 —— **它不是 SemVer**。
- 注意两侧 `key` 正则不一致：catalog 的 `^\w+$` 允许数字开头，脚本侧不允许。

## D12 汇总多源为目录仓库：镜像 + 去重 + 体检

用户决策：**全量镜像**两个上游源仓库（并参考 `handahao666-boop/venera_comic_source`），
发布为**私有**仓库 `venera-sources`。

### 布局

| 路径 | 内容 |
|---|---|
| `sources/mirror/venera-configs/` | 33 个文件（完整镜像，原样未改） |
| `sources/mirror/venera_comic_source/` | 40 个文件（完整镜像，原样未改） |
| `index.json` | 57 条去重后的清单（生成物） |

> 2026-10-26 刷新后：33 + 43 = **76** 个镜像文件、**60** 条清单（见 D14）。

两个上游**各自完整**镜像、分层存放：同名文件（`baozi.js`/`ccc.js`/`comick.js`/`copy_manga.js`/
`goda.js`/`manga_dex.js`/`manhuagui.js`/`manhuaren.js`/`mycomic.js`/`shonen_jump_plus.js`/
`zaimanhua.js`/`comic_walker.js` 等）**不会互相覆盖**，来源一眼可辨。

### 去重

73 个文件里 **15 个重复 key / 16 个落选文件**（原文把两个口径混写成"16 组"，已更正；
一个 key 可能被丢过多次，如 `copy_manga` 有 3 个候选）。规则与宿主一致（`compareSemVer`，`parser.dart:24`）：
前 3 段整数比较，第 4 段只特判 `"hotfix"`，否则字典序；**版本高者胜，同版本时主目录优先**。
结果：57 条 = venera-configs 27 + venera_comic_source 29 + 自有 1。
`copy_manga`/`Komiic`/`ykmh`/`manwaba` 四个 key 由 `venera_comic_source` 胜出（版本更高）。

### ⚠️ 信脚本、不信清单（4 处纠正）

汇总的第一版直接采用上游 `index.json` 的 key/version，结果被本项目**自己的契约测试**挡下：
3 处清单版本与实际脚本不符。补齐后共 **4 处**：

| 上游 | 文件 | 清单 | 脚本 | 后果 |
|---|---|---|---|---|
| venera-configs | `ehentai.js` | 1.1.8 | **1.2.0** | 不提示更新 |
| venera-configs | `manwaba.js` | 1.0.2 | **1.0.3** | 不提示更新 |
| venera-configs | `lanraragi.js` | 1.1.0 | **1.2.0** | 不提示更新 |
| venera_comic_source | `copy_manga.js` | 1.6.7 | **1.6.6** | **更新循环** |

最后一行是真 bug：宿主拿清单版本与已装版本比较，清单虚高 → 永远认为有更新 →
装完仍是 1.6.6 → 无限循环。

**因此 `harness/build-catalog.js` 一律以脚本自身声明的 key/version 为准**，
清单只提供展示名与描述，差异写入 `docs/mirror-provenance.md`。
`tests/source-repo.test.js` 会逐条核对 57 个条目 —— 这类错误不可能再悄悄回来。

### 体检结论，以及一次扫描器误报的教训

`harness/validate-sources.js` 对两个上游共 73 个源的结论：
**加载失败 0、阻断 0、告警 1**。唯一告警是 `venera-configs/hitomi.js:795` 的
`Array.prototype.toReversed()`（ES2023）—— 说明 D11 的"ES2022 **下界**"不等于"上界"，
该源能否运行取决于 QuickJS-NG 的实际实现，需运行时验证，**不能凭静态扫描断言**。

第一版体检器报了 34 个"问题"，**全是误报**，教训值得留档：

| 被误报的名字 | 真实情况 |
|---|---|
| `XMLHttpRequest` | 只作为请求头**值**出现：`'x-requested-with': 'XMLHttpRequest'` |
| `localStorage` | 局部变量 `const localStorage = this.loadData("_localStorage")`，或在注释里 |
| `atob` | 只在注释里 —— 而注释内容（"venera 运行时不支持 atob"）**反向印证了 D11**：作者手写 base64 解码器 |
| `document` | 局部变量 `const document = new HtmlDocument(res.body)` |

修正办法（`harness/code-scan.js`）：先剥离注释与字符串/模板串，再排除**已声明的同名局部标识符**；
并把结论降级为**告警**，阻断项只保留"一定会导致导入失败"的那些。
已知局限（不认识正则字面量、不识别函数参数同名）写在该模块注释里 —— **不要把它当判据**。

## D13 冗余分析：目录已接近零冗余，真正的收获是抓出一处"静默选错"

用 `harness/analyze-redundancy.js` 对 73 个镜像做了分层实测（脚本可复跑）：

| 层 | 定义 | 实测 |
|---|---|---|
| L0 | 内容同一（**先统一行尾再比**） | **8 组 / 16 文件** |
| L1 | 同 key（多镜像源指向同一个源） | **15 组 / 16 个落选文件** |
| L2 | 同站不同 key | **1 组**：`ikmmh` v1.0.6 ↔ `ikmmh_v2` v3.0.0 |
| L3 | 参数型变体（可机械合并） | **0 处** |
| L4 | 功能型变体（应保留但需标注） | 3 组 |

**结论：强制且无损的净减少 = 0 条；全部建议执行 = −1 条（57→56，且那 1 条是有损可选的）。**
清单已按 key 去重完毕，57 条每条都对应真实站点/后端，没有凑数条目 —— 所以策略的重点是
**给未来加镜像源立规则**，不是"能删多少"。

### ⚠️ 真正的收获：一处静默降级（已修）

L1 里有 **2 组"同版本 + 内容不同"**。我原来的规则"版本相同 → 主目录优先"**静默选了较差的一份**：

| key | 两边 version | 被选中的 vc 侧缺什么 | 落选的 han 侧 |
|---|---|---|---|
| `comic_walker` | 都是 1.0.1 | 缺 `_refreshingToken` 并发保护、`updateAppVersion()`、服务端 `upgrade_required` 处理（本机实测三项标记全无） | 三项全有 |
| `shonen_jump_plus` | 都是 1.1.1 | `latestVersion` 默认 4.0.24 | 4.5.24（**注**：该字段运行时会从站点响应自我刷新 `:42`，故影响小于上一行） |

危害不只是"版本旧"：**版本号相同 ⇒ 宿主永远不会推更新 ⇒ 用户长期停留在较差的那份，且毫无提示。**

**机制性修复**：`harness/build-catalog.js` 新增 `WINNER_OVERRIDES` 人工覆盖表；
遇到"同版本 + 内容不同"且**未登记**时**直接抛错中止**，并打印两份文件与操作指引。
静默选错这件事在机制上不可能再发生。

### 顺带纠正的两处我方错误

1. **L0 曾被我算成 1 组**：`analyze-redundancy.js` 按**原始字节**算 sha，而本机
   `core.autocrlf=true`（73 个镜像的索引存储全是 `i/lf`，工作树 29 `w/lf` + 44 `w/crlf`），
   同内容文件的字节形态不同 → 误判为"内容不同"。已改为**先 `\r\n`→`\n` 再算**。
2. **`tools/validate-catalog.js` 是多余且有害的**：它用正则猜元数据，把
   `manwang_fixed_v120.js:15` **注释行**里的 `AES key = "..."` 当成了类字段，报出假阳性；
   而且会把取到的值原文打印出来。合仓后 `npm test` 用 `loadSource` **真求值**校验清单，
   因此该工具已删除。

## D14 2026-10-26 上游刷新记录（镜像 73→76、清单 56→60）

上游两个仓库在 2026-10-05 基线之后仍有提交。本次按 `AGENTS.md` 硬规则 7 重新生成，
**没有手改任何生成物**（`index.json`、`sources/mirror/**`、`docs/mirror-provenance.md`、
`subscription/index.json` 全部由脚本产出）。

| 项 | 刷新前 | 刷新后 |
|---|---|---|
| 上游快照 | `venera-configs`、`venera_comic_source` 均为 2026-10-05 抓取 | `venera-configs@a04e055`（2026-10-19）、`venera_comic_source@3349bdd`（2026-10-22） |
| 镜像文件 | 73（33 + 40） | **76**（33 + 43） |
| 清单条目 | 56 | **60**（`venera-configs` 23 + `venera_comic_source` 36 + 自有 1） |
| 去重判定 | 15 组 / 16 个落选文件 | 15 组 / 15 个落选文件（`copy_manga_multi_accounts` 换 key 后不再落入 `copy_manga` 组） |
| 人工覆盖（同版本+内容不同） | 2 处（`comic_walker`、`shonen_jump_plus`） | 1 处（`comic_walker`；`shonen_jump_plus` 已随上游升到 1.2.0，版本规则直接胜出） |
| 语义冗余摘除 | 1 条（`ikmmh`） | 1 条（`ikmmh`） |
| 版本纠正（信脚本、不信清单） | 3 处 | 3 处（`ehentai` 1.1.8→1.2.0、`manwaba` 1.0.2→1.0.3、`lanraragi` 1.1.0→1.2.0） |

**清单新增 4 条**：

| key | 版本 | 来源 | 说明 |
|---|---|---|---|
| `mangabz` | 1.0.0 | venera_comic_source | 全新源（`minAppVersion 1.6.3`） |
| `cxc` | 1.0.3 | venera_comic_source | 全新源（`minAppVersion 1.6.3`） |
| `sunday_webry` | 1.0.0 | venera_comic_source | 全新源 |
| `copy_manga_multi_accounts` | 1.4.1 | venera-configs | 旧版 `key = "copy_manga"` 与普通版撞 key，因此不可达（D13 的 L4 变体）；上游 2026-10 把 key 改成独立值后自然进入清单，**本仓未改他人代码** |

**镜像内容更新 8 个文件**：`venera-configs/copy_manga.js`、`venera-configs/copy_manga_multi_accounts.js`、
`venera_comic_source/{baozi,dongman_la_fixed_v101,ffppt,manhuaren,shonen_jump_plus,youku}.js`。
清单版本随之变化：`baozi` 1.1.6→1.1.7、`dongman_la` 1.0.1→1.0.5、`ffppt` 1.0.1→1.0.3、
`manhuaren` 1.0.0→1.0.1（并改由 `venera_comic_source` 提供）、`shonen_jump_plus` 1.1.1→1.2.0、
`ykmh` 1.0.6→1.0.7；`copy_manga` 仍为 1.6.6（内容更新、版本未变）。
另有 65 个原有镜像文件与上次字节一致（行尾规范化后比对），并新增 3 个文件。

**校验**：

- `npm test` → **51/51 通过**（订阅清单已用 `harness/build-subscription.js` 同步重建为 60 条、全部 `url`）。
- `harness/validate-sources.js` 覆盖全部 76 个镜像文件：**加载失败 0 / 阻断 0**；告警仅
  `venera-configs/hitomi.js` 的 ES2023 `toReversed()`（D11 既有结论，非本轮新增）。
- 自有源 `sources/ehentai.js` 与上游 `ehentai.js` 1.2.0 **字节一致**（上游自基线未改），本轮未动。

**口径说明**：D12 当时按"私有仓库"设计；当前该 GitHub 仓库已转为**公开**状态，
授权状态与再分发口径以 `NOTICE.md` 为准。

## D15 2026-12-15 上游刷新与深度清洗（清单 60→80、镜像 76→79、夹具 33→12）

本次包含两件经用户确认独立推进的工作：先按上游最新提交刷新镜像与清单，再清理仓库中不再需要的文件。
刷新仍只由生成器写 `index.json`、`sources/mirror/**`、`docs/mirror-provenance.md`、`README.md`；
清洗后生成器改为**只落盘最终入选的源**，不再保留落选旧版本。

### 上游刷新

| 项 | 刷新前 | 刷新后 |
|---|---|---|
| 上游快照 | `venera-configs@a04e055`（2026-10-19）、`venera_comic_source@3349bdd`（2026-10-22） | `venera-configs@a04e055`（未变）、`venera_comic_source@7ad2294`（2026-12-12，前进 16 个提交） |
| 上游候选 | 76（33 + 43） | **97**（33 + 64；另有 21 个新文件） |
| 实际镜像文件 | 76（全量候选） | **79**（venera-configs 22 + venera_comic_source 57；只留入选） |
| 清单条目 | 60（vc 23 + han 36 + 自有 1） | **80**（vc 22 + han 57 + 自有 1） |
| 去重判定 | 15 组 / 15 个落选 | 16 组 / 16 个落选 |
| 同版本内容不同的人工覆盖 | 1 处（`comic_walker`） | **2 处**（`comic_walker`、新增 `mh1234`） |
| 语义冗余摘除 | 1 条（`ikmmh`） | 1 条（`ikmmh`） |
| 列表版本与脚本不符的纠正 | 3 处 | 3 处（均不变） |

- **新增 20 条**：`lizimh`（栗子漫画 1.2.4）加上 19 个全新 key 的 Mihon 转换源（`relamanhua`、`xkcd`、`bh3`、`manhuashe`、`zazhimi`、`terrahistoricus`、`manhuawu`、`sixmh`、`mh160`、`globalcomix`、`namicomi`、`toomics`、`kuaikanmanhua`、`comicfury`、`comicabc`、`favcomic`、`jisumanhua`、`mikagogo`、`manben`）；第 20 个转换源 `mh1234` 接管的是已有旧条目，不另计新增。
- **内容更新并升版的 6 个 key**：`baozi` 1.1.7→1.2.2、`bilimanga` 1.1.7→1.2.9、`copy_manga` 1.6.6→1.7.2、`ffppt` 1.0.3→1.0.8、`ikmmh_v2` 3.0.0→3.0.1、`wmanhua` 1.0.1→1.0.3；均在 `venera_comic_source` 侧。`venera-configs` 自 D14 快照无新提交。
- **`mh1234@1.0.0` 同版本冲突人工判定**：两边版本相同但内容不同。`venera_comic_source` 侧是 2026-11 基于 Keiyoushi `mh1234` 扩展重写的转换源，带 `SPDX-License-Identifier: Apache-2.0`、现行域名 `m.wmh1234.com`、阅读页解析与改版/空结果报错；`venera-configs` 侧是旧实现，仍以 `amh1234.com` 为默认域名并在 `loadEp` 中硬编码图床 `gmh1234.wszwhg.net`。因此 `WINNER_OVERRIDES.mh1234` 登记采用 `venera_comic_source`，不修改任何一方代码。
- **热辣漫画未强行去重**：新增 `relamanhua`（熱辣漫畫，Mihon 转换）与既有 `hot_manga`（热辣漫画）使用同一站点/API 家族（`2024manga.com` / `manga2026`），属于同站不同 key。用户明确选择**两者均保留**，不写入 `SUPERSEDED_KEYS`，由用户自行选择；两者均进入最终 80 条。
- **许可证信息更正**：`venera_comic_source` 本轮新增的 20 个转换源在其脚本头带 Apache-2.0 SPDX 标识，上游 README 与 docs 声明其许可并附全文。仓库新增 `licenses/Apache-2.0.txt`（上游提供的全文原文）及上游提供的 `licenses/CxC-third-party-notices.txt`；`NOTICE.md` 与生成物 `docs/mirror-provenance.md` 已改为"混合许可、其余未声明"的准确口径。`package.json` 的 `UNLICENSED` 只表示自有部分不给额外许可。

### 仓库清洗（用户确认的"深度精简"）

- **镜像只留入选文件**：`harness/build-catalog.js` 改为先在内存评估全部候选、通过冲突检查后再复制最终胜者；`sources/mirror/` 作为生成目录整体重建。最终 18 个未入选的旧版/重复版/语义摘除项不再落盘（较全量方案少约 0.51 MB）；锁定的上游候选共 97 个，入选 79 个加自有 `ehentai.js` 1 个，清单 80 条。生成失败（例如未登记同版本冲突）时不再先写坏镜像。新增测试核对 `sources/mirror` 文件集合与 `index.json` 的引用完全一致。
- **删除旧订阅流水线**：私有仓时代遗留的 `subscription/index.json`（只含 `url` 的第二份清单，README 从未使用）、`harness/build-subscription.js`、`harness/verify-subscription.js`、`harness/serve.js`、`package.json` 的 `serve` / `verify:sub` 脚本及对应一致性测试一并移除。现在只维护一份正式订阅清单。
- **夹具只留实际使用的 12 份**：删除 21 个没有任何测试读取/断言的页面样本（约 2.13 MB），保留 10 个列表变体 + `EmptyGalleryList.html` + `GalleryDetail.html`。`harness/fixtures.js` 删除对应的死 `EXPECTED` 登记；`tests/harness.test.js` 改为断言 12 份齐全。历史资料中关于 33 份及 21 份无保护的记录仍保留在本文旧条目中。
- **删除历史调研与一次性工具**：移除 `docs/redundancy-strategy.md`（约 56 KB）、`docs/research/cn-sxj-porting-matrix.md`（约 71 KB）及仅服务冗余调研的 `harness/analyze-redundancy.js`。保留仍有维护价值的 `docs/research/vnext-runtime-api.md`（宿主 API 参考）、`docs/DECISIONS.md`（本决策日志）、`docs/endpoint-measurement.md`（CDN 发布 SOP）、`harness/measure-endpoints.js` 与全部运行时/生成/测试实际引用的模块。
- **移走过期交接**：工作区原有一份未跟踪的 `HANDOVER.md`（2026-10-07，仍写私有仓、56 条、51 项测试等已过时信息），从未入库；已移出仓库并备份到本次会话目录。
- **生成器小修**：`harness/build-readme.js` 同步远端 README 的三段独立代码块格式并加全文一致性断言，避免再次生成时覆盖远端排版；`tests/source-repo.test.js` 用全文比对接管原先只比对表格的缺口。
- **备份与可回滚**：47 个被移出工作树的文件（共 2,827,470 字节：18 镜像、21 夹具、2 文档、4 harness、旧清单、交接）均先移入 `tmp/20261215-205302-ba1006c7/removed-backup/` 并写明相对路径、字节数、SHA-256（`MANIFEST.json`），未重写 git 历史。
- **规模变化**：刷新并清洗前 143 个跟踪文件 / 5,650,195 字节；清洗后 **120 个文件 / 约 3.35 MB**（不含 `.git`、`node_modules`），文件数 −23，工作树体积约 −40.7%。

### 校验（本轮实测）

- `npm test` → **52/52 通过**（`node --test`，约 2.0 s）；覆盖元数据、宿主加载、ES2022 守卫、README 全文、索引与镜像一一对应、12 份夹具与 11 个列表/空列表解析断言。
- `npm run audit` → `fixtures: 12   parse 断言: 11   仅结构断言: 1   无保护: 0`（清洗前为 33 份、21 份无保护）。
- `node harness/validate-sources.js sources/mirror/venera-configs` → 22 个，加载失败 0 / 阻断 0 / 告警 1（既有的 `hitomi.js` ES2023 `toReversed()`）。
- `node harness/validate-sources.js sources/mirror/venera_comic_source` → 57 个，加载失败 0 / 阻断 0 / 告警 4：`comicfury`、`favcomic`、`manhuawu`、`sixmh` 被静态扫描误报"全局 `document`"，实际只是脚本自己的 `async document(route, parse)` 方法及 `this.document(...)` 调用，不是宿主全局访问；均非阻断项，未修改上游原文。
- 两个生成器重跑结果稳定；自有源 `sources/ehentai.js` 未改动，与基线/上游 `ehentai.js` 1.2.0 行尾规范化后字节一致。在线 CDN 刷新与复核记录见 `docs/endpoint-measurement.md`。

## D16 2026-12-29 上游刷新（结构不变：80 条 / 79 镜像，更新 2 个源）

上游 `venera-configs` 仍为 `a04e055`（2026-10-19，未变）；`venera_comic_source` 从
`7ad2294`（2026-12-12）前进 2 个提交到 **`51678d6`**（2026-12-22）。继续只由
`build-catalog.js` / `build-readme.js` 写生成物，继承 D15 的"只镜像入选文件、统一 LF"规则。

| 变更 key | 版本 | 上游提交 | 内容 |
|---|---|---|---|
| `bilimanga`（嗶哩漫畫） | 1.2.9→**1.3.1** | `b9490ce`（2026-12-17） | 修复部分章节只收到桌面端提示页而整章无图：章节请求声明 `Accept-Encoding: gzip`；响应不完整或仅桌面提示时在支持的新版宿主重试一次 `dart:io`；排序规则兼容带引号/变量形式的 `Math.floor` 访问 |
| `lizimh`（栗子漫画） | 1.2.4→**1.2.5** | `51678d6`（2026-12-22） | 源设置新增邮箱登录/退出入口，兼容原有手动凭证；登录态优先使用新会话并在账号变更时清理缓存与旧凭证（许可/署名沿用 D15） |

- 上游新增的只是上述两份脚本修改、索引/README 与两份更新日志；本仓镜像只取入选脚本，不复制上游文档。两仓候选仍 **97**（33+64），实际镜像仍 **79**（vc 22 + han 57），清单仍 **80**（vc 22 + han 57 + 自有 1）；夹具仍 12 份。
- 去重判定仍 16 组 / 16 落选；人工覆盖仍 2 处（`comic_walker`、`mh1234`）；语义摘除仍 1 条（`ikmmh`）；版本纠正仍 3 处。无新冲突、无新增或删除源，`hot_manga` 与 `relamanhua` 均继续保留。
- 实际变更的仓库文件：`sources/mirror/venera_comic_source/bilimanga.js`、`sources/mirror/venera_comic_source/lizimh.js`（与各自上游 `51678d6` 原文行尾统一后一致），及生成物 `index.json`、`README.md`；本日志随后记录。其余镜像与自有 `sources/ehentai.js` 未变。

**校验（本轮实测）**：

- `npm test` → **52/52 通过**（约 2.1 s）；README 全文、索引与 79 个镜像集合一致性测试均绿。
- `npm run audit` → `fixtures: 12   parse 断言: 11   仅结构断言: 1   无保护: 0`。
- `validate-sources.js`：`venera-configs` 22 个、`venera_comic_source` 57 个，两边均加载失败 0 / 阻断 0；告警仍为既有 hitomi ES2023（1 条）及 D15 已核实的四个 `document()` 方法名误报（4 条），本轮无新增告警。
- 在线 CDN 发布及复核结果见 `docs/endpoint-measurement.md` 的 2026-12-29 记录。

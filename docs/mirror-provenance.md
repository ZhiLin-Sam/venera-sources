# 镜像来源与去重决策（生成物，勿手改）

由 `node harness/build-catalog.js` 生成。

## 上游

| 上游仓库 | 上游条目数 | 本仓入选镜像 | 许可证状态 |
|---|---|---|---|
| https://github.com/venera-app/venera-configs | 33 | 22 | **未声明**（仓库内无 LICENSE 文件） |
| https://github.com/handahao666-boop/venera_comic_source | 64 | 57 | 混合：20 个入选文件带 `SPDX-License-Identifier: Apache-2.0`（Mihon 转换源）；其余未单独声明 |

上游候选共 97 个；本仓实际镜像 **79** 个（venera-configs 22 + venera_comic_source 57）。

两仓分层存放、不合并同名文件；只复制最终入选的文件（仅将行尾统一为 LF，不改代码），落选、被覆盖与语义摘除的候选**不落盘**。

## 去重决策（重复 key 16 组 / 落选文件 16 个）

每个重复 key 各有一个落选文件（本表一行即一次判定）。
| key | 采纳 | 版本 | 未采纳 | 版本 | 依据 |
|---|---|---|---|---|---|
| `Komiic` | venera_comic_source | 1.0.8 | venera-configs | 1.0.3 | 版本更高 |
| `ManHuaGui` | venera-configs | 1.2.1 | venera_comic_source | 1.2.1 | 同版本且内容一致（行尾规范化后）→ 主目录优先 |
| `baozi` | venera_comic_source | 1.2.2 | venera-configs | 1.1.6 | 版本更高 |
| `ccc` | venera-configs | 1.0.1 | venera_comic_source | 1.0.1 | 同版本且内容一致（行尾规范化后）→ 主目录优先 |
| `comic_walker` | venera_comic_source | 1.0.1 | venera-configs | 1.0.1 | 人工覆盖 → 采用 venera_comic_source：两边 version 都是 1.0.1；vc 侧缺 han 侧的 _refreshingToken 并发保护、updateAppVersion()、服务端 upgrade_required 处理（本机实测 vc 侧三项标记全无） |
| `comick` | venera-configs | 1.2.0 | venera_comic_source | 1.2.0 | 同版本且内容一致（行尾规范化后）→ 主目录优先 |
| `copy_manga` | venera_comic_source | 1.7.2 | venera-configs | 1.4.3 | 版本更高 |
| `goda` | venera-configs | 1.2.1 | venera_comic_source | 1.2.1 | 同版本且内容一致（行尾规范化后）→ 主目录优先 |
| `manga_dex` | venera-configs | 1.2.0 | venera_comic_source | 1.1.1 | 版本更高（venera-configs 侧） |
| `manhuaren` | venera_comic_source | 1.0.1 | venera-configs | 1.0.0 | 版本更高 |
| `manwaba` | venera_comic_source | 1.1.3 | venera-configs | 1.0.3 | 版本更高 |
| `mh1234` | venera_comic_source | 1.0.0 | venera-configs | 1.0.0 | 人工覆盖 → 采用 venera_comic_source：两边 version 都是 1.0.0；han 侧是 2026-11 基于 Keiyoushi Mihon 扩展重写的新源（SPDX Apache-2.0），使用现行域名 m.wmh1234.com 与阅读页解析，带空结果/改版报错和编号校验；vc 侧仍是旧版，指向 amh1234.com 并在 loadEp 里硬编码图床 gmh1234.wszwhg.net |
| `mycomic` | venera-configs | 1.1.0 | venera_comic_source | 1.1.0 | 同版本且内容一致（行尾规范化后）→ 主目录优先 |
| `shonen_jump_plus` | venera_comic_source | 1.2.0 | venera-configs | 1.1.1 | 版本更高 |
| `ykmh` | venera_comic_source | 1.0.7 | venera-configs | 1.0.0 | 版本更高 |
| `zaimanhua` | venera-configs | 1.0.2 | venera_comic_source | 1.0.2 | 同版本且内容一致（行尾规范化后）→ 主目录优先 |

## 语义冗余（同站不同 key，从清单摘除 1 条）

这些条目与另一个 key 指向**同一站点**，同时列出会让用户不知道该装哪个；
旧版不再列入清单也不镜像；需要恢复时删掉 `SUPERSEDED_KEYS` 对应条目并重跑生成器（前提是上游仍提供该源）。

| 摘除 | 版本 | 保留 | 理由 |
|---|---|---|---|
| `ikmmh` | 1.0.6 | `ikmmh_v2` | 同一站点：两者都暴露 base_url 设置且三要素相同，实现相似度 78.6%；ikmmh_v2 是 v3.0.0 重写版，ikmmh v1.0.6 已过时。仅保留新版；需要恢复时删掉 SUPERSEDED_KEYS 对应条目并重跑生成器。 |

## 人工覆盖（同版本 + 内容不同，2 处）

两边 `version` 相同时宿主**不会**推更新，所以这类冲突不能靠"主目录优先"决定：
选错意味着用户长期停留在较差的那份，且永远收不到提示。

| key | 采纳 | 理由 |
|---|---|---|
| `comic_walker` | venera_comic_source | 两边 version 都是 1.0.1；vc 侧缺 han 侧的 _refreshingToken 并发保护、updateAppVersion()、服务端 upgrade_required 处理（本机实测 vc 侧三项标记全无） |
| `mh1234` | venera_comic_source | 两边 version 都是 1.0.0；han 侧是 2026-11 基于 Keiyoushi Mihon 扩展重写的新源（SPDX Apache-2.0），使用现行域名 m.wmh1234.com 与阅读页解析，带空结果/改版报错和编号校验；vc 侧仍是旧版，指向 amh1234.com 并在 loadEp 里硬编码图床 gmh1234.wszwhg.net |

## 上游清单版本与实际脚本不符（已按脚本纠正，3 处）

本仓库的 `index.json` 一律采用**脚本自身**声明的 key/version。

| 上游目录 | 文件 | 清单 key | 清单 version | 脚本 key | 脚本 version |
|---|---|---|---|---|---|
| venera-configs | `ehentai.js` | `ehentai` | 1.1.8 | `ehentai` | **1.2.0** |
| venera-configs | `manwaba.js` | `manwaba` | 1.0.2 | `manwaba` | **1.0.3** |
| venera-configs | `lanraragi.js` | `lanraragi` | 1.1.0 | `lanraragi` | **1.2.0** |

清单虚高的风险举例（历史实例）：`copy_manga` 清单曾写 1.6.7 而脚本是 1.6.6，
宿主以清单版本与已装版本比较 → 永远认为有更新，装完仍是 1.6.6，形成更新循环。

## 许可与再分发

- handahao666-boop/venera_comic_source 的入选镜像中有 20 个带 Apache-2.0 SPDX 标识的 Mihon 转换源，脚本头部的 SPDX 与上游来源链接原样保留；许可证全文见 licenses/Apache-2.0.txt。
- venera-configs 未声明许可证；venera_comic_source 其余文件也未单独声明许可证。无许可证默认保留所有权利，公开镜像的再分发责任由本仓承担。
- 收到权利人异议即删除对应文件并从清单摘除；本仓不授予第三方代码任何额外许可。

另：字节级比对前请先统一行尾 —— 本机 `core.autocrlf=true` 会把镜像文件的行尾规范化。

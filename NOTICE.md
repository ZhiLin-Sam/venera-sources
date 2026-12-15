# 来源与授权状态（必须读）

本仓库同时包含自有代码、自有源与第三方上游镜像。`package.json` 的 `UNLICENSED`
表示本仓库自有部分不授予额外许可，不改变第三方组件各自的许可状态。

## 1. 本仓库自有代码

`harness/`、`tests/`、`docs/` 为本仓库原创或整理的维护代码与记录。
`licenses/` 不是自有代码，只是上游提供文件的原文副本。

## 2. 自有源 `sources/ehentai.js`

- 基线来源：<https://github.com/venera-app/venera-configs/blob/main/ehentai.js>
- 版本：`1.2.0`，`minAppVersion 1.5.3`；2026-10-05 取基线，2026-12-15 复核上游 `a04e055` 仍未改（字节一致）。
- 固定对照基线：`sources/upstream/ehentai.js`（只读，供 `git diff` 使用）。
- **授权状态：上游未声明许可证。** `venera-app/venera-configs` 没有 `LICENSE` 文件，README 也未授予许可；
  按默认著作权规则为保留所有权利。本仓库的自有源是在其基础上的衍生作品，可再分发性继承同一未决问题。

## 3. 第三方镜像 `sources/mirror/**`（2026-12-15 刷新：79 个文件）

| 上游仓库 | 上游条目数 | 本仓入选镜像 | 授权状态 |
|---|---|---|---|
| `venera-app/venera-configs` | 33 | 22 | **未声明**（上游无 `LICENSE`） |
| `handahao666-boop/venera_comic_source` | 64 | 57 | **混合**：20 个 Mihon 转换源为 Apache-2.0，其余 37 个未单独声明 |

- 两个上游各自分层存放、互不覆盖；镜像文件保持上游原文，仅把 CRLF/LF 行尾统一为 LF（不修改代码）。
  生成器只保留最终入选清单的文件：落选、被覆盖及语义摘除的候选不落盘，部分重复旧版本不再随仓库分发。
- `venera_comic_source` 的 20 个 Mihon 转换源（基于 Keiyoushi 贡献者的扩展）在脚本头部保留了
  `SPDX-License-Identifier: Apache-2.0` 与固定上游源码链接；上游提供的许可证全文原样保存在
  `licenses/Apache-2.0.txt`（来自上游 `docs/Mihon转换源Apache-2.0许可.txt`）。
- 上游提供的 CxC 第三方组件许可声明原样保存在 `licenses/CxC-third-party-notices.txt`
  （来自上游 `docs/CxC第三方许可.txt`）。
- 除上述明确标注的部分外，两个上游均未声明许可证 → 默认保留所有权利。
  本仓库只镜像入选文件，公开再分发责任由本仓承担；若权利人提出异议，将立即删除对应文件并从清单摘除。
- `index.json` 是由自有源、入选镜像及其脚本自身声明的版本生成的清单（**80 条**）；
  逐项来源、去重与人工覆盖记录见生成物 `docs/mirror-provenance.md`，历史刷新见 `docs/DECISIONS.md` D14–D15。

## 4. 测试夹具 `fixtures/cn-sxj/`（12 个文件）

- 来源：`xiaojieonly/Ehviewer_CN_SXJ` 的公开解析器测试资源（GPL-3.0）。
- 仅保留当前测试实际引用的 12 份脱敏静态页面样本，用作离线回归夹具；不包含实时抓取页面、cookie 或 token。

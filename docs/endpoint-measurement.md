# 订阅端点可达性实测（国内直连）

## 测量条件（缺一不可，否则数据无意义）

| 项 | 值 |
|---|---|
| 时间 | 2026-10-05 |
| 网络 | 中国大陆，家宽 WLAN（默认路由 `WLAN 2 → 192.168.1.1`，非 TUN） |
| 代理 | **关闭**。证据：`HKCU:\...\Internet Settings\ProxyEnable = 0`；Clash 隧道进程（`verge-mihomo`/`clash-verge`）已退出，仅余 `clash-verge-service` |
| 有效性探针 | **baidu 200 / google 不通（0，29–10522 ms）→ 判定为直连国内环境** |
| 采样 | 每端点 **3 次**，取中位数 |
| 被测对象 | 公开仓库 `venera-app/venera-configs`（用来体现**各 host 本身**的质量，与本仓是否公开无关） |
| 复跑命令 | `node harness/measure-endpoints.js --repo venera-app/venera-configs --samples 3` |

> 为什么用上游公开仓测：本仓当时仍是私有仓，所有 host 上都是 404（**这本身就是"私有仓不能做订阅"的证据**）。
> host 质量与仓库无关，因此用公开仓取数、把结论套到本仓 URL 上是成立的。

## 结果

| host | 清单 | 源脚本相对路径 | 中位延迟（清单 / 文件） | 结论 |
|---|---|---|---|---|
| `gcore.jsdelivr.net` | 200 3/3 | 200 3/3 | 91 / 109 ms | ✅ 可用 |
| `cdn.jsdelivr.net` | 200 3/3 | 200 3/3 | 92 / 104 ms | ✅ 可用（**主**） |
| `fastly.jsdelivr.net` | 200 3/3 | 200 3/3 | 95 / 141 ms | ✅ 可用 |
| `gh-proxy.com`（第三方反代） | 200 3/3 | 200 3/3 | 214 / 1307 ms | ⚠ 能通但慢一个数量级，且第三方可见全部流量 → 仅应急 |
| `raw.githubusercontent.com`（源站） | **0/3** | **0/3** | 335 ms **快速失败** | ❌ 国内直连不可用（快速失败＝被干扰/阻断，非超时） |
| `ghfast.top`（第三方反代） | **0/3** | **0/3** | 10575 ms 超时 | ❌ 当前不可用 |

补充：三个 jsDelivr 域解析到的边缘不同（主域/Fastly → `151.101.x`（Fastly），Gcore → `104.17.x`（Cloudflare）），
延迟落在同一档（91–141 ms），差异在噪声范围内 —— 所以**三者互为等价备援**，
某个域将来被墙时换另一个即可，清单内容不用改。

## 结论：订阅地址怎么排

| 优先级 | 地址 | 说明 |
|---|---|---|
| **主** | `https://cdn.jsdelivr.net/gh/ZhiLin-Sam/venera-sources@main/index.json` | 国内直连实测 3/3 |
| **等价备** | 把域名换成 `gcore.jsdelivr.net` / `fastly.jsdelivr.net` | 同一份内容的三个入口 |
| 有代理时可选 | `https://raw.githubusercontent.com/ZhiLin-Sam/venera-sources/main/index.json` | 更新最快；**国内直连不通** |
| 应急 | `https://gh-proxy.com/https://raw.githubusercontent.com/...` | 慢 10 倍 + 隐私风险 |
| 不用 | `ghfast.top` | 实测 3/3 超时 |

因为清单用**相对路径**（`fileName: sources/mirror/...`）且基准是"清单最终 URL"，
所以**换 host 不用改清单**，当前 80 个源脚本自动跟着走同一条线路。

## 已知局限（不要过度解读）

1. **单点测量**：一台机器、一个 ISP、一个时刻。国内不同运营商/地区差异很大 ——
   最终以**你手机上的实测**为准（手机浏览器直接打开清单 URL，能出 JSON 即通）。
2. **jsDelivr 分支引用有 CDN 缓存（已实测到具体延迟）**：
   2026-10-05 推送把清单从 57 条改成 56 条后，`@main` 在**数分钟内仍返回旧的 57 条 / 14,047 B**；
   同一时刻用 commit SHA 访问 `@f97e8e2` **立即返回新的 56 条 / 13,815 B**（内容与 git HEAD 一致）。
   **2026-10-26 复测（清单 56→60）**：推送后 `@main` 仍返回旧 56 条；调用
   `https://purge.jsdelivr.net/gh/ZhiLin-Sam/venera-sources@main/index.json` 后，
   `cdn.jsdelivr.net` 与 `fastly.jsdelivr.net` **立即**返回新 60 条 / 14,868 B，
   而 `gcore.jsdelivr.net` 在复测时仍返回旧 56 条（该域名缓存更久，建议只在主域名不可用时才用）。
   **purge 只清被请求的那一条 URL**：只 purge 清单时，端到端复核仍是 **58/60** ——
   `dongman_la`、`ffppt` 的镜像脚本还是旧版；把本次变更的每个镜像文件逐个 purge 后才 60/60。
   → 发布 SOP：purge 清单 + 对 `git diff --name-only <旧sha>..<新sha>` 里的每个 `sources/**`
   文件各 purge 一次。
   → **判据**：要确认"新内容真的发出去了"，用 `@<commit-sha>` 或 `@v1.0.0` 这类**不可变引用**；
   `@main` 适合日常订阅（接受延迟），要立即生效就在推送后按上面的 SOP purge。
   **2026-12-15 复测（刷新并入清洗：清单 60→80、镜像只留入选的 79 个）**：
   `raw.githubusercontent.com` 与不可变引用 `cdn.jsdelivr.net/gh/ZhiLin-Sam/venera-sources@a866e42/index.json`
   推送后立即返回新 80 条，逐项抓取全部 80 个源并与本地提交内容比对（CRLF/LF 归一）**80/80 一致**。
   对 `@main/index.json` 及本次新增/更新的 27 个 `sources/**` 文件逐条调用 purge，服务端均返回
   `status: finished`、`CF: true`、`FY: true`；传播期间节点曾短暂返回旧 60 条索引、旧版脚本或新增文件 404，
   不是推送失败。按主域名复测直到稳定后，**`cdn.jsdelivr.net` 与 `fastly.jsdelivr.net` 的 `@main` 订阅均 80/80**：
   索引 19,913 B、与本地 `index.json` 字节一致，80 个源全部 HTTP 200 且与提交版本一致。
   本次 **`gcore.jsdelivr.net@main` 在多次 purge 与数分钟等待后仍命中旧 60 条索引**（`age` 持续增长、`etag` 为旧值）；
   旧索引仍可解析但不会列出新增的 20 个源，需要新清单时优先用主域名、fastly 或不可变 SHA 地址。
   **2026-12-29 复测（结构仍 80 条 / 79 镜像；仅 `bilimanga` 1.2.9→1.3.1、`lizimh` 1.2.4→1.2.5）**：
   推送 `04a1044` 后立即探测，`raw.githubusercontent.com`、不可变引用
   `cdn.jsdelivr.net/gh/ZhiLin-Sam/venera-sources@04a1044/index.json` 与 `fastly.jsdelivr.net@main` 已是新版本；
   `cdn.jsdelivr.net@main` 与 `gcore.jsdelivr.net@main` 仍返回旧索引/旧脚本。按 SOP 对 `@main/index.json` 与
   两份变更脚本逐条 purge（`lizimh.js` 首次遇到临时 `error code: 525`，重试后同样 `finished`、`CF/FY: true`）。
   数秒后复查：**`cdn.jsdelivr.net@main` 与 `fastly.jsdelivr.net@main` 的索引均与本地 `index.json` 字节一致，
   逐项抓取全部 80 个源并核对内容 80/80 通过**；`@04a1044` 不可变引用与 raw main 也各为 80/80。
   `gcore.jsdelivr.net@main` 当时仍返回旧索引（`bilimanga=1.2.9`、`lizimh=1.2.4`）和旧版 `bilimanga.js`（1.2.9），
   仅 `lizimh.js` 已见 1.2.5；gcore 的滞后与 D15 记录一致，新版本请优先用主域名、fastly 或不可变 SHA。
3. DNS 同时返回 IPv6（如 `2a04:4e42::`、`2606:50c0::`）。若设备优先 IPv6 而该路径不通，
   可能表现为"偶发很慢"；这是设备/网络侧问题，与本仓无关。
4. 本表不含 Gitee —— 它需要**另建仓库**（与"不新建仓库"的决定冲突）且对 NSFW 内容有审核下架风险。

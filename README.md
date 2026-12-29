# quanx

Quantumult X 自用配置与分流规则。

## 目录结构

```
profiles/qx-template.conf   脱敏后的完整配置模板（含 27 个策略组）
rules/google.list           Google、Google Voice 和 YouTube 分流
rules/google-override.list  Google 的少量旧直连规则覆盖
rules/bybit.list            bybit.com 系列分流（走 bybit 组 / 菲律宾）
rules/bybit-eu.list         bybit.eu 系列分流（走 bybitEu 组 / 欧洲节点）
rules/custom.list           个人自定义分流
USGames.list                美区游戏分流
```

## 用法一：只订阅规则（推荐，改动零成本）

在配置文件的 `[filter_remote]` 中加入：

```
https://raw.githubusercontent.com/scccy/QuanX/main/rules/bybit.list, tag=bybit分流, force-policy=bybit, inserted-resource=true, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/scccy/QuanX/main/rules/bybit-eu.list, tag=bybitEU分流, force-policy=bybitEu, inserted-resource=true, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/scccy/QuanX/main/rules/custom.list, tag=自定义分流, update-interval=86400, opt-parser=true, enabled=true
```

规则改动推到仓库后，各设备按 `update-interval` 自动同步，不再需要手写 `[filter_local]`。

`bybit.list` 带 `inserted-resource=true`：因为 `[policy]` 里的策略组无法远程订阅，
`bybit` 组必须在本地存在；同时这条资源需要压过其它远程规则（如 `全球加速` 里
`DOMAIN-SUFFIX,bybit.com`），所以用 inserted-resource 提升到本地规则同级优先级。

## Google 分流（美国节点）

`Google`、`Gemini`、`YouTube` 三组都只使用 `美国节点`。搜索、登录、Gmail、Drive、Maps、Play、Google Voice、通用 API 和静态资源走 `Google`；Gemini 继续订阅独立的 AI 规则，YouTube 网页、资源和 API 一起走 `YouTube`。

已有设备请先从模板同步 `[policy]` 中的这三组，再从 `[filter_remote]` 同步 `Google分流` 和 `Google直连覆盖` 两条订阅，替换旧的 `Google Voice` 订阅，并移除旧的 `Ai-All-In-One` 订阅。`Google分流` 放在 `广告终结者` 之后、`国际媒体` 和 `全球加速` 之前；不加 `force-policy`，保留规则各自的策略。`Google直连覆盖` 只提升少量原先强制直连的下载、更新和推送主机，不提升通用 Google 域名规则，也不取消广告拦截。

## AI / 游戏分流

模板里已含 6 个专用策略组，规则来自上游（自动跟随更新，不必自己维护）：

| 策略组 | 规则来源 | 备用节点顺序 |
|---|---|---|
| ChatGPT | `TannayeJ/ai-vendor-rules` openai.list | 狮城 → 美国 → 菲律宾 |
| Claude | `TannayeJ/ai-vendor-rules` claude.list | 美国 → 日本 → 狮城 |
| Gemini | `VPSDance/ai-proxy-rules` google-ai.list | 仅美国 |
| Meta | `SynlenceLab/SynlenceRule` Meta.list（meta.ai / meta.com / Facebook / Instagram / WhatsApp / Threads / Llama 等） | 仅美国 |
| TikTok | `Semporia/TikTok-Unlock` TikTok.list | 台湾 → 美国 → 狮城 → 日本 → 香港 |
| 美区游戏 | 本仓库 `USGames.list` | 美国 → 自动选择 → direct |
| 国际游戏 | `blackmatrix7` Game.list | 美国 → 狮城 → 日本 → 台湾 → proxy |

实测节点可达性（2026-12）：TikTok 走台湾节点正常（`tiktok.com` 301、`www.tiktok.com` 200），
走美国/狮城节点时握手被掐断，故台湾放在首位。

ChatGPT、Claude、Gemini 和 Meta 使用各自的专用规则，不再订阅通用 AI 规则。
ChatGPT / Claude / Gemini / Meta / TikTok 保留 `inserted-resource=true`，避免被综合代理或流媒体订阅抢先匹配。

### bybit 的两套出口

`bybit.com`（全球站）→ `bybit` 组（菲律宾优先）；`bybit.eu`（EEA 站，API 在
`api.bybit.eu`）→ `bybitEu` 组（德国 → 法国 → 英国）。两者用不同 `.list`，
各自 `force-policy`，互不干扰。

## 用法二：整份配置（新设备初始化）

设置 → 下载配置，填入：

```
https://raw.githubusercontent.com/scccy/QuanX/main/profiles/qx-template.conf
```

⚠️ 下载配置会**覆盖**设备上的全部配置（节点订阅、证书一并覆盖）。导入后还需：

1. 在 `[server_remote]` 填自己的机场订阅（模板中已移除，含 token 一律不入库）；
2. 在 `[mitm]` 填 `passphrase` 与 `p12`，或重新安装证书。

## 注意

- 策略组（`[policy]`）在 Quantumult X 中**没有**远程订阅机制，只能本地维护；模板是它的分发载体。
- 本仓库不存放任何订阅链接、token、证书私钥。

# quanx

Quantumult X 自用配置与分流规则。

## 目录结构

```
profiles/qx-template.conf   脱敏后的完整配置模板（含 18 个策略组）
rules/bybit.list            bybit 全量分流
rules/custom.list           个人自定义分流
USGames.list                美区游戏分流
```

## 用法一：只订阅规则（推荐，改动零成本）

在配置文件的 `[filter_remote]` 中加入：

```
https://raw.githubusercontent.com/scccy/QuanX/main/rules/bybit.list, tag=bybit分流, force-policy=bybit, inserted-resource=true, update-interval=86400, opt-parser=true, enabled=true
https://raw.githubusercontent.com/scccy/QuanX/main/rules/custom.list, tag=自定义分流, update-interval=86400, opt-parser=true, enabled=true
```

规则改动推到仓库后，各设备按 `update-interval` 自动同步，不再需要手写 `[filter_local]`。

`bybit.list` 带 `inserted-resource=true`：因为 `[policy]` 里的策略组无法远程订阅，
`bybit` 组必须在本地存在；同时这条资源需要压过其它远程规则（如 `全球加速` 里
`DOMAIN-SUFFIX,bybit.com`），所以用 inserted-resource 提升到本地规则同级优先级。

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

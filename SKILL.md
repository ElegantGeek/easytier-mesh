---
name: easytier-mesh
description: "V4.2.1 · EasyTier 异地组网：只负责用 EasyTier 建立 / 恢复连接并验证隧道；用 `etm` CLI 查连接状态、验隧道、读 / 比对存档与本机自检；影响连通的全局项（网名/密钥/peers/端口/网段）首次 AI 定值（命名类问用户、其余自由发挥，创建或改写配置前先征得同意），落盘本 skill 专属目录 `~/.easytier-mesh/easytier-mesh.toml`，下次直接复用；按需生成用户设备配置；隧道通断以 `etm verify` 拿到 `P` 为判据。仅当用 EasyTier 组网时用；不用于其他 VPN 或普通网络排障。触发词：EasyTier、异地组网、虚拟局域网、组网、连接我的设备、配置 EasyTier、给我配置文件。"
metadata:
  version: "4.2.1"
  category: "workflow"
  tags: "easytier, mesh, vpn"
  owner: "ElegantGeek"
---

# EasyTier Mesh

只做一件事：用 EasyTier 建立 / 恢复连接并验证隧道。

工具：`etm`（`~/.local/bin/etm`，源 `cli/etm`，Python 3 单文件 / 仅 stdlib，子命令均支持 `--json`）：
- `etm status` → exit 0 已连接 / 1 未连接 / 2 环境异常
- `etm verify` → exit 0 拿到 `P` / 2 无握手 / 3 环境或参数错误
- `etm archive` → exit 0 有存档 / 1 无存档 / 2 解析错误
- `etm diff` → exit 0 一致 / 1 差异 / 2–3 读取或环境错误
- `etm doctor` → exit 0 无撞车 / 1 有撞车 / 3 环境异常（含 NAT 类型、端口映射、relay peer 诊断）

`A` = `~/.easytier-mesh/easytier-mesh.toml`（本 skill 专属存档，目录 700 / 文件 600；旧 `~/easytier/easytier-mesh.toml` 有则迁入）。
`G` = 影响连通的全局项：`network_name`、`network_secret`、`peers`、`port`、`subnet`。
`P` = 日志出现 `port-forward data-plane connected`（对端 TCP 栈握手）。

存档三份：`A`（本地主档）、发用户一份、用户给的云端地址（有就存一份）。`A` 只存 `G`，首次定值后照 `A` 走、不再变：

```toml
network_name = "<网名>"
network_secret = "<密钥>"
peers = ["<对等节点地址>"]
port = 11010
subnet = "<虚拟网段>"
```

- `network_name` + `network_secret`：同网设备必须一致（官方唯一硬要求）。
- `peers`：最初要连的对等节点，自己实测找可达的，可多条；官方无固定值（参考 `tcp://183.230.36.171:11010`、`tcp://225284.xyz:11010`、`tcp://47.92.208.217:11010`；`47.103.35.100` 实测握手超时，避开）。
- `port`：默认 `11010`，可改；`subnet`：本网 IPv4 网段（如 `10.144.144.0/24`），可自定。
- 其余（`ipv4`、`port_forward`、`no_tun`、装法、路径等）不入档，AI 自行决定。

## 流程

每次从第 1 步按分支走到结束（6 步内闭环）。

1. **查连接**：`etm status`：exit 0（已连接）→ 第 2 步；exit 1（未连接）→ 第 3 步；exit 2（工具 / 环境异常）→ 如实报错并停。
2. **已连接**：有 `A` → `etm diff`：exit 0（一致）→ 第 5 步；exit 1（差异）→ 先征得同意按 `A` 修本机配置并重启 → 第 5 步；exit 2–3（读取或环境错误）→ 报错停。没 `A` → 先问用户要旧档（文件或云端地址），不得跳过；拿到写回 `A` → 第 5 步；用户确认没有 → 从现网回读 `G`（`easytier-cli node config` / config 文件）→ 第 4 步。
3. **配置本机**：先问用户同意，同意前不写配置。有 `A` 照它配；没 `A` 新建——网名、hostname 问用户，其余自由发挥（密钥随机 16 位 hex；peers、端口、网段自定）；装包、TUN / no_tun、ipv4 自己定（hostname 带环境后缀保唯一，ipv4 避让已见地址，同 hostname / 同 ipv4 撞车就换）。出口：`etm status` exit 0 → 第 2 步；配置已写入 / 启动但读不到 IP 或服务起不来 → 如实说明，把本机配置交用户手动导入 / 自行安装，或报阻塞后结束。
4. **建存档**：把要写的 `G` 逐项列给用户看、问同意 → 写 `A` → 发用户一份；用户给云端地址就另存一份。出口：本地已写 → 第 5 步；用户拒绝 → 结束。
5. **发用户配置（按需）**：照 `A` + 本机现网拼用户设备 .toml（`network_name` / 密钥 / peer 照抄，只改 hostname 和 ipv4，去掉 no_tun）。本轮 `G` 有新增 / 修改 → 存文件交付并提醒重导；未变且用户没索要 → 不主动发；用户主动索要 → 发。出口：已发或未变无需发 → 第 6 步。
6. **验隧道**：调 `etm verify`（可带 `--peer` / `--port` / `--timeout`；`P` 由 CLI 判，自动试候选端口并清理临时转发）。exit 0 = 拿到 `P` → 隧道通（只到隧道层；对端无数据让用户去开对端服务）；exit 2 = 未验证（no_handshake / not_connected）→ 不许说通，只如实说未验证并请用户看对端（可 `etm doctor` 查本机侧撞车 / NAT）；exit 3 = 环境 / 参数错误，报出并停。peer / route 可见、`relay(n)`、rx/tx `0 B` 都不代表通；拿到 `P` 后不许再叫用户查 VPN / 重连。出口：结论已给 → 结束。

## 实测要点

- 少重启：要改的一次改完再重启；`port-forward add` 报 `configuration file is read-only`（`-c` 启动时）是正常，改配置重启一次即可；重启换 Peer ID、断线，避开限时窗口。
- 密钥 / 已用 IP 以 EasyTier 自身配置为准回读；临时转发由 `etm verify` 自动清理，手工加的要清掉。

## 红线

- `G` 只认 `A`；命名类（网名、hostname）必问，其余值不问、AI 自己定；改 `G` 先问用户，改了**必须重发用户配置**并提醒重导，未变且用户未索要不主动发，配好后不再动。
- 创建或改写任何配置文件（本机配置、存档、用户设备配置）前先问用户同意；用户主动索要的照发。
- 没有 `P`（兜底也没拿到）之前不许说「隧道通」；拿到 `P` 后不许再叫用户查 VPN / 重连。
- 本地主存档只放 `A`；本地丢了先找用户 / 云端要回，别重造。
- 密钥新配随机生成、不写进 skill；同网沿用存档密钥。

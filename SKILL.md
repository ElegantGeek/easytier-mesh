---
name: easytier-mesh
description: "V4.4.2 · EasyTier 异地组网：只负责用 EasyTier 建立 / 恢复连接并验证隧道，给出三档结论 `V`（通 / 降级 / 不通，只有「通」才算通）；用 `etm` CLI 完成状态检查、多实例/身份漂移诊断、隧道验活与独立临时实例 `rescue` 兜底；影响连通的全局项（网名/密钥/peers/端口/网段）首次 AI 定值（命名类问用户、其余自由发挥，创建或改写配置前先征得同意），落盘本 skill 专属目录 `~/.easytier-mesh/easytier-mesh.toml`，下次直接复用；按需生成用户设备配置；P2P 打洞失败时自动走端口转发救援，不把未验证说成通。仅当用 EasyTier 组网时用；不用于其他 VPN 或普通网络排障。触发词：EasyTier、异地组网、虚拟局域网、组网、连接我的设备、配置 EasyTier、给我配置文件。"
metadata:
  version: "4.4.2"
  category: "workflow"
  tags: "easytier, mesh, vpn"
  owner: "ElegantGeek"
---

# EasyTier Mesh

只做一件事：用 EasyTier 建立 / 恢复连接并验证隧道。判定与恢复动作尽量全交 `etm`，AI 只按退出码与关键字走。

工具：`etm`（`~/.local/bin/etm`，源 `cli/etm`，Python 3 单文件 / 仅 stdlib；子命令均支持 `--json`、`--rpc-portal <host:port>`、`--log-file <path>`）：
- `etm status` → exit 0 健康已连接 / 1 未连接 / 2 环境异常 / 4 已连接但降级（多实例、配置漂移或本地身份冲突）
- `etm diff` → exit 0 一致 / 1 差异（`G` 差异或 `identity_diff`）/ 2–3 读取或环境错误
- `etm verify` → exit 0 拿到 `P` / 2 无握手（payload 含 `port_forward=reachable|unreachable|none`）/ 3 环境或日志不可用
- `etm doctor` → exit 0 健康 / 1 需处理（实例、漂移、冲突、坏 peer、NAT 诊断与 `actions`）/ 3 环境异常
- `etm archive` → exit 0 有存档 / 1 无存档 / 2 解析错误
- `etm rescue` → 计划 exit 0；`--apply` 启动隔离临时节点并探活（成功 exit 0，启动/探活失败 exit 2）；`--stop-all` 清理全部受管临时节点

`A` = `~/.easytier-mesh/easytier-mesh.toml`（本 skill 专属存档，目录 700 / 文件 600；旧 `~/easytier/easytier-mesh.toml` 有则迁入）。
`G` = 影响连通的全局项：`network_name`、`network_secret`、`peers`、`port`、`subnet`。
`P` = 日志出现 `port-forward data-plane connected`（对端 TCP 栈握手）。
`V` = 最终结论，三档：`通` = 拿到 `P` 且 `etm doctor` 无 `config_drift` / `local_collisions` / `unhealthy_peers`、无受管实例以外的多实例，且目标 peer 不在 `relay_peers`；`降级` = 拿到 `P` 但有上述任一（`etm rescue` 自己的受管实例不算多实例），或目标 peer 在 `relay_peers`（慢速中继）；`不通` = 没拿到 `P`（含只有 `port_forward=reachable`）。目标 peer = `etm verify` / `etm rescue` 返回的 `peer`。

存档三份：`A`（本地主档）、发用户一份、用户给的云端地址（有就存一份）。`A` 只存 `G`，首次定值后照 `A` 走、不再变：

```toml
network_name = "<网名>"
network_secret = "<密钥>"
peers = ["<对等节点地址>"]
port = 11010
subnet = "<虚拟网段>"
```

- `network_name` + `network_secret`：同网设备必须一致（官方唯一硬要求）。
- `peers`：最初要连的对等节点，自己实测找可达的，可多条；官方无固定值（参考 `tcp://183.230.36.171:11010`、`tcp://225284.xyz:11010`、`tcp://47.92.208.217:11010`）。
- `port`：默认 `11010`，可改；`subnet`：本网 IPv4 网段（如 `10.144.144.0/24`），可自定。
- 其余（`ipv4`、`port_forward`、`no_tun`、装法、路径等）不入档；多实例/漂移/打洞失败时由 `etm rescue --apply` 自动选唯一 hostname/IP、健康 peer、独立 RPC 与本地转发。

## 流程

每次从第 1 步按分支走到结束。

1. **查连接**：`etm status`：exit 0 → 第 2 步；exit 1 → 第 3 步；exit 2 → 如实报错并停；exit 4（degraded）→ 不把 connected 当可用，先 `etm doctor`：有 `config_drift` 且本轮没修过 → 问用户同意后按 `A` 重写本机配置并重启一次（只用配置文件启动，禁用命令行 `--hostname` / `--ipv4` 覆盖），回第 1 步；其余（无 `config_drift` 或已修过一次）→ 第 6 步救援分支。出口：按分支进入第 1 / 2 / 3 / 6 步或报错结束。
2. **已连接**：有 `A` → `etm diff`：exit 0 → 第 5 步；exit 1 且仅 `G` 差异 → 先征得同意按 `A` 修本机配置并重启 → 第 5 步；exit 1 且含 `identity_diff` → 不重启原实例，走 `etm rescue --apply`（第 6 步）；exit 2–3 报错停。没 `A` → 先问用户要旧档（文件或云端地址），不得跳过；拿到写回 `A` → 第 5 步；用户确认没有 → 从现网回读 `G`（`easytier-cli node config` / config 文件）→ 第 4 步。出口：进入第 4 / 5 / 6 步或报错结束。
3. **配置本机**：先问用户同意，同意前不写配置。有 `A` 照它配；没 `A` 新建——网名、hostname 问用户，其余自由发挥（密钥随机 16 位 hex；peers、端口、网段自定）；装包、TUN / no_tun、ipv4 自己定（hostname 带环境后缀保唯一，ipv4 避让已见地址）；启动只用配置文件（不得加 `--hostname` / `--ipv4` 等覆盖身份的参数）。出口：`etm status` exit 0 → 第 2 步；exit 4 → 按第 6 步救援；配置已写入 / 启动但读不到 IP 或服务起不来 → 如实说明并交用户手动导入 / 自行安装，或报阻塞后结束。
4. **建存档**：把要写的 `G` 逐项列给用户看、问同意 → 写 `A` → 发用户一份；用户给云端地址就另存一份。出口：本地已写 → 第 5 步；用户拒绝 → 结束。
5. **发用户配置（按需）**：照 `A` + 本机现网拼用户设备 .toml（`network_name` / 密钥 / peer 照抄，只改 hostname 和 ipv4，去掉 no_tun）。本轮 `G` 有新增 / 修改 → 存文件交付并提醒重导；未变且用户没索要 → 不主动发；用户主动索要 → 发。出口：已发或未变无需发 → 第 6 步。
6. **验隧道与兜底**：调 `etm verify`（自动选实例、自动试候选端口与已有转发并做转发探活；多实例用 `etm doctor` 看实例后传 `--rpc-portal`，可带 `--peer` / `--port` / `--timeout`）。
   - exit 0：拿到 `P` → 第 7 步。
   - exit 2 且 `port_forward=reachable`：端口转发实测可达（**非 P2P 握手**，不得说「隧道通」），给用户可用本地转发 → 第 7 步。
   - exit 2 且 `port_forward=unreachable|none`：`etm doctor` 查 `config_drift` / `multiple_instances` / `local_collisions` / `unhealthy_peers` / `p2p_hint`；命中任一或原实例持续无握手 → `etm rescue --apply --peer <目标> --port <端口>`（目标可从已有转发推断；自动停旧受管救援实例、过滤坏 peer、选唯一 hostname/IP/独立 RPC 与本地转发）→ 用返回的 `local_bind` 连接，并用 `--rpc-portal <new_rpc>` 复验 → 第 7 步；rescue 仍 exit 2 → 第 7 步。
   - exit 3 且 `reason=multiple_instances`：按 `instances` 选 `--rpc-portal` 重跑 `etm verify`（回本步分支），或走救援分支 → 第 7 步；其他 exit 3：环境 / 日志不可用，报出 → 第 7 步。
   peer / route 可见、`relay(n)`、rx/tx `0 B` 都不代表通；不要在原实例反复重启；拿到 `P` 后不许再叫用户查 VPN / 重连。出口：`etm verify` / `rescue` 已给结果 → 第 7 步。
7. **结论 `V`**：调 `etm doctor`，按 `V` 定义对照 `verify` / `rescue` 与 doctor 的结果（`relay_peers`、`config_drift`、`unhealthy_peers`、`multiple_instances`、`local_collisions`）定 `V`，报 `V` + 依据 + 可用端点（有 `local_bind` 就带上）；`降级` / `不通` 列具体降级项；`unhealthy_peers` 非空 → 问用户同意后从 `A.peers` 剔除（G 变更，改后重发用户配置）。出口：`V` 已报 → 第 8 步。
8. **收尾**：`V=通` 且给了 `local_bind` → 受管 rescue 实例先留着用（报里说明「已保留，用完 `etm rescue --stop-all` 清」），由调用方（eglink）整链结束后清；其余情况现在 `etm rescue --stop-all`（自动停受管进程并删临时配置）。`etm doctor` 仍列出的非受管实例由用户决定是否停。出口：已清 或 已说明保留 → 结束。

## 实测要点

- `etm doctor` 会列出全部 `easytier-core` 实例、RPC、日志文件、live/config 身份漂移与坏 peer；多实例时用 `--rpc-portal` 精确选择，`etm` 只读所选实例的日志；`instances[].config_path` 在 `~/.easytier-mesh/instances/` 下的是 `etm rescue` 的受管实例（不算多实例）。
- `etm verify` 自动尝试临时转发；`-c` 启动的实例报 `configuration file is read-only` 时自动改探已有转发并触发 `P`，不要求先重启。
- `etm rescue --apply` 写临时隔离配置（600）到 `~/.easytier-mesh/instances/`、日志到 `~/.easytier-mesh/logs/`、登记 `~/.easytier-mesh/instances.json`；不改 `A`；需要清理时 `etm rescue --stop-all`。
- `local_collisions` 的对方若是远端同名同 IP 的 peer（陈旧节点 / 克隆配置）：本机删不掉它，换本机唯一 hostname / ipv4 重启或走 `etm rescue`。
- 配置里积压的旧 `[[port_forward]]` 会被 `etm verify` 逐个探测（慢）→ 清掉失效转发。

## 红线

- `G` 只认 `A`；命名类（网名、hostname）必问，其余值不问、AI 自己定；改 `G` 先问用户，改了**必须重发用户配置**并提醒重导，未变且用户未索要不主动发，配好后不再动。
- 创建或改写 `A`、本机配置、用户设备配置前先问用户同意；用户主动索要的照发。`etm rescue --apply` 属恢复动作，按用户已授权直接执行，不另问。
- 没有 `P` 之前不许说「隧道通」；`port_forward=reachable` 只能报端口转发可达；只有 `V=通` 才能说「通」，`V=降级` / `不通` 照实报；拿到 `P` 后不许再叫用户查 VPN / 重连。
- 启动实例只用配置文件，不得用 `--hostname` / `--ipv4` 等命令行参数覆盖身份（会 config_drift）；`unhealthy_peers` 要问用户同意后才从 `A.peers` 剔除。
- 本地主存档只放 `A`；本地丢了先找用户 / 云端要回，别重造。
- 密钥新配随机生成、不写进 skill；同网沿用存档密钥。

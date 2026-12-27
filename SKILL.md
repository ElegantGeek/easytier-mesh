---
name: easytier-mesh
description: "V3.3.0 · EasyTier 异地组网：只负责用 EasyTier 建立 / 恢复连接并验证隧道；影响连通的全局项（网名/密钥/peers/端口/网段）首次 AI 定值（命名类问用户、其余自由发挥，创建或改写配置前先征得同意），落盘本 skill 专属目录 `~/.easytier-mesh/` 固定；流程强制不跳步：先查连接→没连就配→没存档就问用户要或建→配置有变或用户索要才发用户配置→做隧道连通检查。仅当用 EasyTier 组网时用；不用于其他 VPN 或普通网络排障。触发词：EasyTier、异地组网、虚拟局域网、组网、连接我的设备、配置 EasyTier、给我配置文件。"
metadata:
  version: "3.3.0"
  category: "workflow"
  tags: "easytier, mesh, vpn"
  owner: "ElegantGeek"
---

# EasyTier Mesh

## 通用配置文件

只存全局连通项，写进存档后照存档走、不再变：

```toml
network_name = "<网名>"
network_secret = "<密钥>"
peers = ["<对等节点地址>"]
port = 11010
subnet = "<虚拟网段>"
```

- `network_name` + `network_secret`：同网设备必须一致（官方唯一硬要求）。
- `peers`：最初要连的对等节点，自己找可达的实测，可多条；官方无固定值（参考 `tcp://47.103.35.100:11010`、`tcp://47.92.208.217:11010`）。
- `port`：监听端口，默认 `11010`，可改；`subnet`：本网 IPv4 网段（如 `10.144.144.0/24`），可自定。

三份：本地 `~/.easytier-mesh/easytier-mesh.toml`（主，本 skill 专属目录，跨对话保留；旧位置 `~/easytier/easytier-mesh.toml` 有则迁入）、发用户一份、用户给的云端地址（有就存一份）。

ipv4、port_forward、no_tun、装法、路径等不入档，AI 自行决定。

## 流程

1. **查连接**：`easytier-cli node` 能读到虚拟 IP 即已连接。出口：已连接 → 第 2 步；未连接 → 第 3 步。
2. **已连接**：有本地存档时，与现网一致直接沿用，不一致先征得同意再按存档修本机配置并重启；没本地存档时**必先问用户要旧档（文件或云端地址）**、不得跳过，拿到写回本地，用户确认没有则从现网回读那几项（`easytier-cli node config` / config 文件）。出口：有存档且一致或已修好，或已取回旧档 → 第 5 步；无存档且现网回读完 → 第 4 步。
3. **配置本机**：**先问用户同意**，同意前不写配置；有存档照它配；没存档新建——**网名、hostname 问用户**，其余自由发挥（密钥随机 16 位 hex；peers、端口、网段自定）；装包、TUN / no_tun、ipv4 自己定（hostname 带环境后缀保唯一，ipv4 避让已见地址，同 hostname / 同 ipv4 撞车就换）。出口：`easytier-cli node` 读到虚拟 IP → 第 2 步；配置已写入/启动但读不到虚拟 IP 或服务起不来（no_tun / 权限 / 安装受阻）→ 不伪造连通：如实说明状态，把本机配置交给用户手动导入/自行安装，或如实报阻塞后结束。
4. **建通用配置文件**：要写的值**逐项列出**给用户看、问同意 → 写本地 `~/.easytier-mesh/easytier-mesh.toml` → 发用户一份；用户给云端地址就另存一份。出口：本地已写 → 第 5 步；用户拒绝 → 到此为止。
5. **发用户配置（按需）**：照存档 + 本机现网拼出用户设备 .toml（network_name / 密钥 / peer 照抄，只改 hostname 和 ipv4，去掉 no_tun）。分支：本轮新增/改了影响连通的值 → 存文件交付并提醒重导；配置未变且用户没索要 → 不主动发；用户主动索要 → 发（同上拼法）。出口：已发，或未变无需发 → 第 6 步。
6. **连通检查（每次）**：先核对 `port-forward list` 目标是当前 peer，旧转发删掉。peer/route 可见只是路由层；`relay(n)`、rx/tx `0 B` 不代表不通。**隧道判据 = 发一个 port-forward 探测拿到对端 TCP 栈的握手**（日志出现 `port-forward data-plane connected`，看不到就 `easytier-cli logger set debug` 或看日志文件；哪怕对端没开服务、随后 EOF / 无数据，也证明隧道通）。握手成功但没数据 → **EasyTier 隧道通**，结论到隧道层，让用户去开对端服务。全部探测都 `DeadlineExceeded` 不能就此下结论：**必换端口 / 换目标兜底再探**（换一个历史回过 SYN-ACK 的端口，或另开一条 port-forward），拿到 `data-plane connected` 即判隧道通；全部无握手 → 先做本机侧自查（hostname / ipv4 冲突 → 转发目标 → 中继），仍不行才如实说只验证到 peer/route 层并让用户看对端。确知在监听的服（如返回 401 的接口）拿到应用响应可作加分佐证，不是必需。出口：结论已给 → 结束。

## 红线

- **流程强制**：每次调用从第 1 步开始，逐条走、达成出口才进下一步；不许跳步、并步、漏步，用户催也照走。漏任一步 = 本轮作废，退回该步补做。
- **问值边界**：命名类（网名、hostname）必问；其余值不问、AI 自己定。
- 影响连通的值（network_name / 密钥 / peers / 端口 / 网段）只认通用配置文件；要改先问用户，改了**必须重发用户配置**并提醒重导；配置未变且用户没索要不主动发（不禁止发：用户索要或新对话重导可发）；配好后不再动。
- 创建或改写任何配置文件（本机配置、存档、用户设备配置）前都先问用户同意；用户主动索要的照发。
- 没有 `data-plane connected` 握手记录（兜底也没拿到）之前，不许下"隧道通"；有记录后不许再叫用户查 VPN / 重连。
- 存档三份；本地主存档只放本 skill 专属目录 `~/.easytier-mesh/`；本地丢了先找用户 / 云端要回，别重造。
- 密钥新配随机生成、不写进 skill；同网沿用存档密钥。
- 撞车：peer 出现同 hostname 或同 ipv4 → 改唯一 hostname 和顺延 ipv4，重启。
- 少重启：要改的一次改完再重启；`port-forward add` 报 `configuration file is read-only`（`-c` 启动时）是正常，改配置重启一次即可；重启换 Peer ID、断线，避开限时窗口。
- 常用 `easytier-cli` 的 node / peer / route / port-forward；临时转发用完清掉；密钥 / 已用 IP 以 EasyTier 自身配置为准回读。
- 越自由越好：不列对照表和排障表；装不了 / 提权不了就换法子（用户目录、no_tun 等），实在不行把配置给用户自己装。

# easytier-mesh
> EasyTier 异地组网 skill + etm CLI：只负责用 EasyTier 建立 / 恢复连接并验证隧道，首次配置落盘专属目录供下次直接复用

## 功能
- 只负责用 EasyTier 建立 / 恢复异地组网连接并验证隧道
- cli/etm：Python 3 单文件 CLI（仅 stdlib）——status / verify / archive / diff / doctor / rescue，均支持 --rpc-portal 与 --log-file
- etm status 识别多实例、配置漂移与本地身份冲突（exit 4 degraded），etm diff 同时检查运行身份与磁盘配置漂移
- etm doctor 列出全部 easytier-core 实例、RPC、日志归属、冲突、坏 peer 与 NAT/relay 诊断
- etm verify 自动试候选端口和已有 port-forward，区分 P 握手与 port_forward=reachable，避免 read-only 误判
- etm rescue 用唯一 hostname/IPV4、健康 peer、独立 RPC 与本地转发启动隔离临时节点并探活，支持 --stop-all 清理
- 影响连通的全局项（网名 / 密钥 / peers / 端口 / 网段）落盘本 skill 专属目录 ~/.easytier-mesh/easytier-mesh.toml，下次直接复用
- 结论 `V` 三档：`通`（拿到 P + doctor 无 config_drift/local_collisions/unhealthy_peers + 非受管多实例 + 目标 peer 非 relay；rescue 自己的受管实例不算多实例）/ `降级` / `不通`（含仅 `port_forward=reachable`）；只有 `通` 才算通
- `config_drift` → 问用户后按存档 `A` 重写本机配置并重启一次（禁用命令行 `--hostname` / `--ipv4` 覆盖身份）；`unhealthy_peers` 问用户后从 `A.peers` 剔除；每轮结束 `etm rescue --stop-all` 清理受管临时实例
- 仅用于 EasyTier 组网；不用于其他 VPN 或普通网络排障

## 技术栈 / 目录
- 技术栈：Markdown、Agent Skills、EasyTier、Python 3
- 关键目录：SKILL.md、cli/etm

## 构建与运行
```bash
# 安装依赖
将 SKILL.md 放入当前环境用户 skill 根目录的 easytier-mesh/SKILL.md（如 .user_skills/easytier-mesh/SKILL.md）；安装 CLI：install -m 755 cli/etm ~/.local/bin/etm（Python 3，仅 stdlib）

# 构建
无构建；python3 -m py_compile cli/etm 可做语法校验

# 运行
etm status / etm verify / etm archive / etm diff / etm doctor / etm rescue；Agent 会话中触发 easytier-mesh skill 按 SKILL.md 流程执行

# 测试 / 校验
egs-lint 0.4.4（spec EGS 4.1.3）PASS；python3 -m py_compile 通过；真实 EasyTier 实例测试 status / diff（漂移）/ doctor / verify（P 握手与无握手）/ rescue --apply 实际启动并拿到 port-forward data-plane connected，--stop-all 清理受管实例与临时配置/日志
```

## 使用
放入 .user_skills/easytier-mesh/SKILL.md 并把 cli/etm 装到 PATH（如 ~/.local/bin/etm）后，对 Agent 说「用 EasyTier 给我连上设备」或「配置 EasyTier」；触发词：EasyTier、异地组网、虚拟局域网、组网、连接我的设备、配置 EasyTier、给我配置文件。CLI 可直接用：etm status [--rpc-portal <host:port>] [--json]；etm verify [--rpc-portal <host:port>] [--peer <host|ipv4>] [--port <n> ...] [--timeout <s>] [--json]；etm archive [--json]；etm diff [--rpc-portal <host:port>] [--json]；etm doctor [--rpc-portal <host:port>] [--json]；etm rescue [--apply|--stop-all|--stop <id|pid>] [--peer <host|ipv4>] [--port <n>] [--local-port <n>] [--new-rpc <host:port>] [--json]。首次连接会先征得同意再创建配置，并把通用配置文件保存到 ~/.easytier-mesh/easytier-mesh.toml，下次直接复用。

## 版本与发布
- 当前版本：4.4.1
- 产物 / 下载：GitHub Releases：https://github.com/ElegantGeek/easytier-mesh/releases

# easytier-mesh
> EasyTier 异地组网 skill + etm CLI：只负责用 EasyTier 建立 / 恢复连接并验证隧道，首次配置落盘专属目录供下次直接复用

## 功能
- 只负责用 EasyTier 建立 / 恢复异地组网连接并验证隧道
- cli/etm：Python 3 单文件 CLI（仅 stdlib）——etm status 查连接、etm verify 验隧道、etm archive / etm diff 读 / 比对存档、etm doctor 本机自查
- etm doctor 诊断 hostname/ipv4 撞车、NAT 类型（HardSymmetric 等）、端口映射可用性与 relay peer
- 首次连接创建配置，影响连通的全局项（网名 / 密钥 / peers / 端口 / 网段）落盘本 skill 专属目录 ~/.easytier-mesh/easytier-mesh.toml
- 下次连接直接读取本地存档复用；旧位置 ~/easytier/easytier-mesh.toml 有则迁入
- 隧道通断以 port-forward 的 data-plane connected 握手为判据（etm verify 退出码 0 / 2）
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
etm status / etm verify / etm archive / etm diff / etm doctor；Agent 会话中触发 easytier-mesh skill 按 SKILL.md 流程执行

# 测试 / 校验
egs-lint（EGS 4.1.1 机械检查 PASS）；etm 已用临时 EasyTier 节点、真实日志与 fake CLI 测试 status / verify（exit 0 与 2）/ archive / diff / doctor（含 NAT 诊断）
```

## 使用
放入 .user_skills/easytier-mesh/SKILL.md 并把 cli/etm 装到 PATH（如 ~/.local/bin/etm）后，对 Agent 说「用 EasyTier 给我连上设备」或「配置 EasyTier」；触发词：EasyTier、异地组网、虚拟局域网、组网、连接我的设备、配置 EasyTier、给我配置文件。CLI 可直接用：etm status [--json]；etm verify [--peer <host|ipv4>] [--port <n> ...] [--timeout <s>] [--json]；etm archive [--json]；etm diff [--json]；etm doctor [--json]。首次连接会先征得同意再创建配置，并把通用配置文件保存到 ~/.easytier-mesh/easytier-mesh.toml，下次直接复用。

## 版本与发布
- 当前版本：4.2.0
- 产物 / 下载：GitHub Releases：https://github.com/ElegantGeek/easytier-mesh/releases

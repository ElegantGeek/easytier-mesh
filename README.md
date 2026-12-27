# easytier-mesh
> EasyTier 异地组网 skill：只负责用 EasyTier 建立 / 恢复连接并验证隧道，首次配置落盘专属目录供下次直接复用

## 功能
- 只负责用 EasyTier 建立 / 恢复异地组网连接并验证隧道
- 首次连接创建配置，影响连通的全局项（网名 / 密钥 / peers / 端口 / 网段）落盘到本 skill 专属目录 ~/.easytier-mesh/easytier-mesh.toml
- 下次连接直接读取本地存档复用，旧位置 ~/easytier/easytier-mesh.toml 有则迁入
- 按需生成用户设备 .toml，并用 port-forward 握手 data-plane connected 作为隧道连通判据
- 仅用于 EasyTier 组网；不用于其他 VPN 或普通网络排障

## 技术栈 / 目录
- 技术栈：Markdown、Agent Skills、EasyTier
- 关键目录：.

## 构建与运行
```bash
# 安装依赖
将 SKILL.md 放入当前环境用户 skill 根目录的 easytier-mesh/SKILL.md（如 .user_skills/easytier-mesh/SKILL.md）

# 构建
无构建（纯 Markdown 单文件 skill，无需编译）

# 运行
在 Agent 会话中触发 easytier-mesh skill，按 SKILL.md 流程查连接、配置本机、建 / 读存档并验证隧道

# 测试 / 校验
egs-lint SKILL.md（EGS 3.7.2 机械检查 PASS）
```

## 使用
放入 .user_skills/easytier-mesh/SKILL.md 后，对 Agent 说「用 EasyTier 给我连上设备」或「配置 EasyTier」；触发词：EasyTier、异地组网、虚拟局域网、组网、连接我的设备、配置 EasyTier、给我配置文件。首次连接会先征得同意再创建配置，并把通用配置文件保存到 ~/.easytier-mesh/easytier-mesh.toml，下次直接复用。

## 版本与发布
- 当前版本：3.3.0
- 产物 / 下载：GitHub Releases：https://github.com/ElegantGeek/easytier-mesh/releases

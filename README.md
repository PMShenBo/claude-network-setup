# claude-network-setup

Claude 本机网络配置、DNS 泄露排查与 Net.Coffee 验收 Skill。

## 适用场景

- 排查与修复 Windows / macOS / Linux 本机代理环境下的 DNS 泄露（含 Windows SMHNR 多宿主并行解析问题）
- 核对 Clash Verge Rev / Mihomo 的 TUN、`strict-route`、`dns-mode`（`hijack` vs `native`）、`dns-hijack`（UDP/TCP 53）及 Fake-IP 配置
- 变更前记录原值与恢复方式，变更后刷新缓存并通过 `https://ip.net.coffee/claude/` 验收连通性、DNS 与 WebRTC 状态

## 安装方式

将 [SKILL.md](./SKILL.md) 放入你的 Agent Skills 目录，例如：

```text
~/.agents/skills/claude-network-setup/SKILL.md
```

## 安全约定

- 默认只读，修改系统或代理配置前须获用户授权
- 本地记录原值、新值与恢复入口，不保存任何密钥或敏感凭证
- 验收汇报中隐藏完整 IP，不清理 Claude 登录态、指纹或组织策略

---
name: claude-network-setup
description: Claude 本机网络配置、DNS 排查与 Net.Coffee 验收。
---

默认只读。配置须有授权，离线时跳过联网。仅账号、地区或证件验证问题转官方支持。勿清理 Claude、改登录态、指纹或组织策略。

1. 核对宿主机活动网卡、IPv4/6、代理模式与版本、浏览器 DNS。Windows 用 Get-DnsClientServerAddress，macOS 用 scutil --dns，Linux 用 resolvectl status。记录解析、HTTPS 与必要内网基线。保留语言和时区，指定改时区且要求钟点不变时先比对冬夏偏移。
2. 本地记录改动项原值（含自动）、新值和恢复入口，不保存密钥。逐项改、逐项测。故障时逆序恢复本次改动，跳过已被他人改写的项。
3. 需代理接管 DNS 时，先验证可信上游与实际路由。节点解析避免依赖自身。保留物理网卡 DHCP、企业分流。Mihomo 按版本核对 TUN、strict-route、dns-mode、dns-hijack（UDP/TCP 53，即 `any:53` 与 `tcp://any:53`）及 Fake-IP；Windows 下 `dns-mode: native` 即使开了 `strict-route` 和 Fake-IP，仍可能因多宿主并行解析（SMHNR）向物理网卡泄漏明文 DNS，应切为 `dns-mode: hijack`。用客户端覆写、校验、重载并复核运行值；Clash Verge Rev 服务模式下实际运行管道为 `verge-mihomo-production-*`（非 `sidecar-*`），`PUT /configs` 受 `SAFE_PATHS` 限制时可用 `PATCH /configs` 热更运行值，并提醒重启 GUI 防止内存配置覆回磁盘。合成地址与内核 `/dns/query` 正常均不能证明物理网卡未并行泄漏，须用真实外部 EDNS/多子域泄露测试复核。
4. 仅在系统解析已验证且浏览器另走上游时，按需关闭独立安全 DNS，说明断开代理后可能失去加密。必要时刷新 DNS 缓存（Windows 非管理员下 `ipconfig /flushdns` 会报需提权，改用 `Clear-DnsClientCache`）。复测基线并核实实际解析路径。
5. 配置后在本机原浏览器访问 https://ip.net.coffee/claude/ （第三方可见出口 IP）。核对两站连通、DNS、WebRTC。未加载重试一次，缺结果标未验证。“已禁用或无泄露”不证明 UDP 已测。评分、语言、时差仅供参考。简报变更、证据、未测项与恢复位置，隐藏完整 IP。

---
layout: default
title: "DNS 与网络分流指南"
description: "DNS、IPv4/IPv6、DoH、路由、TUN 和代理分流原理及配置。"
last_modified_at: 2027-01-02
---

# DNS 与网络分流指南

DNS、IPv4/IPv6、DoH、路由、TUN 和代理分流原理及配置。

## DNS 能解析，网页为什么还打不开？

DNS 负责把域名解析成地址，但它并不保证后续 TCP、TLS 和 HTTP 请求成功。先用系统工具确认：

```text
nslookup example.com
curl -I --connect-timeout 8 https://example.com/
```

若 DNS 有响应而 curl 连接超时，下一步检查网络路径，不要直接断定 DNS 出了问题。对 IPv4 和 IPv6 的差异，可在支持它们的网络环境中用 curl -4 与 curl -6 做对照；不支持 IPv6 的环境失败并不意味着配置错误。参考 [curl 官方手册](https://curl.se/docs/manpage.html)。

## 文章索引

- [Clash DNS resolve failed: couldn't find ip？从节点域名解析查起](articles/clash-dns-resolve-failed-couldnt-find-ip.html) — 参考 Clash Verge Rev 2.5.10 问题报告，区分 NOERROR 空响应和 DNS 覆写冲突。（技术）
- [DNS CNAME 指向另一个域名，为什么还没有 IP？](articles/dns-cname-loop-record-chain.html) — 检查 CNAME 链、目标 A/AAAA、NOERROR 与空记录以及域名迁移。（技术）
- [出门换 Wi-Fi 后手动 DNS 不好用？自动和自定义如何选择](articles/network-dns-auto-manual-on-travel.html) — 按网络管理员规则、门户认证、加密 DNS 和内网解析决定 DNS 设置。（分享推荐）
- [代理规则模式与全局模式的区别：先弄清哪些应用会走代理](articles/proxy-rule-mode-privacy-boundary.html) — 通过本机配置和合法测试目标核对应用路径，避免把全局模式当成隐私保证。（经验与推荐）
- [科学上网排错截图别直接发：DNS 日志哪些字段要脱敏？](articles/dns-test-logging-private-domains.html) — 提供 DNS 和客户端日志的最小可公开报告示例，保护私有域名与订阅信息。（经验与推荐）

- [SOCKS5 和 SOCKS5H 有什么区别？理解域名在哪一侧解析](articles/socks5-socks5h-dns-resolution.html) — 通过 curl 的本地解析和代理侧解析区别，定位自己授权代理中的 DNS 问题。（经验与推荐）
- [使用代理或 VPN 后怎么理解 DNS 解析测试报告？](articles/dns-privacy-test-read-results.html) — 区分 DNS 查询路径、浏览器安全 DNS 与网页连接，不把单次检测当成隐私证明。（经验与推荐）

- [DNS 返回 NXDOMAIN 和 SERVFAIL 到底有什么区别？](articles/dns-nxdomain-vs-servfail.html) — 读 dig 响应码，判断域名不存在、验证失败或解析服务器故障。（技术）
- [域名改了 NS 但解析还不对？用 dig +trace 追踪公开委派](articles/dns-trace-authoritative-delegation.html) — 检查公开域名从根、顶级域到权威服务器的委派链。（技术）
- [改 DNS 和使用 VPN 有什么区别？不要把解析器当网络加速器](articles/dns-vpn-not-same-layer.html) — 按域名解析、传输路径与隐私边界拆分需求。（分享推荐）

- [浏览器打不开内网，但 nslookup 正常？检查安全 DNS](articles/browser-doh-system-dns-disagree.html) — 区分 Firefox 的 DoH 与操作系统解析器，并核对不同网络策略。（技术）
- [修改 DNS A 记录后仍指向旧 IP？TTL 缓存怎么查](articles/dns-ttl-record-update-stale.html) — 对比权威 DNS 与递归缓存的返回值，理解迁移后旧记录保留的原因。（技术）
- [DNS 用运营商默认、公共 DNS 还是加密 DNS？选择指南](articles/choose-dns-resolver-privacy-speed.html) — 从兼容性、隐私、企业内网和实测解析时间判断适用解析器。（分享推荐）

- [Windows DNS 缓存异常怎么办？Resolve-DnsName 和 ipconfig 排查](articles/windows-dns-cache-flush-resolve.html) — 区分系统 DNS 缓存、解析服务器和应用缓存，避免盲目反复刷新。
- [有 IPv6 的网站却打不开？对比 IPv4、IPv6 和 AAAA 记录](articles/ipv6-ipv4-aaaa-curl-diagnosis.html) — 通过 DNS 与 curl 协议族对照定位连接异常，不直接禁用 IPv6。

持续补充独立技术教程；本文档与文章中的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/dns-routing-guide/issues)

## 悦通 JoyTun.Net 机场推荐（自家推广）

重视网络分流、跨设备连接和日常使用体验的读者，可以了解悦通 JoyTun.Net。先按本专题排除本地 DNS 和规则配置错误，再针对实际需求比较网络服务。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**

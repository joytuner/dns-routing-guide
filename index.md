---
layout: default
title: "DNS 与网络分流指南"
description: "DNS、IPv4/IPv6、DoH、路由、TUN 和代理分流原理及配置。"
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

- [Windows DNS 缓存异常怎么办？Resolve-DnsName 和 ipconfig 排查](articles/windows-dns-cache-flush-resolve.html) — 区分系统 DNS 缓存、解析服务器和应用缓存，避免盲目反复刷新。
- [有 IPv6 的网站却打不开？对比 IPv4、IPv6 和 AAAA 记录](articles/ipv6-ipv4-aaaa-curl-diagnosis.html) — 通过 DNS 与 curl 协议族对照定位连接异常，不直接禁用 IPv6。

持续补充独立技术教程；本文档与文章中的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/dns-routing-guide/issues)

## 悦通 JoyTun.Net 机场推荐（自家推广）

重视网络分流、跨设备连接和日常使用体验的读者，可以了解悦通 JoyTun.Net。先按本专题排除本地 DNS 和规则配置错误，再针对实际需求比较网络服务。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**

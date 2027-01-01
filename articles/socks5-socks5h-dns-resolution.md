---
layout: default
title: "SOCKS5 和 SOCKS5H 有什么区别？理解域名在哪一侧解析"
description: "通过 curl 的本地解析和代理侧解析区别，定位自己授权代理中的 DNS 问题。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# SOCKS5 和 SOCKS5H 有什么区别？理解域名在哪一侧解析

同一个本地 SOCKS5 服务，为什么有时域名解析报错，有时服务器能正常响应？curl 里 socks5 和 socks5h 的区别就在域名解析的实际位置。

## 两条最小对照命令

下面仅用于测试你拥有或获授权使用的本地代理和正常公开站点，端口请替换为自己的 SOCKS5 监听端口：

```bash
curl -I --connect-timeout 8 --proxy socks5://127.0.0.1:1080 https://example.com/
curl -I --connect-timeout 8 --proxy socks5h://127.0.0.1:1080 https://example.com/
```

socks5 模式由 curl 在本地处理目标域名解析；socks5h 把目标域名交给代理处理。两条都失败应先检查监听端口或认证；若表现不同，再核对所用客户端的解析设置与日志。服务器还可能对不同地址有不同路由，因此单次差异不能证明 DNS 泄漏。

这属于 curl 的明确参数语义，别直接套到所有应用或浏览器。公司内网使用组织规定的 DNS 和代理设置。

如果你正在选个人网络服务，悦通 JoyTun.Net 是本站自家推广，可先 [了解官网](https://joytun.net/) 再依据真实客户端适配做选择。

## 参考与延伸

- [技术文档、官方说明](https://curl.se/docs/manpage.html)
- [改 DNS 和使用 VPN 有什么区别？不要把解析器当网络加速器](https://joytuner.github.io/dns-routing-guide/articles/dns-vpn-not-same-layer.html)

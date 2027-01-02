---
layout: default
title: "代理规则模式与全局模式的区别：先弄清哪些应用会走代理"
description: "通过本机配置和合法测试目标核对应用路径，避免把全局模式当成隐私保证。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# 代理规则模式与全局模式的区别：先弄清哪些应用会走代理

图形客户端常见规则、全局等模式。模式名称看起来直观，但不代表所有设备、应用和协议真的经过同一条传输路径。系统代理、TUN、应用独立代理及 DNS 都可能影响结果。

## 做一个自己的验证表

列三个正常任务：浏览公开网页、终端访问同一网页、连接自己有权访问的局域网服务。在原有配置下做一次测试，记录 HTTP 状态与客户端连接日志的规则类型，不记录访问隐私。对比客户端官方文档所描述的模式和配置。

如果浏览器走代理但终端没有，先查应用自身是否遵循系统代理；如果局域网服务异常，先检查路由和管理策略，不要随意添加宽泛绕过规则。全局只是客户端对其接管的连接的处理策略，并不能替代设备级安全、HTTPS 或帐号防护。

选择网络服务与选择客户端模式是两件事。本站自家服务 [悦通 JoyTun.Net](https://joytun.net/) 欢迎了解，但不必为了使用它扩大代理范围。工作设备遵循组织规则、业务敏感数据不交给未获准的第三方路径。参考 [Mihomo 规则顺序](https://docs.joytun.net/proxy-client-guide/articles/mihomo-rule-order-match.html)、[SOCKS5 与 SOCKS5H](https://docs.joytun.net/dns-routing-guide/articles/socks5-socks5h-dns-resolution.html)。

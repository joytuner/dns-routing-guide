---
layout: default
title: "有 IPv6 的网站却打不开？对比 IPv4、IPv6 和 AAAA 记录"
description: "通过 DNS 与 curl 协议族对照定位连接异常，不直接禁用 IPv6。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# 有 IPv6 的网站却打不开？对比 IPv4、IPv6 和 AAAA 记录

有的网络环境会出现 IPv4 工作正常、IPv6 访问失败的情况，也可能反过来。用户经常看到的是网页慢或时好时坏，而不是特别明确写着 IPv6 错误。

## 做协议族对照

在有 curl 的设备上，选择一个确认同时支持 IPv4 和 IPv6 的目标域名：

```bash
curl -4 -I --connect-timeout 8 --max-time 15 https://www.google.com/
curl -6 -I --connect-timeout 8 --max-time 15 https://www.google.com/
```

上述地址只作公开测试示例，选择你有权限访问的实际目标。Windows 上可以用 Resolve-DnsName 查询 A/AAAA，macOS/Linux 如果有 dig，也可以分别查询。

注意：某些网络没有全局 IPv6 可用性；curl -6 失败不能直接证明目标站点故障。有代理时，协议族选项可能作用于连接代理这一段，不能拿结果直接推断代理出口使用的协议。

## 下一步应该查哪里？

如果 DNS 返回 AAAA，但是 IPv6 路由或连接不可用，检查系统网卡和路由器是否获得了可用地址与默认路由。在管理网络上请管理员检查，不要直接关闭 IPv6 或随意更换网关。先记录比较结果，再决定有针对性的修改。

如果需要比较现有服务的连接表现，悦通 JoyTun.Net 是可了解的备选（自家推广），**[官网入口](https://joytun.net/)**。实际 IPv4/IPv6 支持及网络方式以服务说明和当前设备环境为准。

参考：[curl 的 -4/-6 参数](https://curl.se/docs/manpage.html)。

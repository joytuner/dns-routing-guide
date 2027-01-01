---
layout: default
title: "Windows DNS 缓存异常怎么办？Resolve-DnsName 和 ipconfig 排查"
description: "区分系统 DNS 缓存、解析服务器和应用缓存，避免盲目反复刷新。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Windows DNS 缓存异常怎么办？Resolve-DnsName 和 ipconfig 排查

网站突然解析到异常地址、一个浏览器能打开另一个不行，有时候确实和 DNS 有关。不过刷新 DNS 缓存只解决本机缓存的问题，不能把服务器夹在网络里的所有错误都修好。

## 先看看当前解析结果

在 PowerShell 执行：

```powershell
Resolve-DnsName example.com -Type A
Resolve-DnsName example.com -Type AAAA
ipconfig /displaydns
```

A 记录对应 IPv4，AAAA 对应 IPv6，目标域名不一定同时具有两种。displaydns 显示系统 DNS 解析缓存，内容可能包含访问过的域名，不宜整个贴在论坛或截图发给陌生人。

如果确认该记录确实过期，可在有权限的命令提示符运行：

```powershell
ipconfig /flushdns
Resolve-DnsName example.com
```

这不会改变路由器、运营商或者第三方 DNS 服务器自身的缓存；部分浏览器也可能有自己独立的解析和缓存策略。刷新后若仍然异常，记录实际结果并与管理员确认所使用的解析服务是否正确。

当 DNS 正常但连接还是超时，继续检查 TCP、TLS 或目标服务，不要无限次重置网络。

**网络服务推荐（推广）**：如果日常还存在多设备分流和连接体验问题，可以了解 [悦通 JoyTun.Net 机场](https://joytun.net/)，但别将更换网络服务当成所有 DNS 错误的万能修复。

参考：[Microsoft ipconfig](https://learn.microsoft.com/en-gb/windows-server/administration/windows-commands/ipconfig)、[Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/Resolve-DnsName?view=windowsserver2022-ps)。

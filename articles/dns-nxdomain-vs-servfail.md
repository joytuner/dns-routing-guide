---
layout: default
title: "DNS 返回 NXDOMAIN 和 SERVFAIL 到底有什么区别？"
description: "读 dig 响应码，判断域名不存在、验证失败或解析服务器故障。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# DNS 返回 NXDOMAIN 和 SERVFAIL 到底有什么区别？

访问一个站点时浏览器可能只显示 DNS 失败，但 DNS 响应里的状态码很有用：NXDOMAIN 是所查询的名称不存在；SERVFAIL 则表示服务器未能完成查询，并不等于域名一定不存在。

## 查看响应

```bash
dig example.com A
dig example.com AAAA
dig example.com SOA
```

替换为自己需要诊断的域名，留意 status、ANSWER SECTION、SERVER 和 flags。NOERROR 但没有 A 记录，并不一定是错误：该名称可以没有此类记录。

## 进一步检查

如果是自有域名，核对注册商委派的 NS、权威服务器与新配置是否一致。对可能的 DNSSEC 故障，检查域名 DS 与 DNSKEY 的配置，或用可信验证工具；不要为了让查询恢复而长期关闭验证。递归解析器可能缓存负响应，TTL 到期前结果不同很正常。

如果只是访问他人的网站，把返回码和查询时间报告给维护者即可。公开截图前隐藏内部主机名和本地解析器地址。

## 参考与延伸

- [官方文档或技术标准](https://developers.cloudflare.com/dns/dnssec/troubleshooting/)
- [域名改了 NS 但解析还不对？用 dig +trace 追踪公开委派](https://joytuner.github.io/dns-routing-guide/articles/dns-trace-authoritative-delegation.html)

---
layout: default
title: "浏览器打不开内网，但 nslookup 正常？检查安全 DNS"
description: "区分 Firefox 的 DoH 与操作系统解析器，并核对不同网络策略。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# 浏览器打不开内网，但 nslookup 正常？检查安全 DNS

命令行能解析公司测试域名，Firefox 却说找不到服务器。两个工具不一定使用相同的 DNS 路径：Firefox 可能配置了 DNS over HTTPS（DoH），而命令行仍使用系统指定解析服务器。

## 先核对三个位置

1. 查询你有权测试的域名，例如 Windows 的 `Resolve-DnsName internal.example.com`，记录结果。
2. 在 Firefox 设置的隐私与安全区域查找 DNS over HTTPS，查看保护级别与状态。
3. 确认这个域名是公开域名、还是只在公司 DNS 中存在；请网络管理员核对应该走哪个解析器。

internal.example.com 是示例。别把内部域名发送给不受信任的公共解析器。Firefox 不同保护模式会有不同回退行为，管理设备还可能有企业策略。

## 为什么安全 DNS 不是万能加速

DoH 加密的是客户端到解析器的 DNS 查询，不会加速整条 HTTPS 路径、隐藏所有网络行为或修复服务器异常。对于企业私有域名，应按照组织批准的 DNS 策略解决冲突。

参考：[Firefox DoH 保护级别](https://support.mozilla.org/en-US/kb/dns-over-https)、[Firefox DoH 常见问题](https://support.mozilla.org/en-US/kb/dns-over-https-doh-faqs)。

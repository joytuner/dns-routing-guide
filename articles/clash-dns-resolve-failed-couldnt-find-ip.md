---
layout: default
title: "Clash DNS resolve failed: couldn't find ip？从节点域名解析查起"
description: "参考 Clash Verge Rev 2.5.10 问题报告，区分 NOERROR 空响应和 DNS 覆写冲突。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# Clash DNS resolve failed: couldn't find ip？从节点域名解析查起

日志出现 `dns resolve failed: couldn't find ip`，通常表示连接前没有取得可用地址。与节点已经连接后握手失败不同，这一步连目标地址都还没确定。

## 先看 DNS 响应，不要不停换公共 DNS

[Clash Verge Rev #8821](https://github.com/clash-verge-rev/clash-verge-rev/issues/8821) 报告了 2.5.10 与 Mihomo 1.19.33/1.19.34 环境中，部分提供方域名在特定 DNS 策略下只返回 CNAME 或空 A 响应的情况。不能概括为全部节点或全部版本有问题。

对自己的公开测试域名，可以检查：

```bash
dig example.com A
dig example.com AAAA
dig example.com CNAME
```

看 status 和 ANSWER，不要只看查询有没有成功退出。NOERROR 但没有所需类型记录，和 NXDOMAIN、SERVFAIL 的含义不同。服务商专用节点域名不要提交到陌生 DNS 测试网站。

## 检查客户端最终配置

在客户端允许的安全视图中比较原订阅 DNS 策略和最终有效设置，特别是 `nameserver-policy`、`proxy-server-nameserver`。相关字段见 [Mihomo DNS 文档](https://wiki.metacubex.one/config/dns/)。不直接照搬别人域名和解析器，也不要全局关闭 DNS 功能；如果属于客户端配置合并问题，先保存原设置并向维护者提供脱敏版本和日志。

观察普通公开域名是否正常、仅某订阅组失败还是所有域名失败，可决定下一步找客户端或服务方。本文只依据公开报告进行排查，不承诺某设置能通用修复。

继续阅读 [DNS 返回码区别](https://docs.joytun.net/dns-routing-guide/articles/dns-nxdomain-vs-servfail.html) 与 [Clash 全部 Timeout](https://docs.joytun.net/network-troubleshooting/articles/clash-all-nodes-timeout.html)。

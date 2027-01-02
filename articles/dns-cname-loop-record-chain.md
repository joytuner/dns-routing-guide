---
layout: default
title: "DNS CNAME 指向另一个域名，为什么还没有 IP？"
description: "检查 CNAME 链、目标 A/AAAA、NOERROR 与空记录以及域名迁移。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# DNS CNAME 指向另一个域名，为什么还没有 IP？

CNAME 是别名关系，不是 IP 地址本身。只看到 CNAME 回答，不能证明最后的目标具有可用的 A 或 AAAA。对于自己的公开网站迁移，尤其需要确认整个链条。

## 逐段检查

```bash
dig www.example.com CNAME +noall +answer
dig www.example.com A
dig www.example.com AAAA
```

将 www.example.com 换成自己管理的公开域名。记录返回的别名目标，再查询该目标的 A 和 AAAA。如果结果是 NXDOMAIN，可能别名指向不存在的名称；如果 NOERROR 没有相应记录，可能域名存在但没有该类型。若 SERVFAIL，则要看递归和权威链是否异常。

当 CNAME 多级跳转时，列出每一级及其 TTL。若看到重复名称形成环路，应修正自己有权修改的 DNS 配置，不要猜测其他服务商内部的原因。即使解析正常，HTTPS 还需要 Host/SNI 和证书匹配。

对方未公开的服务域名不适合拿到公共解析平台试探。DNS 的基础定义与别名规则可读 [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034.html)。迁移中的委派问题参考 [dig +trace](https://docs.joytun.net/dns-routing-guide/articles/dns-trace-authoritative-delegation.html) 和 [TTL 缓存](https://docs.joytun.net/dns-routing-guide/articles/dns-ttl-record-update-stale.html)。

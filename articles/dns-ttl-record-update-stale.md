---
layout: default
title: "修改 DNS A 记录后仍指向旧 IP？TTL 缓存怎么查"
description: "对比权威 DNS 与递归缓存的返回值，理解迁移后旧记录保留的原因。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# 修改 DNS A 记录后仍指向旧 IP？TTL 缓存怎么查

你在 DNS 控制台把网站换到新 IP，手机已经生效，电脑却还访问旧站点。这不一定是控制台保存失败，而可能是递归解析器缓存尚未到期。

## 对比权威与递归

对自己的域名运行以下示例（安装 dig 后可用）：

```bash
dig example.com NS +short
dig example.com A +noall +answer
dig @<权威DNS服务器> example.com A +noall +answer
```

尖括号是占位符，替换成第一次返回的实际权威服务器，不要原样运行。答案区记录 TTL 与 A 记录。如果权威返回新 IP、递归仍旧，通常要等待旧 TTL；如果权威也旧，检查是否编辑了真正生效的 DNS 区域。

## 迁移前比迁移后更容易控制

在计划切换前提前降低 TTL，并等待上一轮旧 TTL 过去，再修改记录。迁移期间保留旧服务直到合理过渡完成。清空本机缓存只能影响本机，不会让世界上所有递归缓存立即失效。对于使用 CDN 代理的域名，公开 A 记录也可能始终指向代理地址。

参考：[Cloudflare DNS TTL](https://developers.cloudflare.com/dns/manage-dns-records/reference/ttl/)，[DNS FAQ](https://developers.cloudflare.com/dns/faq/)。

---
layout: default
title: "域名改了 NS 但解析还不对？用 dig +trace 追踪公开委派"
description: "检查公开域名从根、顶级域到权威服务器的委派链。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# 域名改了 NS 但解析还不对？用 dig +trace 追踪公开委派

域名的 DNS 服务商换过之后，控制面板已经显示新记录，访问却还是连到旧站。先区分你更新了具体记录，还是变更了整个域名的委派服务器。

## 查公开 DNS 链

在有 BIND dig 的终端使用：

```bash
dig example.com NS
dig +trace example.com A
```

将 example.com 换成自己的公开域名。+trace 会逐级向相应 DNS 服务器查询，不是模拟浏览器的实际递归缓存。输出中看上级域给出的委派 NS，是否与注册商后台匹配，以及最后一跳是否取得预期记录。

## 留意实际限制

本地网络可能阻止直连权威 DNS 服务器，此时 trace 的超时不能证明域名配置一定错。换用管理员允许的诊断环境，并用递归解析结果辅助判断。私有域名、公司内网和分视图 DNS 不适合拿公网 trace 验证。

修改时保留旧服务器可用，等委派缓存自然更新，避免迁移窗口同时断掉两套服务。

## 参考与延伸

- [官方文档或技术标准](https://bind9.readthedocs.io/en/latest/manpages.html)
- [改 DNS 和使用 VPN 有什么区别？不要把解析器当网络加速器](https://joytuner.github.io/dns-routing-guide/articles/dns-vpn-not-same-layer.html)

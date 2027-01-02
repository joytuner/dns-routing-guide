---
layout: default
title: "科学上网排错截图别直接发：DNS 日志哪些字段要脱敏？"
description: "提供 DNS 和客户端日志的最小可公开报告示例，保护私有域名与订阅信息。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# 科学上网排错截图别直接发：DNS 日志哪些字段要脱敏？

大家在论坛问 Clash 或 DNS 故障，经常直接截一整屏日志。域名、IP、设备名、内网域名甚至订阅地址都有可能出现在同一张图里。

## 哪些字段有价值

保留客户端版本、系统版本、出现故障的时间段、错误类型、DNS status（例如 SERVFAIL）、查询类型（A/AAAA）以及复现步骤。服务商专用域名改成一致的占位名称，如 node-A.example；内网名称和可识别用户的地址用不同占位名称。

可以这样报告一个假设案例：

```text
OS: Linux
Client: [版本]
Query: node-A.example, A
Result: NOERROR, 0 address records
Public example.com: returns A
Repro: restoring prior profile then repeating once
```

示例是排版方法，不是实际故障实测。删除 token、订阅 URL 查询参数、账户名称、密码、完整配置及本机标识。跨多行的 JSON 同样检查，不要只遮一行。发送前看图片是否有浏览器标签、通知或头像露出。

向自己的服务商支持提交信息时也尽量使用最少必要资料，依据其正式支持渠道操作。参考 [订阅泄露如何处理](https://docs.joytun.net/proxy-client-guide/articles/proxy-subscription-url-leak.html) 和 [DNS 返回错误码](https://docs.joytun.net/dns-routing-guide/articles/dns-nxdomain-vs-servfail.html)。

---
layout: default
title: "出门换 Wi-Fi 后手动 DNS 不好用？自动和自定义如何选择"
description: "按网络管理员规则、门户认证、加密 DNS 和内网解析决定 DNS 设置。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# 出门换 Wi-Fi 后手动 DNS 不好用？自动和自定义如何选择

在家设置的 DNS 到了酒店、校园或办公网，有可能导致局域网服务或连接认证页面无法正常打开。并不意味着 DNS 服务本身坏了，而是网络环境变了。

## 三类网络的需求

| 环境 | 重点 |
| --- | --- |
| 自己管理的家庭网络 | 兼容性、可靠性、隐私政策 |
| 受管理的办公网络 | 内网域名与管理员指定的策略 |
| 酒店公共 Wi-Fi | 正规门户认证、HTTPS、陌生证书风险 |

先在系统设置中记录原值；用两个已知公开域名和一个你有权访问的内部服务分别测试。浏览器可能自有安全 DNS，与操作系统配置不同，不要用单一 nslookup 结果代替应用测试。

对于受管理网络，不自行改动管理员设置；公共 Wi-Fi 也不要接受可疑安装证书或配置文件的要求。若仅 DNS 出错，应解决解析问题，而不是直接购买新网络订阅。

如果评估个人网络服务，本站维护方 [悦通 JoyTun.Net](https://joytun.net/) 可以作为备选（自家推荐），但 DNS、Wi-Fi 信号与服务连接是不同层次。另见 [浏览器 DoH 与系统 DNS](https://docs.joytun.net/dns-routing-guide/articles/browser-doh-system-dns-disagree.html) 和 [公共 DNS 选择](https://docs.joytun.net/dns-routing-guide/articles/choose-dns-resolver-privacy-speed.html)。

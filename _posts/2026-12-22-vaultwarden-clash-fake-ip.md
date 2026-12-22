---
title: "密码库同步转圈，问题不在树莓派，在 Clash 的 fake-ip"
date: 2026-12-22
category: 编程
excerpt: "Vaultwarden 在 Windows 上同步慢到转圈，排查一圈发现是 Clash 的 TUN 和 fake-ip 把 ts.net 域名劫走了。"
minutes: "约 5 分钟"
---

我的密码库是自建的 Vaultwarden，跑在家里树莓派的 Docker 里，只通过 Tailscale 对外提供服务，Windows 客户端填的是 `*.ts.net` 的域名。今天在电脑上同步一直转圈，第一反应是树莓派是不是又出问题了。排查下来，树莓派和 Tailscale 都没事，问题出在电脑这边的 Clash。

## 一、先排除服务端和链路

按层往下查。先看服务端：树莓派上 Vaultwarden 容器健康，本地访问只要约 2 毫秒。再看链路：电脑到树莓派的 Tailscale 是直连，延迟约 8 毫秒，没有绕 DERP 中继。

这两个数字说明，服务活着，路也通，而且是近路。应用层却慢得转圈，问题只能出在「应用发出请求」和「请求真正进入 Tailscale」之间那一段——也就是电脑本地的网络接管层。

其实有个前科：12 月 4 日 Clash 就拦截过这个 ts.net 域名，当时直接报 Failed to fetch。这次症状轻一些，只是慢和转圈，但嫌疑还是它。

## 二、一个判别性测试

怀疑归怀疑，得验证。测试很简单：把 Clash 关掉，再同步一次。

结果是立刻顺畅。关掉就好、打开就转圈，这一下就把问题钉死在 Clash 身上，不用再猜树莓派、Tailscale 和客户端配置。

机制上也说得通：Clash 开着 TUN 模式接管系统流量，又用 fake-ip 给域名分配假 IP。而 `*.ts.net` 本应由 Tailscale 的 MagicDNS 解析成 100 开头的内网地址，流量直接进隧道。域名被 Clash 劫走之后，解析和路由都绕了远路，请求反复重试，表现出来就是同步转圈。

> 直连延迟只有 8 毫秒、应用却慢得转圈时，别急着查服务端，先看看请求在出门之前被谁接管了。

## 三、永久修复：两条规则写进 Merge

临时关 Clash 不是办法，规则要写进 Clash Verge 的 Merge 配置里，这样订阅更新也不会被覆盖：

- `DOMAIN-SUFFIX,ts.net,DIRECT`：ts.net 域名一律直连，不进代理；
- `IP-CIDR,100.64.0.0/10,DIRECT,no-resolve`：Tailscale 的地址段直连。

当时还往 Merge 里写了 `dns.fake-ip-filter: ["*.ts.net"]`，以为三条一起生效。几天后 Clash Verge 弹提示才知道：DNS 字段由应用自己的设置接管，扩展配置里写的 `dns.fake-ip-filter` 被直接丢弃了。真正起作用的一直是上面两条 DIRECT 规则。想让 fake-ip-filter 生效，得去 Verge 的 DNS 设置里加，写在 Merge 里是白写。

加好之后，Clash 开着同步也顺畅了。唯一要注意的是，换另一个订阅配置时，这两条规则得再加一遍，Merge 是跟着配置走的。

## 四、续集：系统代理模式是另一回事

后来切到系统代理模式，密码库又连不上了，TUN 模式却正常。原因不难想：TUN 在网卡层接管流量，DIRECT 规则能把 ts.net 分流出去；系统代理是应用主动把请求交给 Clash，规则救不回来，得让请求根本不进 Clash。

修法是在 Clash Verge 的系统代理绕过列表里追加 `*.ts.net;100.*`（默认的 localhost、内网段别删），关开一次系统代理开关让 Windows 重新读取。加上之后，两种模式都能同步了。

这次排查最省时间的其实是顺序：先量服务端、再量链路，两个数字都正常，范围自然就缩小到本地接管层；最后用「关掉它就好」做判别，一步定性。自建服务出问题时，服务端往往是最先被怀疑、也最无辜的那个。

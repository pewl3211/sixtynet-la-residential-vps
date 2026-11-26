# 洛杉矶家宽 VPS 怎么选：SixtyNet 住宅 IP 全套餐价格表、Cox 双 ISP 回程实测与三条容易忽略的限制

洛杉矶家宽 VPS 的费用主要花在 IP 上。SixtyNet 住宅 IP 线的起步款 Residential-STARTER 是 2 核 2G、40G NVMe、5TB 流量，年缴 $260（页面原价 $300），平均每月 $21.7 左右；同样配置的 LAX 标准线年缴只要 $200，差价固定 $60，贵出的部分对应的就是住宅 IP 这个属性。住宅系列还有一条官网明确写出的限制：不开放 80 和 443 端口。打算拿它建站的人，看到这条可以直接换线。

下面把官网在售的 13 个套餐、住宅线和标准线的实际差异、Cox 双 ISP 的去回程路由，以及退款条款里那句容易被跳过的话讲清楚。

> **选购速览**
> - 做社媒、电商、流媒体，不建站：Residential-STARTER，年缴 **$260**，2 核 2G / 40G / 5TB。
> - 住宅 IP 之外还要回国线路：IRVINE-PRO-STARTER，年缴 **$350**，AS9929 优化，但退款只退网站余额。
> - 不关心 IP 属性，只要美国大带宽落地：LAX-STARTER，年缴 **$200**，带 DDOS 防护。
>
> 👉 [查看 SixtyNet 洛杉矶全部在售套餐与当前价格](https://sixtynet.net/aff.php?aff=39)

## 全套餐价格表

官网把洛杉矶产品拆成住宅 IP、Irvine 优化、LAX 标准、存储和线路接入几组。价格按年缴展示，同时给出原价和折扣比例。

### 住宅 IP 系列（Residential）

| 套餐 | 配置（CPU / 内存 / NVMe） | 流量 / 网络 | 价格（年缴） | 购买 |
| --- | --- | --- | --- | --- |
| Residential-STARTER | 2 核 / 2G / 40G | 5TB / 2G Premium | $260（原价 $300） | [开通 STARTER](https://sixtynet.net/aff.php?aff=39) |
| Residential-MICRO | 4 核 / 4G / 80G | 10TB / 4G Premium | $460（原价 $540） | [开通 MICRO](https://sixtynet.net/aff.php?aff=39) |
| Residential-MEDIUM | 8 核 / 8G / 160G | 20TB / 10G Premium | $860（原价 $1020） | [开通 MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| Residential-LARGE | 16 核 / 16G / 320G | 40TB / 10G Premium | $1660（原价 $1980） | [开通 LARGE](https://sixtynet.net/aff.php?aff=39) |

四档都标注 Residential IP，前两档 NVMe 标 12500 IOPS，后两档 25000 IOPS，且全部注明不开放 80 和 443 端口。

### Irvine Pro 系列

| 套餐 | 配置（CPU / 内存 / NVMe） | 流量 / 网络 | 价格（年缴） | 购买 |
| --- | --- | --- | --- | --- |
| IRVINE-PRO-STARTER | 2 核 / 2G / 40G | 5TB / 2G Premium，AS9929 优化 | $350（原价 $420） | [开通 Irvine STARTER](https://sixtynet.net/aff.php?aff=39) |
| IRVINE-PRO-MICRO | 4 核 / 4G / 80G | 10TB / 4G Premium，AS9929 优化 | $550（原价 $660） | [开通 Irvine MICRO](https://sixtynet.net/aff.php?aff=39) |

这一组同样是住宅 IP，加的是中国方向 AS9929 优化，代价写在退款条款里，后面单独说。

### LAX 标准线

| 套餐 | 配置（CPU / 内存 / NVMe） | 流量 / 网络 | 价格（年缴） | 购买 |
| --- | --- | --- | --- | --- |
| LAX-STARTER | 2 核 / 2G / 40G | 5TB / 2G Premium | $200（原价 $240） | [开通 LAX-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 核 / 4G / 80G | 10TB / 4G Premium | $400（原价 $480） | [开通 LAX-MICRO](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 核 / 8G / 160G | 20TB / 10G Premium | $800（原价 $960） | [开通 LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 核 / 16G / 320G | 40TB / 10G Premium | $1600（原价 $1920） | [开通 LAX-LARGE](https://sixtynet.net/aff.php?aff=39) |

这四档带 DDOS 防护，页面没有出现 80/443 的端口限制说明。

### 存储型与线路接入

| 套餐 | 配置 | 流量 / 网络 | 价格（年缴） | 购买 |
| --- | --- | --- | --- | --- |
| LAX-Storage-500G | 4 核 / 4G / 300G + 200G 赠送，RAID 10 | 10TB / 10G Premium | $400（原价 $480） | [开通 500G 存储型](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-1TB | 8 核 / 8G / 700G + 300G 赠送，RAID 10 | 15TB / 10G Premium | $700（原价 $840） | [开通 1TB 存储型](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | 线路接入产品，页面未标 CPU 内存 | 100M 基础带宽 / 3 倍突发 / 95 计费 | $2500（原价 $3000） | [查看 AS9929 接入方案](https://sixtynet.net/aff.php?aff=39) |

最后一款不是 VPS，是带 AS9929、可免费建立 BGP 会话的带宽接入，按 95 峰值计费，另有季付和年付折扣。

## 住宅线和 LAX 线配置一样，贵的是每年 $60

把两张表叠起来看会发现一件很有意思的事：四档套餐一一对应，配置完全一致，年缴价差全部是 $60。2 核 2G 那档 $260 对 $200，4 核 4G 那档 $460 对 $400，8 核 8G 那档 $860 对 $800，顶配 $1660 对 $1600。唯一有出入的是 LAX-LARGE 给 8 核 16G，住宅 LARGE 给 16 核 16G，价格却只差 $60。

换成月均，每月 $5 换一个数据库里登记为住宅的 IP。做 TikTok、亚马逊、流媒体这类看 IP 属性的业务，这 $5 值；只是要一台美国机器跑服务，LAX 线更划算，还多一层 DDOS 防护。

👉 [对照 SixtyNet 住宅线与标准线的实时价差](https://sixtynet.net/aff.php?aff=39)

## 80 和 443 关闭，影响的是哪一类人

四个住宅套餐下面挂着同一句提示：由于 IP 风控原因，住宅 IP 产品不开放 80 和 443 端口。第三方的 Cox 系列测评也印证了这点，同一台机器还屏蔽了 PING。

后果很直接。不能用标准 HTTP/HTTPS 对外提供网站服务，靠 ping 探活的监控方案也得改。要在这种机器上跑 Web，只能换非标准端口，或者前面挂一台普通 VPS 做反代，多一层成本和一层故障点。做客户端业务的人不受影响，浏览器登录、App 接口调用、流媒体播放都不走这两个端口。

要在美国机器上正经跑网站，从 LAX 标准线或 Irvine Pro 里挑，别在住宅系列上花时间。

## Irvine Pro 带 AS9929，代价写在退款条款里

IRVINE-PRO-STARTER 年缴 $350，2 核 2G / 40G / 5TB，标 AS9929 Optimize for China，同时保留住宅 IP；MICRO 是 4 核 4G / 80G / 10TB，年缴 $550。比同配置的住宅线贵 $90 到 $110 一年，贵的是回国这一段。

产品说明里还有一段值得读两遍：机器默认拒绝一切外部探测和扫描，只有白名单或做过端口转发的设备能访问；退款只退到网站余额。抱着“用不惯就退”的心态下单的人，最好换别的档。

👉 [查看 Irvine Pro 两档的当前价格](https://sixtynet.net/aff.php?aff=39)

## Cox 双 ISP 实测：去程和回程分别走哪条线

有一份针对 SixtyNet Cox Communications 双 ISP 系列的第三方测评，测试机是 AMD EPYC 7002 平台，开启了 BBR，I/O 大约 188MB/s，不支持 IPv6。

路由结果值得记一下：

- 去程：电信走 CN2 直连洛杉矶；联通先到联通洛杉矶节点，再接 GTT，最后进 Cox；移动直连移动洛杉矶节点。
- 回程：电信走 CN2；移动被强制走电信 CN2 回国；联通走 AS10099 加 AS9929。

IP 属性上，测评里 ipinfo 显示为双 ISP，多个数据库判断为美国原生、家宽属性，流媒体解锁基本全绿。作者的结论是带宽和流量给得足、CPU 性能不错、I/O 偏弱，适合流媒体类业务。

这是单次测评的结果，IP 段和路由都会变，不能当长期承诺。但它说明了一件事：真正区分 SixtyNet 的是 Cox、Astound 这类具体运营商的出口，“洛杉矶”三个字本身不构成卖点。

## 单 ISP 和双 ISP，差的是每月 $5

住宅产品分单 ISP 和双 ISP 两条。单 ISP 那组按配置月付 $15、$35、$75、$155，对应 2 核 2G / 5TB 到 8 核 16G / 40TB；要把 IP 换成 Cox Communications 的，每月加 $5。

需要数据库里明确写着住宅的场景，这 $5 加得有必要；只是要个美国出口跑普通业务，单 ISP 够用。

## 洛杉矶家宽这个赛道，SixtyNet 站在哪个价位

人民币计价的商家便宜一个量级。丽萨主机（LisaHost）的 4837 双 ISP 线基础版 68 元/月，1 核 1G / 20G / 300Mbps / 3TB 月流量，特价年付 399 元/年（1 核 1G / 10G / 100Mbps / 600GB 每月）；9929 一期精简版同样 68 元/月；Astound 家宽 VDS 169 元/月起，官方建议中转并开启 BBR。AkileCloud 的双 ISP 款起步在 55 到 80 元/月这一档。

SixtyNet 起步年缴 $260，折每月 $21.7。差价落在两处：Cox、Astound 这类具体运营商的住宅 IP，以及美股计价的资源档位，5TB 起步的流量比 68 元档的 3TB 宽裕一截，网络标的是 2G 起。

预算卡在百元人民币以内、只需要一个能过风控的 IP，人民币商家更合适。指定运营商出口、或者本来就在美元体系里结算的人，才轮到 SixtyNet。

## 这几类人买了会后悔

- 要建站：住宅系列封 80/443，直接排除，Irvine Pro 也带同样的端口政策。
- 要 ICMP 监控：官方屏蔽 PING，靠 ping 探活的方案得换成 TCP 探测。
- 要 IPv6：测评环境里明确不支持。
- 预算百元人民币以内：起步价就超了。
- 需要成百上千个 IP 轮换开号：整机 VPS 一个套餐只有一个固定 IP。按 GB 计费的住宅代理才对口，已核验的价格区间大致是动态住宅 $1.50/GB 起、静态 ISP 固定 IP $7.99/月这一档，大厂在 $2.5 到 $10.5/GB 之间，量越大单价越低。

## 按场景给结论

- 社媒、电商、流媒体养号，不建站，预算能到 $20/月：Residential-STARTER，年缴 $260。
- 同样用途但国内访问体验优先：IRVINE-PRO-STARTER，年缴 $350，接受只退网站余额。
- 只要美国大带宽落地、跑服务、要 DDOS 防护：LAX-STARTER 年缴 $200，往上是 MICRO $400、MEDIUM $800、LARGE $1600。
- 备份、图床、冷数据：LAX-Storage-500G，4 核 4G / 300G+200G RAID10 / 10TB，年缴 $400。
- 需要 BGP 接入和 95 计费：Los Angeles China Unicom-Premium，$2500/年，AS9929，100M 基础带宽，3 倍突发，BGP 会话免费。

下单前确认两件事。一是这档套餐的退款是不是只退网站余额，Irvine Pro 系列是。二是你的业务依赖不依赖 80 和 443，住宅系列全部不开放。

👉 [按你的场景去 SixtyNet 核对套餐与最终结算价](https://sixtynet.net/aff.php?aff=39)

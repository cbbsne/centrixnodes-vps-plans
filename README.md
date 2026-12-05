# centrixnodes 纽约vps 怎么选：9 档套餐哪个够用、$2.13 起的折扣怎么算、Ryzen 和 10Gbps 升级还在不在（附全套餐价格表）

CentrixNodes 纽约 VPS 官网现价最低的一档是 Nano：1 核、2GB 内存、25GB SSD，$4.25/月，机房在纽约州布法罗（BUF1），含独立 IPv4、不限流量和 1Gbps 端口。11 月中旬的促销码 BLACKFRIDAYEARLY 把这档报到 $2.13/月、$25.50/年；11 月底黑五/网络星期一那轮又出现了力度更大的 BF75，最低报到 $0.64/月、$10/年。折扣数字都是商家促销帖里的报价，不是官网标价，下单时以结账页实际扣款为准。

这篇文章解决四件事：9 档配置哪档值得买、折扣到底省多少、官网写的 Ryzen NVMe 现在还能不能买到、以及下单前必须确认的两个细节。

> **选购速览**
> 只是博客、轻量站、练手环境：Nano，$4.25/月，2GB 内存跑一个 WordPress 或几个容器够用。
> 要多站点、Docker 多容器、小数据库：Developer，$13.95/月，2 核 8GB，是这家里最实用的落点。
> 需要独立资源：看独服，$60/月起，但当前页面大多数机型标 Sold out，别当现货看待。
> 👉 [查看 CentrixNodes 当前套餐与结账价](https://billing.centrixnodes.net/aff.php?aff=153)

## 全部 9 档 VPS 套餐与价格

官网 VPS 页标注「9 Budget plans available」，全部是 Intel Xeon E5-2690 V4 处理器、DDR4 内存、SSD 存储，默认 1Gbps 端口（页面写明 10Gbps available，需另外升级）。下表原价来自官网当前页面，5 折列是按 BLACKFRIDAYEARLY 的循环 5 折折算。

| 套餐 | 配置 | 原价（月付） | 5 折折算 | 购买 |
| --- | --- | --- | --- | --- |
| Build Your Own | 1 核 / 1GB / 10GB SSD | 页面未标价 | 需自行配置 | [ 自定义配置](https://billing.centrixnodes.net/aff.php?aff=153) |
| Nano | 1 核 / 2GB / 25GB SSD | $4.25/mo | $2.13/mo（$25.50/yr） | [ 开通 Nano](https://billing.centrixnodes.net/aff.php?aff=153) |
| Starter | 1 核 / 4GB / 40GB SSD | $7.20/mo | $3.60/mo（$43.20/yr） | [ 开通 Starter](https://billing.centrixnodes.net/aff.php?aff=153) |
| Developer | 2 核 / 8GB / 65GB SSD | $13.95/mo | $6.98/mo（$83.70/yr） | [ 开通 Developer](https://billing.centrixnodes.net/aff.php?aff=153) |
| Intermediate | 4 核 / 12GB / 90GB SSD | $21.70/mo | $10.85/mo（$130.20/yr） | [ 开通 Intermediate](https://billing.centrixnodes.net/aff.php?aff=153) |
| Advanced | 4 核 / 16GB / 120GB SSD | $27.60/mo | $13.80/mo（$165.60/yr） | [ 开通 Advanced](https://billing.centrixnodes.net/aff.php?aff=153) |
| Platinum | 6 核 / 32GB / 200GB SSD | $52.00/mo | $26.00/mo | [ 开通 Platinum](https://billing.centrixnodes.net/aff.php?aff=153) |
| Enterprise | 8 核 / 48GB / 350GB SSD | $78.50/mo | $39.25/mo | [ 开通 Enterprise](https://billing.centrixnodes.net/aff.php?aff=153) |
| Ultimate | 10 核 / 64GB / 500GB SSD | $105.00/mo | $52.50/mo | [ 开通 Ultimate](https://billing.centrixnodes.net/aff.php?aff=153) |

Build Your Own 那档点进配置器才能看到价格，官网列表没有标。5 折列里前五档与第三方整理的活动报价一致，后三档是按原价乘 0.5 算的，不是商家公布数字。

## 5 折是不是真便宜：按内存单价拆开看

把原价除以内存，能看出哪档的定价更实在。Nano 是 $2.13/GB，Starter $1.80，Developer $1.74，Intermediate $1.81，Advanced $1.73，Platinum $1.63，Enterprise $1.64，Ultimate $1.64。

三个结论：

1. 2GB 的 Nano 内存单价最贵，但它的绝对价格最低。预算优先就选它，没什么可纠结的。
2. 12GB 的 Intermediate 单价反而比 4GB 的 Starter 略贵。多花的钱主要买的是 4 核 CPU 和 90GB 盘，不是内存。要升内存就直接跳到 Advanced，$27.60 比 Intermediate 贵 $5.90，换来 4GB 内存加 30GB 存储，这笔差价划算。
3. 32GB 以上单价基本停在 $1.63–1.64，不再往下走。Platinum 单价最低，但月付要从 $4.25 跳到 $52，为了单价去买它没有意义。

年付没有额外折扣。Nano 年付 $51.00，正好是 $4.25 × 12；5 折后 $25.50 也正好是 $2.13 × 12。年付买到的是锁价，不是更低的单价。

如果 5 折能一直续下去，Nano 两年 $51、Developer 两年约 $167.4，这是按公开年付报价乘 2 推出来的，前提是折扣真能循环。这一条后面单独说。

## 官网写 NVMe Ryzen，列表里全是 Xeon

VPS 页的标题是「NVMe Ryzen & Xeon Servers」，页面正文也提到 Ryzen 或 Xeon。但当前列表里的 9 档全部是 Xeon E5-2690 V4 加 SSD，没有一档标 NVMe，也没有 Ryzen 选项。

10 月底的一篇第三方文章还列着两款 Ryzen VPS：Premium Ryzen Starter，1 核 2GB DDR5、35GB NVMe、10Gbps，$6.04/月；Premium Ryzen Developer，2 核 4GB DDR5、50GB NVMe，$11.60/月。现在这两款在 VPS 列表里看不到了，可能下架，也可能挪到了别的入口。

冲 Ryzen 和 NVMe 来的读者要注意：E5-2690 V4 是较早的服务器平台，官方对这批套餐只标 SSD，没写 NVMe。跑静态站、博客、代理、轻量容器没问题；跑数据库、编译、高并发 PHP 这类吃单核性能和磁盘 IO 的场景，下单前先找商家确认硬件，别按标题想当然。

👉 [👉 进结账页确认当前在售机型](https://billing.centrixnodes.net/aff.php?aff=153)

## 免费 10Gbps 不是下单就有

单台 VPS 默认 1Gbps，10Gbps 需要额外操作，而且两轮促销的条件写得不一样。

11 月 14 日那轮的条件是：同时购买至少两台符合条件的 Intel VPS，月付和年付都算，两台可免费升级 10Gbps。11 月 30 日那轮换成了在促销帖下回帖订单号申请升级。

两种说法不一致，共同点是单台订单不会自动带 10Gbps。下单前问清楚走哪条路，别付完款才发现端口还是 1Gbps。另外 10Gbps 说的是端口速率，不代表持续跑到 10Gbps，也不代表独享带宽。

## 折扣码管不管续费，谁都没打包票

商家在论坛回复里说 5 折适用于后续续费。第三方整理活动信息时加了一句：实际续费金额和优惠码适用范围以订单账单为准。

这两句话的分量不一样。一句是口头承诺，一句是免责说明。真要把两年的成本算进去，只能以结账页显示的循环折扣为准：下单时看账单里写的是首期优惠还是循环优惠，两者差一倍的钱。

11 月 30 日那轮的 BF75 是 2.5 折，同时适用于 VPS 附加项，包括加内存、加核、加 IPv4、加盘、带宽升级和 10Gbps 升级。折扣能不能叠加，促销帖自己写了「不保证」，所以别把 2.5 折和 5 折想成能叠在一起用。

## 一个容易忽略的实际情况：爆单了，开机要等

官网 FAQ 写多数服务在首付款到账后几分钟内自动开通，独服、托管、定制配置和超大订单要人工装机和二次欺诈核验。

11 月 30 日，商家运营副总裁在论坛发了一份公告，大意是数据中心那边子网还没到位，服务器暂时无法激活，会调整发票并确定部署日期，并为这次促销带来的关注道歉。

这条对判断很有用：低价促销期间下单量集中，所谓「几分钟开通」在爆单时会失效。急着当天上线的人，下单前先在工单里问一句当前交付时间，别把上线时间押在自动开通上。

## 独立服务器：$60 起，但多数没货

独服页面标「11 servers available」，实际大半标着 Sold out。当前能下单的只有 Dual Xeon E5-2667v4（16 核 / 128GB / 2TB SSD / 10Gbps）、Dual Xeon E5-2690v4（28 核 / 128GB / 4TB SSD / 10Gbps）和 Ryzen 9 5950X（16 核 / 64GB / 2TB SSD / 10Gbps）三款，页面都没标起价。

标了起价但没货的：E5-2640v3 32GB $60/月、E5-2697v3 64GB $80/月、Dual E5-2690v4 128GB 2TB $140/月、Ryzen 9 5900X 64GB 1TB SSD $150/月、Ryzen 9 5900X 64GB 4TB NVMe $180/月、Ryzen 7 7800X3D 64GB DDR5 1TB NVMe $200/月、Ryzen 9 5950X 64GB 4TB NVMe $205/月、Ryzen 9 7950X 64GB DDR5 2TB NVMe $250/月。

11 月 30 日那轮促销另给了四款限量特价：E5-2640v3 $40/月、E5-2697v3 $60/月、Dual E5-2667v4 $100/月、Dual E5-2690v4 4TB $120/月，各限 1 到 2 台。这些是促销报价，跟官网起价不是一回事，能不能买到只能看库存。

独服页同时出现「Unmetered Bandwidth」和「40TB Bandwidth」两个字段，口径不清楚，下单前在工单里确认流量到底怎么算。

## 谁适合，谁可以看别家

适合的人：预算每月几美元，要一个美国东部的节点，跑博客、静态站、轻量 WordPress、Docker 实验、学习环境、小型代理，能接受 Xeon E5-2690 V4 这个平台。

不适合的人：吃单核性能的数据库、需要 NVMe 随机 IO 的业务、对交付时间和稳定性有硬性要求的商业站。这批套餐给不了这些保证，官网标题和实际在售硬件也有出入。

## 下单前确认两件事

一，折扣是否循环。结账页账单里写的是首期优惠还是每期优惠，截图留存。
二，端口是 1Gbps 还是 10Gbps。单台默认 1Gbps，升级要走促销条件或加钱，别默认自己会拿到 10Gbps。

测试 IP 是 107.172.136.124，下单前 ping 一下、trace 一下，看自己这边线路能不能接受。不限流量指的是不按流量计费，长期跑满端口仍然受服务条款约束。

选择规则很简单：只跑一个轻量站，Nano；多站点、多容器、小数据库，Developer 8GB；要独占 CPU 和内存，去看独服现货，没货就等补货，别拿 VPS 硬顶。

👉 [👉 按上面的判断去选具体套餐](https://billing.centrixnodes.net/aff.php?aff=153)

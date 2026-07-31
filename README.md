# HostDare Sale 全攻略：CN2 GIA 套餐、日本 Softbank、保加利亚 NVMe 全系列最新优惠码与价格对比一览——年度最低怎么抢？哪个套餐值？双倍内存带宽怎么领？（附全套餐配置表）

如果你最近在论坛里反复刷到 "hostdare sale" 这个词，又恰好想给小站、自用代理、测试环境或外贸业务找一台延迟稳、不抽风的 VPS——那这一篇大概率能省掉你来回翻 LowEndTalk 和官网公告的时间。HostDare 这家从 2015 年做到现在的老牌商家，最被人记住的就是 CN2 GIA 三网优化线路和相对克制的定价，但它的产品线其实远不止"中国优化"一条，套餐编号多得让人眼花：CSSD、CKVM、CAMD、SSD、ASSD、HDD、QKVM、QSSD、JSSD、NKVM、BGSSD……第一次看的人很容易懵。

所以这篇文章我就把官网现在在售的全部系列、全部套餐、当前生效的优惠码、还有领双倍内存带宽和免费端口升级的"隐藏玩法"一次性梳理清楚，顺便聊聊每一档适合什么人。文章不长废话，直接上配置和价格。

## HostDare 是什么品牌，为什么有人专门蹲它的 sale

HostDare 是一家主攻 VPS 和共享主机的美国商家，机房分布在洛杉矶、东京和大索菲亚（保加利亚），虚拟化统一用 KVM，存储主流走 NVMe SSD，少数老型号保留 RAID10 HDD。它在中文圈火起来的核心原因就一条：**洛杉矶机房的 CN2 GIA + 联通 AS9929 + 移动 CMIN2 三网回程优化**，对国内三网用户延迟和丢包都控制得不错，价格又比同样走 GIA 的一线厂便宜一截。日本线走 Softbank IP transit，保加利亚线走欧洲本地带宽，定位上更偏海外业务或测试用途。

它不卖 Windows 授权（需自带 license），不卖控制面板（共享主机除外，自带 DirectAdmin），属于典型的"裸 VPS"商家，**适合有一定动手能力的人**——这一点先说在前面，免得买完才发现没人帮你装宝塔。

品牌当前 6.2/10 的 WHTop 用户评分属于"中规中矩"区间，正面评价集中在网络质量和价格，负面声音主要是偶尔的资源调度抖动和工单响应时快时慢，下单前心里有数就行。

## 当前正在生效的 hostdare sale 优惠码（2026 年 7 月版）

HostDare 的促销分两种：**长期 recurring 折扣码**（续费也打折，是真正划算的那种）和**短期升级福利**（双倍 RAM/带宽、免费 100 Mbps 端口升级，需要下单后在论坛帖子里跟帖报订单号领取）。

下面这张表是官网公告和促销页目前在跑的几组码，**全部仅对年付及更长周期生效**：

| 优惠码 | 适用系列 | 折扣力度 | 额外福利 |
| --- | --- | --- | --- |
| `W3VMAXF40N` | CSSD / CAMD / CKVM（洛杉矶 CN2 GIA） | 10% 循环折扣 | 免费 100 Mbps 端口升级 |
| `XY604XMHXK` | SSD / ASSD / HDD（洛杉矶普通 NVMe） | 25% 循环折扣 | 双倍 RAM + 双倍带宽 |
| `WWP2OEG8IM` | JSSD / NKVM（日本东京） | 10% 循环折扣 | — |
| `QQKF3H319D` | BGSSD（保加利亚索菲亚） | 10% 循环折扣 | — |
| `HOSTDARE25` | 洛杉矶 NVMe SSD 系（部分历史活动） | 25% 折扣 | — |
| `YY89C8XKQV` | QKVM / QSSD（亚洲优化） | 25% 折扣 | — |
| `PFOAB7WJ84` | CKVM / CSSD（中国优化 NVMe） | 10% 折扣 | — |

⚠️ **一个重要细节**：双倍 RAM/带宽和免费端口升级这两项福利，需要在 LowEndTalk 对应的活动帖里跟帖报订单号或 invoice 号才能领取，并且**只在前 3 个计费周期有效**，第 4 期起恢复常规配置。下单时记得顺手去论坛领一下，不领就亏了。

下单入口统一走 AFF 跟踪链，下面所有 👉 链接都已经把 `aff=4104` 参数拼接进去，点进去会自动设置跟踪 cookie 并跳转到对应套餐详情页，不影响价格。

## 洛杉矶 CN2 GIA 三网优化系列：CSSD / CAMD / CKVM

这是 HostDare 的招牌线，回程三网分别走电信 CN2 GIA（AS4809）、联通 AS9929、移动 CMIN2（AS58807），适合建站、跨境业务、自用节点这类对国内连通性敏感的场景。三个子系列的区别是存储和 CPU：CSSD 用 Intel NVMe，CAMD 用 AMD EPYC NVMe，CKVM 是老款 Intel + RAID10 HDD（容量大但随机 IO 慢）。

### CSSD 系列（Intel NVMe，CN2 GIA 三网优化）

| 套餐 | vCPU | NVMe | RAM | 月流量 | 端口 | 年付价（含10%折扣码） | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CSSD0 | 1 | 10 GB | 768 MB | 250 GB | 30 Mbps→**100 Mbps** | $32.39/年 | [订购 CSSD0](https://bill.hostdare.com/aff.php?aff=4104&pid=112) |
| CSSD1 | 1 | 25 GB | 1 GB | 500 GB | 50 Mbps→**100 Mbps** | $50.39/年 | [订购 CSSD1](https://bill.hostdare.com/aff.php?aff=4104&pid=106) |
| CSSD2 | 2 | 50 GB | 2 GB | 1000 GB | 60 Mbps→**100 Mbps** | $77.39/年 | [订购 CSSD2](https://bill.hostdare.com/aff.php?aff=4104&pid=107) |
| CSSD3 | 3 | 100 GB | 4 GB | 1500 GB | 80 Mbps→**100 Mbps** | $216.89/年 | [订购 CSSD3](https://bill.hostdare.com/aff.php?aff=4104&pid=108) |
| CSSD4 | 4 | 200 GB | 8 GB | 2500 GB | 100 Mbps | — | [订购 CSSD4](https://bill.hostdare.com/aff.php?aff=4104&pid=109) |
| CSSD5 | 5 | 400 GB | 16 GB | 3500 GB | 100 Mbps | — | [订购 CSSD5](https://bill.hostdare.com/aff.php?aff=4104&pid=110) |
| CSSD6 | 6 | 800 GB | 32 GB | 5500 GB | 100 Mbps（**2 个独立 IPv4**） | — | [订购 CSSD6](https://bill.hostdare.com/aff.php?aff=4104&pid=111) |

CSSD0 和 CSSD1 这两个低配档只支持 Linux，CSSD2 起支持 Windows（自带 license）。CSSD0 的 30 Mbps 原生端口在用 `W3VMAXF40N` 之后会被免费升级到 100 Mbps，这点对建小站很关键。

### CAMD 系列（AMD EPYC NVMe，CN2 GIA 三网优化）

CAMD 是 CSSD 的 AMD 版本，CPU 换成 EPYC，存储同样是 NVMe，网络和端口策略完全一致。AMD 单核性能在多线程场景下略有优势，价格也基本对齐，**如果你更看重 CPU 多核吞吐而不是单核峰值，CAMD 比 CSSD 更划算**。值得注意的是 CAMD 全系显示 "Setup on 2nd December, 2025" 字样，意味着这是补货型产品，下单前最好确认库存。

| 套餐 | vCPU | NVMe | RAM | 月流量 | 端口 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| CAMD0 | 1 | 10 GB | 768 MB | 250 GB | 30 Mbps→**100 Mbps** | [订购 CAMD0](https://bill.hostdare.com/aff.php?aff=4104&pid=176) |
| CAMD1 | 1 | 25 GB | 1 GB | 500 GB | 50 Mbps→**100 Mbps** | [订购 CAMD1](https://bill.hostdare.com/aff.php?aff=4104&pid=177) |
| CAMD2 | 2 | 50 GB | 2 GB | 1000 GB | 60 Mbps→**100 Mbps** | [订购 CAMD2](https://bill.hostdare.com/aff.php?aff=4104&pid=178) |
| CAMD3 | 3 | 100 GB | 4 GB | 1500 GB | 80 Mbps→**100 Mbps** | [订购 CAMD3](https://bill.hostdare.com/aff.php?aff=4104&pid=179) |
| CAMD4 | 4 | 200 GB | 8 GB | 2500 GB | 100 Mbps | [订购 CAMD4](https://bill.hostdare.com/aff.php?aff=4104&pid=180) |
| CAMD5 | 5 | 400 GB | 16 GB | 3500 GB | 100 Mbps | [订购 CAMD5](https://bill.hostdare.com/aff.php?aff=4104&pid=181) |
| CAMD6 | 6 | 800 GB | 32 GB | 5500 GB | 100 Mbps（**2 个独立 IPv4**） | [订购 CAMD6](https://bill.hostdare.com/aff.php?aff=4104&pid=182) |

### CKVM 系列（Intel + RAID10 HDD，CN2 GIA 三网优化）

CKVM 是这一系列里历史最久的产品，存储用 RAID10 HDD 而不是 NVMe，所以**单盘容量大、价格更便宜，但随机 IO 远不如 SSD 系列**。适合做冷备份、大文件存储、低频访问的归档服务，不适合跑数据库或高并发网站。

| 套餐 | CPU | RAID10 存储 | RAM | 月流量 | 端口 | 年付价（含10%折扣码） | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CKVM1 | 1 | 35 GB | 756 MB | 500 GB | 50 Mbps→**100 Mbps** | $44.99/年 | [订购 CKVM1](https://bill.hostdare.com/aff.php?aff=4104&pid=74) |
| CKVM2 | 2 | 75 GB | 1.5 GB | 1000 GB | 60 Mbps→**100 Mbps** | $69.29/年 | [订购 CKVM2](https://bill.hostdare.com/aff.php?aff=4104&pid=75) |
| CKVM3 | 3 | 150 GB | 4 GB | 1500 GB | 80 Mbps→**100 Mbps** | $202.89/年 | [订购 CKVM3](https://bill.hostdare.com/aff.php?aff=4104&pid=76) |
| CKVM4 | 4 | 300 GB | 8 GB | 2500 GB | 100 Mbps | — | [订购 CKVM4](https://bill.hostdare.com/aff.php?aff=4104&pid=83) |
| CKVM5 | 5 | 600 GB | 16 GB | 3500 GB | 100 Mbps | — | [订购 CKVM5](https://bill.hostdare.com/aff.php?aff=4104&pid=84) |
| CKVM6 | 1 | 150 GB | 756 MB | 500 GB | 50 Mbps→**100 Mbps** | $60.29/年 | [订购 CKVM6](https://bill.hostdare.com/aff.php?aff=4104&pid=93) |
| CKVM7 | 2 | 300 GB | 1.5 GB | 1000 GB | 60 Mbps→**100 Mbps** | $120.59/年 | [订购 CKVM7](https://bill.hostdare.com/aff.php?aff=4104&pid=92) |
| CKVM8 | 3 | 450 GB | 4 GB | 1500 GB | 80 Mbps→**100 Mbps** | — | [订购 CKVM8](https://bill.hostdare.com/aff.php?aff=4104&pid=91) |

## 洛杉矶普通网络 NVMe 系列：SSD / ASSD / HDD

这一组不走 CN2 GIA，走的是洛杉矶普通 1Gbps 公网，**对国内连通性不如 CSSD/CAMD，但价格便宜一大截，适合海外用户、CDN 回源、海外测试机、不面向中国访客的业务**。其中 SSD 是 Intel NVMe，ASSD 是 AMD EPYC NVMe，HDD 是大容量机械盘。

### SSD 系列（Intel NVMe，1Gbps 公网）

| 套餐 | vCPU | NVMe | RAM | 月流量 | 端口 | 年付价（含25%折扣码 + 双倍福利） | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SSD0 | 1 | 10 GB | 768 MB→**1.5 GB** | 500 GB→**1000 GB** | 1 Gbps | $19.49/年（原 $25.99） | [订购 SSD0](https://bill.hostdare.com/aff.php?aff=4104&pid=113) |
| SSD1 | 1 | 25 GB | 1 GB→**2 GB** | 1000 GB→**2000 GB** | 1 Gbps | $29.99/年（原 $39.99） | [订购 SSD1](https://bill.hostdare.com/aff.php?aff=4104&pid=60) |
| SSD2 | 2 | 50 GB | 2 GB→**4 GB** | 2000 GB→**4000 GB** | 1 Gbps | $53.24/年（原 $70.99） | [订购 SSD2](https://bill.hostdare.com/aff.php?aff=4104&pid=61) |
| SSD3 | 3 | 100 GB | 4 GB | 3000 GB | 1 Gbps | $130.99/年 | [订购 SSD3](https://bill.hostdare.com/aff.php?aff=4104&pid=62) |
| SSD4 | 4 | 200 GB | 8 GB | 5000 GB | 1 Gbps | $25.99/月 | [订购 SSD4](https://bill.hostdare.com/aff.php?aff=4104&pid=102) |
| SSD5 | 5 | 400 GB | 16 GB | 10000 GB | 1 Gbps（**2 个独立 IPv4**） | $48.99/月 | [订购 SSD5](https://bill.hostdare.com/aff.php?aff=4104&pid=103) |
| SSD6 | 6 | 800 GB | 32 GB | 20000 GB | 1 Gbps（**2 个独立 IPv4**） | $94.99/月 | [订购 SSD6](https://bill.hostdare.com/aff.php?aff=4104&pid=104) |

SSD0 用 `XY604XMHXK` 之后**年付只要 $19.49，还白送一倍 RAM 和一倍流量**，是这一波 sale 里最被疯抢的入门档，适合做小博客、监控探针、轻量代理后端。低配档只支持 Linux，SSD2 起支持 Windows。

### ASSD 系列（AMD EPYC NVMe，1Gbps 公网）

ASSD 是 SSD 的 AMD 版本，CPU 用 EPYC，存储和网络规格对齐，价格略高一点。**多核场景下 ASSD 的性价比比 SSD 更高**，单核性能差异不大。

| 套餐 | vCPU | NVMe | RAM | 月流量 | 端口 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| ASSD0 | 1（AMD EPYC） | 10 GB | 768 MB→**1.5 GB** | 500 GB→**1000 GB** | 1 Gbps | [订购 ASSD0](https://bill.hostdare.com/aff.php?aff=4104&pid=169) |
| ASSD1 | 1（AMD EPYC） | 25 GB | 1 GB→**2 GB** | 1000 GB→**2000 GB** | 1 Gbps | [订购 ASSD1](https://bill.hostdare.com/aff.php?aff=4104&pid=170) |
| ASSD2 | 2（AMD EPYC） | 50 GB | 2 GB→**4 GB** | 2000 GB→**4000 GB** | 1 Gbps | [订购 ASSD2](https://bill.hostdare.com/aff.php?aff=4104&pid=171) |
| ASSD3 | 3（AMD EPYC） | 100 GB | 4 GB | 3000 GB | 1 Gbps | [订购 ASSD3](https://bill.hostdare.com/aff.php?aff=4104&pid=172) |
| ASSD4 | 4（AMD EPYC） | 200 GB | 8 GB | 5000 GB | 1 Gbps | [订购 ASSD4](https://bill.hostdare.com/aff.php?aff=4104&pid=173) |
| ASSD5 | 5（AMD EPYC） | 400 GB | 16 GB | 10000 GB | 1 Gbps（**2 个独立 IPv4**） | [订购 ASSD5](https://bill.hostdare.com/aff.php?aff=4104&pid=174) |
| ASSD6 | 6 | 800 GB | 32 GB | 20000 GB | 1 Gbps（**2 个独立 IPv4**） | [订购 ASSD6](https://bill.hostdare.com/aff.php?aff=4104&pid=175) |

### HDD 系列（Intel + 大容量机械硬盘，500 Mbps）

HDD 系列是 HostDare 的"存储怪兽"线，单盘容量从 50 GB 一路堆到 900 GB，价格却压得很低，端口统一 500 Mbps。**适合做冷数据备份、媒体归档、低频访问的大文件仓库**，绝对不要拿来跑数据库或动态网站。

| 套餐 | CPU | HDD | RAM | 月流量 | 端口 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HDD1 | 1 | 50 GB | 1 GB | 1000 GB | 500 Mbps | $39.99/年 | [订购 HDD1](https://bill.hostdare.com/aff.php?aff=4104&pid=1) |
| HDD2 | 2 | 100 GB | 2 GB | 2000 GB | 500 Mbps | $59.99/年 | [订购 HDD2](https://bill.hostdare.com/aff.php?aff=4104&pid=2) |
| HDD3 | 3 | 200 GB | 4 GB | 3000 GB | 500 Mbps | $109.99/年 | [订购 HDD3](https://bill.hostdare.com/aff.php?aff=4104&pid=3) |
| HDD4 | 4 | 400 GB | 8 GB | 5000 GB | 500 Mbps | $125.94/6月 | [订购 HDD4](https://bill.hostdare.com/aff.php?aff=4104&pid=4) |
| HDD5 | 5 | 800 GB | 16 GB | 10000 GB | 500 Mbps | $122.97/季 | [订购 HDD5](https://bill.hostdare.com/aff.php?aff=4104&pid=5) |
| HDD6 | 1 | 200 GB | 1 GB | 2000 GB | 500 Mbps | $51.99/年 | [订购 HDD6](https://bill.hostdare.com/aff.php?aff=4104&pid=6) |
| HDD7 | 2 | 400 GB | 2 GB | 4000 GB | 500 Mbps | $81.99/年 | [订购 HDD7](https://bill.hostdare.com/aff.php?aff=4104&pid=7) |
| HDD8 | 3 | 900 GB | 4 GB | 8000 GB | 500 Mbps | $151.99/年 | [订购 HDD8](https://bill.hostdare.com/aff.php?aff=4104&pid=8) |

## 洛杉矶亚洲优化系列：QSSD / QKVM

Q 系列走的是所谓 "China Optimized Network"，**优化力度比 CN2 GIA 系列弱一些**，价格也便宜，可以理解为"次旗舰"档。QSSD 是 NVMe，QKVM 是 RAID10 HDD，逻辑和 CSSD/CKVM 类似但线路降级一档。当前 QSSD 全系显示 "0 Available"，处于缺货状态，QKVM 库存也很紧。

### QSSD 系列（NVMe，亚洲优化）

| 套餐 | vCPU | NVMe | RAM | 月流量 | 端口 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| QSSD0 | 1 | 10 GB | 768 MB | 250 GB | 30 Mbps | [订购 QSSD0](https://bill.hostdare.com/aff.php?aff=4104&pid=115) |
| QSSD1 | 1 | 25 GB | 1 GB | 600 GB | 50 Mbps | [订购 QSSD1](https://bill.hostdare.com/aff.php?aff=4104&pid=116) |
| QSSD2 | 2 | 50 GB | 2 GB | 1000 GB | 60 Mbps | [订购 QSSD2](https://bill.hostdare.com/aff.php?aff=4104&pid=117) |
| QSSD3 | 3 | 100 GB | 4 GB | 1500 GB | 80 Mbps | [订购 QSSD3](https://bill.hostdare.com/aff.php?aff=4104&pid=118) |
| QSSD4 | 4 | 200 GB | 8 GB | 2500 GB | 100 Mbps | [订购 QSSD4](https://bill.hostdare.com/aff.php?aff=4104&pid=119) |
| QSSD5 | 5 | 400 GB | 16 GB | 3500 GB | 100 Mbps | [订购 QSSD5](https://bill.hostdare.com/aff.php?aff=4104&pid=120) |
| QSSD6 | 6 | 800 GB | 32 GB | 5500 GB | 100 Mbps（**2 个独立 IPv4**） | [订购 QSSD6](https://bill.hostdare.com/aff.php?aff=4104&pid=121) |

### QKVM 系列（RAID10 HDD，亚洲优化）

| 套餐 | CPU | RAID10 存储 | RAM | 月流量 | 端口 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| QKVM1 | 1 | 35 GB | 756 MB | 600 GB | 50 Mbps | [订购 QKVM1](https://bill.hostdare.com/aff.php?aff=4104&pid=77) |
| QKVM2 | 2 | 75 GB | 1.5 GB | 1000 GB | 60 Mbps | [订购 QKVM2](https://bill.hostdare.com/aff.php?aff=4104&pid=78) |
| QKVM3 | 3 | 150 GB | 4 GB | 1500 GB | 80 Mbps | [订购 QKVM3](https://bill.hostdare.com/aff.php?aff=4104&pid=79) |
| QKVM4 | 4 | 300 GB | 8 GB | 2500 GB | 100 Mbps | [订购 QKVM4](https://bill.hostdare.com/aff.php?aff=4104&pid=94) |
| QKVM5 | 5 | 600 GB | 16 GB | 3500 GB | 100 Mbps | [订购 QKVM5](https://bill.hostdare.com/aff.php?aff=4104&pid=95) |
| QKVM6 | 1 | 150 GB | 756 MB | 600 GB | 50 Mbps | [订购 QKVM6](https://bill.hostdare.com/aff.php?aff=4104&pid=96) |
| QKVM7 | 2 | 300 GB | 1.5 GB | 1000 GB | 60 Mbps | [订购 QKVM7](https://bill.hostdare.com/aff.php?aff=4104&pid=97) |
| QKVM8 | 3 | 450 GB | 4 GB | 1500 GB | 80 Mbps | [订购 QKVM8](https://bill.hostdare.com/aff.php?aff=4104&pid=98) |

## 日本东京机房：JSSD（Softbank 优化）+ NKVM（普通 NVMe）

日本线分两个档次：JSSD 走 Softbank IP transit，对国内访问有优化，价格贵一截；NKVM 走日本普通公网，带宽给得很大方（200–500 Mbps），价格便宜，**适合做日本本地业务或亚太分发节点，不适合对中国大陆做高优化**。

### JSSD 系列（Softbank 优化 NVMe，东京）

| 套餐 | vCPU | NVMe | RAM | 月流量 | 端口 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| JSSD0 | 1 | 10 GB | 768 MB | 250 GB | 30 Mbps | [订购 JSSD0](https://bill.hostdare.com/aff.php?aff=4104&pid=129) |
| JSSD1 | 1 | 20 GB | 1 GB | 600 GB | 50 Mbps | [订购 JSSD1](https://bill.hostdare.com/aff.php?aff=4104&pid=130) |
| JSSD2 | 2 | 40 GB | 2 GB | 1000 GB | 60 Mbps | [订购 JSSD2](https://bill.hostdare.com/aff.php?aff=4104&pid=131) |
| JSSD3 | 3 | 80 GB | 4 GB | 1500 GB | 80 Mbps | [订购 JSSD3](https://bill.hostdare.com/aff.php?aff=4104&pid=132) |
| JSSD4 | 4 | 160 GB | 8 GB | 2500 GB | 100 Mbps | [订购 JSSD4](https://bill.hostdare.com/aff.php?aff=4104&pid=133) |
| JSSD5 | 5 | 320 GB | 16 GB | 3500 GB | 100 Mbps | [订购 JSSD5](https://bill.hostdare.com/aff.php?aff=4104&pid=134) |
| JSSD6 | 6 | 600 GB | 32 GB | 5500 GB | 100 Mbps（**2 个独立 IPv4**） | [订购 JSSD6](https://bill.hostdare.com/aff.php?aff=4104&pid=135) |

### NKVM 系列（普通 NVMe，东京，大带宽）

| 套餐 | vCPU | NVMe | RAM | 月流量 | 端口 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| NKVM0 | 1 | 10 GB | 768 MB | 500 GB | 200 Mbps | [订购 NKVM0](https://bill.hostdare.com/aff.php?aff=4104&pid=162) |
| NKVM1 | 1 | 25 GB | 1 GB | 1000 GB | 500 Mbps | [订购 NKVM1](https://bill.hostdare.com/aff.php?aff=4104&pid=163) |
| NKVM2 | 2 | 50 GB | 2 GB | 2000 GB | 500 Mbps | [订购 NKVM2](https://bill.hostdare.com/aff.php?aff=4104&pid=164) |
| NKVM3 | 3 | 100 GB | 4 GB | 3000 GB | 500 Mbps | [订购 NKVM3](https://bill.hostdare.com/aff.php?aff=4104&pid=165) |
| NKVM4 | 4 | 200 GB | 8 GB | 5000 GB | 500 Mbps | [订购 NKVM4](https://bill.hostdare.com/aff.php?aff=4104&pid=166) |
| NKVM5 | 5 | 400 GB | 16 GB | 10000 GB | 500 Mbps（**2 个 IPv4**） | [订购 NKVM5](https://bill.hostdare.com/aff.php?aff=4104&pid=167) |
| NKVM6 | 6 | 800 GB | 32 GB | 20000 GB | 500 Mbps（**2 个 IPv4**） | [订购 NKVM6](https://bill.hostdare.com/aff.php?aff=4104&pid=168) |

## 保加利亚索菲亚机房：BGSSD 系列

保加利亚线是 HostDare 用来覆盖欧洲用户的 SKU，机房在索菲亚，1Gbps 端口，**流量配额给得非常慷慨**——最低档就有 5TB/月，顶配直接干到 200TB/月，几乎是同价位里最猛的。适合做欧洲本地业务、CDN 边缘节点、面向欧洲用户的下载站。

| 套餐 | vCPU | NVMe | RAM | 月流量 | 端口 | 购买 |
| --- | --- | --- | --- | --- | --- | --- |
| BGSSD0 | 1 | 10 GB | 768 MB | 5000 GB | 1 Gbps | [订购 BGSSD0](https://bill.hostdare.com/aff.php?aff=4104&pid=152) |
| BGSSD1 | 1 | 25 GB | 1 GB | 10000 GB | 1 Gbps | [订购 BGSSD1](https://bill.hostdare.com/aff.php?aff=4104&pid=153) |
| BGSSD2 | 2 | 50 GB | 2 GB | 20000 GB | 1 Gbps | [订购 BGSSD2](https://bill.hostdare.com/aff.php?aff=4104&pid=154) |
| BGSSD3 | 3 | 100 GB | 4 GB | 30000 GB | 1 Gbps | [订购 BGSSD3](https://bill.hostdare.com/aff.php?aff=4104&pid=155) |
| BGSSD4 | 4 | 200 GB | 8 GB | 50000 GB | 1 Gbps | [订购 BGSSD4](https://bill.hostdare.com/aff.php?aff=4104&pid=156) |
| BGSSD5 | 5 | 400 GB | 16 GB | 100000 GB | 1 Gbps（**2 个 IPv4**） | [订购 BGSSD5](https://bill.hostdare.com/aff.php?aff=4104&pid=157) |
| BGSSD6 | 6 | 800 GB | 32 GB | 200000 GB | 1 Gbps（**2 个 IPv4**） | [订购 BGSSD6](https://bill.hostdare.com/aff.php?aff=4104&pid=158) |

## 共享主机：建站不想折腾的话选这个

HostDare 也提供共享 SSD 主机，年付送免费域名，自带 DirectAdmin 控制面板，Softaculous 一键装 300+ 应用，30 天退款，适合纯建站的小白用户。**不需要 root，不需要自己装环境，适合 WordPress、外贸展示站、博客这类场景**。三档价格分别是 $1.99/月（15 GB NVMe SSD）、$3.99/月（50 GB NVMe SSD）和 $5.99/月（200 GB NVMe SSD），按年付有免费域名赠送。

👉 [查看 HostDare 共享主机套餐](https://bill.hostdare.com/aff.php?aff=4104&page=webhosting.html)

## 怎么领双倍 RAM/带宽和免费 100 Mbps 端口升级

这是 HostDare sale 里最容易被忽略的福利，**领了等于同一档套餐白送一半配置**，不领就是按官网标价硬吃。流程是这样：

1. 在 LowEndTalk 对应的活动帖里找到当前 sale 主题帖（搜 "HostDare VPS Sale - Limited Time Offer"）；
2. 用上面的 AFF 链接下单，记得选年付或更长周期；
3. 下单完成后，回到论坛帖子里跟帖报你的订单号 `#XXXXX` 或 invoice 号；
4. 商家会在后台手动给你升级配置，通常 24 小时内生效；
5. 注意：**升级福利只持续前 3 个计费周期**，从第 4 期开始恢复原配置，所以如果是双倍 RAM 那种比较重要的福利，要做好"3 期后回到原配"的心理准备。

如果你懒得去论坛跟帖，也可以在下单后开一个 support ticket，让客服帮你处理，效果一样。

## 不同场景的套餐选择建议

这一段直接按使用场景给结论，不绕弯。

**给国内用户做建站 / 跨境电商 / 自用代理节点**：闭眼选 CSSD 系列或 CAMD 系列，CN2 GIA 三网回程是这个价位的稀缺品。预算紧选 CSSD0（年付 $32.39），想要更稳的体验选 CSSD2（年付 $77.39，2 核 2G + 1TB 流量）。**CSSD0 一定记得用 `W3VMAXF40N` 把 30 Mbps 端口升级到 100 Mbps**，否则建站会卡。

**做小博客 / 监控探针 / 测试机**：选 SSD0 或 SSD1，年付分别 $19.49 和 $29.99，配 `XY604XMHXK` 还送双倍 RAM 和流量。这俩是这一波 sale 里最便宜的入门组合，性价比无敌。👉 [抢 SSD0 入门档](https://bill.hostdare.com/aff.php?aff=4104&pid=113)

**做日本本地业务或亚太分发**：JSSD 系列走 Softbank 优化，对中国大陆访问比 NKVM 友好；NKVM 端口大（200–500 Mbps）、流量大、价格便宜，**适合做 CDN 回源、亚太边缘节点、不直接面向中国用户的业务**。

**做欧洲本地业务 / 下载站 / 大流量分发**：BGSSD 系列是同价位里流量配额最猛的，最低 5TB/月起，顶配 200TB/月，1Gbps 端口，欧洲用户访问体验好。

**做大容量冷数据存储 / 备份归档**：HDD 系列，HDD8（900 GB / $151.99 年）单盘容量最大；如果还要 CN2 GIA 线路就选 CKVM5（600 GB RAID10），但价格会高一些。

**不想折腾、纯建站**：直接选共享主机三档里的中间档 $3.99/月，年付送域名，DirectAdmin 一键装 WordPress，省心。

## 退款政策和注意事项

HostDare 的 VPS 套餐提供 **3 天退款**（共享主机是 30 天），退款时若当月已用带宽超过配额的 20% 可能被拒，并且会扣 $0.5–1 的手续费。所以**前 3 天一定要狂测**：跑 speedtest、试 ping 国内三网、装好应用压一压，发现问题立刻退，别拖到第 4 天。

另外，2026 年 5 月 HostDare 官方公告提到部分 VPS 套餐价格上调了 1%–5%（这是它自 2015 年以来第一次涨价，理由是电力、硬件、人力成本涨了 2–3 倍），所以**目前的 recurring 折扣码比以前更值钱**——折扣是按当前价格算的，等于变相对冲了一部分涨价。

## 关于优惠码的稳定性

HostDare 的 recurring 折扣码有一个特点：**只要不主动取消，续费一直打折**，不像有些商家只给首年优惠。但码本身可能会不定期更换（比如 `W3VMAXF40N` 是 2025 年那一波 sale 推出的，之前还有 `HOSTDARE25`、`PFOAB7WJ84` 等历史码），**下单前最好在官网促销页或者 LowEndTalk 最新活动帖里再核一遍当前生效码**，避免用了过期码拿不到折扣。本文里列出的码是基于 2026 年 7 月官网公告和促销页的状态，下订单时如果发现某个码失效，去 promo 页或 announcements 页找替代码即可。

## 一句话总结

HostDare 的 sale 逻辑其实就两条线：**CN2 GIA 系列（CSSD/CAMD/CKVM）打 10% 折扣 + 免费 100 Mbps 端口升级，普通网络系列（SSD/ASSD/HDD）打 25% 折扣 + 双倍 RAM/带宽**。前者贵但国内连通性顶级，后者便宜但对中国大陆优化弱。日本和保加利亚各有专属码，分别打 10%。**记得年付、记得领论坛福利、记得前 3 天狂测退订窗口**，基本就不会踩坑。

如果你只想要一句话的购买建议：**国内业务选 CSSD2，海外业务选 SSD1，欧洲业务选 BGSSD1，纯建站选共享主机中间档**。这三组覆盖了 90% 的真实需求，剩下的看钱包。

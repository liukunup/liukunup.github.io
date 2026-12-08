---
title: STM32 国产替代：主流国产 MCU 厂商横向对比
createTime: 2026/12/08 10:00:00
permalink: /blog/stm32-domestic-alternatives/
tags:
  - STM32
  - 国产替代
  - MCU
  - GD32
  - 嵌入式
categories:
  - 嵌入式
---

## 概述

「STM32 国产替代」这四个字背后，其实是三件被混在一起的事：

1. **换料**——PCB 不动，把 STM32 拆下来换成国产芯片（这是本文重点）
2. **换代**——用国产芯片里更强的型号，顺便升级产品（比如从 F103 换到 F407）
3. **换架构**——从 ARM 换到 RISC-V，或者换到国产自研内核（Star-MC1）

这三件事的难度差着数量级。本文先纠正三个流传很广的误解，再给出一套**可操作的兼容性分级框架**，然后逐家拆解主流国产 MCU，最后给出横向对比表和换料 checklist。

> **本文所有参数均来自厂商官方数据手册 / 官方产品页 / 官方 GitHub 仓库**，并在表格中标注来源。无法从官方渠道核实的说法，一律单独标注为「渠道口径」或「未找到官方表述」——国产替代领域最不缺的就是转述，最缺的是原始依据。

---

## 一、先纠正三个常见误解

### 1.1 误解一：出口管制逼出了国产替代

这是流传最广、也最经不起查证的说法。

2022 年 10 月 13 日，美国商务部 BIS 在《Federal Register》公布出口管制新规（引用号 **87 FR 62186**，文档号 2022-21658，2022-10-07 生效）。规则全文约 222KB，其中：

| 检索项 | 命中次数 |
|--------|---------|
| `ARM` / `Arm Limited` / `Arm China` | **0** |

管制对象是 **ECCN 3A090**（先进计算 IC，按 TPP / 性能密度 / 互连带宽设阈值）和 **4A090**（半导体制造设备）。通用 Cortex-M MCU 不满足 3A090 的门槛。

容易被误读的一点：ECCN **3A991**（Reason for Control: **AT**，即中国专项）项下确实有「时钟频率超过 25 MHz 的微控制器微电路」等条款——但那是**早于本次规则就存在的中国专项管制**，2022 年这轮规则只是新增了 3A991.p。把 3A991 说成「2022 年新规针对 MCU」是时间线错位。

Arm 自身在 2021 年的表态是：Armv9 架构经其自行审查后不受美国 EAR 约束。

**结论**：出口管制针对的是 AI 算力芯片与制造设备，**不构成 STM32 国产替代的驱动力**。

> 来源：[Federal Register 规则原文](https://www.federalregister.gov/documents/2022/10/13/2022-21658/implementation-of-additional-export-controls-certain-advanced-computing-and-semiconductor)

### 1.2 误解二：ST 涨价涨了几十上百个百分点

ST 从 2020 年底到 2026 年确实发了多轮涨价函，但**官方从未公布过任何一次的具体百分比**：

| 时间 | 事件 | 官方口径 |
|------|------|---------|
| 2020-12-22 公告，2021-01-01 生效 | 全线产品涨价 | 未公布幅度 |
| 2021-05-17 公告，2021-06-生效 | 所有产品线全线涨价 | 未公布幅度 |
| 2021-09 下旬 | Q4 涨价，**含现有积压订单** | 未公布幅度 |
| 2022-03-24 公告，2022 Q2 生效 | 全线涨价，含积压订单 | 明确「未透露幅度」 |
| 2026-03-24 / 2026-05-28 / 2026-08-18 | 2026 年三轮 | 明确「未披露」，由客户经理逐一告知 |
| 2026-11 传出，拟 2027-01-01 生效 | 第 4 轮 | 产品范围与涨幅均待确认 |

唯一带官方出处的量化数据是 **ST 2021Q2 财报会披露的：2021 年芯片平均价格同比 +5%**。

2026 年流传的「最高 15%」「车规 15%–20%」全部是**渠道口径**（媒体援引客户经理），ST 官方没有确认。

更重要的是价格周期的真相：

```
2021 ──────── 2022 ──────── 2023 ─── 2024 ─── 2025-03 ──── 2026
涨/缺货       涨到顶        回落      崩塌/倒挂    触底回升     再涨

STM32F103C8T6：约 200 元 → 约 20 元 → 2024 年约 4 元 → 2025-03 回升到 4~5 元
STM32F407VET6：约 75 元 → 2024 年约 12 元
```

2024 年 ST **没有发全线涨价函**，反而是全行业价格倒挂（渠道价低于原厂进货价 20 个点都不稀奇）。所以「ST 涨价所以要国产替代」这句话只在 2021–2022 和 2026 前后成立，不是长期叙事。

> 涨价函来源：[2020-12-22 首轮涨价函转载](https://news.qq.com/rain/a/20201222A0FCQ400)、[2021-05 第二轮](https://finance.eastmoney.com/a/202105181926133927.html)、[2021-09 第三轮](https://www.sohu.com/a/493088808_115060)、[2022-03 第四轮（涨价函全文）](https://mbb.eet-china.com/forum/topic/113808_1_1.html)、[2026 年三轮](https://news.mydrivers.com/1/1144/1144919.htm)、[2026-11 第 4 轮（TrendForce）](https://www.trendforce.com/news/2026/11/12/news-stmicroelectronics-reportedly-to-hike-prices-on-jan-1-2027-after-three-rounds-in-2026-citing-supply-chain-costs/)
>
> 价格周期数据：[芯世相（2024-07-09）](https://finance.sina.com.cn/cj/2024-07-09/doc-inccphwn0698147.shtml)、[芯世相（2025-03-31）](https://www.eefocus.com/article/1820428.html)

### 1.3 误解三：国产 MCU 就是「贴牌 ST」

这个说法**没有任何权威来源支撑**，检索不到任何拆解报告（TechInsights 等）或主流媒体报道能证实「兆易创新早期 GD32F103 实际使用 ST 原厂晶圆并重新打标」。

事实层面反而相反——公开可查的灰色渠道案例是**双向**的：

- **GD32 冒充 STM32**：2020 年电商平台大量「STM32F103C8T6 仅 5 元」实为 GD32
- **GD32 擦标重打 STM32**：把 GD32 标志擦除后重新打标

另外从产业结构看，兆易创新是 Fabless，晶圆由中芯国际、华虹、台积电、联电代工，封测由日月光等承担，并不存在「必须从 ST 拿料」的结构性必要。

> **写文章时不要把「GD32 就是 ST 贴牌」当事实。** 这条路线的官方态度见下一节。

### 1.4 顺便说说：ST 自己在中国制造 STM32

2026-03-23，ST 官方新闻稿宣布：**中国本地制造的 STM32 通用微控制器开启交付**，首批由**华虹宏力**代工，深圳封测厂与本地 OSAT 承担封测。ST 称其成为业内首家依托**双供应链**建立全球产品统一标准的半导体公司。产线推进节奏是 STM32H7（部分已量产）→ H5、C5（2026 年底量产）。

> 来源：[ST 新闻稿](https://newsroom.st.com/zh/media-center/press-item.html/t4767.html)

这对国产替代叙事是**双刃剑**：一方面国产 MCU 的机会窗口因 ST 本地化而收窄；另一方面「在中国、为中国」的国产 ST 料号本身，也会挤压低端国产替代的空间。

---

## 二、真正的驱动力：产能、交期与价格

### 2.1 产能分配：ST 把产能优先给汽车和工业

ST 在 2021-07-29 的 Q2 财报会上，CEO Jean-Marc Chery 表示：车用芯片订单「需求仍远高于意法现有与规划产能」，订单能见度相当于 **18 个月、约 72 周**；全球短缺持续到 **2023 年上半年**；ST 当年**只能满足客户总需求的 70%**，次年提升到 85%–90%。

2022-01 的财报电话会进一步明确：**「今年车用芯片产能已销售一空」**，2022 年 capex 约 21 亿美元（14 亿扩产 + 7 亿用于 Agrate 300mm 新厂、SiC、GaN 新厂）。

到 2026 年 11 月，形势再度紧张——Reuters 报道 Chery 在慕尼黑活动上警告，晶圆厂与封测厂正把产能从**汽车/工业转向高毛利 AI 产品**，造成传统芯片市场瓶颈。同期 Microchip CEO 在财报电话会上的说法更直白：「AI 公司进来之后直接霸占了整座工厂，把其他所有客户都挤了出去」。

> 来源：[电子工程世界（非网）— ST 2021Q2 财报会](https://www.eefocus.com/article/501310.html)、[快科技 — ST 2022-01 财报电话会](https://news.mydrivers.com/1/822/822517.htm)、[TrendForce 转引 Reuters（2026-11-12）](https://www.trendforce.com/news/2026/11/12/news-stmicroelectronics-reportedly-to-hike-prices-on-jan-1-2027-after-three-rounds-in-2026-citing-supply-chain-costs/)

### 2.2 交期：从 8 周到 54 周

| 时间 | 交期 |
|------|------|
| 正常水平 | MCU 约 **8 周**（部分口径 8–12 周） |
| 2021-01 | ST MCU 交期延长到 **30–40 周**，国际大厂基本不再接新排单 |
| 2022-02 | 全球芯片平均交期 **26.2 周**；**MCU 平均交期 35.7 周** |
| 2026-08 | ST MCU 交期拉长到 **54 周**（往年常规 8–12 周） |
| 2026-11 | 部分工控 MCU 料号交期 **48–54 周** |

> 来源：[快科技 — 全球芯片交期数据](https://news.mydrivers.com/1/822/822517.htm)、[中国电子报 — MCU 交期与国产份额](http://www.chinaaet.com/article/3000127701)、[什么值得买汇总（2026-08）](https://post.smzdm.com/p/a95gxn7e/)、[电子工程世界（2026-11）](https://www.elecfans.com/d/8945148.html)

### 2.3 但 2026 这一轮，国产厂商也不是避风港

2026 年这一轮结构性挤压中，国产 MCU 厂商同样在跟涨（国民技术 MCU 全面涨 10%–20%，中国大陆厂商部分品类 Q3 涨 15%–25%——均为渠道转述，未见官方调价函）。

**这反而是判断一家 MCU 厂商成熟度的好指标**：只有具备自有晶圆产能保障、且在涨价周期里能顶住压力的厂商，才是真正的替代者，而不是「缺货时的临时供应商」。

### 2.4 国产替代率：只有二手转述

| 指标 | 数值 | 来源性质 |
|------|------|---------|
| 2021 年国产 MCU 总份额 | 不足 **5%** | 中国电子报 |
| 2022 年中国工业 MCU 国产化率 | 不足 **8%** | 二手转述中国半导体行业协会 |
| 2025 年中国工业 MCU 国产化率 | 约 **22%** | 二手转述，**原始统计未获取** |
| 2025 年中国工业 MCU 市场规模 | 约 **420 亿元** | 同上 |
| 2025 年全球 MCU 市场规模 | **210 亿美元** | 弗若斯特沙利文，经兆易创新年报摘要间接引用 |

> **关于「国产替代率」的重要提醒**：这类数据全部是二手转述或付费报告转引，**没有可公开访问的原始统计**。写进技术方案或对外汇报时必须标注来源性质，不要当成硬数据引用。

有官方出处的营收数据（上市公司年报）：

| 公司 | 2025 营收 | 同比 |
|------|----------|------|
| 兆易创新（603986） | **92.03 亿元**（首破 90 亿） | **+25.12%** |
| 国民技术（300077） | **13.60 亿元** | +16.51% |
| 中颖电子（300327） | **12.84 亿元** | -4.41% |

ST 通用 MCU 市占率方面，ST 高管 Remi El-Ouazzane 称当前 **23%**，目标 2030 年 25%–30%，并计划 2025–2028 年 STM32 收入翻倍。

---

## 三、兼容性三档：选型前先给结论

这是本文最实用的框架。所有「国产替代」的宣传语，最终都能归到下面三档之一：

```mermaid
graph TB
    A["STM32 现有工程<br/>想换料"] --> B{"兼容档位"}
    B -->|"L1"| C["引脚 + 寄存器兼容<br/>代码基本不动"]
    B -->|"L2"| D["引脚兼容<br/>外设/寄存器有差异"]
    B -->|"L3"| E["功能对标<br/>完全不同的体系"]
    C --> C1["GD32F10x / F30x / E103<br/>对 STM32F10x"]
    D --> D1["MM32F5 / G5 系列<br/>CH32V307 引脚事实一致"]
    E --> E1["CH32V / GD32V / BL<br/>MM32F5 Star-MC1"]
```

| 档位 | 含义 | 换料工作量 | 代表 |
|------|------|-----------|------|
| **L1 引脚 + 寄存器级兼容** | PCB 不动，寄存器地址一致，原厂固件/驱动可复用 | 改启动文件、时钟初始化、少量宏定义 | **GD32F10x / GD32F30x / GD32E103** 对 STM32F10x |
| **L2 引脚兼容、外设有差异** | PCB 大概率不动，但寄存器/外设行为有差异 | 需逐外设回归，可能要改驱动 | MM32F5 / MM32G5；CH32V307（引脚事实一致但 RISC-V） |
| **L3 功能对标、体系不同** | 只能当「新料号」评估，不是替换 | 等同重新选型 | RISC-V 全系、Star-MC1 系列、Py32 低成本系列 |

> **注意**：本次核验中，**五家头部国产厂商没有任何一家在官方文档中做过「寄存器级完全兼容」的明文声明**。唯一有官方「完全 PIN TO PIN 兼容 + 内部寄存器地址完全兼容」表述的，是兆易创新自己。

---

## 四、厂商逐个拆解

### 4.1 兆易创新 GD32 —— 唯一有官方「完全兼容」表态的

#### 官方原文

兆易创新 GD32 官网 2021-11-15 的文章（[gd32mcu.com/cn/detail/375](https://www.gd32mcu.com/cn/detail/375)）写得非常明确：

> GD32 众多产品是以 STM32 芯片为模板，基于 STM32 的底层寄存器地址进行**正向研发**，部分产品可以直接 PIN TO PIN 替代 STM32 的芯片，部分型号可以直接以 STM32 的程序做部分修改后直接烧入进 GD32 中运行。
>
> **例如：GD32E103、GD32F10x、GD32F30x 都是和 STM32F10x 系列是完全 PIN TO PIN 兼容的，内部地址寄存器完全兼容，唯一区别只是内核不同，但在使用外设时影响不会很大。**

「正向研发」这四个字很重要：不是逆向抄板，而是**照着寄存器手册重新设计并验证**。这决定了产品生命周期的可控性，也决定了它在「完全兼容」声明下要承担的责任。

#### 产品线与规格

| 系列 | 内核 | 主频 | Flash | SRAM | 关键外设 | 官方兼容性说明 |
|------|------|------|-------|------|---------|---------------|
| **GD32F101/103** | Cortex-M3 | **108 MHz** | 16K~3M | 6K~96K | 3×ADC、2×DAC、2×CAN、USBFS+USBD、ENET、SDIO | **对 STM32F10x 完全 PIN TO PIN + 寄存器兼容** |
| GD32F105/107 | Cortex-M3 | 108 MHz | 64K~1024K | 64K~96K | 增加 USBFS；F107 再增加 ENET | 与 F101/103 共用底层模块代码 |
| GD32F205/207 | Cortex-M3 | **120 MHz** | 256K~3072K | 128K~256K | 增加 LCD/Camera/Hash | **向下 PIN TO PIN 兼容 F105/107** |
| **GD32F303/305/307** | Cortex-M4 | **120 MHz** | 128K~3072K | 32K~96K | 2×CAN、USBFS、ENET、SDIO | **F303 向下 PIN TO PIN 兼容 GD32F103**；F305/307 兼容 F105/107 |
| GD32F330/350 | Cortex-M4 | 84 / 108 MHz | 16K~128K | 4K~16K | 低成本 | F330 兼容 F130；F350 兼容 F150 |
| **GD32F405/407** | Cortex-M4 | **168 MHz** | 512K~3072K | 192K | 3×ADC、2×DAC、2×CAN、USBHS+USBFS、ENET、SDIO、IPA | 与 STM32F407 参数逐项对应 |
| **GD32F450** | Cortex-M4 | **200 MHz** | 512K~3072K | 256K~512K | SPI 由 3 增至 6，增 LCD-TFT/IPA | **软件兼容 GD32F405/407** |
| **GD32F470** | Cortex-M4 | **240 MHz** | 512K~3072K | 256K~768K | 软硬件规格全项对齐 F450 | **与 GD32F450 软硬件完全兼容** |
| GD32E230/232 | Cortex-M23 | 72 MHz | 16K~64K | 4K~8K | 4×DAC、-40~105°C | — |
| GD32L233 | Cortex-M23 | 64 MHz | 64K~256K | 16K~32K | DMAMUX、段码 LCD、GPIO 复用率 93% | — |
| GD32E503/507 | Cortex-M33 | **180 MHz** | 128K~512K | 80K~128K | **3×CAN-FD(6Mbps)**、10/100M ETH、6×UART、SDIO | — |
| GD32E501 | Cortex-M33 | 100 MHz | 128K~512K | 20K~32K | 8×CLA 可编程逻辑，面向光模块 | — |
| **GD32W515** | Cortex-M33 | **180 MHz** | 0~2048K | 384K~448K | Wi-Fi 802.11b/g/n、TrustZone、**PSA Level 1 认证** | — |
| **GD32H759** | Cortex-M7 | **600 MHz** | 3840K | 1024K（+512K TCM） | 3×CAN-FD、2×ETH、2×USB HS、2×OSPI、SAI、SPDIF、IPA | 对标 STM32H7 |
| GD32VW553 | RISC-V | 160 MHz | 4MB | 320KB | Wi-Fi 6 + BLE 5.2 | — |

> 来源：GD32 官网各内核产品页（`/cn/product/m3`、`/m4`、`/m23`、`/m33`、`/m7`、`/risc`）

对比 **STM32 官方数据手册**（已核验）：

| | STM32 官方规格 | GD32 对应型号 |
|---|---|---|
| F4 档 | STM32F407：168 MHz，1 MB Flash，192+4 KB RAM，140 I/O（DS8626 Rev 12, 2026-03） | GD32F407 168 MHz / 3072K / 192K；**GD32F470 240 MHz / 768K SRAM** |
| H7 档 | STM32H743：480 MHz，2 MB Flash，1 MB RAM，168 I/O（DS12110 Rev 11, 2026-01） | **GD32H759 600 MHz / 3840K / 1024K + 512K TCM** |
| 低功耗档 | STM32U575：160 MHz，2 MB Flash，786 KB SRAM，TrustZone，651 CoreMark（DS13737 Rev 10） | GD32E503 180 MHz / 512K / 128K |
| 无线档 | STM32WBA5：Cortex-M33 **100 MHz**，BLE 5（Core Spec 6.0），802.15.4（DS14127 Rev 10, 2026-05） | **GD32W515 180 MHz**，Wi-Fi b/g/n，PSA Level 1 |

在 F4 档 GD32 靠 **更快的 F470（240MHz vs 168MHz）** 和 **更大的 F30x Flash（3MB vs 1MB）** 形成差异化；在 H7 档 GD32H759 的 600 MHz 也高于 STM32H743 的 480 MHz。

#### 官方列出的 10 个差异（换料必读）

这是 GD32 官网同一篇文章里给出的「GD32 与 STM32 软硬件设计对比」，原文照抄：

| # | 差异 | 官方原文 |
|---|------|---------|
| 1 | **工作电压范围更窄** | STM32 为 2.0~3.6V 或 1.65~3.6V；GD32 为 **2.6~3.6V** |
| 2 | **主频更高** | GD32F303/F103 主频比 STM32F103 高 |
| 3 | **同频执行更快** | GD32 提高了相同工作频率下的代码执行速度，`_NOP()` 时间比 STM32 更短，用定时器做延时时要注意修改 |
| 4 | **Flash 擦除更慢** | GD32 的 flash 擦除时间要比 STM32 更长 |
| 5 | **功耗略高** | GD32 的功耗要相对高一点 |
| 6 | **BOOT0 必须下拉** | **GD32 的 BOOT0 必须接 10K 下拉或接 GND，ST 可悬空，这点很重要** |
| 7 | **RC 复位电路必须有** | RC 复位电路必须要有，否则 MCU 可能不能正常工作，ST 有时候可以不要 |
| 8 | **SWD 驱动能力弱** | 线尽可能短；降低 SWD 通讯速率；SWDIO 接 10K 上拉、SWCLK 接 10K 下拉 |
| 9 | **外设配置顺序严格** | GD 对时序要求严格，**配置外设需要先打开时钟，再进行外设配置**，否则可能配置失败；ST 可以先配置再开时钟 |
| 10 | **晶振起振超时不同** | 修改外部晶振起振超时时间；不用外部晶振可跳过 |

> 这 10 条是全文最有价值的部分——它们不来自第三方拆解或论坛吐槽，而是**厂商自己承认的差异**。第 6、7、9 条是硬件改板必查项。

### 4.2 沁恒 WCH CH32 —— RISC-V 路线，外设强，引脚事实对齐

#### 官方从未宣称 STM32 兼容

本次核验对 WCH 的 5 份官方 PDF 做了全文正则检索 `STM32|STMicroelectronics`：

| 官方文档 | 页数 | 命中数 |
|---------|------|--------|
| CH32V307DS0.PDF V3.9（V303/305/307/317 数据手册） | 87 | **0** |
| CH32FV2x_V3xRM.PDF V2.5（V2x/V3x 参考手册） | 553 | **0** |
| CH32xRM.PDF V2.0（F103x/V103x 参考手册） | 286 | **0** |
| CH32V003RM.PDF V1.9 | 194 | **0** |
| CH32F103DS1.PDF V1.0 | 31 | **0** |

WCH 官方唯一的「兼容」表述是**同系列内部兼容**：

> CH32V 系列产品……但在软件和功能、硬件引脚配置上保持相互兼容，为用户在产品开发中进行产品迭代及快速应用提供了自由和方便。

官方对 Cortex-M 系列的定位措辞是：

> CH32F 系列 MCU 采用成熟的 Arm Cortex-M3 内核，**兼容当前主流 MCU 架构和通用外设**，通过集成 USB、低功耗蓝牙、以太网等专业接口外设增强连接能力。

#### 但引脚事实是对齐的

把 CH32V307 与 STM32F103VC 的 LQFP100 引脚表逐脚比对，**完全一致**：

| 引脚 | STM32F103VC LQFP100 | CH32V307 LQFP100 |
|------|---------------------|-----------------|
| NRST | 14 | 14 |
| BOOT0 | 94 | 94 |
| PA11 / PA12（USB DM/DP） | 70 / 71 | 70 / 71 |
| PC8 / PC9（SDIO_D0/D1） | 65 / 66 | 65 / 66 |
| PC10 / PC11 / PC12 | 78 / 79 / 80 | 78 / 79 / 80 |
| PD0 / PD1 / PD2 | 81 / 82 / 83 | 81 / 82 / 83 |
| PB5 / PB6 / PB7 | 91 / 92 / 93 | 91 / 92 / 93 |
| PB12 / PB13 | 51 / 52 | 51 / 52 |

**唯一差异**：CH32V307 的 50 / 100 脚是 **VIO（IO 独立供电）**，STM32F103 对应为 VDD。

**关键结论**：CH32V307 是 RISC-V，**ISA 与 ABI 都不同，现有 STM32 固件无法烧录**。引脚一致只是 PCB 层面的「可替换性」，不是软件兼容性。而且引脚一致 ≠ 功能一致，以下几项必须注意：

| 对比项 | STM32F103 | CH32V307 |
|--------|----------|-----------|
| USB | 1× USB2.0 FS（PA11/PA12） | USB2.0 FS OTG（PA11/PA12）+ **USB2.0 HS 480Mbps（PB6/PB7）**——高速在 PB6/PB7，与 F103 完全不同 |
| 以太网 | **无** | **千兆 MAC + 内置 10M PHY**（PC6~PC9 等） |
| CAN | 1×（默认 PA11/PA12） | **2×**（CAN1 默认 PA11/PA12 一致；CAN2 默认 PB12/PB13） |
| SDIO | PC8~PC12 + PD2 | **完全相同** |
| DMA | 12 通道 | 2 组 18 路（共 36 通道） |
| 供电 | 2.0~3.6 V | **VDDA 2.4~3.6V，不支持 5V**，VIO 独立供电 |

CH32V307 还有一组**引脚冲突**是官方在数据手册里标注的（做 ETH + SDIO + USB HS + FSMC 组合时必看）：

- ETH 与 SDIO 冲突：ETH_TXP/TXN 占 PC8/PC9，开启 ETHMACEN + SDIOEN 时 **SDIO_D0/D1 自动改到 PB14/PB15**
- USB HS 与 FSMC/DVP 冲突：开启 USBHS 时 **FSMC_NADV 从 PB7 改到 PD2**、**DVP_D5 从 PB6 改到 PB3**
- ETH 与 I2S3 冲突、CAN2_TX 重映射到 PB6 与 USBHS_DM 冲突

#### 型号规格

| 型号 | 内核 | 主频 | Flash | SRAM | 关键外设 |
|------|------|------|-------|------|---------|
| **CH32V307** | 青稞 V4F（RV32IMAFC，含 FPU） | 144 MHz 零等待 | 480K（256K 零等待）+ 28K BootLoader | 64K | 千兆 ETH MAC + 10M PHY、**USB2.0 HS**、2×CAN、SDIO、FSMC、DVP、2×16ch ADC、2×DAC、TRNG、4×OPA、2×I2S、80 I/O |
| CH32V208 | 青稞 V4C（IMAC） | 144 MHz | 480K | 64K | **BLE 5.3 + 10M ETH**、USB FS×2、CAN、16ch ADC |
| CH32V203 | 青稞 V4B（IMAC） | 144 MHz | 224K（64K 零等待） | 20K | USB FS×2、CAN、10ch ADC + 10 路 TouchKey |
| **CH32V003** | 青稞 V2A（RV32EC 子集） | 48 MHz | 16KB | 2KB | 1×10bit ADC、OPA/比较器、7 路 DMA、**单线调试（1-wire SDI）**、SOP8 起 |
| CH32F203 | Cortex-M3 | 144 MHz | 224K/480K | 10K~64K | USB、CAN、SDIO、FSMC、2×DAC、TRNG |
| CH32F207 | Cortex-M3 | 144 MHz | 480K | 64K | **USB HS + 千兆 ETH + 10M PHY**、2×CAN、SDIO、FSMC、DVP |

> 注意：**CH32F207 是 CH32V307 的 ARM 内核版本**，外设等价。如果你的目标只是替换 STM32F103 又不想换 ISA，CH32F203/F207 才是对位产品。
>
> 另外，**CH32F303 在 WCH 官方产品线中不存在**（官网 Cortex-M 分类仅 F103/F203/F205/F207/F208）。

#### 生态

| 项 | 内容 |
|----|------|
| IDE | **MounRiver Studio（MRS）**，免费，自第三代起集成 AI（MRS Agent + WCH 芯片知识库）；当前 V3.1.0（2026-11-26，仅 Windows x64）；Windows/Linux/macOS/统信/红旗/麒麟 |
| RISC-V 工具链 | EVT 工程使用工具链名 "GNU MCU RISC-V GCC"（GNU MCU Eclipse 系 riscv-none-embed-gcc）；WCH 另发布 xPack GNU RISC-V Embedded GCC **8.2.0-3.1.1** |
| 调试器 | **WCH-Link** 系列（WCH-Link / LinkE / DAPLink / LinkW），双模式（RISC-V ↔ ARM），可控 3.3V/5V 供电；**USB2.0 HS 转 JTAG** 高速调试器（基于 CH32V305） |
| 烧录 | **WCHISPTool** V4.0，覆盖 CH32F10x/20x、CH32V00x/10x/20x/30x/317x/4x7、CH32H41x |
| 例程 | EVT 按外设分目录，含 ADC/DAC/CAN/DVP/ETH/FSMC/USBFS/USBHS/SDIO 等；ETH 目录内置 **WCHNET 协议栈**（DHCP/DNS/MQTT/TcpServer 等）；RTOS 移植含 FreeRTOS / RT-Thread / TencentOS / HarmonyOS |
| 特色 | CH32V003 EVT 里有一个 **`CH32V003_1Line_Base_on_CH32F103`**——用 CH32F103 实现 CH32V003 的单线调试与 Flash 编程 |

### 4.3 灵动微 MindMotion MM32 —— 唯一官方明说「引脚兼容 STM32」

#### 官方原文

灵动微《灵动·星系列高性能实时控制产品手册 2025H1》里的「主要特点」条目：

> - 引脚兼容 **S**F103 & S**F407**　灵动·天枢 MM32F5230 简介
> - 引脚兼容 **S**F103 & S**F407**　MM32F5240 / F5260 / F5330 / F5370 / F5340
> - 引脚兼容 **S**G43x　灵动·玉衡 MM32G5330 简介
> - 引脚兼容 **S**G47x & S**G49x　MM32G5370

（原文用掩码写法，完整为 STM32F103 & STM32F407 / STM32G43x / STM32G47x & STM32G49x）

**注意一个容易张冠李戴的点**：这句话属于 **MM32F5 / MM32G5 系列**，**不属于 MM32F3270**。MM32F3270 的官方数据手册全文检索「STM32」出现次数为 **0**，官网产品页同样没有。

不过把 MM32F3270 的官方引脚表与 ST DS5319 逐脚对齐后，**LQFP100 与 LQFP64 是逐脚一致的**（VBAT=6、PC13=7、OSC_IN=12、NRST=14、VSSA=19、VDDA=22、PA0=23…PB11=48、VSS=49 均相同）。

**但 LQFP48 不兼容**：MM32F3270 在 5/6 脚放 **PH0/PH1**（STM32F4 风格），而 STM32F103 中容量 LQFP48 在 5/6 脚是 PD0/PD1。MM32F3270 没有 PD0/PD1，**与 STM32F103 中容量 LQFP48 不互换**。

#### 型号规格

| 型号 | 内核 | 主频 | Flash | SRAM | 关键外设 | 对标 |
|------|------|------|-------|------|---------|------|
| MM32F3270 | Cortex-M3 | 120 MHz | 512KB（E6P=256K） | 128KB | 3×12bit ADC、2×DAC、2×比较器、8×UART、2×I2C、3×SPI、3×I2S、USB OTG FS、CAN、SDIO、FSMC | 引脚兼容 STM32F103（LQFP100/64） |
| MM32F5270 | **Star-MC1**（兼容 Cortex-M33） | 120 MHz | 256KB | 192KB（32K ITCM+32K DTCM+128K SRAM） | 2×3MSPS ADC、2×DAC、CORDIC、MindSwitch、QSPI(XIP)、FSMC、部分型号 10/100M ETH | 官方：引脚兼容 STM32F103 & F407 |
| MM32F5330 | Star-MC1 | 120 MHz（F5333 为 180 MHz） | 128KB | 32KB | USB FS、**FlexCAN-FD**、2×I2C+1×I3C、2×3MSPS ADC、12bit DAC | 官方：引脚兼容 STM32F103 & F407 |
| MM32F5370 | Star-MC1 | 120 MHz | 512KB（带 ECC） | 128KB | 4×OPA(PGA)、4×16bit 超级定时器(208ps PWM)、2×FlexCAN-FD、QSPI、USB FS | 官方：引脚兼容 STM32F103 & F407 |
| MM32L0130 | Cortex-M0+ | 48 MHz | 64KB | 8KB | 段码 LCD(8×36)、红外调制、12bit ADC、Standby 300nA | 低功耗仪表 |
| MM32L0xx_n | Cortex-M0 | 48 MHz | 128KB | 8KB | 12bit ADC、USB/CAN 选配 | — |

> **Star-MC1 是灵动微基于 Arm China 授权自研的 Cortex-M33 兼容内核**，不是 Cortex-M33 本体——这意味着它与 STM32 的寄存器体系毫无关系，即便引脚兼容，代码也是重写的。

#### 生态

| 项 | 内容 |
|----|------|
| IDE | 无自有 IDE；提供 KEIL Pack / IAR Pack / J-Link Pack / ISP Tool |
| SDK | `LibSamples_MM32F3270_V1.8.zip`（2026-08-14），「支持 MM32F3270 与 CMSIS，支持 MM32 标准库（Standard peripheral library），支持 IAR 和 MDK 开发」 |
| 调试器 | **MM32-LINK MINI** 仿真器，「支持 MM32 MCU SWD 方式编程调试，**兼容 CMSIS-DAP 调试通道**」、CDC 虚拟串口、免驱、Windows/Linux |
| RTOS/GUI | FreeRTOS、LVGL |

### 4.4 极海 Geehy APM32 —— 参数逐项对标 STM32F4

极海官网 APM32F407/405 页给出的参数表与 STM32F407 逐项对应：Cortex-M4F / 168 MHz / Flash 512KB 或 1024KB / SRAM 192+4KB / 140 I/O / 3×12bit ADC(24ch) / 12bit DAC 双通道 / 6×U(S)ART / 3×I2C / 3×SPI(2 I2S) / 3×USB_OTG / 2×CAN / SDIO / EMMC / 1×Ethernet MAC / BN·SM3·SM4 加密 / 96bit UID。

**但官方未见「完全兼容 STM32F407」「寄存器兼容」这类明文表述。** 在可访问的极海官网页面与官方 GitHub 仓库中未检索到此类声明。

生态上极海做得相当扎实，SDK 形态是 STM32Cube 同构：

| 项 | 内容 |
|----|------|
| IDE | **APM32 IDE**（Eclipse 集成开发环境），官方仓库 `APM32-Eclipse-development-Kit-for-Windows` |
| SDK | **APM32F4xx_SDK V1.5.4**（2026-11-04, 68.45MB）；另有 F10x / F00x / E030 等系列 |
| SDK 结构 | CMSIS + device + peripheral driver + Boards + Examples + Middlewares + **Package(DFP)** + Utilities |
| Keil/IAR | `APM32F1xx_DFP Pack` V1.2.2、`G32F462_463_464_DFP pack` V1.0.7、`APM32E030_DFP Pack` V1.0.5；官方 `GeehySemi/IAR-Package` |
| 调试器 | **GEEHY-LINK**（调试+编程一体）、**APM32 PROG**（量产工具）；官方 OpenOCD 包 `GeehySemi/Openocd`；官方 mbed-os-DAPLINK 固件 |
| 迁移证据 | 官方仓库 `GeehySemi/APM32F103_CAN_Porting_Guide`——「Porting notes for moving an STM32F105 CAN application to APM32…」 |

| 型号 | 内核 | 主频 | Flash | SRAM |
|------|------|------|-------|------|
| APM32F407/405 | Cortex-M4F | 168 MHz | 512KB / 1024KB | 192KB + 4KB |
| APM32F403 | Cortex-M4F | 120 MHz | 128KB | 32KB |
| APM32F427/425/423 | Cortex-M4F | 最高 **240 MHz** | 最高 1MB | 最高 448KB |
| APM32F103/F105/F107 | Cortex-M3 | — | — | — |

> **APM32H7 未核实**：极海现行官网产品中心只列 Cortex-M0+/M3/M4F 三类，无 H7 产品页；官方 GitHub 搜索 H7 结果为 0；老站 `apm32.com` 在本次调研网络下不可达。**不要引用第三方的「550MHz / 1MB Flash」等数字。**

### 4.5 国民技术 Nationz N32 —— 安全与无线见长

| 型号 | 内核 | 主频 | Flash | SRAM | 关键外设 |
|------|------|------|-------|------|---------|
| N32G45x（G451/452/455/457） | Cortex-M4F | 144 MHz | 最高 512KB | 最高 144KB | 10/100M ETH、DVP、QSPI、USB Device、CAN、SDIO、12bit DAC/ADC、OPA、CMP、**10 余种密码算法硬件加速** |
| N32WB452 | **Cortex-M4F + Cortex-M0 双核** | 144 MHz（180 DMIPS） | 512KB（加密+分区+ECC） | 144KB（含 16KB Retention RAM） | **BLE 5.0**（内置 Balun，RX −94dBm，TX +3dBm）、2×CAN、USB FS、SDIO、DVP、2×12bit 5MSPS ADC |
| N32G031 | Cortex-M0 | 48 MHz | 最高 64KB eFlash（加密+ECC） | 8KB | 12bit 1MSPS ADC、OPAMP(32×PGA)、**1.8–5.5V**、96bit UID + 128bit UCID |
| N32G03x / G05x / G003 | Cortex-M0 | — | — | — | 官网：N32G 通用 MCU 共 128 个型号，管脚覆盖 20~128 |

生态：

| 项 | 内容 |
|----|------|
| IDE | **N32Studio**（官方新闻：AI 辅助，从写代码到调试全过程）、**N32Cube**（芯片配置与代码生成） |
| Keil/IAR | `KEIL-N32G033 V1.1.0`（支持 KEIL v5.28+）、`IAR V1.9.0`（支持 IAR v7.x.x+）、`JLink V1.8.0` |
| GCC | **GCC-N32G033 V1.2.0**「GCC 开发环境搭建」——官方支持 GCC 路线 |
| 其他 | 官方提供 Keil Flash 算法包源码工程、N32G033 ClassB 应用笔记 |

> **无线产品线说明**：官网当前**不存在 N32W（Wi-Fi）产品线**，无线只有 N32WB（BLE）。

### 4.6 普冉 Puya PY32 —— 超低成本路线

| 型号 | 内核 | 主频 | Flash | SRAM | 关键外设 |
|------|------|------|-------|------|---------|
| PY32F072 | Cortex-M0+ | 72 MHz | 128KB | 16KB | **USB 2.0**、**CAN 2.0**、2×DAC、3×CMP、3×OPA、12bit ADC(16+8ch)、4×USART |
| PY32F030 | Cortex-M0+ | 48 MHz | 16–64KB | 2–8KB | 1 通道 DMA、4×GPTM、2×USART、12bit ADC(10+2ch)、4×OPAMP |
| PY32F002A | Cortex-M0+ | 24 MHz | 20KB | 3KB | 12bit ADC(9+2ch)、1×DAC、2×I2C、2×SPI、SOP8 起 |
| PY32F403 | Cortex-M4F | 144 MHz | 256–384KB | 64KB | USB 2.0、CAN 2.0/FDCAN、SDIO、ESMC、AES RNG、2×ADC(3×16+3ch) |
| PY32F410 | Cortex-M4 | 128 MHz | 128KB | 16KB | USB、CAN、SDIO 视型号 |
| PY32L020 / L090 | Cortex-M0+ | 48 / 72 MHz | 24KB / 128–256KB | 3KB / 16–32KB | 低功耗、2×DAC、22×PWM |

生态：**PY32Studio V1.0.0**（2026-08-18）+ **PY32_DfuTool V1.1.2**；开发者站 <https://py32.org>；官方固件库 `PY32F0xx_Firmware` 提供「文档、启动文件、**HAL/LL 库文件**、例程」；官方只读镜像 `OpenPuya/openocd`。

**PY32 的定位不是替换 STM32F1，而是替换 8/16 位 MCU**（如 STM32C0/G0 这一档）。官方**没有做 STM32 兼容宣称**。

### 4.7 博流 Bouffalo BL —— RISC-V 无线 SoC

| 型号 | 内核 | 主频 | Flash | SRAM | 关键外设 |
|------|------|------|-------|------|---------|
| BL616 / BL616CL | RISC-V RV32IMAFCP（含 FPU+DSP） | **320 MHz**（1MHz–320MHz 动态调频） | 内嵌 2/4/8MB + pSRAM 4/8MB | 412KB（224K OCRAM + 160K WRAM + 4K HBNRAM） | **Wi-Fi 6**（OFDMA/MU-MIMO/TWT/SR/DCM）、**BLE 5.3**、Camera DVP、MJPEG 编解码、LCD 控制器(QSPI/DBI)、Audio Codec、**USB 2.0 HS OTG**、**EMAC 10/100M**、SDIO 2.0、TrustZone、OTFAD、8 电源域 / 5 种低功耗模式 |
| BL602 / BL604 | RISC-V 32 位单核（BLA60） | 192 MHz | 外接 Flash | 276KB RAM + 128KB ROM | Wi-Fi 4、BLE 5.0、Bluetooth Mesh、TrustZone、AES/SHA/TRNG/PKA、3.1 CoreMark/MHz |
| BL618M / BL618DG | RISC-V 多核（SDK 内核为 SiFive **E907**） | 官方**未公布数值** | 未查到 | 未查到 | Wi-Fi 6、BT、BLE、Zigbee、Thread、**Matter（官方标注「未测试」）** |

生态：**Bouffalo SDK**（CMake + Make/Ninja，**GCC 14.3** riscv64-unknown-elf，Kconfig，LHAL 统一外设 API），集成 FreeRTOS、lwIP、mbedTLS、LVGL 8/9、CherryUSB、FatFS、LittleFS、OpenAMP、WAMR；调试器 **CKLink**，烧录工具 **Flash Cube**；官方文档提供 **Eclipse CDT** 指南。

> **两个常见误传**：① 「BL618 是 550MHz 单核」——官方资料中查不到该数字，官方 BL616CL 页给出的最高主频是 **320MHz**；② BL618 是多核，编译时要用 `CPU_ID=ap`（默认）或 `CPU_ID=np` 选择目标核。

### 4.8 先楫半导体 HPMicro —— 性能已经越过 STM32H7
先楫半导体（上海先楫半导体科技有限公司，HPMicro）的定位和其他几家不同：它不做「便宜的 STM32」，而是做**高性能 RISC-V 通用 MCU**，在算力指标上已经压过 STM32H7。

| 系列 | 内核 / 主频 | 性能指标 | 关键能力 |
|------|------------|---------|---------|
| **HPM6700 / 6400** | RISC-V，**816 MHz** | **9220 CoreMark / 4651 DMIPS** | 32KB I/D Cache、512KB 零等待 ILM/DLM、**1MB 内置 SRAM**；LCD 控制器 1366×768@60fps、图形加速器、JPEG 硬编解码、双目摄像头；**2 个千兆实时以太网（IEEE 1588）**、2×内置 PHY 高速 USB、多达 4 路 CAN/CAN-FD；SDRAM 控制器 166MHz 16/32 位；AES-128/256 + SHA-1/256 加速、固件签名认证、加密启动与加密执行 |
| **HPM6800** | RISC-V，**> 600 MHz** | 3390 CoreMark / 1710 DMIPS | **2.5D OpenVG 1.1 GPU**；2×4-Lane MIPI-DSI/LVDS-Tx + 2×2-Lane MIPI-CSI/LVDS-Rx；1920×1080@60fps 多图层 Alpha 混合；DDR2-800/DDR3-1333/DDR3L-1333；多达 8 路 CAN/CAN-FD；1× 2MSPS 16bit ADC（12bit 时 4MSPS） |
| **HPM6E00** | RISC-V **双核**，**> 600 MHz** | **6780 CoreMark / 3420 DMIPS** | **国内首款内嵌 ESC（EtherCAT 从站控制器）的高性能实时以太互联运动控制 MCU**；EtherCAT 从站控制器 + **3+1 端口千兆以太网交换机** + 千兆以太网控制器；4×8 通道增强 PWM，**PWM 精度 100ps**；旋转变压器解码、磁编码器接口；**硬件运动控制环路**（空间矢量变换 + 闭环控制器）；ΣΔ 数字滤波 SDM（SINC 滤波器） |
| **HPM6200** | RISC-V **双核**，**> 600 MHz** | 3390 CoreMark / 1710 DMIPS | 高性能混合信号：4×8 通道增强 PWM（2 组 100ps 精度）、**2×PLA 可编程逻辑阵列**；3× 2MSPS 16bit ADC（12bit 时 4MSPS，24 个模拟输入通道）、4×比较器、2× 1MSPS 12bit DAC；4 路 CAN/CAN-FD + 4 路 LIN；多达 20 路 32 位定时器、5 个看门狗 + RTC |
| HPM5E00 | RISC-V | — | **EtherCAT 运动控制 MCU**，先楫在 HPM6E00 之外扩展的工业总线产品线 |

> **对照 STM32H7**：STM32H743 官方为 **480 MHz / 1027 DMIPS**（DS12110 Rev 11），HPM6700 是 **816 MHz / 4651 DMIPS**。这不是「替代」关系，而是两个不同赛道——但如果你的产品需要高端图形 + 千兆以太网 + EtherCAT，国产这边确实有能打的选项了。

生态是 HPMicro 最突出的优势：

| 项 | 内容 |
|----|------|
| SDK | **HPM SDK 完全开源，BSD 3-Clause 许可**，覆盖全系 MCU |
| 工具链 | **HPM Pinmux Tool**——引脚复用工具，可把内部信号分配到外部引脚、设置电气属性、**解决 I/O 冲突**，并生成可直接与 `hpm_sdk` 一起使用的**纯 C 源码** |
| 其他工具 | HPM_APPS（开源应用方案参考设计包）、HPM ADC Evaluation Studio（高精度 ADC 评估）、HPM Manufacturing Tool（量产工具） |
| 应用方向 | 工业应用、汽车电子、新能源、电力电网、消费电子、AI 应用 |

> **注意厂商名容易搞混**：**先楫半导体 = HPMicro**（hpmicro.com，HPM5xxx/6xxx 系列）；**芯驰科技 = Semidrive**（semidrive.ai，SD 系列汽车 SoC）——两家名字接近但完全无关。

### 4.9 华大半导体 / 小华半导体 HC32 —— 安全认证是它的招牌

华大半导体（CEC 旗下）官网的小华半导体 MCU 板块写得很清楚：

> 小华半导体面向家电、工业、汽车、物联网等领域，专注于核心智能控制芯片的设计，为客户提供**通用控制 MCU、电机控制 MCU、汽车电子 MCU、超低功耗 MCU** 四大产品线。

一条值得单独强调的事实：**SGS 为小华半导体颁发 ISO 26262 功能安全 ASIL-D 认证证书**（官方新闻标题）。ASIL-D 是汽车功能安全的最高等级，认证周期长、门槛高，这在小华之外目前只有少数几家国产厂商做到。

> 来源：[华大半导体 MCU 板块](https://www.hdsc.com.cn/products/mcu)
>
> **本次核验未取到 HC32 具体型号的官方数据手册**（小华官网的型号参数由 JS 动态加载，纯 HTTP 抓取拿不到）。因此本节只保留官网可核验的定位与认证信息，**不列未经核实的型号参数**。选型时请直接访问官网或向厂商索取数据手册。

### 4.10 其他值得关注的国产 MCU 厂商

除上述七家之外，还有这些活跃玩家。**本次核验只确认了它们的官方站点与定位，具体型号参数请以各家官网为准**（表中不列未经核实的参数）：

| 厂商 | 定位 | 主打 | 官网 |
|------|------|------|------|
| **先楫半导体 HPMicro** | RISC-V 高性能通用 MCU + 实时控制，工业物联网网关批量出货 | HPM6xxx / HPM5E00 | https://www.hpmicro.com/ |
| **华大半导体 / 小华半导体**（CEC 旗下） | 通用 / 电机 / 汽车 / 超低功耗四条 MCU 线，工业与电力 | HC32 | https://www.hdsc.com.cn/ |
| **芯海科技 Chipsea** | 模拟信号链 + 通用 MCU，车规级（MCU 与高精度 ADC 一体化） | CS32F | https://www.chipsea.com/ |
| **雅特力 ARTERY** | Cortex-M4/M0+ 高性能通用 MCU（55nm），**AT32F413 已被国内前三大车厂量产** | AT32F4xx | https://www.artery.com/ |
| **航顺芯片 HK32** | Cortex-M/M4 通用 MCU，汽车/工业 | HK32F | http://www.hsxp-hk.com/ |
| **云途半导体 YT Semicon** | 专注车规 MCU（通用/电机/车身域），SafLib 通过 ISO 26262 ASIL-D | YT32F / YT32M | https://www.ytmicro.com/ |
| **复旦微电 Fudan Micro** | 智能电表/电力 MCU + 安全芯片 + FPGA | FM33 | https://www.fmsh.com/ |
| **中颖电子 Sinowealth** | 家电/白电 MCU 龙头（变频、电机控制） | SM32 | https://www.sinowealth.com/ |
| **比亚迪半导体 BYD Semi** | 车规 MCU + IGBT/SiC 功率 + 传感器，垂直整合 | BF 系列 | http://www.bydmicro.com/ |
| **同方微电子 TsinghuaIC** | 安全芯片 + 智能电表/电力 MCU | THM32 | https://www.tsinghuaic.com/ |
| **中微半导 CMSEMICon** | 家电控制 MCU 平台型公司 | 8/32 位混合信号 MCU | https://www.mcu.com.cn/ |
| **峰岹科技 Fortior** | 无刷电机控制专用 MCU（含驱动） | FortiorDR / FU6832 | https://www.fortiortech.com/ |

其中 **AT32F413 已被国内前三大车厂量产**、**云途 SafLib 通过 ISO 26262 ASIL-D** 这两条如果要在方案里引用，建议直接向厂商索取证书编号核实。

> 想看 GD32 在 IDE 里怎么实际开工？另有一篇：[如何使用 VS Code 开发 GD32 单片机](/blog/gd32-vscode-development/)——覆盖官方 GD32 DevSuite 扩展包、PlatformIO 社区平台和 Cortex-Debug 通用方案三条路线。

---

## 五、横向对比总表

### 5.1 主力型号参数对比（全部来自官方源）

| 厂商 | 型号 | 内核 | 主频 | Flash | SRAM | 对标 STM32 | 兼容档位 |
|------|------|------|------|-------|------|-----------|---------|
| **兆易创新** | GD32F103 | M3 | 108 MHz | 16K~3M | 6K~96K | STM32F103 | **L1** |
| | GD32F303 | M4 | 120 MHz | 128K~3072K | 32K~96K | STM32F103 | **L1** |
| | GD32F407 | M4 | 168 MHz | 512K~3072K | 192K | STM32F407 | L2（参数对标） |
| | GD32F470 | M4 | **240 MHz** | 512K~3072K | 256K~768K | STM32F4 高端 | L2 |
| | GD32E230 | M23 | 72 MHz | 16K~64K | 4K~8K | STM32L0 | L3 |
| | GD32E503 | M33 | 180 MHz | 128K~512K | 80K~128K | STM32G4/U5 | L3 |
| | GD32W515 | M33 | 180 MHz | 0~2048K | 384K~448K | STM32WBA | L3（Wi-Fi） |
| | GD32H759 | M7 | **600 MHz** | 3840K | 1024K | STM32H7 | L3 |
| **沁恒** | CH32V307 | RISC-V V4F | 144 MHz | 480K | 64K | STM32F103 + ETH/USB HS | L3（引脚事实一致） |
| | CH32V003 | RISC-V V2A | 48 MHz | 16KB | 2KB | STM32C0/G0 | L3 |
| | CH32F203 | M3 | 144 MHz | 224K/480K | 10K~64K | STM32F1 高性能 | L2 |
| **灵动微** | MM32F3270 | M3 | 120 MHz | 512KB | 128KB | STM32F103 | L2（LQFP100/64 引脚兼容） |
| | MM32F5370 | Star-MC1 | 120 MHz | 512KB | 128KB | STM32F103/F407 | L2（官方称引脚兼容） |
| **极海** | APM32F407 | M4F | 168 MHz | 512K/1024K | 192K+4K | STM32F407 | L2 |
| | APM32F427 | M4F | 240 MHz | 最高 1M | 最高 448K | STM32F4 高端 | L3 |
| **国民技术** | N32G455 | M4F | 144 MHz | 128K~512K | 48K~144K | STM32G4 | L3 |
| | N32WB452 | M4F+M0 | 144 MHz | 512KB | 144KB | STM32WB | L3（BLE） |
| **普冉** | PY32F072 | M0+ | 72 MHz | 128KB | 16KB | STM32C0/G0 | L3 |
| | PY32F403 | M4F | 144 MHz | 256~384KB | 64KB | STM32G4 | L3 |
| **博流** | BL616CL | RISC-V | 320 MHz | 2/4/8MB | 412KB | — | L3（无线 SoC） |
| **先楫** | HPM6700 | RISC-V | **816 MHz** | — | 1MB SRAM + 512KB ILM/DLM | STM32H7 | L3（性能超 H7） |
| | HPM6E00 | RISC-V 双核 | > 600 MHz | — | — | — | L3（EtherCAT 运动控制） |

### 5.2 STM32 官方基线（已核验数据手册）

| 系列 | 内核 | 主频 | Flash | SRAM | 数据手册 |
|------|------|------|-------|------|---------|
| STM32F103 | M3 | 72 MHz | 最高 1MB | 最高 96KB | DS5319 Rev 20 / DS5792 Rev 13 |
| STM32F407 | M4F | 168 MHz | 最高 1MB | 192+4KB | DS8626 Rev 12（2026-03） |
| STM32H743 | M7 | 480 MHz | 最高 2MB | 最高 1MB | DS12110 Rev 11（2026-01） |
| STM32U575 | M33 | 160 MHz | 最高 2MB | 786KB | DS13737 Rev 10（2024-07） |
| STM32WBA5 | M33 | 100 MHz | — | — | DS14127 Rev 10（2026-05） |
| STM32C0 | M0+ | — | — | 6K/12K | stm32-cmake MCU 库 |
| STM32G0 | M0+ | — | — | 最高 144K | stm32-cmake MCU 库 |
| STM32G4 | M4F | — | — | 最高 128K | stm32-cmake MCU 库 |
| STM32L4 | M4F | — | — | 最高 640K | stm32-cmake MCU 库 |

### 5.3 生态成熟度对比

| 厂商 | 自有 IDE | Keil/IAR | GCC | CMSIS | 官方调试器 | 官方 OpenOCD | RTOS |
|------|---------|---------|-----|-------|-----------|--------------|------|
| 兆易创新 | **GD32 DevSuite**（VS Code，CMake+Ninja） | ✅ DFP Pack | ✅ | ✅ | GD-Link / GDLink GDB Server | ✅（含 GD32 flash 驱动） | FreeRTOS / RT-Thread 等 |
| 沁恒 | **MounRiver Studio** | ✅ | ✅（RISC-V GCC 8.2.0-3.1.1） | ✅ | WCH-Link 系列 | ✅（`openwch/openocd_wch`） | FreeRTOS / RT-Thread / TencentOS / HarmonyOS |
| 灵动微 | ❌ | ✅ Keil/IAR/J-Link Pack | ⚠️ | ✅ | MM32-LINK MINI（兼容 CMSIS-DAP） | ✅ | FreeRTOS / LVGL |
| 极海 | **APM32 IDE**（Eclipse） | ✅ DFP Pack | ⚠️ | ✅ | GEEHY-LINK / APM32 PROG | ✅ | ✅ |
| 国民技术 | **N32Studio / N32Cube** | ✅ | ✅ | ✅ | 官方 STB 开发板 + J-Link | ✅ | ✅ |
| 普冉 | **PY32Studio** | ❌（未查到 Pack 条目） | ⚠️ | ✅（推定） | — | ✅（只读镜像） | ✅ |
| 博流 | ❌（Eclipse CDT 指南） | ❌ | ✅（GCC 14.3） | ❌（RISC-V ABI） | CKLink | ✅ | ✅ |
| 先楫 HPMicro | ❌（SDK + 工具链链式） | ❌ | ✅（HPM SDK，**BSD 3-Clause 开源**） | ❌（RISC-V ABI） | ✅（HPM Manufacturing Tool） | ✅ | ✅ |

---

## 六、选型决策树

```mermaid
graph TD
    S["现有 STM32 工程<br/>要换料"] --> Q1{"PCB 能否改动？"}
    Q1 -->|"不能动"| Q2{"要 L1 完全兼容？"}
    Q2 -->|"要"| G1["GD32F10x / F30x / E103<br/>唯一有官方寄存器兼容声明"]
    Q2 -->|"L2 够用"| G2["MM32F3270 LQFP100/64<br/>CH32F203 / F207<br/>APM32F407"]
    Q1 -->|"可以动"| Q3{"要不要换指令集？"}
    Q3 -->|"不换，只升级性能"| G3["GD32F470 240MHz<br/>GD32H759 600MHz<br/>APM32F427 240MHz"]
    Q3 -->|"换 RISC-V"| G4["CH32V307 ETH+USB HS<br/>GD32VW553 Wi-Fi 6+BLE<br/>BL616CL Wi-Fi 6"]
    Q3 -->|"高性能/图形/EtherCAT"| G7["先楫 HPM6700 816MHz<br/>HPM6800 OpenVG+双 MIPI<br/>HPM6E00 EtherCAT"]
    Q3 -->|"需要无线"| G5["GD32W515 Wi-Fi<br/>N32WB452 BLE 双核"]
    G3 --> Q4{"新项目而非替换？"}
    Q4 -->|"是"| G6["直接按功能选<br/>别被 STM32 型号名绑架"]
```

**几条实操建议**：

1. **老项目换料优先看 GD32F10x**。它是唯一有官方「引脚 + 寄存器完全兼容」背书的，Keil/IAR 工程改一下启动文件和时钟初始化就能跑。但如果你的板子是 STM32F103 **中容量 LQFP48**，注意 GD32F103 在这一点上没问题，但 MM32F3270 有坑（它用 PH0/PH1 做 OSC）。
2. **要性能升级不要只看主频**。GD32F470 的 240 MHz 是同内核里最快的 Cortex-M4 之一；但 F470 的 SRAM 最大 768K，比 F407 的 192K 大得多，这对带屏/带网的项目比主频更值钱。
3. **要以太网，CH32V307 是国产里最激进的**——千兆 MAC + 内置 10M PHY + USB HS 全在一颗 RISC-V 里。但它是 RISC-V，且有上面那一串引脚冲突，必须照数据手册重画原理图。
4. **RISC-V 迁移的正确姿势**：把它当**新料号**评估，而不是「STM32 平替」。CH32V003 只有 16KB Flash / 2KB SRAM / 单线调试，它对标的是 8/16 位 MCU 和 STM32C0 那一档。
5. **别被型号名骗了**。CH32F303、APM32H7 在官方产品线里**不存在**或**未核实**；APM32F407 参数对标 F407 但官方从未说过「寄存器兼容」；PY32F403 的型号名对应 F4 但同样没有任何兼容宣称。
6. **安全与功能安全是国产 MCU 的差异化优势**，不只是低价：N32 系列有 10 余种密码算法硬件加速 + 加密存储 + 用户分区保护 + 安全启动；GD32W515 通过 PSA Level 1 认证；GD32E503 集成 TrustZone。

---

## 七、换料 Checklist

不管选哪家，PCB 上 STM32 换国产芯片前，这 10 项必须逐条过一遍：

### 7.1 硬件层

| # | 检查项 | 常见问题 |
|---|--------|---------|
| 1 | **BOOT0 上下拉** | GD32 必须 10K 下拉或接 GND，ST 可以悬空。漏了会变砖 |
| 2 | **RC 复位电路** | GD32 必须有，ST 有时可以不要 |
| 3 | **供电电压范围** | GD32 是 2.6~3.6V，STM32F103 可以到 2.0V。5V 供电的场合要重新核对 |
| 4 | **IO 电平容限** | 确认目标 IO 是否 5V 容忍（GD32 大多是 5V 容忍，但要看具体型号） |
| 5 | **SWD 驱动能力** | GD32 的 SWDIO 驱动弱：线尽量短、降 SWD 速率、SWDIO 10K 上拉 + SWCLK 10K 下拉 |
| 6 | **晶振与起振超时** | GD32 与 ST 的起振时间不同，晶振超时参数要改 |
| 7 | **电源分区** | CH32V307 有 VIO 独立供电（50/100 脚），不能照抄 F103 原理图 |
| 8 | **调试器兼容性** | ST-Link **不能**给 GD32 烧录；J-Link 可以。国产芯片要用 GD-Link / WCH-Link / MM32-LINK / CMSIS-DAP |
| 9 | **Flash 擦除时间** | GD32 擦除更慢，量产烧录节拍要重新算 |

### 7.2 软件层

| # | 检查项 | 常见问题 |
|---|--------|---------|
| 10 | **启动文件与向量表** | 换 GD32 要用 `startup_gd32f30x_hd.S` 等，链接脚本换成 `gd32f303xC_flash.ld`（按 Flash 大小选 xB/xC/xE/xG/xI/xK 变体） |
| 11 | **时钟初始化** | `system_gd32f30x.c` 与 `system_stm32f10x.c` 不是同一份代码 |
| 12 | **外设配置顺序** | GD32 必须**先开时钟再配外设**，照抄 STM32 顺序可能静默失败 |
| 13 | **延时函数** | GD32 同频执行更快，基于定时器的 `_NOP()` 延时需要重新标定 |
| 14 | **勘误表** | 查 GD32 官网「勘误手册」栏目，别只看数据手册 |
| 15 | **低功耗** | GD32 功耗略高，电池供电场景要重新测续航 |
| 16 | **RTOS 移植** | Cortex-M3/M4 之间移植通常无痛；换 M23/M33/Star-MC1/RISC-V 要重做 port 层 |

---

## 八、总结

1. **国产替代的真实驱动力是产能、交期和价格，不是出口管制**。2022 年那轮美国管制全文里 "ARM" 出现 0 次，管制的是 AI 算力芯片与制造设备。
2. **ST 的涨价幅度官方从未公布**。唯一官方量化口径是 2021Q2 财报会的 ASP +5%；2026 年的 15%/15–20% 是渠道转述。2024 年甚至出现过价格倒挂。
3. **「GD32 = ST 贴牌」没有证据**。可查的灰色渠道案例反而是 GD32 冒充 STM32 和擦标重打。兆易创新的官方说法是「基于 STM32 底层寄存器地址进行**正向研发**」。
4. **兼容度只有三档，务必按档位评估工作量**：L1 引脚+寄存器兼容（只有 GD32F10x/F30x/E103 有官方声明）、L2 引脚兼容外设有差异（MM32F5、CH32F 系列、APM32）、L3 功能对标体系不同（RISC-V 全系、Star-MC1、Py32）。
5. **性能上国产已经不只是「便宜」**。GD32F470 240 MHz vs STM32F407 168 MHz、GD32H759 600 MHz vs STM32H743 480 MHz、GD32W515 180 MHz Wi-Fi vs STM32WBA5 100 MHz BLE；先楫 **HPM6700 816 MHz / 9220 CoreMark** 更是把 STM32H743 的 480 MHz / 1027 DMIPS 甩开。差异化还有安全（PSA Level 1、TrustZone、国密硬件加速、小华 ISO 26262 ASIL-D）和外设集成度（CH32V307 一颗芯片塞进千兆 ETH + USB HS）。
6. **2026 年国产厂商自己也在涨价**，替代窗口不是永久红利。真正值得长期绑定的是有自有产能保障、且在涨价周期里能稳住交付的厂商。
7. **最后别忘了 ST 自己**：2026-03 起中国本地制造的 STM32 已由华虹宏力代工出货，「国产替代」的边界正在被重新定义。

---

## 参考资料

### 规范与官方数据手册
- [ST DS8626 Rev 12 — STM32F405xx/407xx](https://www.st.com/resource/en/datasheet/stm32f407ig.pdf)
- [ST DS12110 Rev 11 — STM32H742xI/G, STM32H743xI/G](https://www.st.com/resource/en/datasheet/stm32h743ai.pdf)
- [ST DS13737 Rev 10 — STM32U575xx](https://www.st.com/resource/en/datasheet/stm32u575ai.pdf)
- [ST DS14127 Rev 10 — STM32WBA5xxx](https://www.st.com/resource/en/datasheet/stm32wba52cg.pdf)
- [ST DS5319 Rev 20 / DS5792 Rev 13 — STM32F103](https://www.st.com/resource/en/datasheet/stm32f103c8.pdf)
- [Federal Register 87 FR 62186 — 2022 出口管制新规](https://www.federalregister.gov/documents/2022/10/13/2022-21658/implementation-of-additional-export-controls-certain-advanced-computing-and-semiconductor)
- [ST 官方新闻稿：中国本地制造的 STM32 开始交付](https://newsroom.st.com/zh/media-center/press-item.html/t4767.html)

### 国产厂商
- [兆易创新 GD32 MCU 官网](https://www.gd32mcu.com/) —— 产品页 `/cn/product/m3|m4|m23|m33|m7|risc`
- [GD32 与 STM32 兼容说明及 10 项差异](https://www.gd32mcu.com/cn/detail/375)
- [GigaDevice-GD32-MCU（官方固件库镜像）](https://github.com/GigaDevice-GD32-MCU)
- [沁恒 WCH 官网](https://www.wch.cn/) —— [CH32V307](https://www.wch.cn/products/CH32V307.html)、[CH32V003](https://www.wch.cn/products/CH32V003.html)
- [openwch/ch32v307（官方 EVT）](https://github.com/openwch/ch32v307)、[openwch/ch32v003](https://github.com/openwch/ch32v003)
- [MounRiver Studio](https://www.mounriver.com/)
- [灵动微 MindMotion](https://www.mindmotion.com.cn/) —— [MM32F3270](https://www.mindmotion.com.cn/products/mm32mcu/mm32_other_product/mm32_other_MCU/mm32f3270/)、[《灵动·星系列手册 2025H1》](https://www.mindmotion.com.cn/download1.aspx?itemid=6251&typeid=5)
- [极海 Geehy](https://www.geehy.com/) —— [APM32F407_405](https://www.geehy.com/product/fifth/APM32F407_405)、[GeehySemi/Geehy-MCU-SDK](https://github.com/GeehySemi/Geehy-MCU-SDK)
- [国民技术 Nationz](https://www.nationstech.com/) —— [N32G45x](https://www.nationstech.com/product/general/n32g/n32g45x/)、[N32WB452](https://www.nationstech.com/product/general/n32wbble/n32wb452)
- [普冉 Puya](https://www.puyasemi.com/) —— [PY32F072](https://www.puyasemi.com/py32f072xilie374.html)、[OpenPuya/PY32F0xx_Firmware](https://github.com/OpenPuya/PY32F0xx_Firmware)
- [博流 Bouffalo](https://www.bouffalolab.com/) —— [bouffalo_sdk](https://github.com/bouffalolab/bouffalo_sdk)
- [先楫半导体 HPMicro](https://www.hpmicro.com/) —— [HPM6700/6400](https://www.hpmicro.com/product-center/microcontroller/hpm6700)、[HPM6800](https://www.hpmicro.com/product-center/microcontroller/hpm6800)、[HPM6E00](https://www.hpmicro.com/product-center/microcontroller/hpm6e00)、[HPM6200](https://www.hpmicro.com/product-center/microcontroller/hpm6200)
- [华大半导体 MCU 板块（小华半导体）](https://www.hdsc.com.cn/products/mcu)
- [CommunityGD32Cores/platform-gd32](https://github.com/CommunityGD32Cores/platform-gd32)

### 市场与行业
- 电子工程专辑：ST 通用 MCU 市占率 23% 与 2030 目标
- 中国电子报：2021 年国产 MCU 总份额不足 5%
- 兆易创新 2025 年年度报告（营收 92.03 亿元，+25.12%）

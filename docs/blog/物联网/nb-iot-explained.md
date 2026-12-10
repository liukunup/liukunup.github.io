---
title: NB-IoT 技术详解：从 3GPP Rel-13 到工程选型
createTime: 2026/12/10 22:00:00
permalink: /blog/nb-iot-explained/
tags:
  - NB-IoT
  - 3GPP
  - LPWAN
  - 物联网
  - 嵌入式
categories:
  - 物联网
---

## 概述

NB-IoT（NarrowBand IoT，窄带物联网）是 3GPP 在 **Release 13**（2016 年 3 月）标准化的一项蜂窝物联网技术。

它解决的核心问题是：**传统蜂窝技术（4G Cat.1 / Cat.4）太耗电、太耗带宽，不适合让电池供电的传感器在墙角待十年；而 Wi-Fi、蓝牙、Zigbee 又覆盖不了广域。** NB-IoT 的答案是：把 LTE 的空口**裁剪**成一条极窄、极慢、但极其耐打的数据通道。

关于 NB-IoT 有一个流传很广的误解需要先澄清：

> **NB-IoT 不是一种新的无线空口，它是 LTE 的窄带化版本。**

它的下行仍然是 OFDM，上行仍然是 SC-FDMA，子载波间隔仍然是 15 kHz，甚至可以直接和 LTE 共用同一段频谱、同一套基站设备。区别在于：**它只用了 180 kHz 里的 12 个子载波，并且允许通过大量重复传输来换取链路预算。**

所以 NB-IoT 的技术特色可以浓缩成一句话：

> **用带宽和速率换覆盖和电池寿命。**

本文分三层讲：物理层怎么做的、覆盖增强怎么实现的、省电机制怎么设计的，最后落到工程选型。

> **本文的规范事实核验来源**：
> - **3GPP TS 36.211**（物理层）——NB-IoT 的 OFDM/SC-FDMA 空口、12 子载波、NB-IoT PRB、四种部署模式
> - **3GPP TS 36.213**（物理层过程）——覆盖增强的重复编码机制
> - **3GPP TS 36.331**（RRC）——eDRX / PSM 的信令与时序边界
> - **3GPP TS 36.300 / GSMA NB-IoT Technical Overview**——能力指标与设计目标
>
> 引用的原文见文末「参考资料」。

---

## 一、出身：它其实是 LTE 的「阉割版」

### 1.1 从 Rel-13 开始

NB-IoT 在 3GPP 里的正式名字是 **eMTC（enhanced Machine Type Communications）**，Rel-13 冻结时的 CR 标题就是 **"Introduction of LC/CE MTC"**（2016 年 3 月，RAN#71）。

- **LC** = Lightweight MTC（轻量级 MTC）
- **CE** = Coverage Enhancement MTC（覆盖增强型 MTC）

这个内部代号解释了很多设计：NB-IoT 根本不是另起炉灶的新空口，而是**在 LTE 框架内做减法**。

在 3GPP 规范的行文里，NB-IoT 终端有专门的称呼——**BL/CE UE**（Band-Limited / Coverage Enhancement UE，「带受限 / 覆盖增强终端」）。这个缩写遍布 TS 36.211、36.213、36.331。

### 1.2 复用了 LTE 的哪些东西

| 复用项 | 说明 |
|--------|------|
| **子载波间隔 15 kHz** | 与 LTE 完全一致，因此能和 LTE 共站、共频谱、共天线 |
| **下行 OFDM** | 与 LTE 的下行波形一致，芯片可以复用 LTE 基带 |
| **上行 SC-FDMA** | 与 LTE 上行一致，终端发射仍是单载波 |
| **正常循环前缀（normal CP）** | TS 36.211 明确：「Only normal CP is supported for Narrowband IoT downlink in this release of the specification」 |
| **同步信号 NPSS / NSSS** | 窄带专用，替代 LTE 的 PSS/SSS |
| **基站侧协议栈** | eNB 基本不用改，这是 NB-IoT 能快速铺开的关键 |

**「只支持 normal CP」这条值得留意**：它省掉了 LTE 里 extended CP 的实现分支，简化了芯片，但也意味着 NB-IoT 的时序和 LTE 常规 CP 一样。

### 1.3 NB-IoT 的一个「变态」特性：关机了也能被找到

普通 LTE 手机关机就是彻底离线。而 NB-IoT 终端有一个特殊状态：**设备可以「关机」（射频关闭、深度休眠），但依然在网络上注册着，基站能寻呼到它。**

这正是 PSM（Power Saving Mode）能工作的物理前提——设备不是「离线」，而是「睡得很死，但随时能被一通电话叫醒」。

---

## 二、物理层：180 kHz 的窄带

### 2.1 12 个子载波 = 180 kHz

NB-IoT 的整个频谱占用就是 **12 × 15 kHz = 180 kHz**。

这个数字在 TS 36.211 里可以直接查到——在描述窄带随机接入信道（NPRACH）的频跳规则时，规范原文写着：

> 「Frequency hopping shall be used within the **12 subcarriers** and 36 subcarriers when preamble format 2 … is configured.」

配合 15 kHz 的子载波间隔，NB-IoT 的下行带宽就是 **180 kHz**，也就是**一个 NB-IoT PRB**（对比：LTE 一个 PRB 是 12 × 15 kHz = 180 kHz，两边数值巧合地一致，但含义完全不同——LTE 的 PRB 是资源调度的单位，NB-IoT 的整个载波才一个 PRB 宽）。

### 2.2 上行：单载波与多载波

NB-IoT 的上行有**两种模式**：

| 模式 | 占用子载波 | 说明 |
|------|-----------|------|
| **多载波（multi-tone）** | 12 个 | 速率高，但发射功耗大、覆盖差一点 |
| **单载波（single-tone）** | 1 个 | 速率低，但**发射功率集中、覆盖最好、功耗最低** |

单载波还有两个变体：使用 1 个 15 kHz 子载波，或使用一个 **900 kHz / 1.4 MHz 的「窄带块」**（把多个子载波合并成一个资源块传输），进一步换取覆盖。

**工程含义**：设备在网络边缘时，基站会指示它切到单载波模式——牺牲速率换信号质量。

### 2.3 和 LTE 的频谱共存

NB-IoT 可以和 LTE 共用基站、共用频段，但必须处理相互干扰。3GPP 用 `operationModeInfo` 这个参数定义了 **四种部署方式**（TS 36.211 中的取值）：

| 模式 | 含义 | 特点 |
|------|------|------|
| **inband-SamePCI** | 带内，PCI 相同 | NB-IoT 和 LTE 用同一个 PCI。**部署最省事**，但 NB-IoT 的窄带信号会被 LTE 终端当成噪声 |
| **inband-DifferentPCI** | 带内，PCI 不同 | NB-IoT 用独立 PCI，网络能识别出这是 NB-IoT 载波。**LTE 终端在 NB-IoT 载波上会「失聪」** |
| **Guardband** | 保护带 | NB-IoT 占用 LTE 之外的保护频段。对 LTE 影响最小，但占用额外频谱 |
| **Standalone** | 独立组网 | NB-IoT 独占一块频谱，不与 LTE 共存。**覆盖最好、干扰最小**，但需要额外频谱资源 |

> **为什么会有这四种？因为 NB-IoT 复用了 LTE 的 15 kHz 子载波间隔和部分频段，任何部署方式都会遇到「NB-IoT 的窄带信号在 LTE 接收机看来是什么」这个问题。**
> - LTE 终端在 inband-SamePCI 载波上：把 NB-IoT 信号当噪声 → 只损失一点点吞吐
> - LTE 终端在 inband-DifferentPCI 载波上：认为这是另一个小区的 LTE → **可能直接失联**
>
> 中国运营商在 800 MHz 上部署 NB-IoT 时，大多采用**独立组网（Standalone）或保护带**，因为 800 MHz 频段本身是干净的，不需要和 LTE 共存。

---

## 三、覆盖增强：NB-IoT 的立身之本

### 3.1 目标：比 GPRS 好 20 dB

NB-IoT 的设计目标是**在保持低功耗的同时，把链路预算做到比传统 GPRS 强约 20 dB**（链路预算量级约 164 dB）。

20 dB 是个什么概念？

- 换成功率：**功率比 100 倍**（10^(20/10) = 100）
- 换成覆盖半径：实际环境的路径损耗指数大约 3～3.5，按此估算**覆盖半径扩大约 3～4 倍**
- 直观效果：从「小区内勉强可见」变成「**地下室、地下车库、密集楼宇的深处**也能稳定连上」

这正是 NB-IoT 在**智能表井（水表/气表在地下）、井盖、烟感、楼宇表箱**这些场景里胜出的原因。

### 3.2 代价：带宽利用率极低

180 kHz 的带宽里只传极少的比特。峰值速率（按 Rel-13 能力）：

| 方向 | 峰值速率 | 说明 |
|------|---------|------|
| **下行** | 约 **62.5 kbps** | 相对于 LTE 的几十 Mbps，这是「慢了一个数量级」 |
| **上行（多载波）** | 约 **16.7 kbps** | 实际上行能力更受限 |
| **上行（单载波）** | 约 **62.5 kbps** | 单载波模式下上行反而更快 |

**62.5 kbps 意味着什么？**

先看下行：62.5 kbps 连**一路标清视频（通常需要 1–2 Mbps）都做不到**，差着 20 倍。

再看上行，这才是真正的瓶颈——多载波模式只有 16.7 kbps：

| 上行数据量 | 纯空口时间（按 16.7 kbps） | 附加代价 |
|-----------|------------------------|---------|
| 1 KB 传感数据 | 约 0.5 s | 必须保持连接 |
| 100 KB 现场照片 | 约 **49 s** | 设备持续高功耗 49 秒 |
| 1 MB 固件包 | 约 **8 分钟** | 电池撑不住；必须分片 |

而且这些数字还**没有算协议栈开销**：RLC/MAC/PDCP/UDP/TCP/NAS/CoAP 一层层封装下来，一条实际的应用消息要携带大量头部，**有效吞吐远低于 PHY 峰值**。

所以 NB-IoT 的定位非常明确：**小数据量、低频上报**。凡是需要传大包的场景（摄像头、OTA 升级、语音），NB-IoT 都不是答案。

### 3.3 覆盖增强的实现：重复编码

链路预算是靠**重复发送**换来的，而不是靠加大发射功率。

TS 36.213 里可以看到这套机制的两个层次：

**① 随机接入阶段的重复**

规范原文：

> 「A single preamble is transmitted using the selected preamble sequence with transmission power P<sub>PRACH</sub> on the indicated PRACH resource. For a **BL/CE UE**, the single preamble is transmitted for the **number of PRACH repetitions** for the associated PRACH coverage enhancement level as indicated by higher layers.」

也就是：**BL/CE（即 NB-IoT）终端的随机接入前导码要重复发送多次**，重复次数由「覆盖增强等级」决定。

**② 首次上行（Msg3）的重复**

规范给出了覆盖增强模式 A / B 下的重复次数：

> 「…the repetition level (r) for the initial transmission of Msg3 PUSCH is given by Table 6.2-C for **CEmodeA** and Table 6.2-D for **CEmodeB**, where r<sub>A</sub> is determined by higher layer parameter `pusch-maxNumRepetitionCEmodeA-r13` if it is signaled, **otherwise r<sub>A</sub> = 8**, r<sub>B</sub> is determined by `pusch-maxNumRepetitionCEmodeB-r13` if it is signaled, **otherwise r<sub>B</sub> = 512**."

**CEmodeA 默认重复 8 次，CEmodeB 默认重复 512 次。** 这两个数字直接说明了覆盖增强的力度——512 次重复意味着上行数据被发了几百遍。

**③ 时分重复 vs 频分重复**

| 方式 | 做法 | 优点 | 代价 |
|------|------|------|------|
| **时分重复** | 同一频率上，跨多个子帧重复发 | 接收端累加，能把信号和噪声一起积累 | **占用大量时间**，UE 必须在整个重复期间保持连接 |
| **频分重复** | 换到不同子载波重复发 | 时间上更紧凑 | 分散了能量，单次接收的 SNR 增益略低 |

TS 36.211 里 NPRACH 的「在 12 个子载波内跳频」正是**频分重复**的实现。

> **这就是 NB-IoT 覆盖增强的全部秘密**：用时间和频率换 SNR。链路上看到的是「一个设备发了 512 遍同样的内容」，基站那边靠累加把它从噪声里捞出来。

---

## 四、省电：eDRX 与 PSM

NB-IoT 的目标之一是 **10 年级电池寿命**。要做到这一点，光靠「省电芯片」不够，得从协议层减少唤醒。

### 4.1 eDRX（extended DRX，扩展空闲接收周期）

传统的 DRX 是「每隔 N 个子帧醒一次听一次寻呼」。eDRX 把这个周期**大幅拉长**——可以一次睡几十秒到几分钟。

**规范细节（TS 36.331）**：为了配合 eDRX，NB-IoT 定义了专门的「eDRX 获取周期」：

> 「the boundaries of the eDRX acquisition period are determined by H-SFN values for which **H-SFN mod 1024 = 0**.」

以及 SIB1-NB 的系统信息修改边界：

> 「For NB-IoT, the possible boundaries of modification for SystemInformationBlockType1-NB are defined by SFN values for which **(H-SFN × 1024 + SFN) mod 4096 = 0**.」

这两个式子说明 NB-IoT 的超帧结构比 LTE 更长——**这本身就是为低功耗和深度覆盖设计的**。

同时，基站通过 `eDRX-Allowed-r13` 字段告诉终端「本小区允许使用空闲态 eDRX」：

> 「The presence of this field indicates if idle mode extended DRX is allowed in the cell for the UE connected to EPC. The UE shall stop using extended DRX in idle mode if eDRX-Allowed is not present when connected to EPC.」

**注意**：eDRX 是**基站说了算**的。终端想省电，得运营商在网络侧给你开通这个策略。

### 4.2 PSM（Power Saving Mode，节能模式）

PSM 比 eDRX 更激进：**设备主动进入一个长时间不响应任何寻呼的深睡状态**，只有在以下两种情况才醒来：

1. **周期性的活动定时器到期**（active time）
2. **有下行数据到达**（网络用 paging 唤醒它）

Rel-13 的典型量级：

| 参数 | 量级 | 说明 |
|------|------|------|
| eDRX paging window | 最长约 **32 s** | 每次醒来要监听寻呼的窗口长度 |
| PSM active time | 最长约 **320 s** | 深睡中允许保持"在线"的总时长 |

### 4.3 三个设备工作模式

综合起来，NB-IoT 终端在省电上有三种典型策略（对应 3GPP 定义的设备类别）：

| 类别 | 行为 | 功耗 | 时延 |
|------|------|------|------|
| **Class A** | 上行后开 2 个接收窗口，其余时间深睡 | 最低 | 下行要等下次上行 |
| **Class B** | 额外在周期性寻呼时隙打开接收 | 中 | 有一定保证 |
| **Class C** | 几乎一直开着接收 | 最高 | 最低 |

**PSM 和 Class A 的区别**：Class A 是「设备主动决定何时醒」，PSM 是「设备睡到网络来叫它」，后者对上行触发型业务更省电。

### 4.4 10 年电池是怎么算出来的

一个典型的 NB-IoT 温湿度传感器，1 小时上报一次 8 字节（PSM 生效、射频真正关闭）：

```
每次上报：唤醒 + 建立连接 + 发送 8 字节 + 回到深睡
上报间隔：3600 s
其中真正工作时间：约 1 s

平均电流 ≈ (1 s × 120 mA + 3599 s × 3 µA) / 3600
         ≈ 36 µA
```

按这个平均电流算：

| 电池容量 | 续航 |
|---------|------|
| 200 mAh | 约 **229 天** |
| 2400 mAh（AA） | 约 **7.5 年** |

**要达到「10 年」这个宣传数字，必须把上报间隔拉到几小时甚至一天**，并且靠 PSM 让基站的唤醒开销降到最低。

这也是为什么 **NB-IoT 芯片厂商宣传的「10 年电池」都附带严格前提**（特定上报频率、特定网络配置、特定 PSM 策略）——脱离前提谈续航没有意义。

> **反过来看这个数字的价值**：NB-IoT 的功耗优势是**相对于 4G Cat.1**，不是相对于 LoRa。LoRa Class A + ADR 的一节 AA 电池跑 5–10 年是常规操作，而 NB-IoT 要达到同等水平需要更大的电池或更长的上报间隔。**真正拉开差距的是「运营商网络 vs 自建网络」的运维成本，不是电池。**

---

## 五、时延：NB-IoT 的短板

| 场景 | 时延量级 |
|------|---------|
| 设备已连接（Connected），上行 | 几十到几百 ms |
| 设备空闲（Idle），被寻呼唤醒后上行 | **数秒** |
| PSM 深睡设备，被唤醒后上行 | **数十秒到数分钟** |
| 下行到 PSM 设备 | 取决于 active time 定时器，**可达数分钟** |

**NB-IoT 不是一个实时技术。** 它的设计目标是「用小时级甚至天级的时延换电池」，任何需要秒级闭环控制的场景都不该用它。

对比一下：

| | NB-IoT | LoRaWAN | 4G Cat.1 | 5G URLLC |
|---|--------|----------|----------|-----------|
| 端到端时延 | 秒 ~ 分钟级 | 秒级（Class A 受上行约束） | 几十 ms | 1 ms |
| 适合闭环控制 | ❌ | ❌ | ✅ | ✅ |

---

## 六、选型：NB-IoT vs LoRaWAN

### 6.1 完整对比

| 维度 | **NB-IoT** | **LoRaWAN** |
|------|-----------|-----------|
| **标准化** | 3GPP Rel-13（2016-03），Rel-14/15/16 持续增强 | LoRa Alliance，LoRaWAN 1.0 → 1.0.3 → 1.1 |
| **频谱** | **授权频谱**，3GPP LTE 频段（B3/B8/B20/B28…） | **免授权 ISM**（CN470 / EU868 / US915 / AS923…） |
| **物理层** | OFDM 下行 + SC-FDMA 上行，12×15 kHz = **180 kHz** | CSS 扩频，SF7–SF12，125/250/500 kHz |
| **链路预算** | 约 164 dB（比 GPRS 提升约 20 dB） | SF12/125 kHz 灵敏度约 −137 dBm |
| **峰值速率** | 下行 ~62.5 kbps / 上行 ~16.7 kbps（多载波） | 0.25–11 kbps（125/250 kHz） |
| **覆盖半径** | 跟随基站，城区 ~1 km，深度覆盖好 | 自建网关：城区 2–5 km，郊野 10–15 km |
| **下行时延** | 数秒；PSM 设备可达数分钟 | Class A 受下次上行约束；Class C 最低 |
| **电池寿命** | 10 年级（需严格配置） | 5–10 年（Class A + ADR，AA 电池） |
| **网络来源** | **运营商**，全国覆盖 + 漫游 | 自建（网关 + NS + AS）或第三方 |
| **成本结构** | 模块 + SIM + 流量/年费 | 模块 + 网关（一个网关带几百上千节点）+ 自己的服务器 |
| **数据出口** | 运营商平台 → 通常还要自己接一层 | 自己的应用服务器，**数据完全自控** |
| **可靠性来源** | 运营商级网络，有 SLA | 自建，取决于你的网关和供电 |
| **典型场景** | 全国资产追踪、智能表计（表井内）、共享单车 | 智慧城市、园区私有传感、农业、表计（自建） |

### 6.2 场景对照

| 场景 | 推荐 | 理由 |
|------|------|------|
| 智能水表/气表，**表井在地下** | **NB-IoT**（有基站覆盖时） | 深度覆盖是 NB-IoT 的强项；LoRa 需要专门往井下布网关 |
| 智能水表/气表，**自建网络** | **LoRa** | 表井密集，自建 LoRa 网关成本更低、数据自控 |
| 全国范围的资产追踪设备 | **NB-IoT** | 需要运营商覆盖 + 出省漫游，LoRa 做不到 |
| 城市级路灯 / 井盖 / 垃圾桶 | **LoRa** | 城市自建网络成本远低于按连接数付费 |
| 农业田间监测 | **LoRa** | 公网覆盖差、供电受限、私有布网灵活 |
| 楼宇内 / 工厂内的传感器 | Zigbee / BLE / Wi-Fi | 广域网技术在室内是杀鸡用牛刀 |
| 需要运营商级 SLA 的关键监测 | **NB-IoT** | 有 SLA、有漫游、有专网 |
| 数据绝不能出厂的场景 | **LoRa** | NB-IoT 的数据必然经过运营商网络 |
| 需要下行频繁交互 | **都不合适** | 4G Cat.1 / 5G |

### 6.3 混合架构：最常见的落地形态

工厂里最常见的不是二选一，而是分层：

```mermaid
graph LR
    S1["传感器<br/>LoRa Class A"] -->|"LoRa 空口"| GW["LoRa 网关<br/>边缘节点"]
    GW -->|"MQTT over 4G/以太网"| PLAT["IoT 平台<br/>ThingsBoard / EMQX"]
    S2["资产追踪器<br/>NB-IoT 模块"] -->|"运营商 NB-IoT"| NET["运营商核心网"]
    NET --> PLAT
    PLAT --> APP["业务系统"]
```

- **现场密集、供电受限的固定传感器 → LoRa**
- **需要跨区域漫游、位置随时可查的移动设备 → NB-IoT**
- 边缘网关再统一用 4G 或有线回传

---

## 七、落地实操要点

### 7.1 频段选择决定成败

**在中国，NB-IoT 的主力频段是 800 MHz（Band 8 / Band 20）**，这不是巧合：

| 特性 | 800 MHz | 1800/2100 MHz |
|------|---------|--------------|
| 传播绕射能力 | **强**（波长长，绕射好） | 弱 |
| 穿墙能力 | 强 | 弱 |
| 基站覆盖半径 | 大 | 小 |
| 适合 | 地下室、表井、室内 | 室外开阔地 |

**选择原则**：终端在地下室/室内 → 必须 800 MHz；终端在开阔室外且运营商 800 MHz 覆盖差 → 可以考虑 B3（1800 MHz）但会牺牲覆盖。

> **跨运营商不通用**：不同运营商的 NB-IoT 频段和 SIM 卡策略不同。**产品设计阶段就要确认目标运营商和频段**，否则硬件可能要做变体。

### 7.2 SIM 与资费

- NB-IoT 使用**特殊的 NB-IoT SIM 卡**（普通物联网卡不一定支持 NB-IoT 频段）
- 常见计费模式：按连接数包年、或按流量（KB）
- **省电模式下运营商可能限制连接数**，需要和商务确认
- **必须和运营商确认是否开通了 PSM / eDRX 策略**——不开的话，功耗会差一个数量级

### 7.3 模块选型

| 考量 | 说明 |
|------|------|
| **是否支持 PSM** | 不支持 PSM 的模块，电池寿命直接减半 |
| 频段 | 是否包含目标运营商的 B8/B20/B3/B28 |
| **eSIM / 预付费支持** | 批量部署时人工插卡是灾难 |
| 认证 | 是否已通过运营商入网认证（避免现场被卡） |
| 尺寸 | 贴片 vs 邮票孔 vs  breakout 板 |
| 固件 | 能否关闭 TCP/IP 协议栈（用模组自带的 AT 协议栈更省 RAM/Flash） |

### 7.4 天线

- 800 MHz 天线和 1800 MHz 天线**物理尺寸完全不同**，不能混用
- 电池供电设备要用**低功耗天线**（低 Q 值、无增益要求的贴片天线）
- **地平面（PCB 铺铜）尺寸会影响天线性能**，模块厂商的参考设计里通常有明确要求
- 常见坑：模块厂家推荐的天线在他们的板子上调好了，你换 PCB 布局后性能就变了

### 7.5 常见故障排查

| 现象 | 优先排查 |
|------|---------|
| 模组能上电但注册不上网络 | ① SIM 卡是否支持 NB-IoT 频段 ② 天线是否匹配频段 ③ 是否欠费/是否开通 NB-IoT 业务 ④ SIM 卡方向 |
| 信号强度 RSSI 正常但 RSRP 很差 | 天线净空区、地平面、SMA 接头焊接 |
| 能附着但数据发不出去 | 是不是用了 UDP 而运营商限制了；或者 IP 地址没开通 |
| **功耗远高于预期** | ① PSM/eDRX 没生效 ② 上报频率太高 ③ 模块没关射频（`CFUN` 没设成 4） ④ AT 串口没关 |
| 现场信号好但设备仍离线 | 运营商侧的省电策略把设备「劝退」了，找运营商查 |

> **第 4 条是 NB-IoT 项目里最常见的问题**：开发板上能测出好数据，但产品上功耗高得离谱。九成是 PSM 没真正生效，或者模组的射频没有真正关闭。**在 AT 命令层面确认 `CPSMS`（PSM）和 `CEDRXS` 的返回值**，别只看业务指标。

---

## 参考资料

| 规范 / 文档 | 版本 | 链接 | 本文引用的内容 |
|------------|------|------|--------------|
| 3GPP TS 36.211 | f40 (Rel-16) | [https://www.3gpp.org/ftp/Specs/archive/36_series/36.211/](https://www.3gpp.org/ftp/Specs/archive/36_series/36.211/) | NB-IoT OFDM 波形、12 子载波、NB-IoT PRB、operationModeInfo 四种模式、normal CP、NPRACH 跳频 |
| 3GPP TS 36.213 | f40 (Rel-16) | [https://www.3gpp.org/ftp/Specs/archive/36_series/36.213/](https://www.3gpp.org/ftp/Specs/archive/36_series/36.213/) | BL/CE UE 术语、PRACH 重复、Msg3 PUSCH 重复（CEmodeA=8 / CEmodeB=512） |
| 3GPP TS 36.331 | f40 (Rel-16) | [https://www.3gpp.org/ftp/Specs/archive/36_series/36.331/](https://www.3gpp.org/ftp/Specs/archive/36_series/36.331/) | eDRX 获取周期、H-SFN mod 1024、SIB1-NB 修改边界、eDRX-Allowed-r13 |
| 3GPP TS 36.300 | f40 (Rel-16) | [https://www.3gpp.org/ftp/Specs/archive/36_series/36.300/](https://www.3gpp.org/ftp/Specs/archive/36_series/36.300/) | NB-IoT 整体架构与设计目标 |
| GSMA NB-IoT Technical Overview | — | [https://www.gsma.com/solutions-and-impact/technologies/networks/nb-iot/](https://www.gsma.com/solutions-and-impact/technologies/networks/nb-iot/) | 链路预算、峰值速率、eDRX / PSM 参数、设备类别 |

**关联阅读**：

- [LoRa 与 LoRaWAN 技术详解：从扩频调制到工程选型](/blog/lora-lorawan-explained/) —— 另一个 LPWAN 主力方案，本文 §六 的详细对比在那篇里展开
- [Modbus RTU 与 Modbus TCP 协议对比](/blog/modbus-rtu-vs-tcp/) —— 有线侧的工业协议，可作为「同一台设备同时接 NB-IoT 和 Modbus」的参考

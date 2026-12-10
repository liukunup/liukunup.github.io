---
title: Modbus RTU 与 Modbus TCP 协议对比：从帧格式到工程选型
createTime: 2026/12/10 17:30:00
permalink: /blog/modbus-rtu-vs-tcp/
tags:
  - Modbus
  - Modbus RTU
  - Modbus TCP
  - 工业通信
  - 嵌入式
categories:
  - 嵌入式
---

## 概述

Modbus 是 1979 年由 Modicon（现 Schneider Electric）提出的一套工业通信协议。四十年过去，它依然是工业自动化领域**装机量最大、协议实现最分散**的协议——从 PLC、变频器、仪表到智能电表、电能质量分析仪，RS-485 总线上跑着的设备数量远超其他任何现场总线。

它的设计哲学可以用一句话概括：**把复杂度留给设备，把简单留给工程师**。没有对象字典、没有设备描述文件、没有动态标签，只有一张固定的功能码表和四张地址表。这种「笨」恰恰是它在现场活下来的原因。

但要厘清一个常见的误解：

> **Modbus RTU 和 Modbus TCP 不是两个协议，而是同一个 Modbus 应用协议在两种不同物理链路上的两种封装。**

它们的**应用层 PDU（Protocol Data Unit）完全相同**——同样的功能码、同样的数据模型、同样的异常码。变的只是外面那层壳：

```
Modbus RTU:  [从站地址] [功能码] [数据] [CRC-16]              ← 串行链路
Modbus TCP:  [MBAP 头 7 字节] [功能码] [数据]                 ← TCP/IP 链路
```

理解了这一点，剩下的就只是一堆工程细节的对比：**怎么分帧、怎么校验、怎么寻址、一次往返要多久、断线了怎么办、什么场景该用哪个**。本文就把这些逐项摊开讲。

> **本文的字节级数据全部对照 Modbus 官方规范原文核验**，涉及的四份文件见文末「参考资料」。示例报文由脚本按规范算法生成并与规范附录中的已知向量交叉验证；正文中的 C 代码用 `gcc -std=c11 -Wall -Wextra -Wpedantic` 编译通过，并配有逐条断言的单元测试。

---

## 一、协议族速览

先把 Modbus 的「表亲」认清，后面才好对比。

| 变体 | 承载链路 | 端口 | 帧界定方式 | 校验方式 | 官方规范 |
|------|----------|------|------------|----------|----------|
| **Modbus RTU** | RS-485 / RS-232 串行 | — | **3.5 字符静默间隔** | CRC-16 | Serial Line V1.02 |
| Modbus ASCII | RS-485 / RS-232 串行 | — | `0x3A` 起始 + `CRLF` 结束 | LRC | Serial Line V1.02 |
| **Modbus TCP** | TCP/IP（以太网） | **502** | MBAP 头的 Length 字段 | TCP 校验和 + 以太网 CRC-32 | Messaging on TCP/IP V1.0b |
| Modbus Security | TLS over TCP | **802** | MBAP 头的 Length 字段 | TLS 记录层 | Security Protocol |
| Modbus/UDP | UDP | 502 | MBAP 头的 Length 字段 | UDP 校验和 + 以太网 CRC-32 | **无官方规范** |

两点提醒：

1. **Modbus/UDP 不是 Modbus 官方规范的一部分**。官方文档里只有 Serial Line、TCP/IP、Security 三份规范。UDP 封装是各厂商自定的变体，虽然载荷格式与 Modbus TCP 完全一致（UDP 头部 8 字节里同样带长度字段），但**没有规范背书**，跨厂商互通要靠自己核对实现。
2. **Modbus ASCII 几乎已经绝迹**。它可读性好（每个字节用两个 ASCII 字符表示），但每个字符要占 10 位（1 起始 + 7 数据 + 1 校验 + 1 停止），一个数据字节要编成 2 个字符共 20 位——**同样的波特率下有效带宽利用率只有 RTU 的一半左右**（11 位 vs 20 位）。规范自己也说它「less efficient than RTU since each byte needs two characters」。唯一还活着的地方是某些老旧仪表和调试终端。

本文的主角是 RTU 和 TCP 这两个。

---

## 二、体系结构：PDU 是核心，ADU 是外壳

Modbus 的分层模型是理解一切差异的钥匙。规范里定义了三种 PDU：

```
mb_req_pdu     = { function_code, request_data }
mb_rsp_pdu     = { function_code, response_data }
mb_excep_rsp_pdu = { function_code | 0x80, exception_code }
```

- **请求 PDU**：功能码 + 请求数据
- **响应 PDU**：功能码 + 响应数据
- **异常响应 PDU**：功能码最高位置 1（即 `功能码 | 0x80`）+ 异常码

而**实际在线路上跑的**叫 ADU（Application Data Unit）：

```
ADU = PDU + 传输相关字段
```

传输相关字段是什么，取决于底层承载：

```mermaid
graph LR
    subgraph RTU["Modbus RTU（串行）"]
        RA["ADU<br/>最大 256 字节"]
        RP["PDU<br/>最大 253 字节"]
        RA --- RP
    end
    subgraph TCP["Modbus TCP（以太网）"]
        TA["ADU<br/>最大 260 字节"]
        MH["MBAP 头<br/>7 字节"]
        TP["PDU<br/>最大 253 字节"]
        TA --- MH --- TP
    end
```

**这里有个关键结论：PDU 上限 253 字节，RTU 和 TCP 是完全一样的。**

这个数字的来历很有意思——它不是拍脑袋定的，而是历史包袱：

```
Modbus PDU = 256（RS-485 ADU 上限） - 1（从站地址） - 2（CRC） = 253

所以：
  RS232 / RS485 ADU = 253 + 1（地址） + 2（CRC）= 256 字节
  TCP MODBUS ADU   = 253 + 7（MBAP）          = 260 字节
```

即：**TCP 的报文能装得比 RTU 多 4 个字节，因为它的「校验和地址」开销加得更少**（MBAP 7 字节 vs 地址+CRC 3 字节）。但协议规定 PDU 本身不能超过 253 字节，所以 TCP 的 ADU 上限也只有 260 字节。

实际工程中这个上限几乎碰不到——读 125 个保持寄存器（`0x03` 的数量上限）时，**响应 PDU 就已经是 252 字节**了（1 字节功能码 + 1 字节字节计数 + 125 × 2 字节数据）。

---

## 三、帧格式对比

### 3.1 RTU 帧结构

规范原文（Serial Line V1.02 §2.5.1）的 RTU 帧定义：

```
+---------------+-------------+----------------+------------------+
| Slave Address | Function    | Data          | CRC              |
| 1 byte        | Code 1 byte | 0..252 bytes  | 2 bytes          |
+---------------+-------------+----------------+------------------+
| 从站地址      | 功能码      | 数据          | CRC (Hi/Lo)      |
+---------------+-------------+----------------+------------------+
```

要点：

- **从站地址**：1 字节，`1–247` 为具体从站，`0` 表示广播
- **功能码**：1 字节
- **数据**：`0–252` 字节
- **CRC**：2 字节，**低字节先传**（这一点经常搞反）
- **整帧最大 256 字节**

RTU 模式下每个字符占 **11 位**：

```
1 起始位 + 8 数据位 + 1 校验位 + 1 停止位 = 11 位
```

默认**偶校验**。若配置为无校验，则需要 **2 个停止位**来凑够 11 位。

### 3.2 TCP 帧结构（MBAP + PDU）

TCP 侧多了一个 7 字节的 **MBAP 头**（MODBUS Application Protocol header）：

```
+---------------+----------------+-----------------+--------+---------+
| Transaction   | Protocol       | Length          | Unit   | PDU     |
| Identifier    | Identifier     |                 | ID     |         |
| 2 bytes       | 2 bytes        | 2 bytes         | 1 byte | 1..253  |
+---------------+----------------+-----------------+--------+---------+
```

| 字段 | 长度 | 客户端填 | 服务端回 |
|------|------|----------|----------|
| Transaction Identifier | 2 字节 | 客户端初始化事务 ID | **原样复制请求的 ID** |
| Protocol Identifier | 2 字节 | 恒为 `0x0000` | **原样复制** |
| Length | 2 字节 | 后续字节数（**含 Unit ID**） | 同理 |
| Unit Identifier | 1 字节 | 路由用，直连时一般填 `0xFF` | **原样复制** |

**三个必须记住的细节：**

1. **MBAP 的四个字段全部是大端（Big-endian）**。这和 PDU 里的多字节数据（起始地址、寄存器值等）**也是大端**一致，但和 RTU 的 CRC **低字节先传**正好相反。
2. **Length 字段是「后续字节数」，不是「PDU 长度」**。它 = `1（Unit ID） + PDU 长度`。例如读 1 个寄存器的请求，PDU 是 5 字节，Length 字段就是 `0x0006`。
3. **Protocol Identifier 恒为 0**。它存在的唯一目的是「为将来的协议复用预留空间」，遇到非 0 的值直接丢弃整帧。

### 3.3 同一个操作，两种封装

用一个具体例子把两边对齐：**从站 1，读取保持寄存器，起始地址 0x0004，数量 1**。

**RTU 请求帧（8 字节）：**

```
01 03 00 04 00 01 C5 CB
│  │  │     │     │  └── CRC Lo
│  │  │     │     └───── CRC Hi
│  │  │     └─────────── 数量 = 1
│  │  └───────────────── 起始地址 = 0x0004
│  └──────────────────── 功能码 = 0x03（读保持寄存器）
└─────────────────────── 从站地址 = 1
```

**TCP 请求帧（11 字节）：**

```
00 01 00 00 00 06 FF 03 00 04 00 01
│     │     │     │     │  │     │  └── 数量 = 1
│     │     │     │     │  │     └───── 起始地址 = 0x0004
│     │     │     │     │  └─────────── 功能码 = 0x03
│     │     │     │     └────────────── Unit ID = 0xFF
│     │     │     └──────────────────── Length = 6（1 + 5）
│     │     └────────────────────────── Protocol ID = 0x0000
│     └──────────────────────────────── Transaction ID = 0x0001
└──────────────────────────────────────
```

**逐字段对照表：**

| 语义 | RTU 位置 | RTU 长度 | TCP 位置 | TCP 长度 |
|------|----------|----------|----------|----------|
| 事务标识 | —（串行天然一问一答） | 0 | Transaction Identifier | 2 |
| 协议标识 | — | 0 | Protocol Identifier | 2 |
| 长度指示 | —（靠静默间隔） | 0 | Length | 2 |
| 站号 | 从站地址（帧首） | 1 | Unit Identifier | 1 |
| 功能码 | 第 2 字节 | 1 | PDU 第 1 字节 | 1 |
| 数据 | 第 3 字节起 | 0–252 | PDU 第 2 字节起 | 0–252 |
| 校验 | CRC-16（帧尾） | 2 | 由 TCP/IP 栈承担 | 0 |
| **合计开销** | — | **4** | — | **7** |

**响应帧：**

```
RTU 响应 (7 字节): 01 03 02 01 23 F8 0D
TCP 响应 (10 字节): 00 01 00 00 00 05 FF 03 02 01 23
                              ^^^^ Length = 5（1 + 4）
```

可以看出：**TCP 侧每个报文固定多出 3 个字节**（7 − 4），换来的是「不用再靠时间静默来分帧」。

### 3.4 异常响应：两边完全一样

异常响应的 PDU 在两种协议下是**逐字节相同**的，因为异常码在 PDU 里，而 RTU 和 TCP 共用同一个 PDU。

```
RTU 异常帧 (6 字节): 01 83 02 C0 F1
                      │  │  │  └── CRC
                      │  │  └───── 异常码 0x02（ILLEGAL DATA ADDRESS）
                      │  └──────── 功能码 0x03 | 0x80 = 0x83
                      └─────────── 从站地址 = 1

TCP 异常帧 (9 字节): 00 01 00 00 00 03 FF 83 02
                              ^^^^ Length = 3
```

---

## 四、校验机制对比

| 维度 | Modbus RTU | Modbus TCP |
|------|-----------|-----------|
| 应用层校验 | **CRC-16**（Modbus 专有） | **无** |
| 链路层校验 | 无（RS-485 是差分物理层，不校验） | 以太网 CRC-32 |
| 传输层校验 | 无（UART 只有可选的奇偶校验） | TCP 16 位反码校验和 |
| 校验出错的后果 | **静默丢弃，从站不回复** | TCP 层重传，上层无感 |
| 端到端完整性 | 弱（只有 CRC-16） | 强（CRC-32 + 校验和 + ACK） |

### 4.1 Modbus CRC-16 的确切算法

规范附录 B 给出的算法（`modbusoverserial.pdf` Appendix B）：

- **生成多项式**：`1 + x² + x¹⁵ + x¹⁶`，实现时用反向多项式 `0xA001`
- **初值**：`0xFFFF`
- **输出**：低字节先传（little-endian on the wire）

用伪代码描述最清楚：

```text
crc = 0xFFFF
for each byte b in (从站地址, 功能码, 数据...):
    crc ^= b
    repeat 8 times:
        if crc & 1: crc = (crc >> 1) ^ 0xA001
        else:       crc = (crc >> 1)
```

一个容易被忽略的点：**CRC 覆盖范围是「从站地址 + 功能码 + 数据」，不包括 CRC 本身**。而且 CRC 字段在帧里的字节顺序是**低字节在前**：

```
CRC 值 = 0xC5CB  →  线上字节为  C5 CB
```

> 校验和里的「低字节先传」是 RTU 独有的。TCP 侧的 MBAP 头、起始地址、数量、寄存器值**全部是大端**。同一个协议里存在两套字节序，是移植代码时最常见的 bug 来源。

### 4.2 为什么 TCP 不需要自己的校验

TCP/IP 协议规范在解释 MBAP 头为什么只有 7 个字节、为什么不带 CRC 时，给了明确理由：

> 「显式和隐式的长度规则，加上以太网层的 CRC-32 校验，使得请求或响应消息发生**未被检出的损坏**的概率趋近于零。」

换句话说：**链路上已经有两层校验了，再加一层 Modbus CRC 是冗余的**。而且 CRC 的价值主要在于「共享总线上的噪声隔离」，而以太网本身是点对点、全双工、点到点可靠链路的，噪声问题由物理层和交换机解决。

**但这带来一个实际影响**：Modbus TCP **本身没有端到端的报文完整性校验**。如果你的 Modbus TCP 走的是公网而不是隔离的工业网段，那么 Modbus 层对报文篡改/损坏是无能为力的——这正是 Modbus Security Protocol（TLS，端口 802）存在的理由。

---

## 五、寻址与数据模型

### 5.1 站号 vs Unit ID：语义完全不同

| | Modbus RTU | Modbus TCP |
|---|-----------|-----------|
| 设备定位方式 | 帧里的**从站地址**字段 | **IP 地址** |
| 地址范围 | 1–247，`0` = 广播 | 0–255，**语义上是路由号** |
| 直连设备时 | 必须正确填 | **无意义**，规范推荐填 `0xFF` |
| 网关后 | 从站地址 | Unit ID 用来选中网关背后的哪台串行从站 |

TCP 规范对 Unit Identifier 的规定值得原文引用：

> 「在 TCP/IP 上，MODBUS 服务器使用其 IP 地址寻址，因此 MODBUS Unit Identifier **是无用的**。必须使用值 `0xFF`。」
>
> 「直连 TCP/IP 网络的 MODBUS 服务器，建议不要在 Unit Identifier 字段中使用有意义的从站地址……推荐使用 `0xFF` 作为**无意义值**。」

**为什么推荐 0xFF 而不是 0？** 规范解释了：假如一个 IP 地址原来分配给直连设备，后来改分配给网关，此时客户端如果还在发 `Unit ID = 0x01`，网关会试图去路由一个不存在的从站从而报错；发 `0xFF` 则会被网关直接丢弃，不会产生误导性的错误。注释里也提到「值 `0` 也被接受用于直连通信」。

**但如果是通过网关访问串行从站，Unit ID 就是真正的从站地址，必须填对**——而且服务端**必须原样回显**这个值。

### 5.2 四张数据表

Modbus 的数据模型只有四张表，全部是「连续编号」的：

| 数据表 | 标准记号 | 类型 | 访问权限 | 典型用途 |
|--------|----------|------|----------|----------|
| 离散输入（Discrete Inputs） | `1xxxx` | 单 bit | 只读 | 数字量输入 DI |
| 线圈（Coils） | `0xxxx` | 单 bit | 读写 | 数字量输出 DO、继电器 |
| 输入寄存器（Input Registers） | `3xxxx` | 16 位字 | 只读 | 模拟量输入 AI |
| 保持寄存器（Holding Registers） | `4xxxx` | 16 位字 | 读写 | 设定值、参数、状态 |

每张表可选 **65536 个**数据项。

### 5.3 地址偏移：RTU 和 TCP 共同的经典坑

这是新人上手 Modbus 最容易栽跟头的地方，而且**两种协议一模一样**——因为地址在 PDU 里。

- **文档里的标准记号**（如 `40001`）是 **1 起始**的
- **PDU 里的起始地址**是 **0 起始**的

对应关系：

| 文档记号 | PDU 地址（起始地址字段） |
|----------|--------------------------|
| `40001` | `0x0000` |
| `40002` | `0x0001` |
| `40010` | `0x0009` |
| `49999` | `0x270E` |
| `30001` | `0x0000` |

偏移量就是 **文档记号 − 表首编号**（`4xxxx` 表减去 `40001`，`3xxxx` 表减去 `30001`）。

> PDU 里的起始地址是 **2 字节无符号整数**，取值 `0x0000`–`0xFFFF`。理论上每张表能寻址 65536 个数据项，但 5 位数的标准记号只写到 `49999` / `39999`，也就是「常用区间」；超出这个区间的地址（`0x270E` 往后）有些厂商的设备手册根本不列，容易踩空。

所以「读第一个保持寄存器」的正确请求是：

```
RTU: 01 03 00 00 00 01 ...
TCP: ... FF 03 00 00 00 01 ...
```

而**不是** `00 01`。

规范在异常码 `0x02`（ILLEGAL DATA ADDRESS）的说明里把这个逻辑讲得很清楚：

> 「对于一个有 100 个寄存器的控制器，PDU 把第一个寄存器寻址为 0，最后一个为 99。若提交的请求起始寄存器地址为 96、数量为 4，则该请求在地址维度上成功操作 96、97、98、99。若起始地址为 96、数量为 5，则请求**失败**并返回异常码 `0x02`，因为它试图操作不存在的寄存器 100。」

**这个坑的隐蔽之处在于**：不同厂商的设备手册对地址的标注方式不一致——有的写 `40001`（1-based），有的写 `0`（0-based），有的写 `4x` 区段但用 0 起始。看到手册里出现「起始地址 0」和「40001」并存时，先确认它指的是哪个坐标系。

---

## 六、功能码与异常码

### 6.1 常用功能码

RTU 和 TCP 的功能码表**完全一致**：

| 功能码 | 名称 | 数据访问 | RTU | TCP |
|--------|------|----------|-----|-----|
| `0x01` | Read Coils | 位，读 | ✔ | ✔ |
| `0x02` | Read Discrete Inputs | 位，读 | ✔ | ✔ |
| `0x03` | Read Holding Registers | 寄存器，读 | ✔ | ✔ |
| `0x04` | Read Input Registers | 寄存器，读 | ✔ | ✔ |
| `0x05` | Write Single Coil | 位，写 | ✔ | ✔ |
| `0x06` | Write Single Register | 寄存器，写 | ✔ | ✔ |
| `0x0F` | Write Multiple Coils | 位，写 | ✔ | ✔ |
| `0x10` | Write Multiple Registers | 寄存器，写 | ✔ | ✔ |
| `0x08` | Diagnostics | 诊断 | ✔ | ✔ |
| `0x0B` | Get Comm Event Counter | 诊断 | **仅串行** | ✘ |
| `0x11` | Report Server ID | 诊断 | ✔ | ✔ |
| `0x2B` | Read Device Identification（MEI `0x0E`） | 设备标识 | ✔ | ✔ |

最后一行值得单独提一句：**`0x2B / MEI 0x0E`（Read Device Identification）是 2012 年 V1.1b3 才加入的功能码**，用来读取设备的身份信息。它是识别「线上到底接了哪些设备」的标准手段，虽然现场普及率远不如 `0x03` 那样高。

请求格式是「功能码 `0x2B` + MEI Type `0x0E` + ReadDevId code + Object Id」，其中 ReadDevId code 取 `0x01`（Basic）/ `0x02`（Regular）/ `0x03`（Extended）/ `0x04`（读单个对象）。响应返回的对象按 Object Id 索引：

| Object Id | 对象名 | 必选性 | 所属层级 |
|-----------|--------|--------|----------|
| `0x00` | VendorName | 必选 | Basic |
| `0x01` | ProductCode | 必选 | Basic |
| `0x02` | MajorMinorRevision | 必选 | Basic |
| `0x03` | VendorUrl | 可选 | Regular |
| `0x04` | ProductName | 可选 | Regular |
| `0x05` | ModelName | 可选 | Regular |
| `0x06` | UserApplicationName | 可选 | Regular |

> **注意「序列号」并不在这个列表里**——Modbus 规范没有为设备序列号定义标准对象。如果你的设备有序列号，要么放在某个非标准 Object Id 里，要么干脆用 `0x11`（Report Server ID）。这也是很多上位机软件「读到设备型号但读不到序列号」的原因。

### 6.2 异常码

异常响应的格式是「功能码 | 0x80」+ 一个异常码字节。RTU 和 TCP 的异常码表也完全一致：

| 异常码 | 名称 | 含义 |
|--------|------|------|
| `0x01` | ILLEGAL FUNCTION | 功能码不被支持 |
| `0x02` | ILLEGAL DATA ADDRESS | 地址 + 数量越界（见 §5.3） |
| `0x03` | ILLEGAL DATA VALUE | 数据字段的值不合法（如隐含长度错误） |
| `0x04` | SERVER DEVICE FAILURE | 服务器执行请求时发生不可恢复错误 |
| `0x05` | ACKNOWLEDGE | 已受理，正在处理（编程类命令，防止客户端超时） |
| `0x06` | SERVER DEVICE BUSY | 正在处理长耗时命令，请稍后重发 |
| `0x08` | MEMORY PARITY ERROR | 扩展文件区一致性校验失败（仅用于功能码 `0x14`/`0x15`） |
| `0x0A` | GATEWAY PATH UNAVAILABLE | 网关无法建立到目标端口的内部通路（配置错误或过载） |
| `0x0B` | GATEWAY TARGET DEVICE FAILED TO RESPOND | 网关已把请求转发出去，但目标设备没应答 |

注意 `0x03` 的边界：规范明确说它**不表示**「写入的寄存器值超出了应用可接受范围」——**Modbus 协议不知道任何特定寄存器的业务含义**，只负责结构正确性。

### 6.3 RTU 侧异常的特殊之处

**RTU 下的 CRC 错误不会产生异常码。** 因为此时接收方连帧是不是合法都还不知道。

规范给出的处理原则是：**CRC 校验失败的帧必须被静默丢弃，从站不做任何回应**。

这直接导致一个工程现象：

> **在 RTU 总线上，主站无法区分「从站没收到请求」和「从站收到了但 CRC 坏了」。** 两者在主站看来都是「超时无应答」。

这条认知差异很重要：RTU 的「读不到数据」永远是超时，TCP 的「读不到数据」可能是超时、也可能是明确的异常响应。

---

## 七、一次交互的时序对比

### 7.1 RTU：一问一答，独占总线

```mermaid
sequenceDiagram
    participant M as 主站
    participant S as 从站 (地址 1)
    participant T as 其他从站

    Note over M,S: 总线空闲，静默 ≥ t3.5
    M->>S: 请求帧 (8 字节)
    Note over M: 发送完毕，切换为接收<br/>等待应答（timeout）
    S->>M: 响应帧 (7 字节)
    Note over M,S: 帧后静默 ≥ t3.5
    Note over T: 其他从站全程保持沉默
```

要点：

- **同一时刻总线上只能有一个节点在说话**（半双工）
- **帧内字符之间静默超过 1.5 字符时间（t1.5）**，接收方即判定帧不完整并丢弃
- **从站的应答时限由主站的 Response time-out 决定**——这是主站侧的实现参数，不是协议强制值。规范给的参考是「9600 bps 下 1 秒到数秒」
- **广播（地址 0）之后必须等 Turnaround delay** 才能发下一帧，规范建议 100–200 ms。这个 delay 比 Response time-out 短，作用是「让任何从站处理完当前请求并能接收下一条」
- **RS-485 收发器换向 + 驱动器使能**是另一个量级的开销（亚微秒到 1 ms 量级），别和上面的 Turnaround delay 混为一谈

### 7.2 TCP：长连接，多路并发

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器 :502

    C->>S: TCP 三次握手
    Note over C,S: 连接建立，MBAP 头开始工作
    C->>S: 请求 A (TxID=0x0001)
    C->>S: 请求 B (TxID=0x0002)
    Note over C,S: 同一连接上可流水多个事务
    S-->>C: 响应 A (TxID=0x0001)
    S-->>C: 响应 B (TxID=0x0002)
    Note over C,S: 连接保持，跨请求复用
```

要点：

- **TCP 规范实现规则 2**：建议**保持连接**，不要每个事务都重开重关
- **实现规则 3**：建议对同一台服务器**至少开一条以上连接**，每个应用一条是合理做法
- **实现规则 4**：同一条连接上**可以并发多个事务**，靠 Transaction ID 区分
- **实现规则 6**：一条 TCP 报文只承载**一个** Modbus ADU，不要把多个请求拼进一个 TCP 包

### 7.3 RTU 的关键时间参数

规范（Serial Line V1.02 §2.5.1.1）对时序的定义：

| 参数 | 含义 | 波特率 ≤ 19200 | 波特率 > 19200 |
|------|------|----------------|-----------------|
| **t1.5** | 帧内字符间静默上限，超过则判帧不完整 | 1.5 字符时间 | **固定 750 µs** |
| **t3.5** | 帧间静默间隔，用于分帧 | 3.5 字符时间 | **固定 1.750 ms** |

「字符时间」= 1 起始位 + 8 数据位 + 1 校验位 + 1 停止位 = **11 位**，所以：

| 波特率 | 字符时间 | t1.5 | t3.5 |
|--------|----------|------|------|
| 9600 | 1.146 ms | 1.719 ms | 4.010 ms |
| 19200 | 0.573 ms | 0.859 ms | 2.005 ms |
| 38400 | 0.286 ms | 0.750 ms（固定） | 1.750 ms（固定） |
| 57600 | 0.191 ms | 0.750 ms（固定） | 1.750 ms（固定） |
| 115200 | 0.096 ms | 0.750 ms（固定） | 1.750 ms（固定） |

> **这里有一个极其常见的实现错误**：很多代码把 t3.5 写成一个固定值（比如 4 ms）就用于所有波特率。这在 9600 bps 下勉强能用（4.010 ms ≈ 4 ms），但到了 115200 bps 就变成了 **4.7 倍于规范值**——总线上会出现大量「帧还没结束就被判定为空闲」的误判，表现为**随机丢帧、时好时坏**。
>
> 反过来，如果在高波特率下仍按字符时间计算（115200 → 3.5 × 0.096 = 0.334 ms），又**小于**规范要求的 1.750 ms，会导致相邻两帧被粘在一起解析。
>
> 规范给出「> 19200 bps 用固定值」的原因正是：字符时间在高波特率下已经小到接近 UART 硬件定时器的分辨率，而且固定值反而更宽松、更容错。

---

## 八、性能对比

### 8.1 RTU：带宽就是天花板

先算线速。9600 bps、11 位/字符 → **872.7 字节/秒**。

一次「读 1 个保持寄存器」的完整往返成本：

```
8 字节请求  +  7 字节响应  +  2 × t3.5 静默  +  约 1 ms 收发器换向
   9.17 ms   +   8.02 ms    +   8.02 ms     +    1 ms
= 约 26.2 ms  →  理论上限 38 次/秒
```

> 这个估算**没有计入从站的业务处理时间**。真实往返 = 26.2 ms + 从站处理耗时 + 主站任务调度延迟。所以「38 次/秒」是一个乐观到位的物理上限。

不同波特率下的估算：

| 波特率 | t3.5 | 单次往返 | 理论 QPS | 有效载荷吞吐 |
|--------|------|----------|----------|--------------|
| 9600 | 4.010 ms | 26.21 ms | **38** | ~153 B/s |
| 19200 | 2.005 ms | 13.60 ms | **74** | ~294 B/s |
| 38400 | 1.750 ms | 8.80 ms | **114** | ~455 B/s |
| 57600 | 1.750 ms | 7.36 ms | **136** | ~544 B/s |
| 115200 | 1.750 ms | 5.93 ms | **169** | ~675 B/s |

> 「有效载荷吞吐」= 4 字节寄存器数据 ÷ 单次往返时间。这是**理论上限**，实际还要扣掉从站处理时间、主站任务调度开销和重传，是打对折甚至更低的。

**RTU 性能的三个硬约束**：

1. **单总线串行**——所有从站共享一条线，一次只能对话一个
2. **波特率与线长互相牵制**——规范只**要求**设备支持 9600 和 19200 bps，且 **19200 是强制默认波特率**；38400 / 57600 / 115200 属于可选实现。线长上限同样由波特率决定：**9600 bps + AWG26 线规时最长 1000 m**（4 线制当 2 线用要再除以 2），支线不超过 20 m
3. **帧间静默是纯浪费**——每次往返都要付 2 × t3.5 的死时间

> 规范对波特率精度的要求也很具体：「每个已实现的波特率，发送侧的偏差必须优于 1%，接收侧必须能容忍 2% 的偏差」。**主站和从站的时钟精度不够，就会表现为「偶发 CRC 错」**——这是现场查 CRC 错误时容易被忽略的一环。

### 8.2 TCP：瓶颈是 RTT，不是带宽

100 Mbps 以太网跑 Modbus TCP，带宽根本用不完（一个请求才 11 字节）。**真正的限制是往返时延**：

| 局域网 RTT | 单连接理论 QPS |
|------------|----------------|
| 0.2 ms（千兆直连） | ~2000 |
| 0.5 ms | ~1250 |
| 1.0 ms（跨交换机） | ~770 |

再叠加 TCP 规范建议的**多连接并发**（实现规则 3、4），实际吞吐还能再上一个数量级。

### 8.3 并发模型对比

| | Modbus RTU | Modbus TCP |
|---|-----------|-----------|
| 同时可处理的从站 | **1 个**（总线独占） | 不限（每台独立 IP） |
| 同时可进行的事务 | 1 个 | 单连接上多个（TxID 区分）；多连接更多 |
| 典型并发连接数 | — | 规范建议每应用一条，常见 4–16 |
| 单客户端可并发的事务数 | — | `NumberMaxOfClientTransaction`，取值 **1–16**（取决于设备资源与 TCP 窗口） |
| 扩展性 | 加从站 → 总线负载线性增加，速率下降 | 加设备 → 只多一条连接，主站负载几乎不变 |

最后一行是本质区别：**RTU 的扩展性是「总线共享带宽」，TCP 的扩展性是「交换机交换带宽」**。

---

## 九、可靠性与异常处理

### 9.1 RTU 侧的固有风险

| 风险 | 表现 | 应对 |
|------|------|------|
| **CRC 错误** | 从站静默丢弃，主站超时 | 降低波特率、改用屏蔽双绞线、加终端电阻 |
| **地址冲突** | 两个从站同时应答 → 主站收到乱码 → CRC 错 → 超时 | 规划地址表，上电逐台确认 |
| **噪声干扰** | 间歇性丢帧，现场最难查的一类问题 | 隔离动力线与信号线，避免星型拓扑 |
| **无重传机制** | 一次失败就是失败 | 主站侧做超时重试（注意写操作要幂等） |
| **无法区分错误原因** | 沉默超时 | 上位机记录请求/响应配对日志 |

> **RTU 的「沉默失败」是它最大的软肋**。因为 CRC 校验失败的帧不会产生任何回应，一块坏掉的设备和一个 CRC 持续出错的设备，在主站日志里长得一模一样。

### 9.2 TCP 侧的固有风险

| 风险 | 表现 | 应对 |
|------|------|------|
| **连接断开** | `ECONNRESET` / 读超时 | 断线重连 + **重放未决请求** |
| **粘包 / 拆包** | 一次 `recv` 收到半帧或多帧 | **按 MBAP 的 Length 字段组帧** |
| **Nagle + Delayed ACK** | 命令下发后**卡住 40 ms** | `TCP_NODELAY`（`setsockopt(IPPROTO_TCP, TCP_NODELAY, 1)`） |
| **半开连接** | 拔网线后 TCP 不知情，表现为「写成功但永远读不到」 | 应用层心跳 + `SO_KEEPALIVE` |
| **重连后状态丢失** | 重连后继续用旧的 Transaction ID | 重连时重置事务表，TxID 从 0 重新计数 |
| **写操作重放** | 断线重试导致重复写入 | 写操作必须幂等，或先读后写做对比 |

**Nagle 那个 40 ms 值得单独强调**：它是 TCP 侧最经典的「玄学延迟」。现象是「单独发一帧很快，批量发就慢 40 ms」，根因是 Nagle 算法会等上一个未确认 ACK，而对端的 Delayed ACK 又要等 40 ms 才发。对 Modbus 这种「小报文 + 请求-响应」模式，**几乎总是应该关掉 Nagle**。

### 9.3 错误语义对照

| 场景 | RTU 的表现 | TCP 的表现 |
|------|-----------|-----------|
| 功能码不被支持 | 异常码 `0x01` | 异常码 `0x01` |
| 地址 + 数量越界 | 异常码 `0x02` | 异常码 `0x02` |
| 从站内部故障 | 异常码 `0x04` | 异常码 `0x04` |
| **报文 CRC 校验失败** | **静默丢弃，从站不回应** | 不适用（Modbus 层没有 CRC） |
| 链路层误码 | 表现为 CRC 失败 → 静默丢弃 | TCP 重传，应用层无感 |
| 从站掉电 / 拔网线 | 沉默超时 | 明确的 socket 错误（`ECONNRESET` 等） |
| 从站活着但不响应 | 沉默超时 | 读超时（socket 仍是连着的） |

**这张表是 RTU 最大的运维痛点，但要看清楚差别到底在哪：**

**异常码机制在两种协议下是完全一样的**——功能码不支持、地址越界、从站内部故障，RTU 一样会返回 `0x01`/`0x02`/`0x04`。真正的差别只有两处：

1. **RTU 的 CRC 校验失败只能静默丢弃**（§6.3）。主站看到超时，无从区分「线路噪声打坏了一帧」和「从站根本没收到」，也无法知道是**哪一帧**坏了——因为坏帧里连从站地址都不可信。
2. **从站掉线在两种协议下的可诊断性不同**。RTU 上是「超时」，TCP 上是明确的 socket 错误码。

所以「TCP 能告诉你是为什么失败」这个说法需要收窄：**TCP 能告诉你链路层发生了什么，但 Modbus 层的异常语义两种协议一样单薄。** 真正能补上这一层的，只有日志。

---

## 十、RTU over TCP：最容易踩的坑

现场经常听到「我们的 Modbus over TCP 网关」，但它可能指**两种完全不同的东西**：

| | **标准 Modbus TCP** | **RTU over TCP**（Serial Line over TCP） |
|---|---|---|
| TCP 载荷内容 | MBAP 头（7 字节）+ PDU | **完整 RTU 帧**（地址 + 功能码 + 数据 + CRC） |
| 分帧依据 | MBAP 的 Length 字段 | 协议本身没有长度字段 → 依赖 TCP 报文边界 |
| 常见端口 | 502 | 502 或厂商自定义 |
| 谁在用 | PLC、SCADA、主流网关 | 老设备改造、老上位机软件 |
| 官方规范 | 有（Messaging on TCP/IP V1.0b） | **无** |

**为什么 RTU over TCP 是个坑？**

RTU 帧里**没有长度字段**。放进 TCP 之后，如果接收方按「一次 `recv` = 一帧」来解析，一旦遇到粘包或拆包就会彻底错乱——而这种错乱**不会报错**，只会静默地读出错误的数据。

**怎么区分？**

看 TCP 载荷**开头的几个字节**：

- 若是**标准 Modbus TCP**：第 3、4 字节必然是 `00 00`（Protocol Identifier），且第 1、2 字节是 Transaction ID（每次递增）
- 若是 **RTU over TCP**：第 1 字节是从站地址（`01`–`247`），第 2 字节是功能码，**不会出现固定的 `00 00`**

用抓包工具（`tcpdump` / Wireshark）看一眼就清楚了。

**第三种情况**：网关做**协议转换**（TCP 侧收 MBAP，串口侧发 RTU）。这时 TCP 侧是完全标准的 Modbus TCP，网关负责拆 MBAP、填串口从站地址、算 CRC。这种网关反而是三种里最规范的。

---

## 十一、网关与互转

```mermaid
graph LR
    subgraph LAN["以太网"]
        SCADA["SCADA / 上位机<br/>Modbus TCP 客户端"]
        GW["协议转换网关<br/>MBAP ⇄ RTU"]
    end
    subgraph BUS["RS-485 总线"]
        D1["变频器<br/>地址 1"]
        D2["温控仪表<br/>地址 2"]
        D3["电表<br/>地址 3"]
    end
    SCADA -->|"TCP :502<br/>MBAP + PDU"| GW
    GW -->|"RTU 帧 + CRC<br/>9600 8E1"| BUS
    BUS --- D1
    BUS --- D2
    BUS --- D3
```

网关需要做的事：

1. 拆掉 MBAP 头，取出 PDU
2. 在 PDU 前面拼上串口侧的从站地址
3. 计算 CRC-16 并附加在帧尾
4. **按串口参数发送，并严格遵守 t3.5 帧间静默**
5. 收到 RTU 响应后，剥掉地址和 CRC，反向封装 MBAP + PDU 回给 TCP 客户端

**网关最常见的两个「玄学故障」**：

- **串口参数不匹配**：波特率、校验位、停止位（9600/8E1 vs 9600/8N1）不一致 → CRC 全部错 → 表现为「网关能连上但读不到任何数据」。这是最高频的故障。
- **t3.5 处理不当**：t3.5 有两个作用方，处理错了有两种完全不同的症状——
  - **接收侧的判定阈值大于规范值** → 一帧还没收完就被判为「帧已结束」→ **丢帧**，表现为随机的时好时坏
  - **发送侧的帧间隔小于接收侧的判定阈值** → 相邻两帧被粘在一起 → **粘帧**，表现为解析出乱七八糟的数据

  典型场景是网关和从站对 t3.5 的理解不一致：网关按「固定 4 ms」发，从站按「字符时间」收。在 115200 bps 下这 4 ms 远大于从站的 0.334 ms 阈值（不会粘帧，但白白浪费带宽）；一旦两边都按字符时间算而波特率又配错，问题就来了。

**网关的 Unit ID 路由表**：当网关后面挂着多台串行设备时，网关需要用 Unit ID 来决定往哪个串口、哪个地址转发。配置错了就会出现「Unit ID 写 1，读到的是地址 2 的数据」这种诡异现象。

---

## 十二、代码示例

> 下面的 C 代码片段已用 `gcc -std=c11 -Wall -Wextra -Wpedantic` 编译通过，并配有断言单元测试：CRC-16 对照规范附录 B 的已知向量（`02 07` → 寄存器值 `0x1241`）和广为流传的 `01 03 00 00 00 0A` → 寄存器值 `0xCDC5`（线上字节是 `C5 CD`，**低字节在前**）；MBAP 组帧与 TCP 规范原文的示例请求逐字节比对一致；异常路径（坏 CRC、超长帧、错协议标识、零长度）均正确拒绝。
>
> 三段代码属于同一个编译单元，后一段依赖前一段的 `#include`。

### 12.1 CRC-16 计算

```c
#include <stdint.h>
#include <stddef.h>

/* Modbus CRC-16: poly 0xA001 (gen 1 + x^2 + x^15 + x^16), init 0xFFFF */
uint16_t modbus_crc16(const uint8_t *data, size_t len)
{
    uint16_t crc = 0xFFFFu;

    for (size_t i = 0; i < len; i++) {
        crc ^= data[i];
        for (int bit = 0; bit < 8; bit++) {
            if (crc & 0x0001u) {
                crc = (uint16_t)((crc >> 1) ^ 0xA001u);
            } else {
                crc = (uint16_t)(crc >> 1);
            }
        }
    }
    return crc;
}
```

### 12.2 RTU 帧解析

```c
typedef enum {
    MODBUS_RTU_OK = 0,
    MODBUS_RTU_ERR_CRC,
    MODBUS_RTU_ERR_LENGTH
} modbus_rtu_status_t;

modbus_rtu_status_t modbus_rtu_parse(const uint8_t *frame, size_t len,
                                      uint8_t *out_addr, uint8_t *out_fc,
                                      const uint8_t **out_data, size_t *out_data_len)
{
    if (frame == NULL || len < 4u || len > 256u) {
        return MODBUS_RTU_ERR_LENGTH;
    }

    /* CRC 低字节在前 */
    uint16_t received = (uint16_t)((uint16_t)frame[len - 2u] |
                                   ((uint16_t)frame[len - 1u] << 8));
    if (received != modbus_crc16(frame, len - 2u)) {
        return MODBUS_RTU_ERR_CRC;
    }

    *out_addr = frame[0];
    *out_fc = frame[1];
    *out_data = frame + 2;
    *out_data_len = len - 4u;
    return MODBUS_RTU_OK;
}
```

### 12.3 MBAP 组帧与 TCP 流组帧

组帧（需要 `<string.h>` 里的 `memcpy`）：

```c
#include <string.h>

#define MODBUS_TCP_HEADER_LEN 7u
#define MODBUS_PDU_MAX        253u

size_t modbus_tcp_build(uint8_t *buf, size_t cap, uint16_t transaction_id,
                        uint8_t unit_id, const uint8_t *pdu, size_t pdu_len)
{
    if (pdu == NULL || pdu_len > MODBUS_PDU_MAX) {
        return 0u;
    }
    if (buf == NULL || cap < MODBUS_TCP_HEADER_LEN + pdu_len) {
        return 0u;
    }

    buf[0] = (uint8_t)(transaction_id >> 8);       /* Transaction ID Hi */
    buf[1] = (uint8_t)(transaction_id & 0xFFu);    /* Transaction ID Lo */
    buf[2] = 0x00u;                                 /* Protocol ID Hi */
    buf[3] = 0x00u;                                 /* Protocol ID Lo */
    uint16_t length = (uint16_t)(pdu_len + 1u);     /* Unit ID + PDU */
    buf[4] = (uint8_t)(length >> 8);
    buf[5] = (uint8_t)(length & 0xFFu);
    buf[6] = unit_id;
    memcpy(buf + MODBUS_TCP_HEADER_LEN, pdu, pdu_len);

    return MODBUS_TCP_HEADER_LEN + pdu_len;
}
```

**流式组帧**——这是 TCP 侧必须处理的一环。收到多少字节都不能直接当成一帧，必须先算出这一帧应该有多长：

```c
/* 返回该 ADU 的总长度；数据不足或非法时返回 0（表示"还需要更多字节"） */
size_t modbus_tcp_frame_len(const uint8_t *buf, size_t len)
{
    if (buf == NULL || len < 6u) {
        return 0u;                       /* MBAP 头还没收全 */
    }
    if (buf[2] != 0x00u || buf[3] != 0x00u) {
        return 0u;                       /* Protocol ID 必须为 0 */
    }

    size_t pdu_len = (size_t)((((uint16_t)buf[4] << 8) | buf[5]));
    if (pdu_len < 1u || pdu_len > (MODBUS_PDU_MAX + 1u)) {
        return 0u;                       /* Length 字段非法 */
    }

    /* Length = Unit ID(1) + PDU；ADU 总长 = MBAP(7) + PDU */
    return MODBUS_TCP_HEADER_LEN + pdu_len - 1u;
}
```

调用方（伪代码）：

```text
loop:
    n = recv(sock, buf + have, sizeof(buf) - have)
    if n <= 0: handle_disconnect()

    have += n
    while have >= 7:
        frame_len = modbus_tcp_frame_len(buf, have)
        if frame_len == 0: break            /* 头部不完整或非法，继续收 */
        if have < frame_len: break          /* 帧还没收全，继续收 */
        handle_adu(buf, frame_len)
        memmove(buf, buf + frame_len, have - frame_len)
        have -= frame_len
```

这个循环同时处理了**粘包**（一次 `recv` 收到多帧）和**拆包**（一帧分多次 `recv`）。

---

## 十三、选型建议

| 场景 | 推荐 | 理由 |
|------|------|------|
| 现场总线，设备固定，距离在百米级 | **RTU** | 无需 IP 配置，天然多点，线缆成本低 |
| 变频器、仪表密集的产线 | **RTU** | 单总线挂 30+ 设备，TCP 方案要配 30 个 IP |
| 跨楼层 / 跨厂区 | **TCP** | 距离限制只有以太网（100 m / 交换机级联） |
| 需要接 SCADA / MES / 云平台 | **TCP** | 上位机、数据库、OPC UA 全在以太网上 |
| 需要高并发数据采集 | **TCP** | 单连接即可并发事务，RTU 只能串行 |
| 需要明确的错误诊断 | **TCP** | RTU 只有超时，TCP 有异常码 |
| 设备数量少（< 10）、数据量小 | **两者皆可** | 差别主要在成本和运维便利性 |
| 跨公网 / 非隔离网段 | **Modbus Security (TLS, 802)** | Modbus TCP 自身无端到端校验 |
| 需要完全控制协议栈的嵌入式设备 | **RTU** | UART 外设直连，无 lwIP 负担 |
| 已有以太网硬件的嵌入式设备 | **TCP** | W5500 这类硬件 TCP 芯片能把协议栈下沉到硅片 |

**一条经验法则**：

> **「线在哪里，协议就在哪里」。** 现场设备密集的楼层用 RTU 把数据汇总到边缘网关，网关再上 TCP——这是当前工厂网络最常见的混合架构，也同时用上了两种协议各自的优势。

---

## 十四、实战检查清单

**RTU 侧：**

- [ ] 波特率、校验位、停止位在主站和从站两侧完全一致（`8E1` vs `8N1` 是重灾区）
- [ ] 波特率本身符合规范要求：9600 与 19200 bps 是**必须支持**的，**19200 是规范默认值**；38400 及以上是可选实现，两端设备都得支持才行
- [ ] t3.5 **按波特率算字符时间**，而不是写死一个毫秒数；> 19200 bps 用规范给的固定值（t1.5 = 750 µs，t3.5 = 1.750 ms）
- [ ] 寄存器地址用 **0-based**（`40001` → `0x0000`）
- [ ] RS-485 总线两端各接一个 120 Ω 终端电阻
- [ ] 用手型拓扑（手拉手），不要用星型；支线不超过 20 m
- [ ] 总线长度在波特率对应的上限内（9600 bps + AWG26 最长 1000 m）
- [ ] 动力线与信号线分槽走线，屏蔽层单端接地
- [ ] 主站 Response time-out 按最坏情况设置（从站处理时间 + 收发器换向）；规范参考值是 9600 bps 下 1 秒到数秒
- [ ] 广播请求后留足 Turnaround delay（规范建议 100–200 ms），且它必须短于 Response time-out
- [ ] 写操作带幂等保护（重试时避免重复执行）

**TCP 侧：**

- [ ] 直连设备时 Unit ID 填 `0xFF`
- [ ] 通过网关时 Unit ID 填串口从站地址，并确认网关路由表已配
- [ ] **关闭 Nagle 算法**（`TCP_NODELAY`），并检查内核的 `TCP_NODELAY`/`tcp_low_latency` 生效
- [ ] **按 MBAP 的 Length 字段组帧**，正确处理粘包与拆包
- [ ] 校验 Protocol Identifier 必须为 `0x0000`
- [ ] 同一连接上的并发事务用 Transaction ID 严格配对
- [ ] 实现断线重连，并**重放未决请求**；重连时重置 Transaction ID 计数器
- [ ] 配置应用层心跳，检测半开连接
- [ ] 每个应用一条独立连接（规范实现规则 3）

**通用：**

- [ ] 区分好是标准 Modbus TCP 还是 RTU over TCP（抓包看第 3、4 字节是不是 `00 00`）
- [ ] 广播写（从站地址 0）只用于 RTU，TCP 直连没有广播语义
- [ ] 记录请求/响应配对日志，RTU 侧没有异常码，日志是唯一的诊断手段

---

## 参考资料

以下四份均为 Modbus 官方组织发布的规范原文，本文所有字节级数据均取自其中：

| 规范 | 版本 | 链接 | 用途 |
|------|------|------|------|
| MODBUS Application Protocol Specification | V1.1b3 | [https://www.modbus.org/file/secure/modbusprotocolspecification.pdf](https://www.modbus.org/file/secure/modbusprotocolspecification.pdf) | 数据模型、功能码、异常码 |
| MODBUS over Serial Line Specification and Implementation Guide | V1.02 | [https://www.modbus.org/file/secure/modbusoverserial.pdf](https://www.modbus.org/file/secure/modbusoverserial.pdf) | RTU 帧格式、t1.5/t3.5、CRC-16 算法 |
| MODBUS Messaging on TCP/IP Implementation Guide | V1.0b | [https://www.modbus.org/file/secure/messagingimplementationguide.pdf](https://www.modbus.org/file/secure/messagingimplementationguide.pdf) | MBAP 头、TCP 实现规则、请求编码示例 |
| MODBUS Security Protocol | — | [https://www.modbus.org/file/secure/modbussecurityprotocol.pdf](https://www.modbus.org/file/secure/modbussecurityprotocol.pdf) | TLS 传输、端口 802 |

规范索引页：[https://www.modbus.org/modbus-specifications](https://www.modbus.org/modbus-specifications)

此外，Modbus 标准的注册信息与端口分配见 IANA：
- Modbus/TCP 端口 502 —— <https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml>
- Modbus Security Protocol 端口 802

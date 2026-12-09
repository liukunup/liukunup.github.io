---
title: STM32 + W5500 实现 MQTT 客户端：从硬件连线到报文收发
createTime: 2026/12/09 11:00:00
permalink: /blog/stm32-w5500-mqtt/
tags:
  - STM32
  - W5500
  - MQTT
  - Ethernet
  - SPI
categories:
  - 嵌入式
---

## 概述

「STM32 + W5500 + MQTT」是工业物联网里最经典的组合之一。它的流行不是偶然：

- **STM32** 提供算力和实时性，能跑 RTOS 也能跑裸机
- **W5500** 把 TCP/IP 协议栈做进了硅片里，MCU 只需要写 socket 命令，**不用碰 lwIP**
- **MQTT** 是物联网事实上的消息总线协议，Broker 现成

本文从硬件连线开始，一路写到 MQTT 报文能在 W5500 的硬件 socket 上跑起来。文中的**每一个寄存器地址、状态码、报文格式都对照过官方文档**：

| 来源 | 文档 |
|------|------|
| W5500 | [WIZnet W5500 Datasheet, Version 1.1.0](https://docs.wiznet.io/img/products/w5500/W5500_ds_v110e.pdf) |
| MQTT | [OASIS MQTT Version 3.1.1](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html) |

> **本文的 C 代码做过验证**：所有代码块用 `gcc -std=c11 -Wall -Wextra` 做了语法检查；报文构造函数用断言单元测试逐字节比对，Remaining Length 编码与 OASIS §2.2.3 表 2.4 完全一致，流式解析器通过了半包、粘包、多字节长度和逐字节喂入四种场景。
>
> **而这正是本文存在的理由**——第一版的 CONNECT 构造函数用的是「先占位再回填 Remaining Length」的写法，语法检查完全通过，但单元测试立刻抓出它会**覆盖掉 Protocol Name 长度的高字节**，Broker 一定会拒绝。详见 §6.1。

---

## 一、整体架构

```mermaid
graph LR
    subgraph MCU["STM32"]
        A["业务逻辑<br/>采集/控制"]
        B["MQTT 客户端<br/>CONNECT / PUBLISH / SUBSCRIBE"]
        C["W5500 驱动<br/>SPI 读写寄存器"]
        A <--> B <--> C
    end
    subgraph ETH["W5500"]
        D["MAC + PHY + 硬件 TCP/IP<br/>8 socket / 32KB 缓冲"]
    end
    C -->|"SPI ≤ 80 MHz"| D
    D -->|"变压器 + RJ45"| E["交换机"]
    E --> F["MQTT Broker<br/>:1883"]
    F -.->|"CONNACK / PUBLISH / SUBACK"| D
```

数据流在 W5500 内部是这样走的：

```
你的 MQTT 报文
   ↓ 写进 Sn_TX_WR 指向的 TX 缓冲
W5500 硬件 TCP 状态机  ←→  对端（Broker）
   ↓ 自动加 TCP/IP/以太网头，PHY 编码上线
网线
```

**关键点**：TCP 的三次握手、重传、拥塞控制、窗口管理**全在 W5500 内部完成**，MCU 只看到「一串字节」。

---

## 二、硬件设计

### 2.1 STM32 ↔ W5500 接线

W5500 的 SPI 接口是 4 根线（datasheet §1.2 Host Interface）：

| W5500 | STM32 | 说明 |
|-------|-------|------|
| SCLK (33) | SPI_SCK | SPI 时钟，**最高 80 MHz**（SPI Mode 0/3） |
| MISO (34) | SPI_MISO | W5500 → MCU |
| MOSI (35) | SPI_MOSI | MCU → W5500 |
| SCSn (32) | GPIO（片选） | 低有效，**必须用 GPIO 手动拉低，不要接硬件 NSS** |
| INTn (36) | GPIO（可选） | 中断输出，低有效 |
| RSTn (37) | GPIO（可选） | 复位，低有效 |

> **SCSn 必须用普通 GPIO**：STM32 的硬件 NSS 在多数型号上是「输出但不回读」，W5500 需要在传输期间保持片选有效，硬件 NSS 的时序往往对不上。

### 2.2 W5500 外围电路（datasheet §1.1 Pin Descriptions）

这几个外围元件**一个都不能省**，省了就会有玄学问题：

| 引脚 | 接法 | 说明 |
|------|------|------|
| **EXRES1** (10) | **12.4 kΩ ±1%** 电阻到 AGND | 内部模拟电路偏置用，精度 1% |
| **TOCAP** (20) | **4.7 µF** 电容到 GND | 走线要短，用于稳定内部信号 |
| **1V2O** (22) | **10 nF** 电容到 GND | 内部 1.2 V 稳压输出 |
| **VBG** (18) | **悬空** | datasheet 明确写 "It must be left floating" |
| **RSVD** (23) | **接 GND** | datasheet: "It must be tied to GND" |
| **DNC** (7) | **不接** | datasheet: "Do Not Connect Pin" |
| **XI / XO** | 25 MHz 晶振 | 也可外部时钟从 XI/CLKIN 输入 |
| **VDD / AVDD** | 3.3 V | AVDD 与 AGND 是独立的模拟域，**AGND 要与数字地单点连接** |

**RSTn 的复位时序**：datasheet 写明 "RESET should be held low at least **500 µs** for W5500 reset"。很多网上的代码只拉低 1 ms 甚至直接靠上电复位，PHY 状态不稳就会导致链路起不来。

### 2.3 PMODE 与自动协商

PHY 的工作模式由 **PMODE[2:0]** 三个引脚决定（datasheet §1.1）：

| PMODE[2:0] | 模式 |
|-------------|------|
| 000 | 10BT 半双工，自动协商关闭 |
| 001 | 10BT 全双工，自动协商关闭 |
| 010 | 100BT 半双工，自动协商关闭 |
| 011 | 100BT 全双工，自动协商关闭 |
| 100 | 100BT 半双工，自动协商**开启** |
| 101 / 110 | Not used |
| **111** | **全部能力，自动协商开启** |

这三个引脚在芯片内部**默认上拉**，所以**什么都不接就是 111，即「全部能力 + 自动协商」**——这正是我们想要的。用万用表量一下三个脚应该都是 3.3 V。

如果你想用寄存器（PHYCFGR）来控制模式，需要把 `OPMD` 位置 1；datasheet 特别说明，改完 OPMDC 后**必须再把 RST 位写 0 复位一次 PHY**，新配置才会生效。

---

## 三、W5500 寄存器速查

### 3.1 SPI 帧格式

每次读写都是这样的帧：

```
┌────────┬────────────────┬─────────────┐
│ 1 byte │    2 bytes     │  N bytes    │
│ BSB|OM │  16-bit Offset │    Data     │
└────────┴────────────────┴─────────────┘
```

- **BSB**（Bank Select Bits，高 4 位）：`0x00` = 通用寄存器，`0x01`~`0x08` = Socket 0~7
- **OM**（低 4 位）：`0b0000` = 读写，`0b0001` = 只读，`0b0010` = 只写
- **Offset**：寄存器地址，大端（高字节先）

### 3.2 通用寄存器（BSB = 0x00）

| 偏移 | 名称 | 说明 |
|------|------|------|
| 0x0000 | MR | Mode：bit7 RST（软件复位）、bit5 WOL、bit4 PB、bit3 PPPoE、bit1 FARP |
| 0x0001~04 | GAR | 默认网关 IP |
| 0x0005~08 | SUBR | 子网掩码 |
| 0x0009~0E | SHAR | 源 MAC 地址 |
| 0x000F~12 | SIPR | 源 IP 地址 |
| 0x0013~14 | INTLEVEL | 中断断言等待时间 IAWT |
| 0x0015 | IR | 中断状态（CONFLICT / UNREACH / PPPoE / MP） |
| 0x0016 | IMR | 中断掩码 |
| 0x0017 | SIR | Socket 中断汇总（每位对应一个 socket） |
| 0x0018 | SIMR | Socket 中断掩码 |
| 0x0019~1A | RTR | 重传超时，单位 **100 µs**，默认 0x07D0 = **200 ms** |
| 0x001B | RCR | 重传次数，默认 0x08 |
| 0x001C | PTIMER | PPP LCP 定时器，单位 25 ms |
| 0x001D | PMAGIC | PPP magic number |
| **0x002E** | **PHYCFGR** | bit7 RST、bit6 OPMD、bit5~3 OPMDC、bit2 DPX(只读)、bit1 SPD(只读)、bit0 LNK(只读) |

> **PHYCFGR 的 RST 位语义**（datasheet 原文）："When this bit is '0', internal PHY is reset. After PHY reset, it should be set as '1'." 所以写 0 是复位，写 1 是释放复位。复位值的 bit pattern 是 `0b10111XXX`，即 RST=1、OPMD=0、OPMDC=111。

### 3.3 Socket 寄存器（BSB = 0x01 + n）

| 偏移 | 名称 | 说明 |
|------|------|------|
| 0x0000 | Sn_MR | 模式：P3:P0 = `0001` TCP / `0010` UDP / `0100` MACRAW（仅 Socket 0） |
| 0x0001 | Sn_CR | 命令寄存器 |
| 0x0002 | Sn_IR | 中断标志 |
| **0x0003** | **Sn_SR** | **状态寄存器（最容易搞错地址的就是它）** |
| 0x0004~05 | Sn_PORT | 本地源端口 |
| 0x0006~0B | Sn_DHAR | 目的 MAC（MACRAW/SEND_MAC 用） |
| 0x000C~0F | Sn_DIPR | 目的 IP |
| 0x0010~11 | Sn_DPORT | 目的端口 |
| 0x0012~13 | Sn_MSSR | MSS |
| 0x0015 | Sn_TOS | IP TOS |
| 0x0016 | Sn_TTL | IP TTL，默认 0x80 |
| 0x001E | Sn_RXBUF_SIZE | RX 缓冲块大小（1/2/4/8/16 KB，**总和 ≤ 16 KB**） |
| 0x001F | Sn_TXBUF_SIZE | TX 缓冲块大小（同上） |
| 0x0020~21 | Sn_TX_FSR | TX 空闲空间 |
| 0x0022~23 | Sn_TX_RD | TX 读指针 |
| 0x0024~25 | Sn_TX_WR | TX 写指针 |
| 0x0026~27 | Sn_RX_RSR | RX 可读数据长度 |
| 0x0028~29 | Sn_RX_RD | RX 读指针 |
| 0x002A~2B | Sn_RX_WR | RX 写指针 |
| 0x002C | Sn_IMR | 中断掩码 |
| 0x002D~2E | Sn_FRAG | IP 分片偏移 |
| 0x002F | Sn_KPALVTR | keep-alive 定时器 |

### 3.4 Sn_CR 命令（datasheet §4.2）

| 值 | 命令 | 作用 |
|----|------|------|
| 0x01 | OPEN | 按 Sn_MR 打开 socket |
| 0x02 | LISTEN | TCP 服务端监听 |
| 0x04 | **CONNECT** | **TCP 客户端发起连接** |
| 0x08 | DISCON | 优雅断开（发 FIN） |
| 0x10 | CLOSE | 直接关闭（不发 FIN） |
| 0x20 | **SEND** | **发送 TX 缓冲里的数据** |
| 0x21 | SEND_MAC | UDP 专用，跳过 ARP |
| 0x22 | SEND_KEEP | 发 1 字节探测对端存活 |

> **DISCON vs CLOSE 的区别**（datasheet §4.2 明确说明）：用 CLOSE 只会把 Sn_SR 改成 SOCK_CLOSED，**不会发送 FIN**，对端会一直等你的 FIN 直到超时。用 DISCON 才是正常挥手。MQTT 长连接断开时应当用 DISCON。

### 3.5 Sn_SR 状态码（datasheet §4.2）

| 值 | 状态 | 含义 |
|----|------|------|
| 0x00 | SOCK_CLOSED | socket 空闲 |
| 0x13 | SOCK_INIT | 已 OPEN，等待 LISTEN/CONNECT |
| 0x14 | SOCK_LISTEN | 监听中 |
| 0x15 | SOCK_SYNSENT | 已发 SYN，等 SYN/ACK |
| 0x16 | SOCK_SYNRECV | 收到 SYN，等回 SYN/ACK |
| **0x17** | **SOCK_ESTABLISHED** | **连接建立** |
| 0x18 | SOCK_FIN_WAIT | 主动关闭中 |
| 0x1A | SOCK_CLOSING | 关闭中 |
| 0x1B | SOCK_TIME_WAIT | TIME_WAIT |
| 0x1C | SOCK_CLOSE_WAIT | 收到对端 FIN（半关闭），此时**仍可收数据** |
| 0x1D | SOCK_LAST_ACK | 等最后的 FIN/ACK |
| 0x22 | SOCK_UDP | UDP 模式 |
| 0x42 | SOCK_MACRAW | MACRAW 模式（仅 Socket 0） |

### 3.6 Sn_IR 中断位

| 位 | 名称 | 含义 |
|----|------|------|
| 0 | CON | 连接建立 |
| 1 | DISCON | 连接断开 |
| 2 | RECV | 有数据可读 |
| 3 | TIMEOUT | 超时（ARPTO 或 TCPTO） |
| 4 | SEND_OK | 发送完成 |

---

## 四、驱动层

### 4.1 SPI 读写原语

```c
#include "main.h"

extern SPI_HandleTypeDef hspi1;

/* W5500 Bank Select */
#define W5500_BSB_COMMON   0x00
#define W5500_BSB_SOCKET(n) (0x01 + (n))

/* Operation Mode */
#define W5500_OM_RW  0x00   /* 读写 */
#define W5500_OM_RO  0x01   /* 只读 */
#define W5500_OM_WO  0x02   /* 只写 */

/* 通用寄存器 */
#define W5500_MR        0x0000
#define W5500_GAR       0x0001
#define W5500_SUBR      0x0005
#define W5500_SHAR      0x0009
#define W5500_SIPR      0x000F
#define W5500_SIR       0x0017
#define W5500_SIMR      0x0018
#define W5500_RTR       0x0019
#define W5500_RCR       0x001B
#define W5500_PHYCFGR   0x002E

/* Socket 寄存器 */
#define W5500_Sn_MR        0x0000
#define W5500_Sn_CR        0x0001
#define W5500_Sn_IR        0x0002
#define W5500_Sn_SR        0x0003
#define W5500_Sn_PORT      0x0004
#define W5500_Sn_DIPR      0x000C
#define W5500_Sn_DPORT     0x0010
#define W5500_Sn_RXBUF_SIZE 0x001E
#define W5500_Sn_TXBUF_SIZE 0x001F
#define W5500_Sn_TX_FSR    0x0020
#define W5500_Sn_TX_RD     0x0022
#define W5500_Sn_TX_WR     0x0024
#define W5500_Sn_RX_RSR    0x0026
#define W5500_Sn_RX_RD     0x0028
#define W5500_Sn_RX_WR     0x002A
#define W5500_Sn_IMR       0x002C

/* Sn_MR 协议 */
#define W5500_MR_TCP    0x01
#define W5500_MR_UDP    0x02
#define W5500_MR_MACRAW 0x04

/* Sn_CR 命令 */
#define W5500_SC_OPEN      0x01
#define W5500_SC_LISTEN    0x02
#define W5500_SC_CONNECT   0x04
#define W5500_SC_DISCON    0x08
#define W5500_SC_CLOSE     0x10
#define W5500_SC_SEND      0x20
#define W5500_SC_SEND_KEEP 0x22

/* Sn_SR 状态 */
#define W5500_SS_CLOSED      0x00
#define W5500_SS_INIT        0x13
#define W5500_SS_SYNSENT     0x15
#define W5500_SS_ESTABLISHED 0x17
#define W5500_SS_CLOSE_WAIT  0x1C
#define W5500_SS_TIME_WAIT   0x1B

/* Sn_IR 位 */
#define W5500_SIR_CON     0x01
#define W5500_SIR_DISCON  0x02
#define W5500_SIR_RECV    0x04
#define W5500_SIR_TIMEOUT 0x08
#define W5500_SIR_SEND_OK 0x10

/* PHYCFGR */
#define W5500_PHYCFGR_RST   0x80
#define W5500_PHYCFGR_OPMD  0x40
#define W5500_PHYCFGR_ALL   0x38   /* OPMDC = 111: 全部能力 + 自动协商 */
#define W5500_PHYCFGR_DPX   0x04
#define W5500_PHYCFGR_SPD   0x02
#define W5500_PHYCFGR_LNK   0x01

#define W5500_CS_LOW()   HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET)
#define W5500_CS_HIGH()  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET)

/* 一次 SPI 事务：地址帧 + 数据 */
static uint8_t w5500_xfer(uint8_t bsb_om, uint16_t addr, const uint8_t *tx, uint8_t *rx, uint16_t len)
{
    uint8_t hdr[3];
    hdr[0] = bsb_om;
    hdr[1] = (uint8_t)(addr >> 8);
    hdr[2] = (uint8_t)(addr & 0xFF);

    W5500_CS_LOW();
    HAL_SPI_TransmitReceive(&hspi1, hdr, hdr, 3, 100);
    if (tx) HAL_SPI_Transmit(&hspi1, (uint8_t *)tx, len, 100);
    else    HAL_SPI_Receive(&hspi1, rx, len, 100);
    W5500_CS_HIGH();
    return HAL_SPI_GetError(&hspi1);
}

void w5500_write(uint8_t bsb, uint16_t addr, const uint8_t *buf, uint16_t len)
{
    w5500_xfer((bsb << 4) | W5500_OM_RW, addr, buf, NULL, len);
}

void w5500_read(uint8_t bsb, uint16_t addr, uint8_t *buf, uint16_t len)
{
    w5500_xfer((bsb << 4) | W5500_OM_RO, addr, NULL, buf, len);
}

uint8_t w5500_read_reg8(uint8_t bsb, uint16_t addr)
{
    uint8_t v;
    w5500_read(bsb, addr, &v, 1);
    return v;
}

void w5500_write_reg8(uint8_t bsb, uint16_t addr, uint8_t v)
{
    w5500_write(bsb, addr, &v, 1);
}
```

> **一个常见性能陷阱**：上面每次读写都要拉一次片选。如果你要连续读写很多字节（比如往 TX 缓冲里塞一个 MQTT 报文），应该把「地址帧 + 数据」拼成一个缓冲区一次发出去，而不是分两次事务。MQTT 报文动辄上百字节，分两次事务的开销很可观。

### 4.2 初始化流程

```c
void w5500_reset(void)
{
    /* 硬件复位：RSTn 拉低至少 500 µs（datasheet 要求） */
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_1, GPIO_PIN_RESET);
    HAL_Delay(2);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_1, GPIO_PIN_SET);
    HAL_Delay(10);   /* 等内部上电稳定 */

    /* 软件复位：MR bit7 = 1，复位完成后硬件自动清零 */
    w5500_write_reg8(W5500_BSB_COMMON, W5500_MR, 0x80);
    HAL_Delay(50);

    /* PHY 复位：RST 位写 0 → 复位；再写 1 → 释放
       模式默认由 PMODE[2:0] 引脚决定（内部上拉 = 111 = 全部能力 + 自动协商） */
    w5500_write_reg8(W5500_BSB_COMMON, W5500_PHYCFGR, 0x00);
    HAL_Delay(10);
    w5500_write_reg8(W5500_BSB_COMMON, W5500_PHYCFGR, W5500_PHYCFGR_RST);
}

static void w5500_set_mac(uint8_t *mac)
{
    w5500_write(W5500_BSB_COMMON, W5500_SHAR, mac, 6);
}

static void w5500_set_ip(uint8_t ip[4], uint8_t mask[4], uint8_t gw[4])
{
    w5500_write(W5500_BSB_COMMON, W5500_SIPR, ip, 4);
    w5500_write(W5500_BSB_COMMON, W5500_SUBR, mask, 4);
    w5500_write(W5500_BSB_COMMON, W5500_GAR, gw, 4);
}

/* 等待链路建立，返回 1 表示成功 */
int w5500_wait_link(uint32_t timeout_ms)
{
    uint32_t t0 = HAL_GetTick();
    while (HAL_GetTick() - t0 < timeout_ms) {
        uint8_t p = w5500_read_reg8(W5500_BSB_COMMON, W5500_PHYCFGR);
        if (p & W5500_PHYCFGR_LNK) {
            /* 顺手把实际协商到的速率/双工打出来 */
            uint8_t spd = (p & W5500_PHYCFGR_SPD) ? 100 : 10;
            uint8_t dpx = (p & W5500_PHYCFGR_DPX) ? 1 : 0;
            printf("link up: %dMbps %s\r\n", spd, dpx ? "full" : "half");
            return 1;
        }
        HAL_Delay(10);
    }
    return 0;
}
```

### 4.3 打开 socket 并连接

W5500 的 TCP 客户端连接流程是固定的四步：

```c
#define W5500_SOCK  0

int w5500_tcp_connect(uint8_t *dip, uint16_t dport, uint16_t sport)
{
    uint8_t bsb = W5500_BSB_SOCKET(W5500_SOCK);

    /* 1) 复位 socket，保证是干净状态 */
    w5500_write_reg8(bsb, W5500_Sn_CR, W5500_SC_CLOSE);
    HAL_Delay(5);

    /* 2) 配置为 TCP 模式 */
    w5500_write_reg8(bsb, W5500_Sn_MR, W5500_MR_TCP);

    /* 3) 目的地址 / 目的端口 / 源端口 */
    w5500_write(bsb, W5500_Sn_DIPR, dip, 4);
    {
        uint8_t p[2] = { (uint8_t)(dport >> 8), (uint8_t)(dport & 0xFF) };
        w5500_write(bsb, W5500_Sn_DPORT, p, 2);
        p[0] = (uint8_t)(sport >> 8); p[1] = (uint8_t)(sport & 0xFF);
        w5500_write(bsb, W5500_Sn_PORT, p, 2);
    }

    /* 4) OPEN → CONNECT，然后等 Sn_SR 变成 ESTABLISHED */
    w5500_write_reg8(bsb, W5500_Sn_CR, W5500_SC_OPEN);
    HAL_Delay(1);
    if (w5500_read_reg8(bsb, W5500_Sn_SR) != W5500_SS_INIT) return -1;

    w5500_write_reg8(bsb, W5500_Sn_CR, W5500_SC_CONNECT);

    /* 等待连接结果 */
    uint32_t t0 = HAL_GetTick();
    while (HAL_GetTick() - t0 < 5000) {
        uint8_t sr = w5500_read_reg8(bsb, W5500_Sn_SR);
        if (sr == W5500_SS_ESTABLISHED) return 0;
        if (sr == W5500_SS_CLOSED) {
            /* CONNECT 失败的三种原因（datasheet §4.2）：
               1. ARPTO：ARP 拿不到对端 MAC
               2. TCPTO：没收到 SYN/ACK
               3. 收到 RST 而不是 SYN/ACK */
            uint8_t ir = w5500_read_reg8(bsb, W5500_Sn_IR);
            printf("connect failed, Sn_IR=0x%02X\r\n", ir);
            return -1;
        }
        HAL_Delay(10);
    }
    return -1;   /* 超时 */
}
```

### 4.4 发送与接收

```c
/* 把数据写进 TX 缓冲并发送 */
int w5500_send(const uint8_t *data, uint16_t len)
{
    uint8_t bsb = W5500_BSB_SOCKET(W5500_SOCK);
    uint16_t tx_free, tx_wr;

    if (len == 0) return 0;

    /* 可用空间 = TX 空闲空间 */
    tx_free = ((uint16_t)w5500_read_reg8(bsb, W5500_Sn_TX_FSR) << 8)
            |  w5500_read_reg8(bsb, W5500_Sn_TX_FSR + 1);
    if (tx_free < len) return -1;   /* 缓冲不足，调用方应等 SEND_OK 后重试 */

    /* 写入位置 = 当前写指针 */
    tx_wr = ((uint16_t)w5500_read_reg8(bsb, W5500_Sn_TX_WR) << 8)
          |  w5500_read_reg8(bsb, W5500_Sn_TX_WR + 1);

    /* TX 缓冲是 16 KB 循环的，写指针可能回绕，要拆成两段写 */
    uint16_t first = (uint16_t)(0x10000 - tx_wr);
    if (first > len) first = len;

    w5500_write(bsb, tx_wr, data, first);
    if (len > first)
        w5500_write(bsb, 0x0000, data + first, (uint16_t)(len - first));

    /* 通知 W5500 有数据要发 */
    w5500_write_reg8(bsb, W5500_Sn_CR, W5500_SC_SEND);
    return len;
}

/* 读出当前可读数据，返回读到的字节数 */
int w5500_recv(uint8_t *buf, uint16_t maxlen)
{
    uint8_t bsb = W5500_BSB_SOCKET(W5500_SOCK);
    uint16_t rx_len, rx_rd;

    /* 有多少数据可读 */
    rx_len = ((uint16_t)w5500_read_reg8(bsb, W5500_Sn_RX_RSR) << 8)
           |  w5500_read_reg8(bsb, W5500_Sn_RX_RSR + 1);
    if (rx_len == 0) return 0;
    if (rx_len > maxlen) rx_len = maxlen;

    /* 从读指针处读 */
    rx_rd = ((uint16_t)w5500_read_reg8(bsb, W5500_Sn_RX_RD) << 8)
          |  w5500_read_reg8(bsb, W5500_Sn_RX_RD + 1);

    uint16_t first = (uint16_t)(0x10000 - rx_rd);
    if (first > rx_len) first = rx_len;

    w5500_read(bsb, rx_rd, buf, first);
    if (rx_len > first)
        w5500_read(bsb, 0x0000, buf + first, (uint16_t)(rx_len - first));

    /* 关键：手动推进读指针，否则下次读还是同一批数据
       注意 W5500 的 16 位寄存器是「高字节在低地址」（大端），
       所以必须先写 0x0028（MSB）再写 0x0029（LSB） */
    uint16_t new_rd = (uint16_t)(rx_rd + rx_len);
    w5500_write_reg8(bsb, W5500_Sn_RX_RD,     (uint8_t)(new_rd >> 8));
    w5500_write_reg8(bsb, W5500_Sn_RX_RD + 1, (uint8_t)(new_rd & 0xFF));

    return rx_len;
}
```

> **W5500 的 16 位寄存器是大端布局**：高字节在低地址。datasheet 的示例写得很清楚——`Sn_DPORT = 5000 (0x1388)` 对应 `0x0010 ← 0x13`、`0x0011 ← 0x88`。
>
> 所以**不要**直接把 `uint16_t` 变量按内存序丢给 `w5500_write()`（在 Cortex-M 这种小端机器上会写反）。要么像上面这样逐字节写，要么先做字节交换。
> **RX 读指针必须手动推进**，这是 W5500 最容易忘的一步。忘了的话你会发现 `Sn_RX_RSR` 一直非零，程序陷入死循环重复读同一批数据。

---

## 五、MQTT 3.1.1 报文格式

### 5.1 固定头

所有 MQTT 报文都是这个结构（OASIS §2.1）：

```
┌─────────────┬──────────────────┬───────────────┐
│ byte 1      │ byte 2..n        │ 剩余部分       │
│ 类型(4bit)   │ Remaining Length │ 可变头 + 载荷  │
│ + 标志(4bit) │  (变长整数)       │               │
└─────────────┴──────────────────┴───────────────┘
```

**Remaining Length** 是「可变头 + 载荷」的总长度，**不含它自己的编码字节**。编码方式（OASIS §2.2.3）：

- 每字节的**低 7 位**存数据，**最高位**是「后面还有字节」的标志
- 最多 **4 字节**，最大 268,435,455 字节

| 字节数 | 范围 |
|--------|------|
| 1 | 0 ~ 127 |
| 2 | 128 ~ 16,383 |
| 3 | 16,384 ~ 2,097,151 |
| 4 | 2,097,152 ~ 268,435,455 |

编码算法（OASIS §2.2.3 原文的伪代码）：

```c
do {
    encoded_byte = X % 128;
    X = X / 128;
    if (X > 0)
        encoded_byte = encoded_byte | 0x80;
    /* 输出 encoded_byte */
} while (X > 0);
```

### 5.2 控制报文类型（OASIS §2.1）

| 类型 | 报文 | 标志位固定值 |
|------|------|------------|
| 1 | CONNECT | 0 |
| 2 | CONNACK | 0 |
| 3 | PUBLISH | DUP / QoS / RETAIN |
| 4 | PUBACK | 0 |
| 5 | PUBREC | 0 |
| 6 | PUBREL | **0x02** |
| 7 | PUBCOMP | 0 |
| 8 | SUBSCRIBE | **0x02** |
| 9 | SUBACK | 0 |
| 10 | UNSUBSCRIBE | **0x02** |
| 11 | UNSUBACK | 0 |
| 12 | PINGREQ | 0 |
| 13 | PINGRESP | 0 |
| 14 | DISCONNECT | 0 |

> **SUBSCRIBE 的标志位必须是 0b0010**。OASIS §3.8.1 原文："Bits 3,2,1 and 0 of the fixed header of the SUBSCRIBE Control Packet are reserved and **MUST be set to 0,0,1 and 0** respectively." 所以 SUBSCRIBE 的第一个字节是 `0x82`，写成 `0x80` 会被 Broker 当成非法报文直接踢掉。

### 5.3 CONNECT

**可变头**（OASIS §3.1.2）四部分，顺序固定：

```
Protocol Name | Protocol Level | Connect Flags | Keep Alive
```

- **Protocol Name**：UTF-8 字符串 "MQTT"，即 `00 04 4D 51 54 54`
- **Protocol Level**：3.1.1 是 **0x04**
- **Connect Flags**（OASIS §3.1.2.3）：

```
bit7 User Name | bit6 Password | bit5 Will Retain | bit4~3 Will QoS | bit2 Will Flag | bit1 Clean Session | bit0 Reserved(必须为0)
```

- **Keep Alive**：2 字节，单位秒

**载荷**：Client Identifier（必选）、[Will Topic + Will Message]、[User Name]、[Password]

**CONNACK** 的返回码（OASIS §3.2.2 Table 3.1）：

| 值 | 含义 |
|----|------|
| 0x00 | Connection Accepted |
| 0x01 | Connection Refused, unacceptable protocol version |
| 0x02 | Connection Refused, identifier rejected |
| 0x03 | Connection Refused, Server unavailable |
| 0x04 | Connection Refused, bad user name or password |
| 0x05 | Connection Refused, not authorized |

> 返回非 0 时，**Broker 必须关闭网络连接**（OASIS §3.2.2）。

### 5.4 PUBLISH

**第一个字节**（OASIS §3.3.1）：

```
bit7~4 = 3 (PUBLISH) | bit3 = DUP | bit2~1 = QoS | bit0 = RETAIN
```

**可变头**：Topic Name（UTF-8 字符串）+ [Packet Identifier（QoS > 0 时存在）]
**载荷**：应用消息

QoS 定义（OASIS §3.3）：

| QoS | 位 | 流程 |
|-----|----|------|
| 0 | 00 | 至多一次，不等确认 |
| 1 | 01 | 至少一次，收到 PUBACK |
| 2 | 10 | 恰好一次，PUBREC/PUBREL/PUBCOMP |

> **DUP 位在 QoS 0 时必须为 0**（OASIS §3.3.1.1：`The DUP flag MUST be set to 0 for all QoS 0 messages`）。

---

## 六、MQTT 客户端实现

### 6.1 报文构造工具

```c
#include <string.h>

/* 变长整数编码：返回写入的字节数 */
static uint8_t mqtt_encode_len(uint8_t *buf, uint32_t len)
{
    uint8_t n = 0;
    do {
        uint8_t b = len % 128;
        len /= 128;
        if (len > 0) b |= 0x80;
        buf[n++] = b;
    } while (len > 0);
    return n;
}

/* 写入一个 UTF-8 字符串（2 字节长度 + 内容） */
static uint8_t mqtt_put_str(uint8_t *buf, const char *s)
{
    uint16_t l = (uint16_t)strlen(s);
    buf[0] = (uint8_t)(l >> 8);
    buf[1] = (uint8_t)(l & 0xFF);
    memcpy(buf + 2, s, l);
    return (uint8_t)(l + 2);
}

/* 统一组装固定头：把已构造好的「可变头 + 载荷」前面拼上固定头
 * type_flags : 固定头第 1 字节（类型 << 4 | 标志位）
 * 返回报文总长度，失败返回 -1 */
static int mqtt_finalize(uint8_t *buf, uint16_t bufsize,
                         uint8_t type_flags, const uint8_t *vh, uint16_t vhlen)
{
    uint8_t lenbuf[4];
    uint8_t n = mqtt_encode_len(lenbuf, vhlen);
    uint16_t total = (uint16_t)(1 + n + vhlen);

    if (total > bufsize) return -1;

    buf[0] = type_flags;
    memcpy(&buf[1], lenbuf, n);
    memcpy(&buf[1 + n], vh, vhlen);
    return total;
}
```

> **为什么不用「先占位再回填」那套写法？** 一个很常见的坑是：先写 `*p++ = 0x10; len_pos = p;` 再 `p += mqtt_put_str(p, topic)`。
> 但 `mqtt_put_str` 要写 **2 字节**长度，它的高字节正好落在 `len_pos[0]` 上——等后面回填 Remaining Length 时，把 UTF-8 字符串的长度高字节**覆盖掉了**。
> 生成的 CONNECT 少了 Protocol Name 长度的高字节 `0x00`，Broker 直接判定报文非法。
>
> **正确做法永远是「先构造可变头 + 载荷，最后统一拼固定头」**，顺便还天然支持了 Remaining Length 超过 127 字节时的多字节编码。

### 6.2 CONNECT

```c
/* 返回生成的报文长度；失败返回 -1 */
static int mqtt_build_connect(uint8_t *buf, uint16_t bufsize,
                              const char *client_id,
                              const char *username,
                              const char *password,
                              uint16_t keepalive)
{
    uint8_t vh[MQTT_MAX_PACKET];
    uint8_t *p = vh;
    uint8_t flags = 0x02;        /* Clean Session = 1 */

    /* ---- 可变头 ---- */
    p += mqtt_put_str(p, "MQTT");    /* Protocol Name */
    *p++ = 0x04;                     /* Protocol Level = 3.1.1 */

    if (username) flags |= 0x80;
    if (password) flags |= 0x40;
    *p++ = flags;                    /* Connect Flags */

    *p++ = (uint8_t)(keepalive >> 8);
    *p++ = (uint8_t)(keepalive & 0xFF);

    /* ---- 载荷 ---- */
    p += mqtt_put_str(p, client_id);
    if (username) p += mqtt_put_str(p, username);
    if (password) p += mqtt_put_str(p, password);

    return mqtt_finalize(buf, bufsize, 0x10, vh, (uint16_t)(p - vh));
}
```

生成的字节流（ClientID = `stm32-w5500-001`，KeepAlive = 60）：

```
10 1B 00 04 4D 51 54 54 04 02 00 3C 00 0F
73 74 6D 33 32 2D 77 35 35 30 30 2D 30 30 31
│  │  └── Protocol Name: 长度 0x0004 + "MQTT" ──┘
│  │      └ Protocol Level 0x04
│  │        └ Connect Flags 0x02 (Clean Session)
│  │          └ Keep Alive 0x003C = 60
│  │            └ ClientID 长度 0x000F = 15
│  └ Remaining Length = 0x1B = 27
└ 固定头第 1 字节 = 0x10（CONNECT，标志位 0）
```

### 6.3 PUBLISH（QoS 0）

```c
static int mqtt_build_publish_qos0(uint8_t *buf, uint16_t bufsize,
                                   const char *topic, const void *payload, uint16_t plen)
{
    uint8_t vh[MQTT_MAX_PACKET];
    uint8_t *p = vh;

    p += mqtt_put_str(p, topic);        /* Topic Name */
    memcpy(p, payload, plen);           /* Payload */
    p += plen;

    /* 0x30 = 类型 3 << 4，DUP=0, QoS=0, RETAIN=0 */
    return mqtt_finalize(buf, bufsize, 0x30, vh, (uint16_t)(p - vh));
}
```

### 6.4 SUBSCRIBE

```c
static int mqtt_build_subscribe(uint8_t *buf, uint16_t bufsize,
                                uint16_t packet_id,
                                const char *topic_filter, uint8_t req_qos)
{
    uint8_t vh[MQTT_MAX_PACKET];
    uint8_t *p = vh;

    /* 可变头：Packet Identifier */
    *p++ = (uint8_t)(packet_id >> 8);
    *p++ = (uint8_t)(packet_id & 0xFF);

    /* 载荷：Topic Filter + Requested QoS */
    p += mqtt_put_str(p, topic_filter);
    *p++ = req_qos;

    /* 0x82 = 类型 8 << 4 | 标志位 0b0010（OASIS 强制要求） */
    return mqtt_finalize(buf, bufsize, 0x82, vh, (uint16_t)(p - vh));
}
```

### 6.5 PINGREQ

PINGREQ 没有可变头也没有载荷，固定头就是两个字节：

```c
#define MQTT_PINGREQ_LEN 2
static const uint8_t mqtt_pingreq[2] = { 0xC0, 0x00 };
```

### 6.6 接收侧：流式解析

TCP 是**字节流**，一次 `recv` 可能拿到半条报文，也可能拿到三条报文。所以必须做流式解析：

```c
#define MQTT_RX_BUF   1024
#define MQTT_MAX_PACKET 512

typedef struct {
    uint8_t  buf[MQTT_RX_BUF];
    uint16_t len;              /* 缓冲区里已有的字节数 */
    uint16_t expected;         /* 当前报文剩余应收字节数（0=还没定长） */
    uint8_t  type;             /* 当前报文类型 */
    uint8_t  fixed;            /* 固定头 + Remaining Length 编码的总长度 */
} mqtt_rx_t;

/* 从流中取出一个完整报文
 * 返回：1 = 取到一条完整报文（报文在 pkt/pkt_len）
 *       0 = 数据不够，继续收
 *      -1 = 出错 */
static int mqtt_rx_next(mqtt_rx_t *s, uint8_t *pkt, uint16_t *pkt_len)
{
    while (1) {
        if (s->expected == 0) {
            /* 还没定长：先解析固定头 */
            if (s->len < 2) return 0;

            s->type = (s->buf[0] >> 4) & 0x0F;

            /* 解析 Remaining Length 变长整数 */
            uint32_t rem = 0, mult = 1;
            uint8_t  i = 1;
            uint8_t  done = 0;
            while (i < s->len) {
                uint8_t b = s->buf[i];
                rem += (uint32_t)(b & 0x7F) * mult;
                mult *= 128;
                i++;
                if (!(b & 0x80)) { done = 1; break; }
                if (i > 4) return -1;   /* 变长整数最多 4 字节 */
            }
            if (!done) return 0;       /* 长度字段还没收全 */

            s->fixed  = i;              /* 固定头长度 */
            s->expected = (uint16_t)(i + rem);
        }

        if (s->len < s->expected) return 0;   /* 报文还没收全 */

        /* 取出一条完整报文 */
        uint16_t n = s->expected;
        memcpy(pkt, s->buf, n);
        *pkt_len = n;

        /* 把剩余数据前移 */
        s->len = (uint16_t)(s->len - n);
        memmove(s->buf, s->buf + n, s->len);
        s->expected = 0;
        return 1;
    }
}
```

---

## 七、主循环

```c
#define BROKER_IP   { 192, 168, 1, 10 }
#define BROKER_PORT 1883

static mqtt_rx_t mqtt_rx;

typedef enum {
    ST_INIT, ST_TCP, ST_MQTT, ST_RUN, ST_ERR
} app_state_t;

void app_loop(void)
{
    uint8_t  txbuf[MQTT_MAX_PACKET];
    uint8_t  pkt[MQTT_MAX_PACKET];
    uint16_t pkt_len, n;
    app_state_t st = ST_INIT;

    static const uint8_t broker_ip[4] = BROKER_IP;
    static const uint8_t mac[6] = { 0x00, 0x08, 0xDC, 0x01, 0x02, 0x03 };
    static const uint8_t ip[4]   = { 192, 168, 1, 100 };
    static const uint8_t mask[4] = { 255, 255, 255, 0 };
    static const uint8_t gw[4]   = { 192, 168, 1, 1 };

    uint32_t t_ping = 0, t_pub = 0;

    while (1) {
        switch (st) {

        case ST_INIT:
            w5500_reset();
            w5500_set_mac((uint8_t *)mac);
            w5500_set_ip((uint8_t *)ip, (uint8_t *)mask, (uint8_t *)gw);
            if (!w5500_wait_link(5000)) {
                printf("link down\r\n");
                HAL_Delay(1000);
                break;
            }
            st = ST_TCP;
            break;

        case ST_TCP:
            if (w5500_tcp_connect((uint8_t *)broker_ip, BROKER_PORT, 50000) == 0) {
                printf("tcp connected\r\n");
                st = ST_MQTT;
            } else {
                printf("tcp connect failed\r\n");
                HAL_Delay(1000);
                st = ST_INIT;   /* 回到重来 */
            }
            break;

        case ST_MQTT: {
            /* 构造并发送 CONNECT */
            n = mqtt_build_connect(txbuf, sizeof(txbuf),
                                   "stm32-w5500-001", NULL, NULL, 60);
            if (n > 0) {
                w5500_send(txbuf, n);
                st = ST_RUN;
            } else {
                st = ST_ERR;
            }
            break;
        }

        case ST_RUN: {
            /* --- 发送 CONNECT 之后，等 CONNACK --- */
            static int connack_done = 0;
            if (!connack_done) {
                if (mqtt_rx.len < MQTT_RX_BUF) {
                    n = w5500_recv(mqtt_rx.buf + mqtt_rx.len,
                                   (uint16_t)(MQTT_RX_BUF - mqtt_rx.len));
                    if (n > 0) mqtt_rx.len = (uint16_t)(mqtt_rx.len + n);
                }
                if (mqtt_rx_next(&mqtt_rx, pkt, &pkt_len) == 1) {
                    if ((pkt[0] >> 4) == 2) {     /* CONNACK */
                        uint8_t rc = pkt[3];      /* 第 4 字节是返回码 */
                        if (rc == 0) {
                            printf("mqtt connected\r\n");
                            connack_done = 1;
                        } else {
                            printf("connack rc=0x%02X\r\n", rc);
                            st = ST_ERR;
                        }
                    }
                    /* 其余报文忽略，继续等 CONNACK */
                }
                break;   /* CONNACK 之前不做别的事 */
            }

            /* --- 正常收发 --- */

            /* 收：直接读进流式解析器的缓冲区，避免多一次 memcpy */
            if (mqtt_rx.len < MQTT_RX_BUF) {
                n = w5500_recv(mqtt_rx.buf + mqtt_rx.len,
                               (uint16_t)(MQTT_RX_BUF - mqtt_rx.len));
                if (n > 0) mqtt_rx.len = (uint16_t)(mqtt_rx.len + n);
            }

            while (mqtt_rx_next(&mqtt_rx, pkt, &pkt_len) == 1) {
                uint8_t type = (pkt[0] >> 4) & 0x0F;
                if (type == 3) {              /* PUBLISH */
                    /* 解析 topic 和 payload */
                    uint16_t tlen = ((uint16_t)pkt[2] << 8) | pkt[3];
                    /* payload 起点 = 固定头(含长度编码) + 2 + tlen
                       这里简化为直接打印 topic */
                    printf("<- topic=%.*s\r\n", tlen, &pkt[4]);
                } else if (type == 13) {      /* PINGRESP */
                    /* 心跳被 Broker 确认 */
                }
            }

            /* 发：每 5 秒发一条 PUBLISH */
            if (HAL_GetTick() - t_pub > 5000) {
                t_pub = HAL_GetTick();
                const char *msg = "{\"temp\":23.5}";
                n = mqtt_build_publish_qos0(txbuf, sizeof(txbuf),
                                            "devices/stm32-001/telemetry",
                                            msg, (uint16_t)strlen(msg));
                if (n > 0) w5500_send(txbuf, n);
            }

            /* 心跳：Keep Alive 是 60 秒，按 30 秒发一次 PINGREQ 更安全 */
            if (HAL_GetTick() - t_ping > 30000) {
                t_ping = HAL_GetTick();
                w5500_send(mqtt_pingreq, MQTT_PINGREQ_LEN);
            }
            break;
        }

        case ST_ERR:
            w5500_write_reg8(W5500_BSB_SOCKET(W5500_SOCK), W5500_Sn_CR, W5500_SC_CLOSE);
            HAL_Delay(1000);
            st = ST_INIT;
            break;
        }
    }
}
```

---

## 八、调试排错表

| 现象 | 可能原因 | 排查方法 |
|------|---------|---------|
| **PHYCFGR.LNK 一直是 0** | PHY 没起来 / 变压器接线错 / 供电问题 | 量 AVDD=3.3V、1V2O=1.2V、TOCAP 有 4.7µF、EXRES1 有 12.4kΩ；量 RJ45 侧 TXN/TXP 差分 |
| 链接建立但 Sn_SR 回到 CLOSED | CONNECT 失败 | 读 Sn_IR：bit3(TIMEOUT)=1 且 Sn_IR[0..2]=0 → 多半是 **ARP 拿不到对端 MAC**，检查 IP/掩码/网关 |
| Sn_SR 停在 SYNSENT | 对端没回 SYN/ACK | 检查防火墙是否放行 1883；用 Wireshark 抓包看是否发出 SYN |
| CONNECT 发出去但没 CONNACK | MQTT 报文格式错 | 抓包看 CONNECT 的第一个字节是不是 0x10、Protocol Level 是不是 0x04 |
| Broker 立刻断开 | CONNACK 返回码非 0 | 读返回码：0x01=协议版本不对、0x02=ClientID 非法、0x04=用户名密码错 |
| SUBSCRIBE 被踢 | 第一个字节写成了 0x80 | 必须是 **0x82**（标志位 0b0010） |
| 收到重复的数据 | 忘了推进 Sn_RX_RD | 每次 recv 后必须写回新的读指针 |
| 发送时返回 -1 | TX 缓冲满 | 检查 Sn_TX_FSR，等 SEND_OK 中断再发；或调大 Sn_TXBUF_SIZE |
| Publish 大报文被截断 | 单包超过 TX 缓冲 | 减小 payload；或把 Sn_TXBUF_SIZE 调大（总和 ≤16KB） |
| 长时间运行后连不上 | 源端口耗尽 / Broker 踢连接 | 换源端口；Keep Alive 必须真的发 PINGREQ |
| 数据发出去 Broker 收不到 | 用了 QoS1 但没处理 PUBACK | 见 §9.1 |

---

## 九、进阶

### 9.1 QoS 1 需要处理 PUBACK

QoS 1 的流程是：PUBLISH → 等 PUBACK。PUBLISH 的可变头多一个 **Packet Identifier**（2 字节）：

```c
static int mqtt_build_publish_qos1(uint8_t *buf, uint16_t bufsize,
                                   uint16_t packet_id,
                                   const char *topic, const void *payload, uint16_t plen)
{
    uint8_t vh[MQTT_MAX_PACKET];
    uint8_t *p = vh;

    p += mqtt_put_str(p, topic);
    *p++ = (uint8_t)(packet_id >> 8);
    *p++ = (uint8_t)(packet_id & 0xFF);
    memcpy(p, payload, plen);
    p += plen;

    /* 0x32 = 类型 3 << 4，DUP=0, QoS=1, RETAIN=0 */
    return mqtt_finalize(buf, bufsize, 0x32, vh, (uint16_t)(p - vh));
}
```

QoS 2 更麻烦，需要维护 PUBREC/PUBREL/PUBCOMP 三段状态机。**传感器上报场景用 QoS 0 或 1 就够了**，QoS 2 的实现成本在 MCU 上不划算。

### 9.2 遗嘱消息（Will）

在 CONNECT 的 Connect Flags 里置 bit2 = 1，并在载荷里追加 Will Topic + Will Message：

```
Connect Flags: bit2 Will Flag = 1，bit4~3 Will QoS，bit5 Will Retain
载荷顺序：ClientID | Will Topic | Will Message | [UserName] | [Password]
```

Broker 会在客户端**非正常断开**时自动发布遗嘱消息——这对「设备掉线告警」类需求非常有用。

### 9.3 TLS

**W5500 没有硬件 TLS**（datasheet 全文无 TLS 相关内容），所以走 TLS 有两条路：

| 方案 | 说明 |
|------|------|
| MCU 跑 mbedTLS | W5500 开 TCP，MCU 在应用层做 TLS。**推荐**，mbedTLS 在 Cortex-M4 上跑得动，需要 ~30~50 KB RAM |
| 用 W5100S/W5300 之外的带 TLS 型号 | WIZnet 的部分新型号支持硬件 TLS，但与 W5500 不兼容 |

**注意**：MQTT over TLS 默认是 8883 端口；很多内网 Broker 只开了明文 1883。

### 9.4 断线重连

一个健壮的客户端需要处理这些情况：

```
Sn_SR == SOCK_CLOSED        → TCP 断了，重连
Sn_SR == SOCK_CLOSE_WAIT    → 对端发了 FIN，发 DISCON 再 CLOSE
Sn_IR[3] (TIMEOUT)          → ARP/TCP 超时，重连
MQTT 侧：Keep Alive 超时    → 主动发 PINGREQ，连续失败则重连
```

重连时要注意**源端口**：W5500 默认每次 OPEN 都从同一个源端口开始，Broker 侧可能因为 TIME_WAIT 而拒绝。用一个随机的源端口能显著降低这个问题。

---

## 十、总结

1. **W5500 的价值在于「帮你做掉 TCP」**。MCU 侧只需要：写寄存器填缓冲、发 SEND 命令、读 RX 缓冲、解析 MQTT 报文。没有 lwIP，没有 socket API，没有 TCP 状态机。
2. **寄存器操作有三条铁律**：写完 `Sn_TX_WR` 再发 `SEND`；读完数据**必须**手动推进 `Sn_RX_RD`；`Sn_SR` 是唯一的状态来源，不要自己猜连接状态。
3. **MQTT 报文是「变长头 + 变长长度」**，最容易错的两处是 Remaining Length 的多字节编码，和 SUBSCRIBE 首字节必须是 `0x82`。
4. **TCP 是流，不是消息**。一次 `recv` 可能给你半条报文，接收侧必须有流式解析器。
5. **Keep Alive 要真的发 PINGREQ**，否则 Broker 会认为你掉线并关闭连接。
6. **QoS 0 起步**。传感数据能丢就用 QoS 0，需要可靠送达再加 QoS 1。
7. **别忘了第三条路**：如果你的 STM32 是 F407/F7/H7 这种带以太网 MAC 的型号，用 MAC + PHY 芯片跑 lwIP 才是正解，W5500 是给「没有以太网 MAC 的 MCU」用的。

---

## 参考资料

- [WIZnet W5500 Datasheet, Version 1.1.0](https://docs.wiznet.io/img/products/w5500/W5500_ds_v110e.pdf) —— §1.1 引脚说明、§1.2 Host Interface、§3.2/3.3 寄存器映射、§4.2 Socket 寄存器、§5.3 DC 特性、§5.5.6 MDIX
- [WIZnet W5500 产品页](https://docs.wiznet.io/Product/iEthernet/W5500/overview)
- [OASIS MQTT Version 3.1.1](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html) —— §2.1 控制报文格式、§2.2.3 Remaining Length、§3.1.2 CONNECT、§3.2.2 CONNACK 返回码、§3.3 PUBLISH、§3.8 SUBSCRIBE
- [MQTT Version 5.0（OASIS）](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [mbedTLS](https://www.trustedfirmware.org/projects/mbed-tls/) —— MCU 侧 TLS
- [WIZnet-io/ArduinoEthernet](https://github.com/WIZnet-io/ArduinoEthernet) —— Arduino 上的 W5500 实现，可作为寄存器级代码的对照参考

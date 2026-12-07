---
title: USB 麦克风原理：从 MEMS 换能到 UAC 描述符全解
createTime: 2026/12/07 10:00:00
permalink: /blog/usb-microphone-principles/
tags:
  - USB
  - 音频
  - UAC
  - MEMS
  - 嵌入式
categories:
  - 音视频
---

## 概述

市面上的「USB 麦克风」看起来只是一个插在电脑上的塑料棒，但拆开之后你会发现它是一条完整的**声学 → 模拟 → 数字 → USB** 链路：

```
┌────────────┐   ┌──────────────┐   ┌───────────────┐   ┌─────────────┐   ┌──────────┐
│  声学换能器  │──▶│   模拟前端     │──▶│  编解码 / USB  │──▶│  USB 设备    │──▶│  主机    │
│ MEMS / 驻极体│   │ 幻象供电 / 前放 │   │ 控制器 / 抖动  │   │  控制器      │   │  ALSA 等  │
└────────────┘   └──────────────┘   └───────────────┘   └─────────────┘   └──────────┘
     声压→电容        放大/滤波/增益        模拟→数字          打包/等时传输       解码/混音
```

本文沿着这条链路逐段拆解，重点放在**最体现「原理」的两段**：USB 上的等时传输如何保证音频不丢帧，以及 USB Audio Class（UAC）如何用一组描述符把「我是一个麦克风、支持 48kHz/16bit、每帧发 96 字节」这件事告诉操作系统。

```mermaid
graph LR
    A["声压"] --> B["换能器<br/>MEMS / 驻极体"]
    B --> C["模拟前端<br/>幻象供电 / 前放 / PGA"]
    C --> D["ADC 或<br/>PDM → 抽取滤波"]
    D --> E["USB 设备控制器<br/>等时端点打包"]
    E --> F["主机<br/>ALSA / WASAPI / CoreAudio"]
    C -.->|"UAC 控制请求"| E
```

> 规范版本说明：USB-IF 文档库当前公开的最新版为 **USB Device Class Definition for Audio Devices Release 4.0**（2026-12-01，含至 2026-11 的 ECN）；**Release 2.0**（含至 2026-09-14 的勘误与 ECN）仍是最广泛实现的基线；**Release 1.0**（Basic Audio Devices）为最早期版本；面向 USB 3.x 的 **Release 3.0** 主要在会员区发布。

## 一、声学换能：驻极体与 MEMS

### 1.1 驻极体电容麦克风（Electret Condenser Microphone）

结构上是一个「永久带电的电容」：

```
        声压
          ↓
   ┌──────────────┐
   │   金属膜片     │  ← 可动电极
   ├──────┬───────┤
   │ 绝缘间隙  │      驻极体（永久磁化背极）
   ├──────┴───────┤
   │   底座/PCB    │
   └──────────────┘
        恒流源充电 → 电压变化
```

声压推动膜片，电容随之变化，配合 FET 放大器和恒流源，把电容变化转成电压输出。

| 参数 | 典型值 |
|------|--------|
| 灵敏度 | 5 mV/Pa（约 −26 dBV/Pa） |
| 偏置电压 | 1.5 V ~ 5 V（由麦克风内部 FET 需要） |
| 等效噪声 | 20 ~ 25 dBA（好的动圈/驻极体） |
| 输出阻抗 | > 100 kΩ（必须配高输入阻抗前放） |
| 频率响应 | 20 Hz ~ 20 kHz |

驻极体麦克风是**模拟输出**，必须接外部 ADC。它至今仍是**电容式（真电容）麦克风**的默认选择。

### 1.2 MEMS 麦克风

MEMS（微机电系统）麦克风把硅膜片和 CMOS  ASIC 封装在同一个die 里，输出可以是**模拟**、**PDM 数字**或 **I²S 数字**。

以常见的 Infineon IM69D130 为例：

| 参数 | 典型值 |
|------|--------|
| 信噪比 | 69 dB |
| 灵敏度 | −26 dBFS/Pa |
| 输出 | 模拟 / PDM / I²S 可选 |
| 供电 | 1.62 V ~ 3.6 V |

相比驻极体，MEMS 的优势是**一致性好、抗机械振动、无需偏置电压、可直接输出数字流**。劣势是低频延伸和高声压级（最大声压级 SPL）通常不如传统电容式。

> 数字接口麦克风正在快速替代模拟接口：整机 BOM 更少（省掉 ADC），且 PDM 天然抗时钟抖动（见 1.3）。

### 1.3 PDM：把模拟世界塞进 1 bit

PDM（Pulse Density Modulation）用 1 bit 的 0/1 序列表示模拟信号，密度即瞬时电压。麦克风内部用 Σ-Δ 调制器以远高于音频的速率采样：

```
 模拟信号
    │
    ▼
 ┌─────────┐   过采样 64×      ┌──────────┐   抽取滤波       ┌────────┐
 │ Σ-Δ 调制 │──────────────────▶│ PDM 位流  │────────────────▶│ PCM 流  │
 └─────────┘   3.072 MHz       └──────────┘   降 64×         └────────┘
               (48kHz × 64)                       抽出 48kHz PCM
```

关键数字：48 kHz 采样率下，PDM 时钟是 **3.072 MHz**（48k × 64）。

PDM 的两个工程要点：

1. **必须做高通滤波**：Σ-Δ 的量化噪声在低频累积，麦克风 datasheet 里通常要求在 PDM 域串一个高通（典型 20 Hz ~ 100 Hz 的 1 阶或 2 阶）。
2. **抽滤波必须在主控侧做**：从 3.072 MHz 降到 48 kHz 需要级联 CIC/FIR 抽取滤波器。这是 ESP32-S3、STM32、GD32 等 MCU 上做 USB 麦克风时最主要的一笔软件开销。

### 1.4 I²S

I²S 是成熟的同步数字音频接口，三根线：

| 信号 | 方向 | 说明 |
|------|------|------|
| SCK (BCK) | 主 → 从 | 位时钟，采样率的倍数 |
| WS | 主 → 从 | 声道选择（左/右） |
| SD | 双向 | 数据 |

典型配置：MCLK = 256 × Fs（16 bit）或 384 × Fs（24 bit）。ESP-IDF 的 `i2s_usb` 示例即采用 256（16 bit）/ 384（24 bit）的 MCLK 倍频。

## 二、模拟前端：幻象电源与低噪声前放

### 2.1 48V 幻象电源

专业电容式麦克风需要 48V 供电（幻象电源，Phantom Power）。标准做法是：

```
        +48V (来自声卡/调音台)
          │
     ┌────┴────┐
     │ 100kΩ   │ 100kΩ
     └────┬────┘
          ├────┬──── 2 × 2.2µF 隔直电容 → 音频输出
          │    │
        GND   GND

  麦克风内部：pin2/pin3 各串 6.8kΩ 到地
  → 音频输入的直流偏置 = 48V × 6.8k / (100k + 6.8k) ≈ 3.06 V
```

两个 100kΩ 电阻把幻象电压降压，同时**限制故障电流**（麦克风短路时也不会烧毁功放）；两枚电容把 48V 直流完全隔离，只让音频信号通过。

注意：**驻极体麦克风不需要幻象电源**，它自带偏置。幻象电源主要服务于电容式（Condenser）麦克风。很多 USB 麦克风同时提供 XLR（需要 48V）和 USB（不需要）两种接口，所以只有走 XLR 时才涉及幻象供电。

### 2.2 低噪声前置放大器

麦克风输出只有几毫伏，前放负责提供 20~40 dB 增益，同时不能引入可闻噪声。

| 器件 | 噪声密度 | 特点 |
|------|---------|------|
| OPA1652 | 1.8 nV/√Hz | 音频级，±18V |
| TL071/TL072 | 18 nV/√Hz | 经典 JFET 运放，廉价 |
| NJM4552 | 8 nV/√Hz | 精密 JFET |

前放还要做**高通滤波**去掉低频隆隆声（Rumble），典型 `R = 100 kΩ, C = 0.1 µF → fc ≈ 15.9 Hz`；以及 **PGA/AGC** 让用户能调节输入增益而不改变输出电平。

平衡输出（XLR pin2 / pin3 / pin1 地）能抵消共模干扰，是专业场景的硬性要求。

## 三、编解码芯片选型

USB 麦克风的「一颗芯片」通常把 ADC、DAC、USB 控制器和模拟前端集成在一起。

| 型号 | 厂商 | 特点 | 备注 |
|------|------|------|------|
| **PCM2902** | TI | 立体声 USB 1.1 CODEC，2×ADC / 2×DAC | 经典方案，HID 控制接口，48 kHz 封顶 |
| PCM2903 / PCM2912 | TI | 同系列升级版本 | 更常见的 USB 麦克风主料 |
| PCM2702 / PCM2706 | TI | 单声道/立体声，集成 PLL | 廉价 USB 麦克风常用 |
| CS4398 / CS4213 | Cirrus Logic | 多通道 DAC，监听级音质 | 偏高端 |
| XMC1400 | Infineon | 面向 USB Audio 2.0 的 SoC | 车载/专业 |
| ES8311 | Everest | 单声道 ADC/DAC | MCU 外挂 codec，配合 USB 控制器 |

以 TI PCM2902 为例，官方给出的定位是：**Stereo USB1.1 CODEC with line-out and S/PDIF I/O, Bus-powered (HID Interface)**——2 路 ADC、2 路 DAC、最高 48 kHz、控制走 HID。

> 这暴露了一个有趣的事实：**音频数据走等时端点，而音量/静音控制走 HID**。所以 USB 麦克风的「旋钮」实际上是 HID 设备，主机把它识别成一个 HID 音频控制接口，而不是 UAC 里的 Feature Unit。

## 四、USB 传输层：等时传输与带宽账本

### 4.1 为什么必须是等时传输

USB 有四种传输类型：

| 类型 | 用途 | 保证 |
|------|------|------|
| 控制 Control | 枚举、类请求 | 必达 |
| 批量 Bulk | U 盘、打印机 | 尽力而为 |
| 中断 Interrupt | 键盘、HID | 周期性轮询，1~255 ms |
| **等时 Isochronous** | **音频、视频** | **周期性、带宽预留、不重传** |

音频流不允许重传（重传一帧音频比丢一帧更糟——会有咔哒声），也不能用 Bulk（没有带宽保证）。所以 UAC 规定音频端点必须是**等时端点**：每 1 ms 帧（Full-Speed）发送一个包，丢了就丢了。

### 4.2 带宽账本

USB 2.0 Full-Speed 每帧是 1 ms，每帧最多 1024 字节，其中**最多 80% 预留给等时传输**（其余给控制、中断、批量）：

```
每帧等时可用字节 = 1024 × 80% ≈ 819 字节
```

单声道 48 kHz / 16 bit 的音频码率：

```
48000 样本/秒 × 16 bit × 1 声道 = 768 000 bit/s = 96 000 byte/s
每个 1 ms 帧 = 96 字节
```

多声道对照：

| 格式 | 码率 | 每帧字节 | 占 819 字节预算 |
|------|------|---------|---------------|
| 48k/16bit/1ch | 768 kb/s | 96 | 12% |
| 48k/16bit/2ch | 1.536 Mb/s | 192 | 23% |
| 48k/24bit/2ch | 2.304 Mb/s | 288 | 35% |
| 96k/24bit/2ch | 4.608 Mb/s | 576 | 70% |
| 192k/24bit/2ch | 9.216 Mb/s | 1152 | **超预算** |

最后一行是关键结论：**Full-Speed 设备做不了 192 kHz/24bit 立体声**。想要高采样率就必须上 High-Speed（USB 3.x），HS 每帧 125 µs（8 帧/毫秒），预算宽松得多。

### 4.3 端点描述符

等时端点的 `bmAttributes` 里同时编码了传输类型和同步类型。UAC 2.0 规范 §4.10.1.1「Standard AS Isochronous Audio Data Endpoint Descriptor」给出的位定义：

```
bmAttributes:
  D1..0  Transfer Type     01 = Isochronous
  D3..2  Synchronization Type
         01 = Asynchronous
         10 = Adaptive
         11 = Synchronous
  D5..4  Usage Type
         00 = Data endpoint
         10 = Implicit feedback Data endpoint
```

## 五、UAC 协议：描述符全解

### 5.1 三个接口

一个 USB 音频设备由三个逻辑接口组成：

| 接口 | 名称 | 职责 |
|------|------|------|
| AC | Audio Control | 拓扑描述、音量/静音/采样率控制 |
| AS | Audio Streaming | 真正的音频数据流（等时端点） |
| MS | MIDI Streaming | MIDI（麦克风基本用不到） |

### 5.2 描述符树

以一个 UAC 2.0 的 USB 麦克风为例：

```
Configuration Descriptor
├── Interface 0: Audio Control (bInterfaceClass = 0x01, 0x02, 0x03)
│   ├── AC Header (bDescriptorSubtype = 0x01)      ← 拓扑总入口
│   ├── AC Feature Unit (0x06)                       ← 音量 / 静音
│   ├── AC Input Terminal (0x02)                     ← 麦克风本体
│   │     wTerminalType = 0x0201 (Microphone Terminal Type)
│   ├── AC Input Terminal (0x02)                     ← USB 端点
│   │     wTerminalType = 0x0101 (USB Streaming Terminal Type)
│   └── AC Clock Source (0x0A)                       ← UAC2 新增：采样时钟
├── Interface 1: Audio Streaming (bAlternateSetting 0/1/2…)
│   ├── AS Interface (0x01)
│   ├── AS Format Type I (0x02)                      ← PCM 格式
│   │   └── SAMPLE_RATE (0x0A)                      ← 采样率控制
│   └── Isochronous IN Endpoint
└── Interface 2: HID (0x03)                          ← 旋钮 / 静音键
```

UAC 1.0 与 2.0 的核心差异：

| 维度 | UAC 1.0 | UAC 2.0 |
|------|---------|---------|
| 采样率控制位置 | Input Terminal 的 `bmaControls` | 独立的 **Clock Source** 实体 |
| 时钟模型 | 隐含在 Terminal Type 中 | 显式的时钟域 / Clock Source / Clock Multiplier |
| 高速支持 | 仅 Full-Speed | 完整 High-Speed 支持，通道数/采样率/位深大幅提升 |
| 状态通知 | 无 | 中断端点上报时钟变化、状态位 |
| 多时钟域 | 不支持 | 支持 |

UAC 2.0 的 Clock Source 描述符（§4.7.2.1）：

```
bLength          = 8
bDescriptorType  = CS_INTERFACE (0x24)
bDescriptorSubtype = CLOCK_SOURCE (0x0A)
bClockID         = 唯一 ID
bmAttributes:
    D1..0  Clock Type
           00 = External Clock
           01 = Internal fixed Clock
           10 = Internal variable Clock
           11 = Internal programmable Clock
    D2     Clock synchronized to SOF
bmControls:
    D1..0  Clock Frequency Control
    D3..2  Clock Validity Control
```

### 5.3 终端类型

规范里出现的终端类型值（取自 UAC 1.0 规范正文）：

| 值 | 含义 |
|----|------|
| 0x0101 | USB Streaming Terminal Type（代表 USB 端点的那一侧） |
| 0x0201 | Microphone Terminal Type（麦克风本体） |
| 0x0302 | Headphones Terminal Type |

> UAC 2.0 规范 §4.7.2.4 / §4.7.2.5 明确写道：「A complete list of Terminal Type codes is provided in a separate document, **USB Audio Terminal Types** that is considered part of this specification.」完整码表在独立文档中，需要查阅该文档。

## 六、时钟：三种同步类型

声学采样是连续时间，USB 是离散帧。两者对齐不上就会「爆音」（buffer underrun/overrun）。UAC 2.0 §3.11 定义了三种同步类型：

| 类型 | 行为 | 典型设备 |
|------|------|---------|
| **Asynchronous** | 数据速率锁定到 USB 域之外的时钟或自由运行的内部时钟，**无法**对齐到 SOF | 独立时钟的高保真设备 |
| **Synchronous** | 采样时钟锁定到 1 ms 的 SOF tick（HS 可选 125 µs 微帧 SOF） | 与 USB 时钟同源 |
| **Adaptive** | 在工作范围内以任意速率收发，内部机制把自然速率「拉」到接口要求的速率 | **绝大多数 USB 麦克风** |

### 6.1 Adaptive 怎么「拉」

自适应端点的本质是：**设备端用一个小小的 FIFO 缓冲区吸收速率差**。

```
音频时钟 48kHz                USB 帧 1ms
      │                             │
      ▼                             ▼
 ┌─────────┐  数据不足→补静音/重复   ┌──────────┐
 │  抽取滤波 │                       │ USB 端点  │
 │  + FIFO  │── 每帧固定 96 字节 ───▶│ 打包发送  │
 └─────────┘  数据过多→丢样本/抖动  └──────────┘
```

所以 USB 麦克风上的「爆音」通常只有两种成因：

1. **FIFO 欠载/过载**：主控算错采样率、时钟漂移过大，导致缓冲被抽干。
2. **音频时钟与 USB 帧拍频**：若两者频率接近但不同相位，缓冲水位会周期性地忽高忽低，听起来像缓慢起伏的「哇哇」声。

### 6.2 反馈端点

Adaptive 源端点和 Asynchronous 汇端点需要显式同步机制，这就是 **Isochronous Feedback Endpoint**（UAC 2.0 §3.16.2.2）：

设备通过一个中断 IN 端点，把自己当前实际消耗/产生的采样率反馈给主机，主机据此调整软件侧的 buffer 大小。

反馈值的格式遵循 USB 规范 §5.12.4.2，典型是 16.16 定点数表示每 1 ms 帧的样本数。

对**麦克风**（数据源）来说，常见做法是用 **Asynchronous** 端点 + 反馈端点，设备作为时钟主控。

### 6.3 一个具体的换算

XMOS lib_xua 文档给出的换算很直观：

> High-speed USB frames are sent at 8 kHz. For a 48 kHz sample frequency, this means each packet typically contains six samples per channel. If the audio clock drifts faster than the host, the device may input/output seven samples; if slower, it may input/output five samples.

也就是 HS 下每 125 µs 帧携带 6 个样本，设备时钟快了就送 7 个、慢了送 5 个——这就是 Adaptive 端点的调节余量。

## 七、主机侧：枚举与驱动

### 7.1 Linux

```
$ lsusb
Bus 001 Device 014: ID 0c45:6715 Microdia Technology, Inc. 
$ arecord -l
**** List of CAPTURE Hardware Devices ****
card 1: USB [USB Audio]
  Subdevice 1: subdevice #1
$ arecord -D hw:1,0 -f S16_LE -r 48000 -c 1 -d 5 out.wav
$ arecord -D hw:1,0 --dump-hw-params     # 查看实际协商到的采样率/格式
```

内核由 `snd-usb-audio` 驱动，它会解析 UAC 描述符并自动创建 `pcmC0D0p`（播放）和 `pcmC0D0c`（录音）。

### 7.2 Windows / macOS

- Windows：`USBAudio.sys` + WASAPI（`IAudioClient`），驱动模型是「设备类驱动 + 音频驱动」
- macOS：CoreAudio，Aggregate Device 可把 USB 麦克风 + 声卡合并成一个输入设备

### 7.3 采样率不匹配是重灾区

USB 麦克风通常只支持有限几档采样率（44.1k / 48k / 96k）。如果应用请求 32 kHz 或 22050 Hz，驱动会做**重采样**，带来：

- 额外的 CPU 开销
- 额外的延迟
- 轻微的音质劣化（尤其在低采样率上）

实测时务必用 `--dump-hw-params`（Linux）或 Audio MIDI Setup（macOS）确认**实际**生效的采样率，而不是看应用的设置值。

## 八、自己做一个 USB 麦克风

如果需要定制（多通道、低延迟、DSP 处理），主流 MCU 都能胜任：

| 平台 | USB 能力 | 备注 |
|------|---------|------|
| **ESP32-S3** | USB 2.0 Full-Speed OTG | TinyUSB 直接支持 UAC，官方有 `i2s_usb` 示例（麦克风 + 扬声器） |
| **RP2040** | USB 1.1 Full-Speed | PIO 硬件可软 I²S，Audio Injector 等社区方案成熟 |
| **STM32F4/F7/H7** | USB OTG FS/HS | CubeMX 可生成 UAC 描述符 |
| **GD32F3/F4** | USB OTG FS | 国产替代路线，USB Device 支持成熟 |
| **XMOS xCORE** | USB 2.0 HS | 高端方案，lib_xua 提供完整 UAC 1.0/2.0 协议栈 |

ESP-IDF 官方的 `i2s_usb` 示例已经跑通了完整链路：

```c
i2s_std_config_t std_cfg = {
    .clk_cfg = I2S_STD_CLK_DEFAULT_CONFIG(EXAMPLE_AUDIO_SAMPLE_RATE),
    .slot_cfg = I2S_STD_PHILIPS_SLOT_DEFAULT_CONFIG(EXAMPLE_AUDIO_BIT_WIDTH, I2S_SLOT_MODE_MONO),
    .gpio_cfg = {
        .mclk = EXAMPLE_I2S_MCK_IO,
        .bclk = EXAMPLE_I2S_BCK_IO,
        .ws   = EXAMPLE_I2S_WS_IO,
        .din  = EXAMPLE_I2S_DI_IO,
    },
};
/* MCLK 倍频：16 bit 用 256，24 bit 用 384 */
std_cfg.clk_cfg.mclk_multiple = EXAMPLE_CODEC_MCLK_MULTIPLE;
```

示例还演示了 **dynamic rate tuning**：当 USB 侧的期望速率与 I²S 侧实际速率有偏差时，动态微调 I²S 时钟去匹配 UAC 速率。ESP-IDF 的注释里也提醒了副作用——「dynamic rate tuning might cause plosive sounds while changing the rate」，所以最好在播放/录音暂停时再做调整。

## 九、常见故障排查

| 现象 | 可能原因 | 排查手段 |
|------|---------|---------|
| 录音里有规律「咔哒」声 | 采样率不匹配 / FIFO 欠载 | `arecord --dump-hw-params` 确认实际采样率 |
| 底噪大、嘶嘶声 | 前放噪声大、增益过高、屏蔽差 | 换短屏蔽线、检查接地、降低增益 |
| 波形削顶失真 | 输入电平超过 ADC 满量程 | 降输入增益或加 AGC |
| 只有单声道有信号 | 描述符里 `bNrChannels` 写错 | `lsusb -v` 看 AudioStreaming 描述符 |
| 采样率选项里没有 44.1k | 端点只声明了部分速率 | `lsusb -v` 看 SAMPLE_RATE 描述符 |
| 麦克风不被识别 | 描述符错误 / 供电不足 | `dmesg \| grep -i usb` |
| 延迟明显偏大 | 驱动缓冲 + 主机缓冲叠加 | 调 ALSA `period size` 与 `latency` |

常用诊断命令：

```bash
lsusb -v -d 0c45:6715     # 完整描述符转储
arecord -l                   # 列出录音设备
arecord -D hw:1,0 --dump-hw-params
aplay -l                     # 列出播放设备
```

## 十、选型速查表

| 需求 | 建议 |
|------|------|
| 会议 / 直播，够用即可 | USB 麦克风 + 内置 DSP 降噪，UAC 1.0，48k/16bit |
| 需要高保真、无 DSP 失真 | 模拟麦克风 + 独立 ADC + UAC 2.0，绕过任何压缩/降噪 |
| 多通道阵列 | UAC 2.0 HS，多个 AS 接口（每个 cluster 一个端点） |
| 需要自定义 DSP（降噪/AEC/AGC） | MCU 方案（ESP32-S3 / STM32 / GD32）+ 自建 UAC 描述符 |
| 需要超低延迟 | Asynchronous 端点 + 反馈端点，主机侧调小 buffer |
| 需要 > 48kHz 多声道 | 必须 USB 3.0 High-Speed |

## 总结

1. **USB 麦克风的物理本质**是「换能器 + 模拟前端 + ADC + USB 控制器」，MEMS + PDM 是当前最省 BOM 的路线。
2. **等时传输**用「每帧一个包、带宽预留、不重传」保证音频连续性，但也决定了 Full-Speed 设备的采样率/位深上限。
3. **UAC 描述符**是 USB 麦克风的「说明书」：AC 接口描述拓扑与控制，AS 接口描述数据格式与采样率，端点描述符的 `bmAttributes` 决定同步语义。
4. **时钟同步**是音质的关键：Adaptive 靠内部 FIFO 吸收速率差，Asynchronous 靠反馈端点把实际速率告诉主机。
5. **动手路线**：ESP32-S3 的 TinyUSB 官方示例是最短路径；追求专业级则看 XMOS lib_xua。

## 参考资料

- [USB-IF Document Library](https://www.usb.org/documents)（Audio Devices Release 4.0 / 2.0 / 1.0）
- USB Device Class Definition for Audio Devices, Release 2.0（September 2026）§3.11 Audio Synchronization Types、§4.7.2 Clock Source Descriptor、§5.4.1.3 Endpoint Descriptor
- USB Audio Device Class Specification for Basic Audio Devices（Release 1.0）
- [XMOS lib_xua 文档](https://github.com/xmos/lib_xua)
- [ESP-IDF `i2s_usb` 示例](https://github.com/espressif/esp-idf/tree/master/examples/peripherals/i2s/i2s_advance/i2s_usb)
- [TI PCM2902 产品页](https://www.ti.com/product/PCM2902)
- Linux 内核 `sound/usb/`（`snd-usb-audio` 驱动）

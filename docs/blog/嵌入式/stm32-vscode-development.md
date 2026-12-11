---
title: 如何用 VS Code 开发 STM32 单片机：Windows / macOS 全平台方案对照
createTime: 2026/12/11 08:30:00
permalink: /blog/stm32-vscode-development/
tags:
  - STM32
  - VSCode
  - 嵌入式
  - Cortex-Debug
  - EIDE
  - macOS
categories:
  - 嵌入式
---

## 概述

过去做 STM32 开发，标配是 **Keil MDK** 或 **IAR**——闭源、吃授权、Windows 独占。Keil 或许能跑在 Wine 上，但那已经不是「在 macOS 上开发」了。

2024 年起，ST 亲自下场做了官方的 VS Code 扩展，局面彻底变了。现在在 VS Code 上做 STM32，有四条能走通的路：

| 路线 | 工具链 | 平台 | 适合谁 |
|------|--------|------|--------|
| **① ST 官方扩展** | Bundle Manager 托管的 CLI + CMake | Win / macOS / Linux | 新项目、要图形化配外设、要官方支持 |
| **② EIDE** | 可选 GCC / IAR / Keil | Win / macOS / Linux | 国内团队、要复用 Keil/IAR 工程 |
| **③ Cortex-Debug** | arm-none-eabi-gdb + 任意 GDB Server | Win / macOS / Linux | 已经在用 STM32/ESP32，想平滑迁移 |
| **④ PlatformIO** | 社区平台 + 框架 | Win / macOS / Linux | 多平台统一管理、CI 友好 |

本文按这个顺序展开，最后给跨平台差异详解和组合建议。

另外还有一章专门讲 **[§八 让 AI 参与开发](#八、让-ai-参与开发-cli-mcp-skill)**——把「让 AI 直接写 STM32」这件事落到 CLI / MCP / Skill 三层上，包含四个能用的社区 MCP 实现、一个开源调试 Skill 的方法论拆解，以及自己写 Skill 的最小模板。

```
                              VS Code
                                 │
 ┌────────────────┴────────────────┴────────────────┴────────────────┐
 │                                                                      │
 路线 1            路线 2            路线 3            路线 4
 STM32CubeIDE      EIDE              Cortex-Debug      PlatformIO
 for VSCode                          │                 
 │                 │                 │                 │
 Bundle Manager    GCC/IAR/Keil      arm-none-eabi-gdb platform-ststm32
                   工具链                              + 框架库
 │                 │                 │                 │
 CMSIS-PACK DFP    工程配置          GDB Server        PlatformIO Core
 器件包            (.eide.json)      ST-LINK/J-Link/
                                     OpenOCD/pyOCD
 │                 │                 │                 │
 ST 自研 DAP
 (调试适配器)
 └────────────────┴────────────────┴────────────────┴────────────────┘
                                     │
                                 CMSIS-SVD（寄存器视图）
```

> **和 GD32 那篇的分工**：本站还有一篇[《如何用 VS Code 开发 GD32 单片机》](/blog/gd32-vscode-development/)，讲的是兆易创新的官方 DevSuite 路线。那篇的「路线三」和本文的「路线三」其实是同一套 Cortex-Debug 通用方案，**可以直接照搬那篇的 launch.json 配置**，只需要把 GDB Server 和 SVD 换成 GigaDevice 对应的。这是两篇文章刻意做的区分：**本文只讲 STM32，且只讲 ST 生态 + 跨平台差异**，不重复 Cortex-Debug 的通用基础。

---

## 一、路线一：ST 官方 —— STM32CubeIDE for Visual Studio Code

**扩展 ID**：`stmicroelectronics.stm32-vscode-extension`
**显示名**：STM32CubeIDE for Visual Studio Code
**当前版本**：v3.12.0（约 42.8 万次安装，2026-11 更新）

### 1.1 它已经不是「一个扩展」

v3.x 做过一次**架构重构**，拆成三个可以独立更新的积木：

| 积木 | 职责 | 你的体感 |
|------|------|---------|
| **GUI** | 扩展包本体，负责视图、配置、任务编排 | 装一次就够 |
| **CLI tools** | 真正的命令行工具链，由 **Bundle Manager** 下载 | **不再需要单独装 STM32CubeCLT** |
| **STM32 device support** | 器件数据，通过 **CMSIS-PACK DFP** 分发 | **出了新 MCU 不用重装工具链** |

这个设计的意义在于解决了老版本 STM32CubeCLT 的两个老大难：**包体巨大**（几个 GB）、**更新即全量替换**。现在 CLI 工具按 bundle 拆开，Bundle Manager 视图里可以单独下载、升级、激活。

### 1.2 Bundle Manager：工具链不再是一体包

装好扩展包后，侧边栏会出现 **Bundle Manager** 视图。在这里管理命令行工具：

- 需要哪几个 bundle 就下哪几个，不用一次装全
- bundle 可以按项目或全局激活
- `cube` CLI 命令可用——这是 ST 提供的命令行封装，长期看它才是自动化构建的正确入口

### 1.3 器件支持靠 CMSIS-PACK DFP

**这可能是 v3 最有价值的一个变化**：STM32 器件支持（寄存器定义、启动代码、Flash 算法、SVD）从 VS Code 扩展里**解耦**出来，改由标准的 **CMSIS-PACK** 机制分发。

带来两个直接好处：

1. **出了新 MCU（比如刚发布的 STM32U5 新系列），装个 DFP 就能用**，不用等 ST 重新发一版工具链
2. **和 Arm 生态其他工具链打通**——同一个 DFP 可以喂给 CubeIDE、EIDE、CubeCLT、甚至你自己写的 CMake 工程

### 1.4 手把手：从零搭一个能编译能调试的工程

**第 1 步：装扩展**

在 VS Code 扩展面板搜索 `STM32CubeIDE for Visual Studio Code`，装**扩展包**（pack）而不是单个扩展——扩展包会自动带上 CLI 工具管理和器件支持。

**第 2 步：装 CLI 工具**

打开侧边栏的 **Bundle Manager** 视图，按提示下载所需 bundle。

> **这一步可能失败**：Bundle Manager 需要访问 ST 的下载服务器，国内网络有时不稳定。失败时通常可以手动下载对应 bundle 放到本地再导入。

**第 3 步：装器件包（DFP）**

在 Bundle Manager 里找到 **CMSIS-PACK** 分类，安装你项目对应的 MCU 器件包。装完在器件列表里应该能看到你的芯片。

**第 4 步：创建工程**

扩展支持三种工程创建方式：

| 方式 | 说明 | 什么时候用 |
|------|------|-----------|
| **STM32CubeMX Project** | 从 CubeMX 的图形化配置生成工程，**集成 CMake** | 新项目；要配时钟、引脚、DMA、外设 |
| **Empty Project** | 创建一个干净的 CMake 裸工程 | 已有 CubeMX 配置，或从零写 BSP |
| **Cube Discovery** | 扫描并导入**存量的 CMake 代码库**，自动配置工具链 | 老项目迁移到 VS Code |

**第 5 步：构建**

工程基于 CMake，用的是 **Microsoft CMake Tools** 扩展。CubeMX 生成的工程会带 `CMakePresets.json`，预设名一般是 `Debug` / `Release`：

```bash
cmake --preset Debug          # 配置
cmake --build --preset Debug  # 编译
```

或者直接在 VS Code 的 CMake Tools 面板点按钮。

> 扩展还提供了一个新的 **Build Analyzer**：分析链接后的 elf 文件，告诉你**每个符号占了多少 Flash/RAM**。调优 STM32 时这非常有用——很多「Flash 不够」的坑其实只是某个大数组或 printf 浮点支持吃掉了空间。

**第 6 步：调试**

v3 重写了调试层，改用 **ST 自己实现的 DAP（Debug Adapter Protocol）**，支持 **ST-LINK** 和 **SEGGER J-Link** 两种探针。

相比旧版本用 Cortex-Debug，ST 自研 DAP 的好处是**不需要额外装 Cortex-Debug**，并且和 Bundle Manager 里的工具版本严格一致。

### 1.5 外设查看与 RTOS 调试

- **Embedded Peripheral Inspector**：查看外设寄存器。这是 eclipse-cdt-cloud 的 vscode-peripheral-inspector 的分支
- **RTOS 调试增强**：在标准调试视图之外，增加两个树视图——内核对象树，以及**所有线程的完整调用栈**。支持 **FreeRTOS** 和 **ThreadX**
- **串口终端**：直接用 ST-LINK 的虚拟串口（VCP），不用另开串口工具
- **Board Manager**：查看 ST-LINK 序列号、**升级 ST-LINK 固件**

### 1.6 路线一适合谁

✅ 适合：新项目、愿意用 CMake + 官方工具链、想要图形化外设配置、需要 RTOS 调试

❌ 不适合：手里是 Keil/IAR 老工程且不想动；需要立刻支持某个冷门 MCU（DFP 覆盖可能不全）

---

## 二、路线二：EIDE（Embedded IDE for VS Code）

**扩展 ID**：`CL.eide`（注意是大写的 `CL`）
**当前版本**：v3.27.2（约 32.7 万次安装）
**仓库**：github0null/eide ｜ **官网**：em-ide.com

### 2.1 它解决什么问题

EIDE 是国内使用率很高的嵌入式 VS Code 扩展，它的定位很清晰：**把 Keil/IAR 时代的工程管理能力搬进 VS Code，并且不强迫你换工具链**。

- 支持 **mcs51 / stm8 / avr / cortex-m / riscv** 多架构
- 工具链可**按工程切换**：Arm GCC、IAR、Keil 都能用
- 内置 **EIDE Plus** 工具面板：编译、烧录、串口助手、依赖包管理、格式化等
- 工程用 `.eide.json` 描述，编译动作交给 **EIDE 的自定义任务**（本质是调用你配置的编译器命令行）

### 2.2 三种工具链怎么选

| 工具链 | 平台 | 特点 |
|--------|------|------|
| **Arm GNU Toolchain** | 全平台 | 免费、跨平台、Cortex-Debug 友好。**新项目首选** |
| **IAR** | Windows 为主 | 生成的代码最省 Flash；但授权贵、跨平台差 |
| **Keil MDK** | **仅 Windows** | 老工程沿用；macOS 上无解 |

> **macOS 用户请注意**：Keil 路线在 macOS 上**根本不存在**（Keil MDK 没有 macOS 版本，IAR 虽支持 macOS 但授权和体验都一般）。所以在 Mac 上，EIDE 的实际价值是**用 Arm GCC + EIDE 的工程管理和工具面板**，而不是用 EIDE 去驱动 Keil。

### 2.3 快速上手

1. 装扩展 `CL.eide`
2. 在 EIDE 面板里配置工具链路径（`arm-none-eabi-gcc` 所在目录）
3. 新建/导入工程，设置编译器和链接脚本
4. 用 EIDE 的「编译」按钮替代 Keil 的 F7

### 2.4 路线二适合谁

✅ 适合：国内团队、Keil/IAR 老工程要平滑迁移、想要一个集成度高的「嵌入式全家桶」面板

❌ 不适合：想要 ST 官方图形化外设配置；macOS 上想继续用 Keil（不存在）

---

## 三、路线三：Cortex-Debug 通用方案

**扩展 ID**：`marus25.cortex-debug`
**当前版本**：v1.12.1（约 183 万次安装，是嵌入式调试领域装机量最大的扩展）

### 3.1 依赖

Cortex-Debug 官方 README 列的要求很明确：

- **必需**：**ARM GCC Toolchain**（提供 `arm-none-eabi-gdb`）
- **必需（至少一个）**：GDB Server

### 3.2 GDB Server 选型

| Server | 来源 | 平台 | 特点 |
|--------|------|------|------|
| **ST-LINK GDB Server** | 随 STM32CubeIDE / CubeProgrammer 分发 | Win / macOS / Linux | ST 官方，Cortex-Debug **能自动定位**；也可用 `serverpath` 手动指定 |
| **J-Link GDB Server** | SEGGER J-Link Software Tools | Win / macOS / Linux | J-Link 探针体验最好，RTT/SWO 支持完整 |
| **OpenOCD** | 开源 | 全平台 | 探针支持最广（几乎所有 ARM 探针）；**macOS 上有坑，见 §5.5** |
| **pyOCD** | 纯 Python，`pip install pyocd` | 全平台 | **零外部依赖**，跨平台最省事；也支持 CMSIS-DAP |
| **st-util** | Texane 的 stlink 项目 | 全平台 | 轻量，但 SWO 只能走串口 |
| **Black Magic Probe** | 开源硬件 | — | 固件自带 GDB Server |

Cortex-Debug 还会自动带上 `mcu-debug` 组织下的几个附属扩展（Memory Viewer、RTOS Viewer、**Peripheral Viewer**）。其中 `mcu-debug.peripheral-viewer` v1.6.5 有约 163 万次安装——**这就是寄存器视图的来源**，靠 SVD 文件驱动。

### 3.3 launch.json

最小可用配置：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "STM32F407 (ST-Link)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "stlink",
      "cwd": "${workspaceFolder}",
      "executable": "${workspaceFolder}/build/Debug/app.elf",
      "device": "STM32F407VG",
      "svdFile": "${workspaceFolder/STM32F407.svd}",
      "runToEntryPoint": "main",
      "preLaunchTask": "build"
    }
  ]
}
```

几个关键字段：

| 字段 | 说明 |
|------|------|
| `servertype` | `stlink` / `jlink` / `openocd` / `pyocd` / `cmsis-dap` |
| `device` | 芯片型号，用于选 SVD 和复位行为 |
| `svdFile` | SVD 文件路径，驱动 Peripheral Viewer 的寄存器视图 |
| `preLaunchTask` | 先跑哪个 task（通常是编译） |
| `runToEntryPoint` | `main` 或 `Reset_Handler` |

### 3.4 tasks.json

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build",
      "type": "shell",
      "command": "cmake --build --preset Debug",
      "group": { "kind": "build", "isDefault": true }
    }
  ]
}
```

### 3.5 路线三适合谁

✅ 适合：已经在用 VS Code 开发 STM32/ESP32；想摆脱 Keil 授权；需要精确控制调试行为

❌ 不适合：想要图形化外设配置；团队里只有 Windows 且深度依赖 Keil 调试器生态

---

## 四、路线四：PlatformIO

**扩展 ID**：`platformio.platformio-ide`
**当前版本**：v3.3.4（约 761 万次安装，装机量最大）

PlatformIO 的价值不在于「调试体验」，而在于**统一管理多平台工程和依赖**：

- `platform-ststm32` 平台 + `framework-stm32cube` / `framework-arduinoststm32` 等框架
- 库依赖用 `lib_deps` 声明，自动拉取
- CLI 友好（`pio run`、`pio test`），CI 友好
- **调试** 需要配合 Cortex-Debug（PlatformIO 自己的 debug 体验一般）

**适合**：一个团队同时维护 STM32 / ESP32 / 51 单片机多个项目，需要统一的构建和依赖管理

---

## 五、跨平台差异详解

这是本文的重点。同一个项目在 Windows、Intel Mac、Apple Silicon Mac 上，坑完全不同。

### 5.1 总览对照

| 维度 | Windows | macOS (Intel x86_64) | macOS (Apple Silicon arm64) |
|------|---------|----------------------|---------------------------|
| Homebrew 前缀 | —（一般用官方安装包） | `/usr/local` | **`/opt/homebrew`** |
| Arm GCC 安装 | 官方 exe / Scoop / MSYS2 | `brew install gcc-arm-embedded` | 同左，**原生 arm64，无 Rosetta** |
| Keil MDK | ✅ 官方支持 | ❌ 无 macOS 版 | ❌ 无 macOS 版 |
| IAR EWARM | ✅ | ✅ | ✅（看版本） |
| ST-LINK 驱动 | ✅ 官方 exe | ✅ 随 CubeProgrammer | ✅ 随 CubeProgrammer |
| 串口设备名 | `COM3` | `/dev/tty.usbserial-*` | 同左 |
| Python 环境 | 装 `python` 直接用 | `brew` 的 python 是 **externally-managed** | 同左 |
| Gatekeeper 隔离 | 无此概念 | 需要 `xattr -dr com.apple.quarantine` | 同左 |
| 路径写法 | `C:\path\to\elf` | `/opt/homebrew/bin/arm-none-eabi-gdb` | 同左 |

### 5.2 macOS Intel vs Apple Silicon：先搞清楚自己在哪

Apple Silicon 机器上，Homebrew 装在 **`/opt/homebrew`**（arm64 原生），Intel 机器上是 **`/usr/local`**（x86_64）。

**这是 macOS 上最高频的「明明装了却找不到」的原因**：网上教程、issue、博客里的路径十有八九是 `/usr/local`，你在 M 系列机器上照抄就找不到。

判断当前架构：

```bash
uname -m          # arm64 → Apple Silicon；x86_64 → Intel
brew --prefix     # 直接问 Homebrew 要答案，比记路径靠谱
```

> **好消息**：Arm GNU Toolchain（`arm-none-eabi-gcc` / `arm-none-eabi-gdb`）在 Homebrew 上是 **arm64 原生编译**的，**不需要 Rosetta 2**。跨架构移植时唯一要操心的是那些只发 x86_64 二进制的第三方工具。

### 5.3 串口设备名

| 平台 | 常见设备名 | 备注 |
|------|-----------|------|
| Windows | `COM3`、`COM4`… | 用设备管理器看 |
| macOS | `/dev/tty.usbserial-*` | FTDI / CH340 / CP210x |
| macOS | `/dev/tty.usbmodem*` | **ST-LINK 的虚拟串口（VCP）** |
| macOS | `/dev/tty.wchusbserial*` | CH340 克隆芯片的变种名 |

在 VS Code 里配串口（PlatformIO、EIDE、串口扩展）时，**不要写死设备名**——插拔顺序一变名字就变了。macOS 上更稳的做法是用 `/dev/serial/by-id/` 下的符号链接：

```bash
ls -l /dev/serial/by-id/
```

### 5.4 macOS 的三个经典坑

#### 坑一：Gatekeeper 隔离属性

从浏览器/微信/邮件下载的工具包（尤其是 `.tar.gz`、`.zip` 解出来的目录）会被打上 quarantine 标记，直接运行会报「无法验证开发者」。

```bash
# 对整个目录递归清除
xattr -dr com.apple.quarantine /path/to/your-toolchain
```

> **对 STM32 尤其常见**：从 ST 官网下载的 `STM32CubeIDE`、从 GitHub 下载的 `arm-gnu-toolchain`、xPack 的 OpenOCD 包，解压后第一次运行都会撞这个。

#### 坑二：PEP 668externally-managed environment

Homebrew 装的 Python 3 遵循 PEP 668，标记为 **externally-managed**，直接 `pip install` 会直接报错：

```
error: externally-managed-environment
```

正确做法是建虚拟环境：

```bash
python3 -m venv ~/venvs/pyocd
source ~/venvs/pyocd/bin/activate
pip install pyocd
```

或者用 `pipx`（`brew install pipx`）装成全局命令。

> **这条对 `pyocd` 尤其重要**——pyOCD 是纯 Python 工具，很多人第一反应就是 `pip install pyocd`，在 macOS 上必撞。

#### 坑三：Rosetta 2 的边界

有些工具**只有 x86_64 版本**（老版本的 OpenOCD、部分 ST-LINK 工具链、J-Link 的某些老版本）。在 Apple Silicon 上需要 Rosetta：

```bash
softwareupdate --install-rosetta
```

装完之后 x86_64 二进制能跑，但会有两个问题：**性能损失**、**路径出现 `/usr/local` 与 `/opt/homebrew` 混用的坑**。

**能不用 Rosetta 就别用**——优先选 Homebrew 原生版本或 xPack 的通用包。

### 5.5 OpenOCD 在 macOS 上的特殊要求

这是 Cortex-Debug README 里明确写的一条**警告**，值得原样强调：

> 「**在 macOS 上不要使用 Homebrew 提供的默认版本 OpenOCD**，它与 v0.2.4 及更新的版本不兼容。」
>
> 「你可以用 Homebrew 从源码安装（`brew install open-ocd --HEAD`），或者使用 [xPack 的 OpenOCD 发布包](https://github.com/xpack-dev-tools/openocd-xpack/releases/)。」

如果你在 macOS 上用 OpenOCD + Cortex-Debug 又遇到莫名其妙的连接失败/协议错误，**先怀疑这个**。xPack 的包是预编译的通用二进制，不需要 Rosetta，也不碰 Homebrew 的路径。

### 5.6 launch.json 里的路径怎么写

跨平台项目里，**不要在 launch.json 里写死工具链路径**：

```jsonc
{
  // ❌ 写死：换台机器就废
  "serverpath": "/opt/homebrew/bin/openocd",

  // ✅ 交给 PATH 解析，或用 ${env:VAR}
  "servertype": "stlink",
  "toolchainRootPath": "${env:ARM_GCC_ROOT}",
  "gdbPath": "${env:ARM_GCC_ROOT}/bin/arm-none-eabi-gdb"
}
```

Windows 上用 `%ARM_GCC_ROOT%`，macOS/Linux 上用 `$ARM_GCC_ROOT`（VS Code 的变量替换在两个平台都按 `环境变量名` 处理）。

---

## 六、固件库与 CMSIS 资源

| 资源 | 用途 | 从哪来 |
|------|------|--------|
| **STM32 HAL** | 硬件抽象库，官方维护 | STM32CubeFW 固件包 / CMSIS-PACK |
| **STM32 LL** | 寄存器级，比 HAL 更轻 | 同上 |
| **标准外设库 StdPeriph** | 老库，仅老工程用 | ST 官网旧版本下载 |
| **CMSIS-Core / CMSIS-DSP** | Cortex-M 内核接口与 DSP | ARM 官网 / CMSIS-PACK |
| **CMSIS-SVD** | 外设寄存器描述文件，驱动寄存器视图 | ST 官网 / CMSIS-PACK / DFP |
| **CMSIS-PACK** | 器件包的打包格式（`.pack`） | ARM 官网 index |

**SVD 文件是最容易被忽略但极其有用的一份资源**：有了它，VS Code 的 Peripheral Viewer 才能显示寄存器名、位域说明、甚至能直接改寄存器值调试外设。装 DFP 时一般会一起带上。

---

## 七、调试器与烧录工具选型

| 探针 | 价格 | 平台 | 适合 |
|------|------|------|------|
| **ST-LINK V2** | 官方 ~￥200 | Win/mac/Linux | 日常开发，配合 CubeProgrammer / Board Manager 升级固件 |
| **ST-LINK V2-1（克隆）** | ￥10–30 | 同上 | 便宜，但固件经常是旧版，**要单独刷固件** |
| **ST-LINK V3** | 官方 ~￥400 | 同上 | 更快、更稳，支持多探针并发 |
| **J-Link EDU Mini / Base** | 官方授权 | 同上 | 要 RTT/SWO 追踪、要连非 ST 芯片 |
| **CMSIS-DAP** | 几十元 | 同上 | 配合 pyOCD，零配置上手 |

> **关于 ST-LINK V2-1 克隆板**：便宜是真的便宜，但它们出厂固件往往很旧。`ST-LINK_gdbserver` 和 pyOCD 对固件版本都有要求，表现出来是「能识别到设备但连不上」。用官方 **Board Manager**（ST 官方扩展自带）刷固件是最省事的解法。

**烧录工具**：

- **STM32CubeProgrammer**：ST 官方，全平台，支持 ST-LINK 烧录、读保护、OTP、以及命令行脚本
- **pyOCD**：纯 Python，跨平台，能烧录也能调试
- **OpenOCD**：`flash write` 命令也能烧，但通常交给 CubeProgrammer 更稳

---

## 八、让 AI 参与开发：CLI / MCP / Skill

2024 年之后，「让 AI 写嵌入式代码」从噱头变成了一个真实的工程问题。这一节把能用的东西分成三层讲清楚。

### 8.0 先说结论：ST 官方扩展**不带 MCP**

这一点和 GD32 那篇正好相反，值得单独拎出来。

GD32 DevSuite 安装后**自动向 VS Code 注册两个 MCP 服务**（`mcudeva` 和 `mcudeva-serial`），不用手写配置。

**ST 的 STM32CubeIDE for VS Code 则不提供任何 MCP server。** 我把扩展包里的 17 个成员逐个拉下来查了 manifest：

```text
STMicroelectronics.stm32cube-ide-*
  core / project-manager / bundles-manager / build-cmake
  build-analyzer / clangd / registers / rtos
  debug-core / debug-stlink-gdbserver / debug-jlink-gdbserver
  debug-openocd-gdbserver / debug-generic-gdbserver
eclipse-cdt.memory-inspector
eclipse-cdt.serial-monitor
ms-vscode.cmake-tools
```

`contributes.mcpServerDefinition` —— **全部为空**。

所以 STM32 这边想跑 AI 闭环，只有两条路：**用社区的 MCP 实现**，或者**让 AI 直接调 CLI**。下面分别讲。

### 8.1 CLI：最通用的一层

**CLI 是这三层里最通用的**——任何 MCP server、任何 Skill，最终还是要落到具体的命令上。AI 客户端（Claude Code、opencode、Cursor…）本身就能执行 shell 命令，所以哪怕不装任何 MCP，AI 也能驱动整条链路。

| 命令 | 来源 | 干什么 |
|------|------|--------|
| `cube` | ST 扩展的 CLI 封装 | ST 工具的统一入口（bundle 管理、工程生成、构建） |
| `STM32_Programmer_CLI` | STM32CubeProgrammer 自带 | 连接、烧录、擦除、读回、**改 option bytes** |
| `STM32CubeMX -q script.txt` | STM32CubeMX 命令行模式 | 用脚本批量生成工程（需要有效 license） |
| `arm-none-eabi-gcc` / `-gdb` / `-objcopy` | Arm GNU Toolchain | 编译、调试、生成 bin/hex |
| `openocd` | 开源 | GDB Server，烧录、读写内存、实时看变量 |
| `cmake` / `ninja` | 通用 | CubeMX 生成的 CMake 工程构建 |

几个 AI 直接就能用的例子：

```bash
# 烧录并复位（CubeProgrammer CLI，跨平台）
STM32_Programmer_CLI -c port=SWD -w build/Debug/app.elf -v -rst

# 读回 Flash 前 64 字节存成 bin
STM32_Programmer_CLI -c port=SWD -g 0x08000000 64 readback.bin

# 列出 ST-LINK 探针
STM32_Programmer_CLI -l probe

# GDB 远程连 OpenOCD（非交互批处理）
arm-none-eabi-gdb -batch -ex "target extended-remote :3333" -ex "monitor reset halt" build/Debug/app.elf
```

> **`-l probe`（列探针）这一步很重要**：AI 动手烧写之前应该先跑一次，确认接的是哪块板、多探针时别烧错。

### 8.2 社区 MCP：四个可选实现

生态里已经有几个能用的项目，质量参差不齐，但都覆盖了「编译 → 烧录 → 读回」这条主链路。

| 项目 | 星标 | 平台 | 能力 |
|------|------|------|------|
| **[shieldyguy/stm32-mcp](https://github.com/shieldyguy/stm32-mcp)** | 26 | macOS / Linux 优先 | 构建、烧录、探针枚举、**VCP 串口通信**；附带自服务 CLI |
| **[ZMC1011/dsh-keil-mcp](https://github.com/ZMC1011/dsh-keil-mcp)** | 26 | **仅 Windows**（依赖 UV4.exe） | **27 个工具**，全结构化 JSON：编译 + 实时进度、**从 UV4 日志提取结构化错误（文件/行/列/错误码/信息）**、解释错误码、编辑自动备份、烧录、调试 |
| **[microhenrio/openocd-mcp](https://github.com/microhenrio/openocd-mcp)** | 5 | Win / macOS / Linux | 驱动 OpenOCD 做调试，`uvx` 可直接跑 |
| **[jerry-token/serialbot](https://github.com/jerry-token/serialbot)** | 30 | Win / macOS / Linux（x64 + **arm64**） | 串口助手 + 内置 MCP：烧录、读串口、验证真机 |

**安装与注册**（以 `stm32-mcp` 为例）：

```bash
git clone https://github.com/shieldyguy/stm32-mcp.git
cd stm32-mcp
python3 -m venv .venv && source .venv/bin/activate
pip install -e .

# 注册到 Claude Code
claude mcp add stm32 -- /path/to/stm32-mcp/.venv/bin/python -m stm32_mcp.server
```

前提条件（macOS）：

```bash
brew install open-ocd   # 烧录 / 读写内存 / 实时监控
brew install stlink    # 枚举探针
# STM32CubeIDE 装在 /Applications/STM32CubeIDE.app
```

**通用注册格式**（几乎所有 MCP 客户端都吃这个）：

```json
{
  "mcpServers": {
    "openocd": {
      "command": "/path/to/.venv/bin/openocd-mcp"
    }
  }
}
```

各客户端的配置文件位置：

| 客户端 | 路径 |
|--------|------|
| Claude Code | `claude mcp add --scope user openocd -- "<可执行文件路径>"` |
| Claude Desktop | `claude_desktop_config.json` |
| Cursor | `~/.cursor/mcp.json`（或项目内 `.cursor/mcp.json`） |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| Cline（VS Code） | 面板 → MCP Servers → Add Server → Manual |

### 8.3 Skill：把方法论喂给 AI，而不是只给工具

MCP 解决的是「**AI 能做什么**」，Skill 解决的是「**AI 该怎么做**」。

两者是互补的，不是二选一：

```mermaid
graph LR
    U[自然语言需求] --> A[AI Agent]
    A --> S["Skill<br/>方法论 / 决策规范"]
    A --> M["MCP Server<br/>编译 / 烧录 / 串口"]
    S -.约束.-> A
    A --> HW[目标板]
```

一个很值得参考的实现：**[notnameuse/embedded-debug-skill](https://github.com/notnameuse/embedded-debug-skill)**（74 星），它平铺了两个互相配合的 Skill：

| Skill | 定位 |
|-------|------|
| `embedded-debugging` | 通用嵌入式调试方法论 + 编译/烧录/看串口的闭环规范（**本身不连硬件**） |
| `keil-mcp-debug` | STM32F4 + ST-Link 的**源码级在线调试**（mcp-gdb + arm-none-eabi-gdb + OpenOCD，下断点/单步/看变量/读内存/查调用栈），**仅 Windows** |

它覆盖 STM32F0/F1/F2/F3/F4/F7/G0/G4/H5/H7 + FreeRTOS + HAL/LL/CMSIS，SKILL.md 共 24 章。里面最值得抄的是**方法论部分**：

**① 标准调试状态机**

```text
INIT → REPRODUCE → COLLECT → HYPOTHOSE → LOCALIZE
      → PATCH → BUILD → FLASH → VERIFY
```

**② 分层排查法**：物理层 → 驱动层 → RTOS 系统层 → 应用层 → 协议层。**从下往上排**，不要一上来就改应用逻辑。

**③ 工具调用七原则**，核心是「**先观察后修改**」。

**④ 职责边界**——这条是整个 Skill 里最值钱的一句：

> 「环境里没有某项能力时，Agent 必须退化为给出需要人工执行的最小操作步骤，**禁止假装执行**。」

**这正是嵌入式 AI 最容易翻车的地方**：模型读不到串口却假装读到了、编译失败却报告「已烧录成功」。把这条写进 Skill，比多接十个 MCP 有用得多。

### 8.4 自己写一个 STM32 Skill

Skill 的格式非常简单，一个目录一个 `SKILL.md`：

```text
~/.agents/skills/stm32-workflow/
└── SKILL.md
```

```markdown
---
name: stm32-workflow
description: 在 STM32 工程上执行「改代码 → 编译 → 烧录 → 看串口」的闭环。当用户要求修改 STM32 固件、编译工程、烧录固件或查看串口输出时使用。
---

# STM32 开发闭环

## 构建
    cd <工程目录> && cmake --build --preset Debug

## 烧录
    STM32_Programmer_CLI -c port=SWD -w build/Debug/app.elf -v -rst

## 串口验证
    # 用 /dev/serial/by-id/ 下的稳定路径，不要写死设备名

## 约束
- 烧录前必须先执行 `STM32_Programmer_CLI -l probe` 确认目标探针
- 编译失败时，把编译器输出的文件/行/列原样引用，不要臆测
- 板子上没有串口输出时，明确说「无法验证」，不要声称已验证
```

YAML frontmatter 只有两个必填字段：**`name`**（小写短横线）和 **`description`**（写清「什么情况下该用它」——这一行决定 AI 会不会主动加载它）。

放全局（`~/.agents/skills/`）还是放项目里（`.claude/skills/`）取决于你是想「所有项目都能用」还是「只在这个工程用」。团队协作的话，把 Skill 和 MCP 配置一起提交进仓库最省事。

### 8.5 安全边界：必须先读这一段

MCP server 能直接操作你的开发板——**这不是沙箱**。

`stm32-mcp` 的 README 里原话是：

> 「This is powerful and useful, but this is **not a sandbox**. Know what's connected before you let it rip.」

`dsh-keil-mcp` 的做法是**破坏性操作需要显式确认**：flash 和 erase 工具必须传 `confirm=True` 才会执行。

实操建议：

1. **烧录前先枚举探针**——多板并行开发时，烧错板子是最常见的事故
2. **把「读」和「写」的权限分开**——日常只读寄存器、写 Flash 这类操作留给人工确认
3. **别把 MCP 连在生产设备上**——它在 macOS/Linux 上默认就是「能拿到探针就能写 Flash」
4. **MCP server 本身也是代码**——第三方 MCP 要么自己审，要么在容器里跑

### 8.6 一个完整的 AI 闭环长什么样

```text
你：把 UART2 的波特率从 115200 改成 921600，并确认串口还能收发

AI：
  1. 读源码        → 找到 usart.c 里 UART2 初始化，定位 BRR 计算
  2. 改代码        → 只改一处，不动其他逻辑
  3. 编译          → cmake --build --preset Debug，拿真实的编译输出
  4. 烧录          → 先 -l probe 确认目标，再 -w ... -v -rst
  5. 串口验证      → 打开 /dev/serial/by-id/...，发一帧看回显
  6. 汇报          → 贴出串口的真实输出；验证不了就直说验证不了
```

**能全自动的**：读代码、改代码、编译、读寄存器、看串口。
**必须人工确认的**：擦除 Flash、改 option bytes、动安全启动相关配置。

---

## 九、常见问题

**Q：VS Code 里找不到 `arm-none-eabi-gcc`**

工具链装了但不在 PATH 里。在 `launch.json` 用 `gdbPath` 或 `toolchainRootPath` 显式指定，别指望 VS Code 能猜到。macOS 上尤其注意 `/opt/homebrew` vs `/usr/local`。

**Q：调试时提示 `arm-none-eabi-gdb` 版本过低**

Cortex-Debug 需要较新的 GDB 支持 `target extended-remote`。升级 Arm GNU Toolchain，或改用 ST 自研 DAP。

**Q：烧录后程序不跑 / 复位后跑飞**

多半是 **option bytes** 或 **boot 引脚**问题，不是 IDE 的锅。用 CubeProgrammer 读一下 option bytes。

**Q：macOS 上 OpenOCD 连不上（Windows 上正常）**

先看 §5.5，换 xPack 版 OpenOCD。

**Q：串口设备找不到 / 名字每次都不一样**

用 `/dev/serial/by-id/` 的稳定路径，见 §5.3。

**Q：能编译但代码补全不工作**

ST 官方扩展用 **clangd** 做索引，需要额外装 `clangd` 可执行文件并在 `settings.json` 里指定 `clangd.path`。EIDE 和 Cortex-Debug 路线则依赖 `compile_commands.json`——**CMake 工具链记得开 `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`**。

**Q：多核芯片怎么调**

Cortex-Debug 支持多核与多会话调试（见其 wiki 的 Multi-core debugging）；ST 官方 DAP 也支持多核，但配置方式不同。

---

## 十、四条路线对比

| 维度 | ST 官方扩展 | EIDE | Cortex-Debug | PlatformIO |
|------|------------|------|--------------|------------|
| 外设图形化配置 | ✅ CubeMX | ❌ | ❌ | ❌ |
| 官方支持 | ✅ ST | ❌ 社区 | ❌ 社区 | ❌ 社区 |
| 工具链自由度 | Bundle Manager 固定 | **GCC/IAR/Keil 可选** | 任意 | 平台限定 |
| 图形化调试 | ✅ ST DAP | ✅ EIDE | ✅ VS Code 原生 | 弱 |
| 寄存器视图 | ✅ Peripheral Inspector | ✅ | ✅ Peripheral Viewer | 依赖 Cortex-Debug |
| RTOS 调试 | ✅ FreeRTOS / ThreadX | ✅ | ✅ | 依赖 Cortex-Debug |
| 多平台工程 | ❌ | ❌ | ❌ | **✅** |
| CI 友好 | 一般（`cube` CLI） | 一般 | **✅** | **✅** |
| 上手门槛 | 低 | 中 | **高** | 低 |

---

## 十一、推荐组合

**新项目，Windows 或 macOS 都行**
→ **路线① ST 官方扩展**。图形化配外设 + CMake + 一键调试，官方维护，最省心。

**已有 Keil/IAR 老工程**
→ **路线② EIDE** 保留原工具链和工程结构，只换 IDE；等哪天想现代化了，再把编译器换成 Arm GCC。

**已经在用 VS Code 开发别的芯片**
→ **路线③ Cortex-Debug**。工具链（GDB、OpenOCD/pyOCD、SVD）都是通用的，加一个 `launch.json` 就能调 STM32。

**一个团队维护多个平台的嵌入式项目**
→ **路线④ PlatformIO** 管工程和依赖，调试仍然交给 Cortex-Debug。

> **混合也很常见**：用 PlatformIO 管多平台工程和 CI，用 ST 官方扩展做 STM32 的图形化配置和调试。VS Code 的优势就是**可以在一个窗口里同时装这几套扩展，按工程切换**。

**想让 AI 参与写代码**
→ 见 [§八 让 AI 参与开发](#八、让-ai-参与开发-cli-mcp-skill)。一句话总结：**CLI 是底座、MCP 是手、Skill 是脑**——三者可以单独用，也可以叠在一起。

---

## 关联阅读

- [如何用 VS Code 开发 GD32 单片机](/blog/gd32-vscode-development/) —— 兆易创新官方路线，Cortex-Debug 那部分与本文通用
- [STM32 + W5500 实现 MQTT 客户端](/blog/stm32-w5500-mqtt/) —— 一个完整的 STM32 项目长什么样：硬件连线、协议栈、报文收发
- [STM32 国产替代厂商横向对比](/blog/stm32-domestic-alternatives/) —— 换芯片之前先看看生态差异
- [Modbus RTU 与 Modbus TCP 协议对比](/blog/modbus-rtu-vs-tcp/) —— 工业现场最常见的两种有线协议
- [物联网通信选型指南](/blog/iot-communication-selection-guide/) —— 数据出表井之后怎么选通信方案

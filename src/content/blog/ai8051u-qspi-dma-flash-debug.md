---
title: AI8051U 硬件 QSPI 四线 DMA 读 Flash 调试复盘
description: 从软件 SPI 到硬件四线 DMA 读 Flash 的全过程：12 个坑、每个坑的根因与修复，整屏读图 204ms→105ms，Flash 读耗时降 7~10 倍。含 C51 u8 死循环、CKCON 照搬、QSPI 触发规则三大血泪教训。
pubDate: 2026-12-05T16:30
image: https://pic.nywerya.xyz/pic/%E6%B3%A8%E9%87%8A/ai8051u-qspi-cover.png
draft: false
tags:
  - AI8051U
  - STC
  - 嵌入式
  - QSPI
  - 调试复盘
categories:
  - 嵌入式
slug: ai8051u-qspi-dma-flash-debug
cover: E:\Pic\注释\ai8051u-qspi-cover.png
summary: AI8051U 硬件 QSPI 四线 DMA 读 Flash 调试复盘：12 个坑的根因链，整屏读图 204ms→105ms。
type: tutorial
Release Platform:
  - blog.nywerya.xyz

original: "E:/Works/2026/1202-博海_阿拉丁少女枪/docs/AI8051U-QSPI-DMA读Flash调试复盘.md"
---

![AI8051U 硬件 QSPI 四线 DMA 读 Flash 调试复盘](https://pic.nywerya.xyz/pic/%E6%B3%A8%E9%87%8A/ai8051u-qspi-cover.png)

> **一句话**：打通 AI8051U 硬件 QSPI 四线 DMA 读外部 Flash，整屏读图 204ms→105ms、Flash 读耗时降 7~10 倍。核心是三件事——吃透 QSPI「谁写什么寄存器才真正发枪」的触发规则、躲开 C51 的 `u8` 死循环与 `CKCON` 陷阱、认清 `QSPI_CR4` 是时钟分频而非「复位 FIFO」。

> 本文完整记录「阿拉丁少女枪」固件打通 AI8051U 硬件 QSPI（四线 DMA_QSPI 读外部 Flash GT25Q32AU）的全过程：环境与硬件特征、踩过的每一个坑、定位思路、最终方案与性能数据。供后续任何接手维护的人理解这段代码为什么长这样、为什么不能随便改。
>
> 整理日期：2026-12-05。

---

## 一、背景与目标

### 1.1 要解决的问题

控制板上的**界面图片（240×135 RGB565 全屏图 + 数字素材）约 385KB**，远超 AI8051U 的 64K 内部 Flash，因此图片存在**外部 SPI Flash（GT25Q32AU，4MB）**里，固件运行时从 Flash 读图显示到 ST7789 屏幕。

最初读图走的是**软件模拟 SPI**（逐字节 GPIO 翻转），整屏刷新约 204ms，太慢。本次任务的目标是：

> **把读图路径从「软件 SPI」升级到「AI8051U 硬件 QSPI 四线 + DMA_QSPI 自动搬运」**，在保证不黑屏、不破坏串口烧图的前提下，把整屏刷新时间打下来。

### 1.2 硬性约束（不可逾越的红线）

1. **严禁修改 `hardware/` 目录**（硬件设计由硬件同事负责，固件侧只读不改）。
2. **严禁改 Keil SMALL 内存模式**（数据/变量都在 8051 的 8 位内存模型下，改模式牵一发动全身）。
3. **严禁破坏串口烧图**（`Flash_Read` / `UART_FlashProcess` 是生产烧图通道，必须全程可用）。
4. 验收标准：Keil 编译 **0 Error 0 Warning**、生成 `main.hex`、无内存溢出、`UART_LOG_EN=1` 保持、串口烧图正常。

---

## 二、环境与硬件特征

### 2.1 芯片与编译环境

| 项 | 值 |
|---|---|
| 主控 MCU | **AI8051U-34K64-QFP48**（STC 宏晶，AI 系列） |
| 内核 / 内存模型 | **8 位 8051 内核，Keil C51 编译器 V9.61，SMALL 模式** |
| 系统主频 | **FOSC = 40MHz**（IRC，AIapp-ISP 下载时须选 40.000MHz） |
| 编译工具链 | Keil µVision5（`/c/Keil_v5/UV4/UV4.exe`，命令行 `-b` 编译） |
| 开发工具 | VS Code + cpptools（IntelliSense 用 forcedInclude 兼容 C51 语法） |
| 调试手段 | 串口日志（CH340 ↔ UART1，115200 8N1），`UART_LOG_EN=1` 时打印 `[LOG]` |

### 2.2 外部 Flash

| 项 | 值 |
|---|---|
| 型号 | **GT25Q32AU**（聚辰 GigaDevice 兼容，32Mbit = 4MB） |
| 封装 | SOP8（U4） |
| **JEDEC ID 真值** | **C46016**（⚠️ 软件 SPI 实测，**不是**常见的 C84016，见坑 3） |
| 四线读命令 | 0x6B（Quad Output Fast Read：单线命令 + 单线地址 + 8 dummy + 四线数据） |
| 单线读命令 | 0x0B（Fast Read） |
| QE 位 | SR2 的 bit1，用 `0x50`(使能易失性 SR) + `0x31`(写 SR2) 置位 |
| 容量标识 FSIZE | 21 → 2^(21+1) = 4MB（DCR2 = 0x15） |

### 2.3 QSPI 引脚映射（QSPI_S = 01，P4/P5 组）

| QSPI 信号 | Flash 引脚 | MCU 端口 |
|---|---|---|
| CS# | /CS_SS# (18) | **P4.0** |
| IO0 | /QSPIO0 (31) | **P4.1** |
| IO1 | /QSPIO1 (42) | **P4.2** |
| IO2 | /QSPIO2 (48) | **P5.2** |
| IO3 | /QSPIO3 (1) | **P5.3** |
| CLK | /Q_CLK (7) | **P4.3** |

### 2.4 屏幕

- 型号：**ST7789 驱动 IC**，240×135 RGB565，SPI 接口（P2 组：MOSI=P2.5、SCLK=P2.7、RS=P3.5、RES=P3.4、CS=P3.3、BLK=P0.4）。
- 关键点：**Flash 的 QSPI 走 P4/P5 组，屏幕的硬件 SPI 走 P2 组，两组物理引脚独立**，因此可以「Flash 读图」与「屏幕推送」同时进行（真乒乓并行，见 §6）。

### 2.5 QSPI 与 DMA_QSPI 寄存器速查

QSPI 寄存器在 XFR 区（地址 0xf900~0xf92d），访问前须 `P_SW2 |= EAXFR`；DMA_QSPI 寄存器在 0xfad0~0xfadf。

| 寄存器 | 地址 | 关键位 |
|---|---|---|
| QSPI_CR1 | 0xf900 | B1=ABORT，B0=EN（**无 SSHIFT 位**，那是 STM32 概念） |
| QSPI_CR4 | 0xf903 | PSCR[7:0]，时钟 = FOSC/(PSCR+1) |
| QSPI_DCR1 | 0xf905 | CSHT + CKMODE(B0) |
| QSPI_DCR2 | 0xf906 | FSIZE[4:0] |
| QSPI_SR1 | 0xf907 | BUSY(B5) FTF(B2) TCF(B1) TEF(B0) |
| QSPI_SR2 | 0xf908 | FLEVEL[5:0]（FIFO 有效字节数） |
| QSPI_CCR1~4 | 0xf909~0xf90c | 指令 / 模式 / 时序 / 帧模式 |
| QSPI_AR1~4 | 0xf90d~0xf910 | 地址寄存器 |
| QSPI_DR | 0xf911 | 数据寄存器（读清 FIFO） |
| QSPI_DLR1/2 | 0xf912/13 | 数据长度 |
| DMA_QSPI_CFG | 0xfad0 | B5=使能 DMA 读(0x20) |
| DMA_QSPI_CR | 0xfad1 | 0xA1 = ENQSPI\|TRIG_R\|CLRRFIFO |
| DMA_QSPI_STA | 0xfad2 | B0=QSPIIF（传输完成标志） |

**关键编码**：
- FMODE：00=间接写，01=间接读（CCR4 的 B3-2）
- DMODE：01=单线，11=四线（CCR4 的 B1-0）
- IMODE=01（单线指令）、ADMODE=01（单线地址）、ADSIZE=24bit（CCR2）
- 分频值：PSCR = 40MHz/目标频率 − 1，即 20MHz→1、8MHz→4、1MHz→39

---

## 三、命令触发规则（全书最关键的一页）

调试中反复踩坑的根源，是 **QSPI IP 的「谁写什么寄存器才真正发枪」**。手册（AI8051U 官方 PDF 第 1306 页）原文规则：

| 触发动作 | 前提条件 |
|---|---|
| **写 CCR1（指令）触发** | ADMODE=00（无地址）且 FMODE=01 或 DMODE=00 |
| **写 AR（地址）触发** | **ADMODE≠00（需地址）** 且 FMODE=01 或 DMODE=00 |
| **写 DR（数据）触发** | ADMODE≠00 且 FMODE=00 且 DMODE≠00 |

**由此得出的三条铁律**（每一条都对应一个血泪坑）：

1. **带地址的读命令（0x0B / 0x6B），真正「发枪」的是「写 AR」**，不是写 CCR1、也不是写 DMA 侧的 CR。写 AR 之前必须先把 **ADMODE 设为 01**。
2. 写 CCR1 在「ADMODE=00 且 FMODE=01」时会误触发一条指令=当前 CCR1 值的命令 —— 所以**清残留时绝不能写 `CCR1=0`**（会误发一条 0x00 命令，Flash 不响应 → QSPI 永久 BUSY 卡死）。
3. **QSPI_CR4 是时钟预分频寄存器，不是「复位 FIFO」寄存器**。在传输中途改 CR4 会破坏采样时序。

---

## 四、完整踩坑清单（按时间线，每个坑都有日志证据）

> 下面按「出现顺序」记录，共 12 个坑。其中标 ⭐ 的是「真根因」，其余是排查路上的岔路（也一并记录，避免后人重走）。

### 坑 1：上板黑屏（顶部一条彩线）

- **现象**：首次烧录后屏幕黑屏，仅顶部一条彩线，串口无日志。
- **根因**：为提速引入的 **HSSPI 高速模式写入**（`HSSPI_CFG2=0x20/0x30`）打开了硬件 FIFO，破坏了普通 DMA_SPI 主机模式的时序与 SPIF 标志行为，屏幕与 Flash 读写全部乱序。
- **修复**：移除 flash.c / lcd.c 中全部 HSSPI 写入，恢复普通 DMA_SPI 模式；并补回 `try_hwspi` 标签后漏恢复的屏幕 SPI 状态（`SPCTL=spctl_bak; SPSTAT=SPIF|WCOL; LCD_CS=0`）。
- **教训**：HSSPI 的硬件 SS 与 FIFO 与「软件 GPIO 作 CS」的用法不兼容，本项目 CS 是软件 GPIO（LCD_CS=P3.3、FLASH_CS=P4.0），不要开 HSSPI。

### 坑 2：Q9F_1M=000000（QSPI 完全读不到）

- **现象**：1MHz 间接读 0x9F 读回全 0。
- **根因**：`P4BP / P5BP`（端口模式用户控制位，手册 14.1.9）未清零。复位值默认 1（用户控制），导致我用 PxM0/PxM1 把 IO0-3 配成准双向，QSPI 数据阶段 IO 无法在输入/输出/高阻间快速切换，高速数据读回全 0。
- **修复**：`Flash_QSPI_PinConfig()` 增加 `P4BP &= ~0x06; P5BP &= ~0x0c;`，让硬件自动管 IO0-3 端口模式（对齐官方例程）。
- **教训**：QSPI 引脚**不要**手动配 PxM0/PxM1 为准双向，必须清 BP 位让外设自动配置。

### 坑 3 ⭐：JEDEC ID 真值认知错误（C84016 vs C46016）

- **现象**：QSPI 读回 `C46016`，一度误判为「第 3 字节读错」，反复折腾时序。
- **真相**：GT25Q32AU 的 JEDEC ID 真值就是 **C46016**（用可靠的软件 SPI 实测确认），不是常见的 C84016。前两字节 C4 60 一直是对的，QSPI 链路早就通了。
- **修复**：加「软件 SPI 读 JEDEC」基准对照（`Q9F_SW`），把校验值改成 C46016。
- **教训**：**先确立基准真值再排查**。不要用「印象中的型号 ID」当判断标准，用软件 SPI 这类可靠路径实测一次。

### 坑 4：第 3 字节反复错（C46060 / C460FF / C46057）

- **现象**：Q9F_1M 第 3 字节在 16/60/FF/57 之间反复跳。
- **根因**：0x9F 是「无地址无 dummy、仅 3 字节数据」的超短传输，**TCF 置位时第 3 字节可能还没进 FIFO**，读到空值/残留。
- **修复**：读数据段改为「等 TCF → 再等 FLEVEL≥3（3 字节全进 FIFO）→ 读 3 字节」。
- **教训**：短传输读 FIFO 不能只看 TCF，要等 FLEVEL 够数。

### 坑 5：QE 位未置位 + 写 SR2 方式错误

- **现象**：四线读（0x6B）全 FF，间接读正常。
- **根因**：① `Flash_QSPI_EnsureQE()` 定义了但**从未调用**；② 旧的写 QE 用 `0x01`(写 SR1) 写两字节，方式错误。
- **修复**：SelfTest 里（切 QSPI 引脚组之前、软件 SPI 还可用时）调用 EnsureQE；EnsureQE 改用 `0x50`(使能易失性 SR) + `0x31`(写 SR2) 单独写 SR2=0x02。
- **验证**：日志 `QE_ok=01 SR2=02` 确认 QE 置位成功。

### 坑 6：间接读 0x0B 读到 FIFO 残留（TCF=00）

- **现象**：`S1_IND got=16161616... TCF=00`，读到的是 JEDEC 残留的 16。
- **根因**：带地址读命令「写 AR 时 ADMODE=00」不满足触发条件，命令根本没发出。
- **修复**：间接读诊断改为「先 IMODE/ADMODE=01，再写指令/地址触发」的正确顺序。
- **教训**：这就是 §三 铁律 1 的第一次应验。

### 坑 7：ReadJEDEC 结尾关 QSPI 导致后续命令失效

- **现象**：间接读 0x0B 仍读残留、TCF=00，DMA 又变回 timeout。
- **根因**：`Flash_QSPI_ReadJEDEC` 结尾 `QSPI_CR1=0` 关闭了 QSPI，后续所有操作都假设 QSPI 已使能，实际是关闭态。
- **修复**：去掉结尾的 CR1=0，**QSPI 一次使能、全程保持**（对齐官方「init 一次一直使能」的架构）。

### 坑 8 ⭐：u8 循环变量死循环（最隐蔽、最浪费时间的坑）

- **现象**：加 DMA256 实验后，日志卡在 Q4_IND 之后，连 ReadDMA 里第一行分步日志（DMA1）都没打印，看门狗周期性复位。
- **根因**：`u8 xdata j; for(j=0; j<256; j++) dma_buf[j]=0xAA;` —— **j 是 u8（0~255），`j<256` 永远成立，j++ 到 255 溢出回 0，死循环**。
- **修复**：j 从 u8 改 **u16**。
- **教训（血泪）**：**C51 的 `for(u8 j=0; j<256; j++)` 是经典死循环陷阱（u8 永远 <256）。任何循环上界 ≥256 的计数循环必须用 u16 或更大类型。** 这个低级 bug 浪费了多轮「对齐官方例程」的排查，实际是加 DMA256 实验时自己引入的。

### 坑 9 ⭐：CKCON=0 照搬 C251 例程导致总线竞争

- **现象**：卡死。
- **根因**：官方 QSPI DMA 例程**全是 C251（32 位）内存模型**，其 `CKCON=0` 在 C251 下合法；但本项目是 **C51（8 位）SMALL 模式**，`CKCON=1` 才是「启用 DMA 时 XRAM 访问速度=1」的正确值（解决 DMA 与 CPU 同时访问 xdata 的总线仲裁）。照搬 CKCON=0 → 总线竞争卡死。
- **修复**：保持 CKCON=1。
- **教训**：**「对齐官方例程」不能盲目照搬**。官方 C251 例程的 CKCON、寄存器时序都是 C251 内存模型下的配置，本项目 C51 模式必须保持自己的验证值。

### 坑 10 ⭐：写 CCR1=0 误触发命令（卡死）

- **现象**：日志卡在 Q4_IND 之后。
- **根因**：ReadDMA 清残留代码 `QSPI_CCR2=0x00; QSPI_CCR1=0x00;` —— CCR2=0 后 ADMODE=00，此时 CCR4 的 FMODE 残留=01（间接读），满足「写 CCR1 触发」条件，`CCR1=0x00` 误触发一条「指令=0x00」的读命令，Flash 不响应 → QSPI 永久 BUSY。
- **修复**：删掉 `QSPI_CCR1=0x00` 这行（CCR1 会在配帧阶段写 cmd 覆盖，无需预清）。
- **教训**：§三 铁律 2 的应验。

### 坑 11 ⭐：DMA 读 AR 写入时机错误

- **现象**：DMA 读 timeout（`SR1=00 SR2=01 STA=00`，QSPI 命令没启动），而间接读正常。
- **根因**：ReadDMA 里 AR 在 ADMODE=00 时写，之后打开 ADMODE 却没重写 AR，命令从头到尾没被「武装」。（间接读早就改成「AR 最后写」所以通了，ReadDMA 没跟着改。）
- **修复**：ReadDMA 配帧顺序改为：CCR4(FMODE) → DLR → CCR3(DCYC) → CCR2(ADSIZE) → CCR2(IMODE+ADMODE=01) → CCR4(DMODE) → CCR1(写指令) → DMA 侧全配好 → **最后写 AR4~AR1 触发** → DMA_QSPI_CR=0xA1。
- **教训**：§三 铁律 1 的第二次应验，也是 DMA 读 timeout 的真根因。

### 坑 12 ⭐：DMA 传输中途改 QSPI_CR4 时钟（数据全 FF 的最终根因）

- **现象**：DMA 触发链路已通（`SR1=26 STA=01`），但数据全 FF；四线 @pscr=39 出现 `FE657E657E657E65`（接近正确值 E657，只差首字节错位）。
- **根因**：ReadDMA 原代码在触发前 `QSPI_CR4=0x00`（40MHz 全速）、触发后 `QSPI_CR4=pscr`。**QSPI_CR4 是时钟预分频寄存器，不是「复位 FIFO」寄存器**（官方例程 `SetClockDivider(0)` 的「复位 FIFO 指针」注释是误导）。DMA 传输还没完成就改时钟，破坏 Flash 输出与 QSPI 采样的时序 → 数据错位/全 FF。
- **修复**：删掉这两处，**时钟在函数开头 `QSPI_CR4=pscr` 设一次，全程保持不变**。
- **教训**：§三 铁律 3 的应验。这是「数据全 FF」的最终根因，也是被外部 AI 点破的关键一环。

### 已排除的误判（整个排查链总结）

- ~~C51 不支持 QSPI DMA~~（C51 下 DMA 读已成功）
- ~~XDATA 地址错 / 32K 取余覆盖~~（缓冲区未超 32K，见 §六）
- ~~Flash QE / 引脚 / 四线~~（间接读一直正常）
- ~~CFG=0x20 vs 0xA0~~（0x20 = 使能 DMA 读不中断，合法）
- ~~CKCON / C251 移植问题~~（保持 CKCON=1 即可）
- **真根因链**：u8 死循环 → CKCON 照搬 → CCR1=0 误触发 → AR 时机 → **传输中改 CR4 时钟（全 FF 最终根因）**

---

## 五、最终方案与代码结构

### 5.1 读图路径（`Flash_ReadFast`，flash.c）

```
上电 → Flash_QSPI_SelfTest() 自检
  ├─ 软件 SPI 读 JEDEC（基准 Q9F_SW）
  ├─ EnsureQE（软件 SPI 置 QE 位）
  ├─ QSPI 1MHz 间接读 0x9F 诊断（Q9F_1M）
  ├─ 单线/四线间接读对照（S1_IND / Q4_IND）
  ├─ 单线 DMA 对照 + 四线 DMA 多长度验证（QDMA16 / QDMA256）
  └─ 四线 DMA @8MHz 探测 → 成功 state=1(QUAD_DMA)
       └─ 失败 → 回退 P4 硬件 SPI(20/10M) state=2 → 再失败软件 SPI state=3
```

读图时 state=1 走**三级回退链**，确保绝不黑屏：

```
state=1: 四线 DMA 读 @8MHz (0x6B)        ← 主路径
   ↓ 失败
四线间接读 (0x6B)                         ← 可靠回退
   ↓ 失败
P4 硬件 SPI + DMA_SPI (20M/10M)           ← state=2
   ↓ 失败
软件模拟 SPI                              ← state=3 兜底
```

### 5.2 关键函数

| 函数 | 作用 |
|---|---|
| `Flash_QSPI_ReadDMA(addr, buf, len, pscr, single_line)` | 四线/单线 QSPI DMA 读，时钟函数开头设一次全程不变 |
| `Flash_QSPI_ReadIndirect(addr, buf, len)` | 四线间接读 0x6B（回退路径，chunk≤32） |
| `Flash_QSPI_SelfTest()` | 上电自检 + 探测档位 + 设置 state |
| `Flash_ReadFast()` | 读图统一入口，按 state 分流 |

### 5.3 DMA 读的关键正确写法（最终版）

```c
/* 时钟：函数开头设一次，全程不变（坑 12 的教训） */
QSPI_CR4 = pscr;                          /* 8MHz 时 pscr=4 */
QSPI_DCR1 = 0x11;                         /* CSHT=1 + CKMODE=1(Mode 3) */
QSPI_DCR2 = 0x15;                         /* FSIZE=21 → 4MB */

/* 清 FIFO（避免残留），但【不写 CCR1=0】（坑 10） */
while (QSPI_SR2 & 0x3F) (void)QSPI_DR;

/* 配帧：先 IMODE/ADMODE=01，DMODE 四线 */
QSPI_CCR4 = (QSPI_CCR4 & ~0x0C) | 0x04;   /* FMODE=01 间接读 */
QSPI_DLR1 = (u8)(len - 1);
QSPI_DLR2 = (u8)((len - 1) >> 8);
QSPI_CCR3 = 0x20;                         /* DCYC=8 */
QSPI_CCR2 = (QSPI_CCR2 & ~0x0F) | 0x05;   /* IMODE=01 + ADMODE=01 */
QSPI_CCR4 = (QSPI_CCR4 & ~0x03) | 0x03;   /* DMODE=11 四线 */
QSPI_CCR1 = 0x6B;                         /* 写指令（ADMODE≠0 不触发） */

/* DMA 侧全配好、武装 */
DMA_QSPI_AMT = (u8)(len - 1);
DMA_QSPI_AMTH = (u8)((len - 1) >> 8);
DMA_QSPI_RXAH = (u8)(buf_addr >> 8);
DMA_QSPI_RXAL = (u8)buf_addr;
DMA_QSPI_STA = 0x00;
DMA_QSPI_CFG = 0x20;

/* 最后写 AR → 触发命令（坑 11），此刻 DMA 已待命 */
QSPI_AR4 = (u8)(addr >> 24);
QSPI_AR3 = (u8)(addr >> 16);
QSPI_AR2 = (u8)(addr >> 8);
QSPI_AR1 = (u8)addr;
DMA_QSPI_CR = 0xA1;

/* 等 DMA 完成 */
while (!(DMA_QSPI_STA & 0x01) && --timeout);
```

---

## 六、内存布局与 32K 边界核验

- 读图双缓冲 `s_spi_buf[2][7200]`（每块 15 行 × 240 × 2 字节 = 7200 字节，共 14.4KB）。
- map 文件实测地址：`s_spi_buf` @ xdata **0x0000**，`s_spi_buf[0]`=0x0000~0x1C1F、`s_spi_buf[1]`=0x1C20~0x383F。
- **核验结论**：两者都不跨 0x8000（32K）边界，DMA_QSPI 7200 字节连续读**无「取余覆盖」风险**（官方说明：DMA 的 XRAM 起始地址 + 传输长度总和不能大于 32K，否则回到 0 循环覆盖）。

---

## 七、最终性能数据

| 读图路径 | 整屏 PAGE tot | Flash 读耗时 fl | 屏幕推送 dma |
|---|---|---|---|
| 软件 SPI（最初） | 204ms | — | — |
| P4 硬件 SPI 20M（回退态） | 204~217ms | 100~112ms | 100~105ms |
| 四线间接读 @8MHz | 142ms | 130ms | 12ms |
| 四线间接读 @20MHz | 148ms | 71ms | 72ms |
| **四线 DMA @1MHz** | 288ms | 185ms | 103ms |
| **四线 DMA @8MHz（最终）** | **105ms** | **18ms** | 87ms |

**关键结论**：

1. **DMA 读的最大价值在「零分块开销」**：间接读按 32 字节小分块，命令+地址+8dummy 开销重复 225 次（7200/32），所以 8MHz 间接读 fl 高达 130ms。DMA 读一次命令搬整块 7200 字节，fl 直接降到 18ms（**快 7 倍**）。
2. **时钟档位有陷阱**：间接读稳定档（20MHz）≠ DMA 读稳定档（8MHz）。20MHz 档 DMA 会错位（FE65），1MHz 档又太慢（288ms 反而比间接读慢一倍），最终 **8MHz 是最优平衡点**。
3. **剩余瓶颈在屏幕侧**：dma=87ms（LCD 硬件 SPI @20MHz 推 64800 字节）已成新瓶颈，这是 LCD SPI 时钟上限，非 QSPI 任务范围。

---

## 八、经验教训（跨项目复用）

### 8.1 C51 专属陷阱

1. **`for(u8 j=0; j<256; j++)` 死循环** —— u8 永远 <256，任何上界 ≥256 的计数循环必须用 u16。
2. **CKCON 必须保持 1**（C51 模式），官方 C251 例程的 CKCON=0 不能照搬。
3. **C51 SMALL 模式的 overlay 机制**：函数内较大的局部数组可能与其他变量地址重叠，做 DMA 对照实验要用文件级 `static` 缓冲区。

### 8.2 QSPI 专属陷阱

4. **带地址读命令靠「写 AR」触发**，前提 ADMODE 已=01。
5. **清残留绝不写 CCR1=0**（ADMODE=00 + FMODE=01 时会误触发 0x00 命令卡死）。
6. **QSPI_CR4 是时钟分频寄存器，不是「复位 FIFO」**，传输中改它必错位。
7. **短传输（0x9F）读 FIFO 要等 FLEVEL 够数**，不能只看 TCF。
8. **QSPI 引脚不要手动配 PxM0/PxM1 为准双向**，必须清 BP 位让硬件自动管。
9. **QSPI 一次使能、全程保持**，不要反复 CR1=0/EN。

### 8.3 方法论

10. **先确立基准真值再排查**（用软件 SPI 实测 JEDEC，别用印象中的型号 ID）。
11. **「对齐官方例程」不能盲目照搬** —— 先确认官方例程的编译器（C251）和内存模型是否与项目（C51）一致。
12. **排查用「黄金对照实验」分层隔离**：间接读（非 DMA）vs DMA 读，单线 vs 四线，16 vs 256 字节，逐步锁定问题层。
13. **预填哨兵值（0x55/0xAA）判断 DMA 是否真写缓冲**：读后 55=未写（地址错）/ FF=写 FF / E657=成功，三分类快速定位。

---

## 九、交付物与版本

### 9.1 关键提交

| 提交 | 说明 |
|---|---|
| `60af2a4` | QSPI DMA 读 Flash 打通（根因：传输中改 CR4 时钟） |
| `5a94a15` | 读图路径切四线 DMA @1MHz（三级回退链） |
| `d95b22a` | DMA 读 1MHz → 8MHz（最终提速版本） |

### 9.2 最终验收状态

- ✅ Keil 编译 **0 Error 0 Warning**
- ✅ `main.hex` 生成（code=11370，data=113.2，xdata=21657）
- ✅ 无内存溢出（XDATA 21.6KB < 32K）
- ✅ `UART_LOG_EN=1` 保持
- ✅ SMALL 模式未动、`hardware/` 未改
- ✅ 串口烧图（`Flash_Read` / `UART_FlashProcess`）全程可用
- ✅ 四线 DMA 读 @8MHz 稳定，整屏 105ms、局部差分 41ms

### 9.3 主要修改文件

- `software/source/flash.c` —— QSPI 驱动、自检、读图路径（本次核心）
- `software/source/lcd.c` —— 真乒乓双缓冲读图（配套）
- `.workbuddy/QSPI-DMA卡死-issue.md` —— 排查中途写给外部 AI 分析的 issue（历史存档）

---

## 十、一句话总结

> 打通 AI8051U 硬件 QSPI 四线 DMA 读 Flash，本质是**吃透「谁写什么寄存器才真正发枪」的触发规则 + 躲开 C51 的 u8 死循环/CKCON 陷阱 + 认清「CR4 是时钟不是复位 FIFO」**。最终整屏读图 105ms，Flash 读耗时 18ms（较软件 SPI 降一个数量级），并保留了「DMA → 间接读 → 硬件 SPI → 软件 SPI」四级回退，确保任何情况下都不黑屏、不破坏烧图。

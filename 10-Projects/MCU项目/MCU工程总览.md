---
created: "2026-07-23"
type: project-index
domain: MCU
source_root: "E:/Ken/MCU"
tags:
  - project/mcu
---

# MCU 工程总览

源目录：`E:\Ken\MCU`

## 已识别工程与资料族

| 系列 | 工程/资料 | 方向 | 整理状态 |
| --- | --- | --- | --- |
| 通用 C | `flyCtrl` | 无动态内存的 MCU 飞控算法库 | 已建项目卡 |
| N32 | `LedCode/LED_Bootloader` | N32G030 串口 OTA Bootloader | 已建项目卡 |
| N32 | `LedCode/LED_Tool` | LED 上位机工具 | 待补充 README |
| N32 | `SvCode/Sv_Tool` | 上位机工具 | 待补充 README |
| N32 | `LedCode/jlink_download` | Boot、APP、OTA 信息页烧录 | 已纳入 OTA 知识 |
| AT32 | `PadCode/Tool` | 垫体相关 Qt 工具 | 待补充 README |
| AT32 | `ota_tool` | OTA 上位机工具 | 待与 N32 协议对比 |
| MM32F0 | `LibSamples_MM32F0010` | ADC、CRC、FLASH、GPIO、I2C、SPI、TIM 等例程 | 作为参考库索引 |
| HC32 | `HC32F460JEUA/reverse_out` | 逆向/分析输出 | 待核对范围 |
| N32/床垫 | 智能床垫 LED 灯板资料 | RS485、ADXL345、WS2812B | 已建项目卡 |

## MCU 资料生态

- `E:\Ken\Data\GD32`：GD32F4 数据手册、应用笔记、显示屏与外设资料。
- `E:\Ken\MVs`：BP10/BP1048 系列 SDK、蓝牙音频、原理图和开发指南。
- `E:\Ken\MCU\N32`：N32 工程、数据手册、压力传感器和下载工具。
- `E:\Ken\MCU\MM32`：MM32 固件库、Keil Pack 与例程。

## 共性知识

- Bootloader/APP Flash 布局、向量表与断电安全 OTA。
- UART、RS485、CAN、LIN、USB HID 设备通信。
- 传感器轴向、滤波、校准和实时控制。
- J-Link/Keil/CMake/ARM GCC 构建与烧录。

## 待办

- [ ] 为 AT32、N32 工具补充芯片型号、连接方式和构建说明。
- [ ] 对各 OTA 协议建立兼容性对照表。
- [ ] 把芯片手册与应用笔记按“芯片—外设—问题”建立索引。
- [ ] 从 ErrorLog 中提炼可复现故障，避免直接复制含设备信息的原日志。

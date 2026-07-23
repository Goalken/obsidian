---
created: "2026-07-23"
type: resource-index
tags:
  - resource/hardware
---

# E:\Ken 芯片与硬件资料索引

> 原始 PDF 保留在源目录。本页只记录资料族，避免把大量厂商文档复制进 Git 仓库。

| 资料族 | 源路径 | 主要内容 |
| --- | --- | --- |
| GD32 | `E:\Ken\Data\GD32` | GD32F4 数据手册、固件库、USB/IAP、FATFS、LVGL、EMC、显示屏与外设 |
| N32 | `E:\Ken\MCU\N32` | N32 工程、N32G030/N32F105 相关资料、压力传感器、下载工具 |
| MM32 | `E:\Ken\MCU\MM32` | MM32F0 Keil Pack、固件库例程、开发板原理图 |
| MVs/BP10 | `E:\Ken\MVs` | BP1048 系列数据手册、蓝牙音频 SDK、BQB 与应用开发指南 |
| GD32F427 小系统板 | `E:\Ken\Data\GD32\慧勒智远GD32F427ZGT6V1.2小系统板` | 核心板、显示屏、Flash、SRAM、EEPROM 与触摸芯片资料 |

## 常用专题入口

- Bootloader/IAP：在 GD32 与 N32 目录搜索 `IAP`、`Bootloader`、`OTA`。
- 显示与触控：在 GD32 小系统板目录查看 LT768x、GT911/GT1151Q 与屏幕规格。
- 存储：W25Q128、AT24C02、SRAM、FATFS/LFS。
- 音频与蓝牙：`E:\Ken\MVs\...\documents` 与 middleware/audio、bluetooth。

## 建议

- 新建芯片笔记时记录完整料号、文档版本、页码和验证板卡。
- 不同厂商同名外设的寄存器和时序不能直接类推。

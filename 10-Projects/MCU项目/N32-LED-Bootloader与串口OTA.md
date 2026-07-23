---
created: "2026-07-23"
type: project
domain: MCU/N32
source_path: "E:/Ken/MCU/N32/LedCode/LED_Bootloader"
tags:
  - project/mcu
  - ota
  - bootloader
---

# N32 LED Bootloader 与串口 OTA

## 平台

- MCU：N32G030 系列。
- 串口：LPUART，115200，8N1，无硬件流控。
- TX：PA1；RX：PA0。

## Flash 布局

| 区域 | 地址 | 大小 |
| --- | --- | ---: |
| Bootloader | `0x08000000–0x08001FFF` | 8 KB |
| APP | `0x08002000–0x08007DFF` | 24064 B |
| OTA 信息页 | `0x08007E00–0x08007FFF` | 512 B |

## 升级链路

`进入 OTA → 下发大小/CRC → 擦除 APP → 分包写入 → 整包 CRC → 写有效信息页 → 跳转 APP`

## 断电安全机制

- `CMD_INFO` 先擦除 OTA 信息页，使旧有效标记失效。
- 只有 `CMD_END` 完成整包 CRC 后才写入有效标记。
- 启动 APP 需同时满足向量表、有效标记和 APP CRC。
- 中途断电后停留在 Bootloader，不跳转半写入 APP。

## 协议要点

- 帧头 `55 AA`，主命令 `0xA1`。
- 帧长度为大端；payload 中大小、CRC、偏移为小端。
- CRC16 多项式 `0x1021`，初值 `0x0000`。
- 单包固件数据最大 128 B，offset 必须 4 字节对齐。
- 当前协议无序号、窗口与内建超时，上位机需逐包等待 ACK。

## 源资料

- `E:\Ken\MCU\N32\LedCode\LED_Bootloader\docs\serial_ota_protocol.md`
- `E:\Ken\MCU\N32\LedCode\jlink_download\readme.md`

## 相关知识

- [[串口OTA与Bootloader设计]]

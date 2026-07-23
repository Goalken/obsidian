---
created: "2026-07-23"
type: knowledge
domain: CAN/LIN
tags:
  - knowledge/protocol
  - can
  - lin
---

# CAN 与 LIN 泵阀协议要点

## CAN 控制

- Classical CAN，500 kbit/s，11-bit 标准帧。
- 控制 ID `0x015`，DLC 4；Data[2:3] 为 8 路、每路 2 bit 的完整状态。
- `00=停止`、`01=充气`、`10=泄气`、`11=保留`。
- 反馈 ID `0x023`，DLC 8；字节到 CH 的映射不是自然顺序。
- 反馈为百分比；工具估算表压约为 `percent × 0.40675 kPa`，不能称为帧内直接压力。

## LIN 控制

- LIN 2.1，19.2 kbit/s，主机模式，13-bit Break，增强校验。
- 控制 Frame ID `0x02`，线上 PID `0x42`，8 字节。
- Data[6:7] 为 16 路泵阀位图，低字节在前。
- V15 为气泵，V00 为主气路阀；充气组合为 `V15 | V00 | IN`，泄气只打开 `OUT`。
- 压力 PID 为 `0xA3`、`0x64`、`0x25`；每个压力信号 12 bit，`Pressure_kPa = Raw × 0.1`。

## 实现原则

1. 区分 LIN Frame ID 与 PID。
2. 每次发送完整状态，修改单路时保留其他活动位。
3. 多字节位图和 12-bit 信号严格按 LDF 位序打包。
4. 收到无效长度或校验错误时不更新 UI。
5. 异常、停止和断开前先下发全零状态。

## 来源

- [[USB2CAN与泵阀控制工具]]
- `E:\Ken\Qt\Code\usb2can\docs\CAN通道控制与反馈协议.md`
- `E:\Ken\Qt\Code\usb2can\docs\LIN泵阀压力控制协议.md`

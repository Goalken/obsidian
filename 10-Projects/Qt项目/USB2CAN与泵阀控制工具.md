---
created: "2026-07-23"
type: project
domain: Qt
source_path: "E:/Ken/Qt/Code/usb2can"
tags:
  - project/qt
  - protocol/can
  - protocol/lin
---

# USB2CAN 与泵阀控制工具

## 范围

- Classical CAN 8 通道充气、泄气、吸气与百分比反馈。
- LIN 2.1 七路泵阀控制和多路 12-bit 压力采集。
- 协议说明依据当前工具代码与 LDF 整理；目前未提供 DBC。

## 关键安全要求

- 控制帧发送完整状态，不发送增量命令。
- 停止、断开 USB/CAN/LIN 或通信异常前，显式发送全零状态。
- LIN 充气必须建立 `气泵 + 主气路阀 + 目标进气阀` 的有效气路。
- 同一路进气阀和泄气阀不可同时开启。
- CAN 百分比反馈推导出的压力是估算值，不是帧内直接测量值。

## 源资料

- `E:\Ken\Qt\Code\usb2can\docs\CAN通道控制与反馈协议.md`
- `E:\Ken\Qt\Code\usb2can\docs\LIN泵阀压力控制协议.md`

## 相关知识

- [[CAN与LIN泵阀协议要点]]
- [[泵阀通信安全检查]]

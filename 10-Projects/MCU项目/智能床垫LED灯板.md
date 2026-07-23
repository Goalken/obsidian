---
created: "2026-07-23"
type: project
domain: MCU/N32
source_path: "E:/Ken/cClaw/temp/smart_mattress_led"
tags:
  - project/mcu
  - smart-mattress
  - rs485
---

# 智能床垫 LED 灯板

## 系统定位

以 N32G030F6S7 为核心，控制 WS2812B RGBW 灯、采集 ADXL345 加速度，并通过 SP3485/RS485 与主控制器通信。

## 模块

- LED：颜色、亮度、渐变、呼吸、闪烁与定时。
- 运动检测：加速度采集、滤波、姿态与运动状态判断。
- 通信：RS485 帧封装、解析、地址管理与异常恢复。
- 系统：初始化、任务调度、看门狗、错误恢复与升级。

## 初步协议框架

`AA + 地址 + 命令 + 长度 + 数据 + CRC + 55`

此格式来自架构摘要，正式实现前必须以源码和通信双方实际协议为准。

## 指标与风险

- 目标 LED 刷新 ≥30 Hz、传感器采样 ≥10 Hz、命令响应 <100 ms。
- WS2812 时序、RS485 半双工方向切换和 LED 峰值电流需实测。
- 架构摘要中的功耗与可靠性指标尚未看到测试证据，标记为待验证。

## 源资料

- `E:\Ken\cClaw\temp\智能床垫LED灯板软件架构_中文摘要.md`
- `E:\Ken\cClaw\temp\smart_mattress_led`

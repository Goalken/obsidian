---
created: "2026-07-23"
type: knowledge
domain: Linux/USB
tags:
  - knowledge/linux
  - usb/hid
  - ota
---

# Linux hidraw 固件升级

## Windows 到 Linux 的迁移

- Windows 的 `SetupAPI + HidD_*` 设备发现应替换为 Linux `hidraw + ioctl`。
- HID Report Descriptor、usage page/usage、VID/PID 与接口号共同决定设备匹配。
- 某些内核未完整暴露 usage 信息，需要 VID/PID 兜底，但必须避免误选同型号其他接口。

## 升级流程要点

- 先验证固件容器、分包结构与 CRC。
- reset 后等待设备以 Boot 身份重新枚举。
- 每个固定大小分组发送后等待 ACK。
- 重新枚举时间必须可配置，不能把 Windows 的经验时序当成 Linux 常量。
- 记录 hidraw 路径、VID/PID、接口、发送阶段和 ACK，便于现场诊断。

## 建议增强

- 命令行支持 `--vid --pid --interface`。
- 增加协议级日志与原始 HID 报告转储开关。
- 评估 hidapi 后端，提升发行版兼容性。
- 为无设备环境提供容器解析和分包单元测试。

## 来源

- [[MVS-Linux-USB-HID升级工具]]

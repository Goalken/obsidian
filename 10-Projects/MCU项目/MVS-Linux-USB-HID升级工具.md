---
created: "2026-07-23"
type: project
domain: Linux/MCU
source_path: "E:/Ken/Linux/mvs_tool"
tags:
  - project/linux
  - usb/hid
  - ota
---

# MVS Linux USB HID 升级工具

## 目标

把原 Qt/Windows 设备升级流程提炼为适合 Linux ARM 量产环境的纯 C CLI 工具。

## 当前能力

- MVA 文件读取与 CRC16。
- 解析 Code、Const、Config 包并提取 FlashBoot。
- Linux `hidraw` 枚举、Feature Report reset 和设备重枚举。
- 以 `256 B × 16 = 4 KB` 分组发送并等待 ACK。
- 支持本机构建与 ARM 交叉编译。

## 平台差异

- Windows `SetupAPI + HidD_*` 改为 Linux `hidraw + ioctl`。
- usage 信息不完整时退化到 VID/PID 辅助匹配。
- 设备重枚举、历史固定值和时序需要在目标板实测。

## 源资料

- `E:\Ken\Linux\mvs_tool\README.md`
- `E:\Ken\Linux\mvs_tool\linux_mvs_upgrader_src_v4_boot_libusb`

## 相关知识

- [[Linux hidraw固件升级]]

---
created: "2026-07-23"
type: project-group
domain: Qt
source_path: "E:/Ken/Qt/Code"
tags:
  - project/qt
  - production-test
---

# Qt 产测与控制工具族

## 工程组

- `ProductionTestTool`
- `ProductionTestTool_new`
- `ProductionTestTool_AiDi`
- `ProductionTestTool_En`
- `ProductionTestTool_En_Mexico`
- `PadTool`
- `LED`
- `ValveCtrl`
- `SmartMattressTool`
- `SmartMattressTool_3D`

## 当前判断

这些目录均包含 qmake 工程入口，属于设备产测、垫体、LED、阀体或智能床垫相关桌面工具。由于大部分工程缺少统一 README，本笔记不判断哪个目录是正式主线，也不推断各客户版本的具体差异。

## 建议统一补充的工程元数据

- 产品/客户与适用硬件。
- Qt 版本、编译器、Kit 与构建命令。
- USB/串口/CAN/LIN 设备依赖及驱动版本。
- 产测流程、校准数据与报告输出位置。
- 多语言差异、发布版本和正式主线。
- 断电、通信丢失和急停行为。

## 待办

- [ ] 对各 `.pro`、入口和主要窗口做一次只读审阅。
- [ ] 建立变体差异表，选定主线工程。
- [ ] 把通用设备通信层与业务/客户定制层分离记录。

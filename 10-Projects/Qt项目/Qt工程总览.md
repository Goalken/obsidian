---
created: "2026-07-23"
type: project-index
domain: Qt
source_root: "E:/Ken/Qt/Code"
tags:
  - project/qt
---

# Qt 工程总览

源目录：`E:\Ken\Qt\Code`

## 已识别工程

| 工程 | 构建入口 | 主要方向 | 整理状态 |
| --- | --- | --- | --- |
| Meridian3D | `Meridian3D.pro` | Qt Quick 3D 人体经络教学 | 已建项目卡 |
| QremTools | `QremTools.pro` | 压力垫数据与 Qt Quick 3D 可视化 | 已建项目卡 |
| usb2can | `USB2CAN_Test.pro` | USB-CAN、CAN/LIN 泵阀控制 | 已建项目卡 |
| ProductionTestTool | `ProductionTest.pro` | 量产测试工具 | 已归组，待补充细节 |
| ProductionTestTool_AiDi | `ProductionTestTool_AiDi.pro` | 客户/版本变体 | 已归组，待补充差异 |
| ProductionTestTool_En | `ProductionTestTool_En.pro` | 英文版本 | 已归组，待补充差异 |
| ProductionTestTool_En_Mexico | 对应 `.pro` | 墨西哥英文版本 | 已归组，待补充差异 |
| ProductionTestTool_new | `ProductionTestTool.pro` | 新版产测工具 | 已归组，待确认主线 |
| SmartMattressTool | `SmartMattressTool.pro` | 智能床垫工具 | 待补充 README |
| SmartMattressTool_3D | `SmartMattressTool_3D.pro` | 智能床垫三维工具 | 待补充 README |
| PadTool | `PadTool.pro` | 垫体控制/测试 | 待补充 README |
| LED | `LED.pro` | LED 控制工具 | 待补充 README |
| ValveCtrl | `ValveCtrl_uart.pro` | 串口阀体控制 | 待补充 README |
| libusb_demo | `libusb_demo.pro` | libusb 验证程序 | 待补充 README |
| self_adaptive | `self_adaptive.pro` | 自适应算法工具 | 待补充 README |

## 共性知识

- Qt Widgets 与 QML/Qt Quick 3D 混合嵌入。
- qmake 工程维护、静态 Qt 构建和 MSVC 运行库一致性。
- USB、CAN、LIN、串口等设备通信与安全停机。
- 压力阵列的滤波、归一化与 GPU 实时可视化。

## 待办

- [ ] 为没有 README 的工程补充目标、硬件依赖和运行方法。
- [ ] 明确 ProductionTestTool 各变体之间的主线与差异。
- [ ] 记录每个工程可用的 Qt 版本、Kit 与部署方式。
- [ ] 将已验证的编译错误沉淀到 `30-Problems/编译错误`。

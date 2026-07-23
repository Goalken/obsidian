---
created: "2026-07-23"
type: resource-index
tags:
  - resource/tools
---

# E:\Ken 软件工具链索引

| 工具链 | 相关工程 | 用途 |
| --- | --- | --- |
| Qt 6 + qmake | `E:\Ken\Qt\Code` | Widgets、QML、Quick 3D、设备上位机 |
| Qt 6 + CMake | `E:\Ken\SummaryNotes\VideoNote` | Qt 桌面端与多模块构建 |
| MSVC / nmake | Meridian3D 等 | Windows Qt 构建、静态运行库 |
| Keil / J-Link | `E:\Ken\MCU\N32`、MM32、AT32 | MCU 编译、调试与量产烧录 |
| ARM GCC / CMake | `E:\Ken\MCU\flyCtrl` | 可移植 MCU C 算法库 |
| Linux GCC / Make | `E:\Ken\Linux\mvs_tool`、`E:\Ken\cClaw` | Linux ARM 工具与 C 运行时 |
| FFmpeg / ffprobe | VideoNote | 媒体探测与音频提取 |
| Python / FastAPI / pytest | VideoNote、QuanTrading | 本地 AI 后端、研究模型与测试 |
| llama.cpp / GGUF | VideoNote | 本地 LLM 推理 |
| faster-whisper | VideoNote | 本地语音识别 |

固件发布物及校验值见 [[固件二进制索引]]。

## 环境记录建议

- 每个项目记录准确版本、安装路径、构建命令和成功日期。
- 绝对路径放在本机配置示例，不写入可共享的默认配置。
- Qt 静态与动态 Kit 分开命名，避免复用 Makefile 和对象文件。

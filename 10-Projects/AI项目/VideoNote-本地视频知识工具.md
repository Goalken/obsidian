---
created: "2026-07-23"
type: project
domain: AI/Qt
status: mvp
source_path: "E:/Ken/SummaryNotes/VideoNote"
tags:
  - project/ai
  - project/qt
  - local-ai
---

# VideoNote：本地视频知识工具

## 目标

在 Windows 11 本地把学习视频转成带时间戳的结构化笔记，并支持在 Qt 播放器中点击笔记跳转到原视频位置。

## 技术栈

- Qt 6 Widgets、Multimedia、Network 与 C++17。
- FastAPI、SQLite、Pydantic。
- FFmpeg/ffprobe、faster-whisper。
- llama.cpp OpenAI 兼容接口与 GGUF 模型。

## MVP 链路

`视频 → 媒体探测 → 16 kHz 音频 → Whisper 转写 → 时间切片 → 分段总结 → 合并 → Markdown/HTML/SRT → Qt 查看与跳转`

## 工程优点

- 数据和模型可留在本机。
- 每阶段缓存，支持失败续跑与取消。
- Mock LLM 测试不依赖真实模型。
- 外部进程由 Qt 管理，UI 线程不执行长任务。
- 原视频不复制，只记录路径。

## 当前边界

MVP 不包含视频下载、OCR、关键帧、说话人分离、云端模型、多视频向量知识库和总结视频。

## 源资料

- `E:\Ken\SummaryNotes\VideoNote\README.md`
- `E:\Ken\SummaryNotes\VIDEO_NOTE_TOOL_CODEX_SPEC.md`

## 相关知识

- [[本地视频转知识笔记架构]]

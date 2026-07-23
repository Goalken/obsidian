# Obsidian 技术知识库

这是一个面向 **Qt、MCU/嵌入式、通信协议、Linux 和本地 AI** 的中文 Obsidian 工程知识库。

知识库将 `E:\Ken` 下分散的工程文档、技术结论、调试经验和资料入口整理成相互连接的 Markdown 笔记。源码、SDK、模型、固件及大型原始资料仍保留在原目录，仓库主要保存可检索、可复用、可追溯的知识摘要。

## 主要内容

- Qt：Qt Widgets、QML、Qt Quick 3D、静态发布、USB/CAN/LIN 上位机和产测工具。
- MCU：N32、AT32、MM32、GD32、Bootloader、串口 OTA、飞控和智能床垫控制。
- Linux：USB HID/hidraw 固件升级及交叉编译。
- AI：本地视频转结构化笔记、faster-whisper、llama.cpp、C 语言 Agent 运行时。
- 工程管理：项目卡、技术决策、问题排查、资源索引和每日复盘模板。

核心入口：

- [首页](首页.md)
- [工程总索引](工程总索引.md)
- [Qt 工程总览](10-Projects/Qt项目/Qt工程总览.md)
- [MCU 工程总览](10-Projects/MCU项目/MCU工程总览.md)
- [AI 与智能代理工程总览](10-Projects/AI项目/AI与智能代理工程总览.md)

## 特点

- 使用 Obsidian 原生 `[[双向链接]]` 连接项目、知识、问题和资源。
- 支持全局关系图谱与单篇笔记的局部关系图。
- 使用统一 YAML 属性，便于按领域、类型和状态检索。
- 提供每日笔记、项目、技术知识、问题排查、技术决策和资源索引模板。
- 重要知识保留源工程路径和文档依据，未验证内容明确标记为“待验证”。
- 不依赖社区插件即可完成基础浏览、模板和关系图谱功能。

## 目录结构

```text
Obsidian-Knowledge
├── 00-Inbox                 临时记录与待整理内容
├── 01-Daily                 每日工作、学习和调试日志
├── 10-Projects              Qt、MCU、ESP32 和 AI 项目
├── 20-Knowledge             可复用技术知识
├── 30-Problems              编译、崩溃、硬件和调试问题
├── 40-Resources             芯片、工具、仓库和学习资料索引
├── 90-Templates             Obsidian 笔记模板
└── 99-Attachments           图片、PDF 和其他附件
```

## 使用方法

1. 安装 [Obsidian](https://obsidian.md/)。
2. 启动 Obsidian，选择“打开本地仓库”。
3. 选择本仓库根目录作为 Vault。
4. 打开 `首页.md` 或 `工程总索引.md` 开始浏览。
5. 点击左侧“关系图谱”图标查看知识节点之间的连接。

仓库已配置：

- 模板目录：`90-Templates`
- 每日笔记目录：`01-Daily`
- 附件目录：`99-Attachments`
- 自动更新内部链接：启用

## 推荐工作流

`捕获 → 归类 → 提炼 → 链接 → 验证 → 复盘`

- 新内容先放入 `00-Inbox`。
- 有明确目标和交付物的内容进入 `10-Projects`。
- 可跨项目复用的原理和方法进入 `20-Knowledge`。
- 可复现的故障、根因和修复进入 `30-Problems`。
- 外部数据手册、工具与课程在 `40-Resources` 建立索引。
- 在笔记末尾用 `[[相关笔记]]` 建立知识连接。

## 数据与隐私

- 本仓库不包含 `E:\Ken` 下的完整源码、第三方 SDK、模型、原始业务文档或固件二进制。
- 笔记中的本地绝对路径用于在原电脑上追溯来源，在其他设备上可能无法直接打开。
- 上传日志、协议、截图或配置前，应检查客户信息、设备标识、密钥和其他敏感数据。

## 模板与许可来源

Vault 基础配置来自 [andrewmcodes/obsidian-beginner-vault-template](https://github.com/andrewmcodes/obsidian-beginner-vault-template)，笔记模板结构参考并改编自 [llZektorll/OB_Template](https://github.com/llZektorll/OB_Template)。详细署名见 [ATTRIBUTION.md](ATTRIBUTION.md)。

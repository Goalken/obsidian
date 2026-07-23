---
created: "2026-07-23"
type: knowledge
domain: AI/C
tags:
  - knowledge/ai
  - c
  - agent-runtime
---

# 本地 C 语言 Agent 运行时

## 已观察到的工程

- `E:\Ken\cClaw\openclaw-c`
- `E:\Ken\cClaw\openclaw-c-minimal`
- `E:\Ken\cClaw\openclaw-fixed`

## 最小运行时结构

- 配置文件加载。
- REPL 输入循环。
- 模型/代理请求与响应处理。
- 工具注册与分发。
- 受限工作区中的读写工具。

当前 README 展示的工具包括 echo、read_file 和 write_file。工程定位是可编译骨架，不应据此推断已具备完整安全隔离、并发、流式传输或生产级错误恢复。

## C 实现关注点

- 所有长度、路径和 JSON 缓冲区必须有上限。
- 工具执行应区分只读与写入权限，并限制工作区边界。
- 网络超时、HTTP 状态、JSON 解析和内存释放路径都必须可测试。
- REPL 输入和模型输出均是不可信数据。
- 避免把密钥写入配置示例或提交到 Git。

## 来源

- `E:\Ken\cClaw\openclaw-c\README.md`

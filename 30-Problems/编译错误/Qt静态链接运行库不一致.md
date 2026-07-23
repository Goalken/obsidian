---
created: "2026-07-23"
type: problem
domain: Qt/MSVC
status: documented
tags:
  - problem/compile
  - qt/static
---

# Qt 静态链接运行库不一致

## 症状

- `LNK2038 RuntimeLibrary`。
- 出现 `__imp_qt_version_tag_*` 等导入符号。
- 生成 exe 后仍依赖 `Qt6*.dll`。

## 根因

- 使用动态 Qt 的 qmake 生成工程，却期望得到全静态程序。
- 静态库和应用分别使用 `/MD` 与 `/MT`。
- 复用了旧 Makefile、对象文件或静态库。
- 静态 QML/Quick3D 插件未显式链接。

## 解决方案

1. 确认 qmake 来自静态 Qt 安装。
2. 对 MSVC 统一 `/MT` 或 `/MTd`。
3. 用同一个 qmake 重新生成并全量构建所有静态库与应用。
4. 显式加入平台和 QML/Quick3D 静态插件。
5. 使用 `dumpbin /dependents` 检查最终 exe。

## 注意

静态 Qt 仍可能通过 `.prl` 声明动态 ICU。若必须消除 ICU DLL，需要重编 Qt 并禁用 ICU，或链接静态 ICU。

## 来源

- [[Meridian3D-人体经络三维软件]]

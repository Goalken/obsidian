---
created: "2026-07-23"
type: project
domain: Qt
status: mvp
source_path: "E:/Ken/Qt/Code/Meridian3D"
tags:
  - project/qt
  - qt/quick3d
---

# Meridian3D：人体经络三维软件

## 目标

使用 Qt 6、Qt Quick/QML、Qt Quick 3D 与 C++ 构建可交互的人体经络教学软件。当前阶段聚焦腿部经脉 MVP。

## 当前实现

- `Meridian3D.pro` 为 qmake subdirs 入口。
- `Meridian3DCore` 静态库承载经脉数据、线段/穴位模型和动画插值。
- `Meridian3DDemo` 渲染腿部占位模型、经络管线、穴位点和流动光点。
- 支持播放/暂停、速度控制、穴位选择、相机旋转与缩放。
- 支持从外部加载 `assets/models/body.glb`；失败时回退到占位模型。

## 关键设计

- 2D 控制面板与 3D 场景在 QML 中组合。
- 真实人体模型不直接进入 qrc，降低许可证、体积与 DRACO 兼容风险。
- DRACO GLB 可通过本地脚本转换为普通 GLB 后交给 `RuntimeLoader`。
- 经络坐标、穴位坐标、模型缩放和相机必须使用统一坐标系。

## 风险

- 人体模型版权与 CC BY-SA 署名/同方式共享要求。
- 穴位在真实人体表面的标定工作量。
- 3D 坐标投影到屏幕后的标签避让。
- 静态 Qt、ICU 与 MSVC `/MT` 运行库依赖的一致性。

## 源资料

- `E:\Ken\Qt\Code\Meridian3D\ReadMe.md`
- `E:\Ken\Qt\Code\Meridian3D\docs\SoftwareFlow.md`
- `E:\Ken\Qt\Code\Meridian3D\docs\StaticBuild.md`
- `E:\Ken\Qt\Code\Meridian3D\docs\ModelImport.md`

## 下一步

- [ ] 用真实人体 GLB 替换占位模型并完成坐标标定。
- [ ] 将硬编码经脉数据迁移到 JSON/SQLite。
- [ ] 建立标签避让与选中状态测试。
- [ ] 固化静态发布构建与依赖检查流程。

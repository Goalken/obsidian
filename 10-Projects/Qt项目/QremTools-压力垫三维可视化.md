---
created: "2026-07-23"
type: project
domain: Qt
source_path: "E:/Ken/Qt/Code/QremTools"
tags:
  - project/qt
  - qt/quick3d
  - pressure-map
---

# QremTools：压力垫三维可视化

## 目标

把 32×32 压力矩阵实时显示为平滑的三维高度和彩色压力图，并集成到现有 Qt 工程。

## 推荐数据链路

```text
32×32 原始压力
→ C++ 校零、坏点修复、时间/空间滤波与固定量程归一化
→ QQuick3DTextureData 上传单通道浮点纹理
→ 固定高密度 UV 网格
→ 顶点着色器采样并位移
→ 片段着色器生成伪彩色、透明度与光照
```

## 关键约束

- 每帧只更新 32×32 压力纹理。
- 高密度网格只在初始化或画质切换时创建。
- 不在 CPU 每帧插值数十万个顶点。
- 不重复创建 Geometry、Model、Texture 或材质对象。
- 矩阵翻转、转置等方向变换集中在一处处理。
- 默认使用固定满量程，避免按当前帧最大值归一化导致颜色跳变。

## 集成方式

- Widgets 工程：`QQuickView + QWidget::createWindowContainer()`。
- QML 工程：直接嵌入 `PressureView.qml`。

## 源资料

- `E:\Ken\Qt\Code\QremTools\CODEX_TASK_QtQuick3D_PressureMap.md`
- `E:\Ken\Qt\Code\QremTools\CODEX_BUILD_TOOLS.md`

## 待办

- [ ] 核对当前工程实际 Qt 版本与图形后端。
- [ ] 记录真实 32×32 数据接口与采样频率。
- [ ] 补充 GPU/驱动兼容性与性能测试结果。

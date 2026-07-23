---
created: "2026-07-23"
type: knowledge
domain: Qt
tags:
  - knowledge/qt
  - qt/quick3d
---

# Qt Quick 3D 工程实践

## 适用场景

- Qt 桌面软件需要 2D 控制面板与 3D 场景混合。
- 实时曲面、医学/教学模型、压力阵列与设备状态可视化。

## Widgets 与 Quick 3D 混合

现有 Widgets 工程可采用：

```text
QQuickView
→ 加载 QML 场景
→ QWidget::createWindowContainer()
→ 放入现有布局
```

必须完整输出 QML 加载错误，并处理容器伸缩、最小尺寸、资源路径和生命周期。

## 实时压力曲面

- 原始压力作为低分辨率纹理上传。
- 固定高密度 UV 网格提供可位移顶点。
- 顶点着色器采样压力并改变高度。
- 片段着色器生成伪彩色与光照。
- 每帧只更新纹理，不重建场景对象。

## 外部 GLB

- 大型或有第三方许可的 GLB 不宜直接进入 qrc。
- 使用 `RuntimeLoader` 从部署目录加载，失败时应有占位模型或清晰错误。
- DRACO 压缩需先确认运行时支持；不支持时本地解码为普通 GLB。
- 真实模型替换后，标注点、曲线、模型缩放和相机必须重新统一坐标。

## 静态发布

- `contains(QT_CONFIG, static)` 可用于阻止误用动态 Qt Kit。
- MSVC 静态构建需统一 `/MT` 或 `/MTd`。
- Qt Quick/QML/Quick3D 静态插件可能需要显式加入。
- `dumpbin /dependents` 只能验证最终依赖；修改 `.pro` 不会自动改变旧 exe。
- 静态 Qt 若仍动态依赖 ICU，需要重编 Qt 或接受 ICU 随包部署。

## 来源

- [[Meridian3D-人体经络三维软件]]
- [[QremTools-压力垫三维可视化]]

---
created: "2026-07-23"
type: project
domain: MCU
status: implemented
source_path: "E:/Ken/MCU/flyCtrl"
tags:
  - project/mcu
  - control
  - flight-control
---

# MCU 飞控算法库

## 目标

提供无动态内存、单精度、C99、适合 MCU 的飞控算法实现。

## 已实现

- 六自由度刚体离散积分。
- 四元数运算、陀螺更新和欧拉角转换。
- Mahony IMU 姿态融合。
- 姿态外环、角速度 PID 与抗积分饱和。
- 四旋翼 X 构型混控与电机饱和处理。
- 推力/升力模型。
- 固定容量线性卡尔曼滤波器。
- 示例程序与自测。

## 统一约定

- 世界坐标 NED，机体坐标 FRD。
- 四元数 `[w,x,y,z]` 表示机体系到 NED 的旋转。
- 角度 rad，角速度 rad/s，力 N，力矩 N·m。
- 水平静止时 FRD 加速度比力约 `[0,0,-9.80665] m/s²`。

## 构建验证

```text
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## 实机前置条件

- 传感器校准、温漂处理和轴向转换。
- 实测惯量、臂长、推力系数和反扭矩系数。
- 失控保护、超时、倾角与电机停转逻辑。
- 仿真、台架、拆桨、系留低空逐级验证。

## 源资料

- `E:\Ken\MCU\flyCtrl\README.md`
- `E:\Ken\MCU\flyCtrl\include\flyctrl.h`
- `E:\Ken\MCU\flyCtrl\src\flyctrl.c`

## 相关知识

- [[MCU飞控算法与坐标系]]

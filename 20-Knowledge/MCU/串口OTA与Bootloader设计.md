---
created: "2026-07-23"
type: knowledge
domain: MCU
tags:
  - knowledge/mcu
  - ota
  - bootloader
---

# 串口 OTA 与 Bootloader 设计

## 核心不变量

- Bootloader、APP 与状态页地址不可重叠。
- APP 链接地址、向量表位置和跳转检查必须一致。
- 任何中断升级都不能让设备跳转到半写入 APP。
- 有效标记必须在整包写入和 CRC 校验成功后最后写入。

## 推荐状态机

`Idle → InfoReceived → Erased → Receiving → Verified → Runnable`

不允许跳过固件信息或擦除步骤直接写数据。每个命令返回明确 ACK/错误码，上位机逐包等待。

## 启动判定

- 初始 SP 位于合法 SRAM 范围。
- Reset_Handler 为 Thumb 地址且位于 APP Flash。
- OTA 状态页 magic/state 有效。
- APP 区 CRC 与状态页记录一致。

## 断电安全顺序

1. 收到新固件信息后先使旧状态页失效。
2. 擦除并写 APP。
3. 计算整包 CRC。
4. CRC 成功后写固件大小、CRC 与有效标记。
5. 再允许跳转 APP。

## 协议设计改进项

- 增加包序号、期望 offset 和重复包幂等处理。
- 增加超时、最大重试和取消命令。
- 对固件版本、目标硬件、大小和签名做校验。
- 量产环境考虑数字签名，CRC 只防传输错误，不提供真实性保证。

## 来源

- [[N32-LED-Bootloader与串口OTA]]

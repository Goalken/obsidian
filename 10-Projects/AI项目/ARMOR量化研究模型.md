---
created: "2026-07-23"
type: project
domain: Quant/AI
status: research
source_path: "E:/Ken/QuanTrading/Strategy"
tags:
  - project/ai
  - quant
  - risk-model
---

# ARMOR 量化研究模型

## 定位

日频、多资产、只做多、允许现金仓位的自适应稳健多因子风险组合研究模型。它强调可审计、无未来数据、成本约束和样本外纪律，不代表未来收益承诺。

## 信号与风险

- 多周期趋势：21/63/126/252 日收益按波动标准化。
- 63 日突破位置。
- 126 日横截面动量。
- 弱趋势条件下的 5 日均值回复。
- EWMA 协方差向常相关目标收缩。
- 现金仓位、目标波动、单资产上限、换手和回撤降杠杆。

## 回测纪律

- 信号至少延迟一个完整交易日成交。
- 权重随价格自然漂移，成本按真实目标变化计算。
- 缺失价格直接报错，不静默前向填充。
- 输出 CAGR、波动、Sharpe、Sortino、最大回撤、Calmar、VaR/CVaR、换手与成本。
- 测试包含未来数据扰动，验证历史权重不受未来价格修改影响。

## 源资料

- `E:\Ken\QuanTrading\Strategy\README.md`
- `E:\Ken\QuanTrading\Strategy\docs\repository_review.md`

## 重要提醒

这是研究模型，不是投资建议，也不是可直接连接券商的交易机器人。生产使用前必须处理幸存者偏差、真实市场摩擦、交易规则、公司行动、日历与订单失败。

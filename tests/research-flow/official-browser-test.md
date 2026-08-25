# Official Browser Research Test

## Test Objective

验证以下链路能够闭环：

```text
User Request
↓
Provider Router
↓
Official Provider
↓
Browser Source Package
↓
Official Adapter
↓
Fact Evidence Object
↓
Evaluation
↓
Planning
↓
Research Trace
```

本文件是测试规范，不包含自动化代码，也不记录真实网页结果。测试执行时必须使用目标日期和可追溯的官方页面。

## Test Case Structure

每个案例必须记录：

1. **User Request**：用户自然语言问题。
2. **Research Intent**：Fact 及具体 Category。
3. **Router Decision**：选择 Official Provider 的原因。
4. **Browser Action**：目标官方页面和 Source Package 状态。
5. **Evidence Extraction**：生成符合 `evidence-schema.md` 的 Fact Evidence Object。
6. **Planning Usage**：该事实如何影响路线或预约安排。
7. **Research Trace**：Evidence ID、来源 URL、适用日期和决策关联。

## Case 1 — Opening Hours

### User Request

“SHIBUYA SKY 几点开放？”

### Research Intent

Fact / Opening Hours

### Router Decision

选择 Official Provider，因为问题需要官方营业时间，不需要游客体验来源。

### Browser Action

访问景点运营方官方页面，获取包含开放时间、最晚入场和特殊日期说明的 Source Package。

### Evidence Extraction

提取 Opening Hours Fact Evidence；必须保留适用日期、区域差异和页面引用，不能自行推算。

### Planning Usage

用于确定访问时间，并检查与预约、午餐或下一活动是否冲突。

### Research Trace

记录 Evidence ID、官方来源 URL、访问时间、适用日期和对应的行程时间锚点。

## Case 2 — Price

### User Request

“SHIBUYA SKY 门票多少钱？”

### Research Intent

Fact / Price

### Router Decision

选择 Official Provider，因为需要官方票价和票种条件。

### Browser Action

访问官方运营方或官方售票页面，获取成人/儿童、日期或时段限制、税费和附加票种说明。

### Evidence Extraction

提取 Price Fact Evidence；区分固定价格、动态价格和日期依赖价格，不生成平均价。

### Planning Usage

用于预算、是否需要提前购买和是否保留该活动。

### Research Trace

记录票种、币种、适用日期、来源 URL、Evidence ID 和预算证据类型。

## Case 3 — Reservation

### User Request

“SHIBUYA SKY 需要提前预约吗？”

### Research Intent

Fact / Reservation

### Router Decision

选择 Official Provider，因为预约要求必须由官方规则确认。

### Browser Action

访问官方预约/售票页面，获取预约必要性、开放时间、指定时段、取消和迟到规则。

### Evidence Extraction

提取 Reservation Fact Evidence；官方未明确说明时标记 Unknown，不从游客评论反推政策。

### Planning Usage

用于 Reservation Checklist、固定时间锚点和日程缓冲安排。

### Research Trace

记录预约规则的官方 URL、适用日期、Evidence ID 和受影响的行程节点。

## Case 4 — Official Transport

### User Request

“从车站怎么去 SHIBUYA SKY？”

### Research Intent

Fact / Transport

### Router Decision

选择 Official Provider 获取官方入口、车站、出口或接驳说明；实际最优路线仍由 Planning 结合酒店位置重新判断。

### Browser Action

访问运营方官方交通/到达页面，获取官方说明和适用条件。

### Evidence Extraction

提取 Transport Fact Evidence；区分官方提供的入口信息与模型计算的门到门路线。

### Planning Usage

用于确认到达节点、找出口和路线衔接，不把官方推荐当作唯一最优路线。

### Research Trace

记录官方入口说明、Source URL、Evidence ID，以及它如何影响当天路线。

## Case 5 — Policy / Luggage Restriction

### User Request

“SHIBUYA SKY 可以带行李进去吗？”

### Research Intent

Fact / Policy

### Router Decision

选择 Official Provider，因为行李和安全限制属于官方政策。

### Browser Action

访问官方注意事项、入场规则或设施使用政策页面，获取行李尺寸、寄存、禁止物品和现场限制。

### Evidence Extraction

提取 Policy Fact Evidence；不得把“通常可以”或单个游客经验写成官方允许。

### Planning Usage

用于判断是否需要寄存、是否调整到访顺序，以及是否影响行李处理方案。

### Research Trace

记录政策原文摘要、官方 URL、Evidence ID、适用条件和相关行李决策。

## Validation Checklist

每个案例必须满足：

- Router 正确选择 Official Provider。
- Browser 获取了目标官方 Source Package。
- Source Package 状态为 Complete，或明确标记 Incomplete Source。
- Official Adapter 生成了 Evidence Object。
- Evidence Type 为 Fact，Category 正确。
- Evidence 符合 `evidence-schema.md`。
- Planning 只使用 Evidence 支持的事实。
- Research Trace 可追溯到 Evidence ID 和来源。
- 未用游客体验替代官方政策。
- 未猜测缺失字段、价格或时间。

## Failure Classification

失败时只记录类别和证据，不直接修改规划规则：

- **Router Failure**：错误选择了非 Official Provider。
- **Provider Failure**：Official Provider 无法形成有效请求。
- **Browser Failure**：页面打不开、受限或无法获取 Source Package。
- **Extraction Failure**：页面可读但字段提取错误或遗漏条件。
- **Evidence Failure**：输出不符合 Evidence Schema、来源不可追溯或置信度处理错误。
- **Planning Handoff Failure**：Planning 使用了 Evidence 未支持的结论。
- **Trace Failure**：缺少 Evidence ID、来源或决策关联。

## Test Result

```text
Case:
Status: Pass / Fail / Blocked
Failure Category:
Evidence ID:
Source Reference:
Planning Handoff:
Trace Reference:
Notes:
```

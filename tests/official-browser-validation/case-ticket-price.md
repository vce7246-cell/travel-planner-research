# Case: Official Ticket Price — Validation Result

## User Request

“SHIBUYA SKY 门票多少钱？”

## Intent

- Intent: Fact
- Required Evidence Type: Fact
- Category: Price

## Provider Router

- Selected Provider: Official Provider
- Reason: 票价和适用条件属于官方动态事实。
- Result: PASS

## Source Discovery

- Candidate Sources:
  - [SHIBUYA SKY 官方票务页](https://www.shibuya-scramble-square.com/sky/ticket/)
  - SHIBUYA SKY 官方 FAQ
- Selected Source: SHIBUYA SKY 官方票务页
- Selection Reason: 一级运营方来源，直接列出票种、时段和当前销售条件。
- Result: PASS

## Browser

- Request: Target=SHIBUYA SKY; Provider=Official; Intent=Ticket Information
- Result: PASS

## Source Package

- URL: https://www.shibuya-scramble-square.com/sky/ticket/
- Title: チケット購入 | SHIBUYA SKY
- Content Summary: 页面列出成人、儿童和指定时段票价，并说明销售日期范围及窗口购票条件。
- Timestamp: 2026-08-24
- Metadata: 日元；成人价格按15:00前后区分；票价和可售日期依页面当前销售状态变化。
- Source Status: Complete

## Official Adapter

提取当前官方页面显示的价格：成人15:00前2,700日元、15:00后3,400日元；窗口成人票分别为3,000和3,700日元；儿童票为当日窗口1,200日元，6岁未就学儿童免费。

## Evidence Object

- Evidence ID: `FACT-SHIBUYA-SKY-PRICE-20260824-01`
- Evidence Type: Fact
- Category: Price
- Source: SHIBUYA SCRAMBLE SQUARE 官方网站
- Platform Type: Official
- Reference: https://www.shibuya-scramble-square.com/sky/ticket/
- Published Time: 未明确
- Raw Information: 官方票务页显示按入场时段区分的当前票价。
- Extracted Evidence: 当前页面价格为日期/时段依赖，不应硬编码为所有旅行日期的固定价格。
- Confidence: High
- Planning Impact: 预算可使用当前已验证价格；实际旅行日期需重新确认票价和库存。

## Research Trace

- Decision: 将门票计入预算，并将具体金额标记为日期/时段依赖。
- Supporting Evidence: `FACT-SHIBUYA-SKY-PRICE-20260824-01`
- Risk: 未来日期、特殊活动或销售状态可能改变价格和可购票种。

## Planning Impact

- Verified Price: 当前官方页面价格
- Date-dependent: 是
- 禁止：用模型记忆或平均值替代目标日期价格

## Validation Result

- Router: PASS
- Source Discovery: PASS
- Browser: PASS
- Source Package: PASS
- Official Adapter: PASS
- Evidence Object: PASS
- Research Trace: PASS
- Planning Impact: PASS


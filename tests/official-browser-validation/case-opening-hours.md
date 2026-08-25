# Case: Official Opening Hours

## User Request

“SHIBUYA SKY 几点开放？”

## Intent Detection

- Intent: Fact
- Category: Opening Hours
- Required Evidence Type: Fact
- Target: SHIBUYA SKY

## Router Decision

- Provider: Official
- Reason: 需要运营方确认的动态事实。
- Social Provider: 不调用

## Browser Request

```text
Target: SHIBUYA SKY
Source Type: Official
Research Intent: Opening Hours
Required Evidence Type: Fact
```

目标是官方运营方页面，不接受普通博客作为主要事实来源。

## Source Package

```text
URL: [执行时填写]
Title: [执行时填写]
Content: [执行时填写的相关页面摘要]
Timestamp: [执行时填写]
Metadata: [适用日期、页面更新时间、页面状态]
Source Status: Complete / Incomplete Source
```

## Evidence Extraction

只提取页面明确写出的开放时间、最晚入场时间、特殊日期变化和适用条件。不自行推算或补全。

## Evidence Object

```text
Evidence ID: [执行时填写]
Evidence Type: Fact
Category: Opening Hours
Source: [官方运营方名称]
Platform Type: Official
Reference: [官方 URL]
Published Time: [页面信息]
Raw Information: [简短摘要]
Extracted Evidence: [明确营业时间与适用条件]
Confidence: High / Unknown
Planning Impact: 访问时间必须落在开放和入场时间内
```

## Planning Impact

Planning 只能使用 Evidence Object 中已确认的时间，决定访问时间和相邻活动的时间锚点。

## Research Trace

记录：

- Evidence ID
- 官方 URL
- Source Timestamp
- 适用日期
- 由该事实约束的行程节点

## Validation Result

- Browser 只返回 Source Package：待执行验证
- Official Provider 解析事实：待执行验证
- Evidence Object 符合 Schema：待执行验证
- Planning 通过 Evidence 引用事实：待执行验证
- Source 未直接影响 Planning：待执行验证

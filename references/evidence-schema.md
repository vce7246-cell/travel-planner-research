# Evidence Schema

## 1. Evidence Layer

所有外部信息必须经过：

```text
Source
↓
Evidence Object
↓
Evaluation
↓
Planning
```

禁止直接从 Source 进入 Planning。该结构只定义统一数据层，不绑定 JSON、数据库、MCP、API 或具体存储方式。

## 2. Unified Evidence Object

每条证据至少记录：

| 字段 | 内容 |
|---|---|
| Evidence ID | 唯一标识 |
| Evidence Type | Fact / Experience / Trend / Planning Signal |
| Source | 来源名称 |
| Platform Type | Official / Map / Social / Blog / Video |
| URL / Reference | 可用时记录链接或引用 |
| Published Time | 发布时间；未知则标记未知 |
| Visit Time | 来源提及的实际到访时间；不适用可省略 |
| Raw Information | 原始信息摘要 |
| Extracted Evidence | 可用于判断的证据 |
| Evidence Category | 具体类别 |
| Confidence | High / Medium / Low / Unknown |
| Planning Impact | 对规划的影响；仅写证据支持的影响 |

`Raw Information` 不保存整篇网页、帖子或评论；只保留必要摘要。`Extracted Evidence` 应区分事实、体验和趋势，不把推测写成事实。

## 3. Evidence Category

Fact 可包括：Opening Hours、Price、Reservation、Transport、Policy。

Experience 可包括：Crowding、Queue、Value、Atmosphere、Service、Local Feeling。

Planning Signal 可包括：Best Time、Recommended Duration、Route Impact、Alternative。

Trend 主要描述近期热度或关注变化，不能单独证明推荐价值。

## 4. Confidence 边界

置信度由 `source-quality.md` 判断，本文件只规定统一取值：

- **High**：官方来源确认，或多个独立近期来源一致。
- **Medium**：单个权威来源，或多个社区反馈一致但缺少官方验证。
- **Low**：单一用户内容、明显主观或信息过旧。
- **Unknown**：无法有效验证。

规划影响必须随 Confidence 调整：High 可明显影响规划；Medium 可调整优先级或条件；Low 只能作为提示；Unknown 不得影响核心路线。

## 5. Fact Evidence 示例

```text
POI: SHIBUYA SKY
Evidence Type: Fact
Category: Opening Hours
Source: Official Operator
Platform Type: Official
Extracted Evidence: 官方页面显示开放时间为 10:00–22:30
Confidence: High
Planning Impact: 行程必须安排在开放时间内
```

## 6. Social Evidence 示例

```text
POI: SHIBUYA SKY
Evidence Type: Experience
Category: Crowding
Source: Reddit
Platform Type: Social
Extracted Evidence: 近期游客提到日落时段排队明显
Confidence: Medium
Planning Impact: 不应固定依赖日落黄金时段
```

## 7. Candidate Pool 要求

Candidate Pool 不直接保存网页、帖子或评论，只保存 Evidence-backed Candidate：

```text
POI: SHIBUYA SKY
Supporting Evidence:
- Fact Evidence: 开放时间
- Social Evidence: 日落体验高但排队风险
Planning Status: Candidate
```

没有对应 Evidence 的候选内容必须标记为待研究，不得伪装成已验证候选。

## 8. 职责边界

- `evidence-schema.md`：定义统一数据结构
- `source-quality.md`：判断来源可信度
- `social-research.md`：分析社区体验
- `social-to-planning.md`：将社交证据转换为规划影响
- `planning-rules.md`：完成最终路线决策

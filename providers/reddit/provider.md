# Reddit Provider

## 1. Provider Purpose

Reddit Provider 用于 Deep Experience Research，获取：

- 长文本旅行讨论
- 避坑经验
- 替代方案
- 游客真实反馈
- 对热门地点的反思

它不负责官方事实、精确价格或营业时间；这些内容由 Official Provider 负责。

## 2. Provider Capability

### Supported Intent

- Value Assessment
- Alternative Search
- Avoidance
- Planning Advice

### Value Assessment

判断是否值得去、是否被高估，以及是否适合第一次旅行。例如：`Is SHIBUYA SKY worth it?`

### Avoidance Research

发现常见错误、游客陷阱和不推荐原因。例如：`Tokyo tourist traps`。

### Alternative Discovery

发现用户讨论中的替代地点、更低摩擦方案和本地体验。

### Experience Discussion

分析长文本体验、旅行策略和具体场景建议。

## 3. Limitations

Reddit 可能存在：

- 用户群体偏差
- 英语用户比例较高
- 讨论数量有限
- 极端观点比例较高
- 资深游客或特定社区偏好偏差

少数帖子不能代表整体游客，也不能因为讨论较长就自动获得高可信度。

## 4. Input Contract

接收 `Research Request`：

| 字段 | 内容 |
|---|---|
| Entity | 地点、餐厅或路线 |
| Research Intent | Value Assessment / Avoidance / Alternative / Experience |
| Required Evidence Type | 固定为 Experience |
| User Profile | 例如第一次东京、情侣、不喜欢排队 |
| Time Range | 优先近期讨论或指定时期 |

## 5. Output Contract

必须输出符合 `evidence-schema.md` 的 Experience Evidence Object：

```text
Evidence Type: Experience
Category: Value / Crowding / Alternative / Atmosphere 等
Source: Reddit
Platform Type: Social
Content Summary: 讨论主题摘要
Extracted Evidence: 结构化体验信号
Published Time: 帖子或评论时间
Visit Time: 用户提及时记录
Confidence Candidate: High / Medium / Low
Planning Impact: 潜在影响
Reference: 帖子或讨论引用
```

`Confidence Candidate` 只是 Provider 层的候选判断，最终可信度由 `source-quality.md` 评估。

对于 Reddit 特有的社区分析，还应保留以下中间字段：

```text
Entity: 相关地点、餐厅或路线
Discussion Topic: 讨论的问题
Observed Opinions: 支持与反对观点摘要
Consensus Pattern: 多个独立讨论中重复出现的原因；不足时标记 Unknown
Counter Opinions: 重要反例或不同用户群体观点
Decision Signals: 对优先级、预期、替代或时间的潜在影响
Confidence: High / Medium / Low / Unknown
```

这些字段仍需映射到统一 Evidence Object，不能绕过 `evidence-schema.md`。

## 6. Reddit Search Intent

查询应根据 Research Intent 扩展，而不是只使用地点名称：

| Intent | 查询方向 |
|---|---|
| Value | worth it / overrated / recommend |
| Avoidance | mistake / regret / tourist trap / avoid |
| Alternative | alternative / instead / hidden gem |
| Experience | itinerary / experience / tips |

## 7. Discussion Quality

优先选择包含以下内容的讨论：

- 旅行背景
- 到访时间
- 预算或消费场景
- 行程长度
- 推荐或不推荐的具体原因
- 回复中出现的补充经验

单句评价、无背景观点、纯情绪表达或明显引战内容降低证据质量。

## 8. Consensus and Contradiction

Reddit 不是统计投票。“10 个人说好”不能直接转换为推荐。应提取多个独立讨论中重复出现的原因，例如多个帖子都提到日落时间人多，则形成“黄金时间拥堵”的 Pattern。

正负观点冲突时，不简单平均，分析适用人群和场景：第一次东京、摄影用户可能适合；多次到访者或不喜欢游客点的用户可能只适合 Optional 或 Downgrade。

Reddit 讨论中的建议必须和讨论背景一起保存；不同用户画像的结论不能混合成无条件推荐。

## 9. Source Quality Signals

提高信号：长文本、具体经历、明确时间背景、清楚说明原因、多人有实质互动。

降低信号：极端观点、无上下文、明显引战、复制内容或无法判断是否实际到访。

Reddit 的营销风险通常可能低于明显推广平台，但不能默认 Reddit 观点优于其他来源。

## 10. Planning Boundary

Reddit Evidence 主要影响：

- Priority
- Expectation Setting
- Alternative
- Timing

不能直接决定路线或 `Keep / Drop`；必须经过 `source-quality.md`、`social-to-planning.md` 和 `planning-rules.md`。

## 11. 与已有文件关系

- `evidence-schema.md`：定义 Experience Evidence 格式。
- `provider-adapter.md`：定义接入边界和规范化输出。
- `provider-selection.md`：决定何时调用 Reddit。
- `social-research.md`：统一分析社区体验。
- `source-quality.md`：判断可信度和用户群体偏差。
- `social-to-planning.md`：转换规划影响。
- `planning-rules.md`：生成最终路线。

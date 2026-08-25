# Provider Selection

**Provider Selection should happen before every Research iteration.**

每次 Research 或 Re-Research 都必须重新判断需要什么信息、哪种来源最有效，以及是否需要 Social Provider；不能默认沿用上一轮的 Provider。

## 1. 文件职责

本文件接收 Strategy Engine 和 Provider Router 的输出，决定：

```text
Provider Route
↓
Provider Availability
↓
Search Depth
↓
Provider-level Stop Condition
```

本文件不分析内容、不判断来源可信度、不生成路线。内容分析、来源评估和路线影响分别由 `social-research.md`、`source-quality.md` 和 `social-to-planning.md` 负责。

## 2. 是否需要 Social Research

以下问题通常不需要 Social Provider：营业时间、票价、预约规则、交通线路、地址等事实问题；这些进入 Fact Research 和官方来源核验。

以下问题需要 Social Research：是否值得去、近期热门程度、排队、避坑、网红地点真实性、游客体验、餐厅体验、小众地点、拍照体验、情侣体验和亲子体验。

如果同一任务同时包含事实和体验问题，分别处理：事实走 Fact Research，体验才调用 Social Provider。

## 3. Provider Fallback Defaults

Provider 路由以 `provider-router.md` 的 Research Plan 为准。以下顺序只是 Router 不可用或需要选择备用 Provider 时的默认能力映射，不负责重新定义 Research Strategy。

### Value Assessment

问题：是否值得去。

优先：Reddit → Tripadvisor → Google Maps → 小红书。

目标是减少营销影响，判断体验价值与用户匹配。

### Trend Discovery

问题：最近哪里热门。

优先：小红书 → Instagram → TikTok。

结果只能用于趋势发现，必须继续经过 `source-quality.md`，不能直接成为推荐。

### Crowding Research

问题：是否排队、何时拥挤。

优先：Google Maps Reviews → Reddit → 近期小红书内容。

重点关注发布时间、时段、工作日/周末和季节差异。

### Food Experience

问题：餐厅或市场是否值得。

优先：Google Maps → 小红书 → Tripadvisor → Reddit。

重点关注排队、价格、服务、实际口味和营销过度。

### Photo Experience

问题：是否适合拍照。

优先：小红书 → Instagram → YouTube。

重点关注光线、人流、机位和照片与现场体验的落差。

### Local Experience

问题：是否有当地生活感。

优先：Reddit → YouTube → 小红书。

重点减少纯游客内容，关注街区日常、实际停留价值和游客化程度。

平台不可访问时，跳过该平台并选择下一可用 Provider，不因单个平台不可用而停止。

## 4. Provider 组合

不要默认调用全部 Provider。默认使用：

- 一个核心 Provider
- 一个交叉验证 Provider

例如：景点价值使用 Reddit + Google Maps；热门拍照点使用小红书 + Instagram；餐厅体验使用 Google Maps + 小红书。

只有在以下情况增加第三个 Provider：结果冲突、结论会显著改变行程、用户明确要求深度研究，或目标地点的时间/交通成本很高。

## 5. Search Depth

### Lightweight

适用于普通推荐或低影响候选。使用 1–2 个 Provider 和少量结果，获得基本正负信号即可。

### Standard

默认模式，适用于完整旅游攻略。使用 2–3 个 Provider，覆盖正向、负向和近期体验。

### Deep Research

适用于用户明确要求深度研究、小众路线、避坑或高预算旅行。增加 Provider 和交叉验证，但仍以决策需要为限。

## 6. Stop Condition

满足以下条件即可停止：

- 事实：已有可靠官方来源；不需要 Social Provider 继续确认。
- 体验：已有正向信号、负向信号、用户匹配判断，且没有会改变结论的重大冲突。
- 趋势：有多个来源发现、信息较新，且没有明显营销异常。

如果继续搜索不会改变 Planning Decision，应停止。冲突时进入 `source-quality.md` 判断来源群体、时间、商业风险和用户匹配，必要时标记 `Mixed Signal`，而不是无限扩展搜索。

## 7. 成本意识

Provider 调用应优先选择最可能减少不确定性、改变决策的平台。普通景点不必调用所有平台；如果地点需要长时间交通、预约或较高预算，则提高研究深度和交叉验证要求。

核心原则：

**Choose the source that reduces uncertainty, not the source that creates more content.**

**The best provider is the one most likely to change the decision.**

## 8. 与其他文件的关系

- `research-strategy-engine.md`：决定研究什么、缺什么、优先级和研究级别
- `provider-router.md`：决定 Provider 路由、调用顺序和组合
- `provider-selection.md`：决定选定 Provider 的查询深度、成本和停止条件
- `social-provider.md`：描述 Provider 能力与统一数据格式
- `social-research.md`：分析社交体验
- `source-quality.md`：判断可信度
- `social-to-planning.md`：影响路线决策
- `planning-rules.md`：完成最终规划

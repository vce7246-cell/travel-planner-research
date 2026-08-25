# Xiaohongshu Trend Provider Test Cases

本文件只验证 Xiaohongshu Trend Provider 的设计规则，不接入真实小红书，不实现登录、爬虫、MCP 或 API。

统一链路：

```text
Research Intent
↓
Xiaohongshu Provider
↓
Trend Extraction
↓
Trend Evidence
↓
Source Quality Evaluation
↓
Social-to-Planning Interpretation
```

## Case 1 — 发现东京近期热门地点

- Intent：Trend Discovery
- 目标：识别近期被多个不同用户持续提及的地点。
- 提取：Trend Signal、发布时间、内容独立性和 Popularity Reason。
- Must Avoid：用单篇爆款或点赞量断言“最近最热门”。

## Case 2 — 判断网红地点是否值得去

- Intent：Emerging POI Discovery / Value Assessment
- 目标：把热度与实际体验价值分开。
- 提取：拍照吸引力、排队、价格、商业化和期待落差线索。
- Must Avoid：将 Trend Evidence 直接转换为 `Keep`。

## Case 3 — 情侣旅行灵感

- Intent：Inspiration Search
- 目标：发现夜景、散步、拍照或体验类新候选。
- 提取：Audience、Popularity Reason、适合情侣的体验线索。
- Must Avoid：直接复制帖子路线；候选仍需地理、时间和事实研究。

## Case 4 — 识别网红营销风险

- Intent：Trend Discovery
- 目标：判断趋势是否可能由推广、探店或统一模板内容放大。
- 提取：商业合作、购买链接、夸张标题、同质化素材和只讲优点。
- Must Avoid：把高传播量误认为高旅行价值。

## Case 5 — 趋势与实际体验冲突

- Intent：Trend Discovery + Experience Verification
- 目标：处理小红书热度高，但 Google Maps 或 Reddit 体验反馈一般的情况。
- Expected Output：Mixed Signal 或降低 Trend Confidence。
- Must Avoid：用小红书热度压过其他来源，也不能只因负面反馈就抹去趋势线索。

## Case Pass Criteria

每个案例通过必须满足：

1. 输出 Trend Evidence，而不是 Fact、Experience 或 Community Evidence。
2. 至少保留多个独立内容信号，或明确标记为单篇弱信号。
3. 记录 Popularity Reason 和 Marketing Risk。
4. 区分图片传播力、热度和真实旅行价值。
5. Trend Evidence 不直接决定 `Keep / Drop`。

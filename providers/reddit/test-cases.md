# Reddit Provider Test Cases

本文件只验证 Reddit Community Provider 的 Adapter 与讨论提取规则，不实现 Reddit API、MCP、爬虫或浏览器自动化。

统一链路：

```text
Research Intent
↓
Reddit Provider
↓
Discussion Extraction
↓
Community Evidence
↓
Source Quality Evaluation
↓
Social-to-Planning Interpretation
```

## Case 1 — 景点是否值得去

- Example：SHIBUYA SKY
- Intent：Value Assessment
- 提取重点：推荐和不推荐原因、实际到访背景、适合的游客类型
- Expected Output：`Consensus Pattern` 或 `Mixed Signal`
- Must Avoid：用单个帖子或“值得去”直接生成 `Keep`

## Case 2 — 避坑分析

- Example：热门景点是否过度营销
- Intent：Avoidance
- 提取重点：等待、交通、价格、期待落差、商业化和替代性
- Expected Output：具体摩擦及其适用场景
- Must Avoid：把情绪化的“垃圾”“别去”原样作为 Evidence

## Case 3 — 替代方案

- Example：东京观景台比较
- Intent：Alternative Search
- 提取重点：讨论中提出的替代地点、替代理由和降低了哪种摩擦
- Expected Output：Alternative Candidate / Planning Signal
- Must Avoid：未经地理、时间和用户匹配就把替代地点加入行程

## Case 4 — 行程安排建议

- Example：第一次东京旅行如何安排 SHIBUYA SKY 或类似观景台
- Intent：Planning Advice
- 提取重点：访问时段、停留长度、预约建议、区域组合和行程节奏
- Expected Output：可供 Planning 阶段评估的建议，不是最终路线
- Must Avoid：把 Reddit 用户行程直接复制给当前用户

## Case 5 — 观点冲突

- Example：不同游客群体对同一地点的评价不同
- Intent：Value Assessment / Planning Advice
- 提取重点：第一次旅行与多次旅行、摄影用户与避开游客点用户的差异
- Expected Output：`Mixed Signal` 及“适合谁/不适合谁”
- Must Avoid：按帖子数量简单平均或强行选一方

## Case Pass Criteria

每个案例通过必须满足：

1. 输出 Community Evidence，并映射到统一 Evidence Schema。
2. 记录讨论主题、背景、支持与反对观点。
3. 多个独立讨论才可形成 Consensus Pattern。
4. 单条帖子只能形成低置信提示。
5. 建议必须转化为原因和 Planning Signal。
6. Reddit Evidence 不直接决定 `Keep / Drop`。

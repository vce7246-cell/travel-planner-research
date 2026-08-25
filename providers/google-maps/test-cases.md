# Google Maps Provider Test Cases

本文件只验证 Google Maps Experience Provider 的 Adapter 规则，不实现 API、爬虫或浏览器自动化。

所有案例应遵循：

```text
Research Intent
↓
Google Maps Provider
↓
Review Evidence Extraction
↓
Experience Evidence Object
↓
Source Quality Evaluation
↓
Social-to-Planning Interpretation
```

## Case 1 — 景点拥挤

- User Request：某景点周末是否拥挤、是否需要排队？
- Intent：Crowding
- Required Evidence：近期包含日期/时段的排队和人流反馈
- Expected Pattern：按工作日/周末及时间段提取 Conditional Signal
- Must Avoid：用评分或单条评论断言“游客很多”
- Planning Use：调整访问时间、停留缓冲或准备同区域备选

## Case 2 — 景点价值判断

- User Request：这个景点是否值得第一次旅行安排？
- Intent：Value Assessment
- Required Evidence：正向价值、负向摩擦和实际体验原因
- Expected Pattern：解释“为什么值得/不值得”，而非只记录推荐词
- Must Avoid：将高评分直接转换为 `Keep`
- Planning Use：提供给 `social-to-planning.md` 进行用户匹配

## Case 3 — 餐厅体验

- User Request：这家餐厅是否值得安排，排队和性价比如何？
- Intent：Food Experience
- Required Evidence：味道、服务、价格感受、等待时间和用餐时段
- Expected Pattern：区分高峰排队与非高峰体验
- Must Avoid：把商家回复或空泛五星评价当作游客证据
- Planning Use：筛选路线沿线餐厅、安排用餐时间或准备替代餐厅

## Case 4 — 交通便利性

- User Request：游客实际到达这个地点是否方便？
- Intent：Accessibility
- Required Evidence：入口、找路、步行、换乘或站点体验反馈
- Expected Pattern：提取实际到达摩擦，不自行推导官方交通规则
- Must Avoid：把评论中的主观“很方便”当作精确耗时
- Planning Use：影响区域组合、步行缓冲和住宿/路线比较

## Case 5 — 冲突评价

- User Request：同一地点评价两极分化，应该如何理解？
- Intent：User Experience / Value Assessment
- Required Evidence：正负反馈、时间条件、用户类型和具体原因
- Expected Pattern：输出 `Mixed Signal` 或 Conditional Signal
- Must Avoid：按评论数量简单平均，或强行选择正面/负面一方
- Planning Use：转化为“适合谁/不适合谁”，再交由规划规则决定优先级

## Case Pass Criteria

每个案例通过必须满足：

1. 输出 Experience Evidence，而不是官方 Fact Evidence。
2. 记录评论时间或明确标记时间未知。
3. 具体事件优先于评分和空泛形容词。
4. 单一评论不被写成普遍结论。
5. 冲突反馈被保留为条件性或 Mixed Signal。
6. Google Maps Evidence 不直接生成 `Keep / Drop`。

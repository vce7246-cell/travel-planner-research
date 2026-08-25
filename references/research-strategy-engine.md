# Research Strategy Engine

## 1. 文件职责

Research Strategy Engine 位于需求理解与 Provider Router 之间，负责把用户目标转成研究需求：

```text
User Request
↓
Requirement Analysis
↓
Information Gap Detection
↓
Evidence Requirement Mapping
↓
Research Priority
↓
Provider Router
```

它不负责选择具体 Provider、抓取内容、评价来源、生成 Evidence 或设计路线。

## 2. Requirement Analysis

从用户请求中区分：

- **Hard Constraints**：日期、到达/离开边界、预算上限、已订住宿/交通、必须预约事项、大件行李、明确排除项。
- **Preferences**：兴趣、旅行风格、节奏、餐饮、摄影、购物和经典/小众偏好。
- **Risk Preferences**：对排队、换乘、天气、价格波动、临时关闭和不确定性的容忍度。
- **Trip Goals**：用户最终想完成的体验或决策，例如首次到访、情侣散步、美食探索或夜景摄影。

缺失的 Hard Constraint 若会改变首末日、城市分配、住宿或跨城结构，标记为 `Blocking Unknown`；缺失的 Preference 可做合理假设并继续。

## 3. Information Gap Detection

先列出会影响规划决策的未知项，不为收集更多内容而研究。

常见缺口：

| 决策 | 需要确认的未知项 |
|---|---|
| 住宿区域 | 全程主要活动区通勤、首末日交通、夜间返程、价格、行李便利性 |
| POI 是否加入 | 用户匹配、当前开放状态、真实体验、排队/预约、停留时间、替代方案 |
| 跨城移动 | 酒店到节点、节点到酒店的门到门耗时、换乘、行李和末班交通 |
| 餐饮体验 | 当前营业、预约、排队、价格感受、与路线的组合价值 |
| 夜景/摄影 | 可见性、时间窗口、预约、拥挤度、天气影响 |
| 预算 | 已验证单价、数量计算依据、日期依赖项 |

只保留会改变 `Keep / Downgrade / Optional / Drop`、路线顺序、住宿或预算判断的缺口。

## 4. Evidence Requirement Mapping

将每个 Unknown 映射为所需 Evidence：

- 官方营业、票价、预约、交通规则、限制 → `Fact Evidence` → 优先 Official Provider
- 排队、服务、价格感受、拥挤、实际可达性 → `Experience Evidence` → 优先 Google Maps
- 值不值得、避坑、长期讨论、替代方案 → `Community Evidence` → 优先 Reddit
- 近期热门、新兴地点、中文游客关注趋势、拍照灵感 → `Trend Evidence` → Xiaohongshu
- 距离、顺序、组合、停留时间 → `Planning Signal`，必须由 Fact/Experience Evidence 支撑，不凭空生成

一个重要决策通常需要事实证据加体验证据；趋势证据不能单独决定推荐。

## 5. Research Priority

按以下优先级排序：

`Decision Impact × Uncertainty × Cost of Being Wrong`

优先研究：

1. 会改变城市分配、住宿、跨城交通或预约的缺口。
2. 用户明确在意且风险高的缺口，例如长排队、预算超限或大件行李。
3. 会影响多个候选地点或整天路线的共用信息。
4. 普通灵感和低优先级 Optional 地点。

同等影响下，优先研究最可能改变路线、预算或预约判断的缺口。具体 Provider 由 `provider-router.md` 决定。

## 6. Research Budget

- **Level 1 — Quick Planning**：解决核心事实和少量高影响体验缺口；适合简单或低风险行程。
- **Level 2 — Deep Planning**：默认多日旅行；覆盖关键 Fact、正负 Experience、用户匹配和必要交叉验证。
- **Level 3 — Exploration Planning**：用户明确要求深度、小众、避坑或高成本决策；允许增加 Trend、Community 和替代方案研究。

预算不足时，先保证 Hard Constraint、关键预约、交通、住宿和 Primary Plan，不优先研究低价值灵感。Provider 调用数量和具体查询深度不在本文件决定。

## 7. Dynamic Research Loop

规划过程中发现以下情况时，创建新的 Research Need：

- 关键 Evidence 缺失或为 `Unknown`
- 关键来源冲突
- 只有低可信度来源支撑核心决策
- 新信息改变用户匹配或路线可执行性
- 规划需要的门到门交通、行李、营业时间或预算依据不足

每次追加研究都重新生成 Research Need，并将新的需求交给 Router：

```text
Research Need
↓
Research Intent
↓
Provider Router
```

不得固定重复上一轮 Provider；Router 和 Provider Selection 必须根据新的缺口重新判断来源与深度。

## 8. Stop Condition

满足以下条件即可停止：

- Hard Constraint 已处理。
- Primary Plan 所需关键事实已有可接受依据。
- 重要体验已有正向、负向和用户匹配判断，或明确标记不确定性。
- 住宿、交通、预算和预约缺口不会再改变主要路线。
- 继续研究预计不会改变当前 Planning Decision。

核心原则：

**Research until the decision is stable, not until information is endless.**

## 9. Research Strategy Object

内部生成以下摘要，供 Provider Router 和后续 Trace 使用：

```text
Trip Goal:
Hard Constraints:
Preferences:
Risk Preferences:
Unknowns:
Blocking Unknowns:
Required Evidence:
Selected Research Level:
Research Priority:
Routing Inputs:
Cross-validation Need:
Stop Condition:
```

该对象记录研究计划，不记录模型内部思考过程；实际调用过的来源和证据由 Evidence Layer 与 Research Trace 记录。

## 10. 与其他层的边界

- `research-strategy-engine.md`：决定研究什么、缺什么、先研究什么，以及研究级别。
- `provider-router.md`：根据策略决定调用哪些 Provider、顺序和研究组合。
- `provider-selection.md`：在 Router 计划下细化查询深度、成本和 Provider 级停止条件。
- `provider-adapter.md`：获取并规范化来源。
- `evidence-schema.md`：统一 Evidence Object。
- `source-quality.md`：评价 Evidence 可信度。
- `social-to-planning.md`：解释社交证据对优先级和时间的影响。
- `planning-rules.md`：生成最终路线。

核心原则：

**Research strategy defines the questions; providers collect the signals; evidence supports the decisions.**

# Provider Capability Matrix

| Provider | Evidence | Runtime | Status |
|---|---|---|---|
| Official | Fact Evidence | Browser | Frozen |
| Google Maps | Experience Evidence | Browser / Search | Validated |
| Reddit | Community Evidence | Agent-Reach | Frozen |
| Xiaohongshu | Trend Evidence | Agent-Reach / Browser | Validated Design |

## Research Strategy Layer

| Layer | Responsibility | Output |
|---|---|---|
| Research Strategy Engine | 识别研究缺口、Evidence 要求、优先级和研究级别 | Research Need |
| Provider Router | 选择 Provider、顺序和路由组合 | Research Plan |
| Provider Selection | 细化查询深度、成本和停止条件 | Provider Execution Plan |

## Planning Data Dependencies

| Data | Preferred Evidence | Current Capability |
|---|---|---|
| 营业、票价、预约、规则 | Official Fact Evidence | Official Provider |
| 游客体验、排队、服务 | Experience Evidence | Google Maps Provider |
| 深度讨论、避坑、替代 | Community Evidence | Reddit Provider |
| 趋势、中文游客关注、灵感 | Trend Evidence | Xiaohongshu Provider |
| 门到门路线 | Official / Map / Transport Evidence | Depends on available Runtime |
| 酒店、餐饮、活动动态价格 | Verified Price Evidence | Date- and Runtime-dependent |
| 天气与户外影响 | Weather Evidence | External Provider required |
| 行李寄存与转运 | Official Policy Evidence | Must be explicitly verified |

## 职责边界

- Research Strategy Engine：决定研究缺口和优先级。
- Provider Router：决定需要什么研究和调用哪些 Provider。
- Provider Selection：决定具体查询深度和停止条件。
- Runtime：获取平台内容并返回原始 Source Package。
- Provider Adapter：理解内容并生成对应 Evidence。
- Evidence Layer：按统一 Schema 记录 Evidence；来源可信度由 `source-quality.md` 评估。
- Planning：根据 Evidence 和用户约束做最终决策。

Runtime 不负责推荐；Provider 不直接修改路线；Planning 不直接读取原始网页、帖子或评论。

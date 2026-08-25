---
name: travel-research-planner
description: 基于真实、尽可能最新的外部信息，研究并规划可执行的旅行行程；适用于多日旅行、路线优化、住宿区域选择和旅行攻略合理性检查。
---

# Travel Research Planner

## 定位

用于执行：

`Research → Verify → Plan → Deliver`

重点是用外部信息支持旅行决策，而不是直接凭模型记忆生成旅游文章。

## 触发条件

适用于：

- 多日或周末旅行规划
- 城市或多城市路线
- 自驾旅行规划
- 景点筛选与路线优化
- 住宿区域选择
- 现有攻略合理性检查

单纯翻译、背景介绍、常识问题通常不启动完整流程；但营业时间、票价、交通规则等动态事实仍需查证。

## 执行入口

### 1. Understand

提取用户约束、偏好、风险容忍度和旅行目标。首末日到达/离开时间、机场/车站、已订交通/住宿、大件行李和预算上限属于高影响约束。

读取 [references/research-strategy-engine.md](references/research-strategy-engine.md)。

### 2. Research Strategy

根据策略引擎识别信息缺口、Evidence 类型、研究优先级和停止条件。

### 3. Research Routing

读取 [references/research-rules.md](references/research-rules.md) 和 [references/evidence-schema.md](references/evidence-schema.md)。需要外部来源时，按顺序读取：

1. [references/provider-router.md](references/provider-router.md)：决定 Provider 与调用顺序。
2. [references/provider-selection.md](references/provider-selection.md)：决定查询深度、成本和 Provider 级停止条件。
3. [references/source-discovery.md](references/source-discovery.md)：发现候选来源。
4. [references/source-fallback.md](references/source-fallback.md) 或 [references/browser-retry-strategy.md](references/browser-retry-strategy.md)：处理来源失败。

### 4. Runtime and Provider

Runtime 只获取并返回 Source Package；Provider Adapter 将其转换为 Evidence Object。工具边界遵循 [references/tool-integration.md](references/tool-integration.md)、[references/provider-adapter.md](references/provider-adapter.md) 和 [runtime/runtime-interface.md](runtime/runtime-interface.md)。

事实、游客体验、社区讨论和趋势分别使用对应 Provider；平台不可用时降低能力或置信度，不使用模型记忆补全。

### 5. Evidence Evaluation

读取 [references/source-quality.md](references/source-quality.md) 评价来源、时间、独立性、商业风险和可信度。Social Research 需要时读取 [references/social-research.md](references/social-research.md)；其路线影响必须经过 [references/social-to-planning.md](references/social-to-planning.md)。

### 6. Candidate Pool and Planning

只建立 Evidence-backed Candidate Pool。读取 [references/planning-rules.md](references/planning-rules.md) 设计路线、住宿、交通、预算、行李和 Fallback。Planning 不直接读取网页、帖子或评论，也不补写缺失事实。

### 7. Re-Research

若关键事实缺失、来源冲突、置信度不足或规划依赖未定义数据，重新执行：

`Research Need → Strategy → Router → Provider → Evidence → Evaluation`

不得固定重复上一轮 Provider。

### 8. Validate and Deliver

交付前检查路线、时间、预算、首末日、行李、住宿返程、缓冲和关键动态事实。需要可解释性时读取 [references/research-trace.md](references/research-trace.md)。最终输出参考 [assets/itinerary-template.md](assets/itinerary-template.md)，不适用的模块可以省略。

## 核心边界

- Source 不得直接进入 Planning。
- Runtime 不判断可信度、不生成 Evidence、不做推荐。
- Provider 不修改路线。
- Evidence 不自动等于 Recommendation。
- Planning 只能使用已定义、已评估或明确标记 Unknown 的数据。
- 不确定的信息不得猜测；必要时标记 `Unknown`、`Incomplete Source` 或“建议出发前再次确认”。
- Skill 不强制依赖 Browser、Agent-Reach、MCP、API、账号或 Cookie。

当前 v0.9 包含规则层、Provider/Runtime Contract 和验证规范；不包含自动登录、自动预订、Word 生成或具体工具实现。

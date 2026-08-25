# Community Source Access

## 1. Purpose

Community Evidence 的获取不能依赖单一社区页面或单一访问方式。社区 Provider 应通过多个公开入口寻找可验证的原始讨论；如果原始内容不可访问，不得用模型记忆补全讨论结论。

本文件只定义访问抽象和降级边界，不负责社区内容分析、来源质量最终判断或路线规划。

## 2. Community Source Priority

按以下层级评估社区内容入口：

1. **Level 1 — Original Community Page**：原始帖子、评论、评价或讨论页面。
2. **Level 2 — Community Search Result**：社区自身的公开搜索结果，可继续定位原始讨论。
3. **Level 3 — Public Indexed Page**：搜索引擎或公开索引中可访问的社区内容片段。
4. **Level 4 — Trusted Discussion Aggregation**：可信的讨论汇总或引用页面，仅作为低强度辅助信号。
5. **Level 5 — Unavailable**：无法访问、无法确认来源或只有不可核验摘要。

优先访问更高层级来源。搜索摘要和聚合页面主要用于 Source Discovery，不能默认等同于原始讨论。

## 3. Access Strategy

社区数据获取遵循：

```text
Community Provider
↓
Source Discovery
↓
Browser Access
↓
Content Package
↓
Community Evidence
```

Provider 决定需要什么体验信息；Source Discovery 寻找候选来源；Browser 或其他宿主能力负责访问；只有取得可用 Content Package 后，才由 Provider Adapter 提取 Community Evidence。

不要让社区页面直接影响 Planning。

## 4. Failure Handling

如果原始社区页面不可访问：

- 尝试社区搜索结果、公开索引或其他可信公开入口。
- 重新判断替代来源是否保留了足够上下文。
- 降低 Confidence，或标记 `Incomplete Evidence`。
- 无法验证时标记 `Unknown`，不得形成核心路线依据。

禁止：

- 使用模型记忆补充社区观点。
- 把搜索摘要拼接成伪造的社区共识。
- 把单一高赞标题或营销摘要当作完整讨论。
- 因为访问失败而猜测原帖内容。

如果所有入口均失败，应停止该社区研究项，并继续使用其他可用 Provider，不得阻塞整个旅游规划。

## 5. Evidence Impact

社区来源层级对 Evidence 的影响：

| 来源层级 | 默认影响 |
|---|---|
| Original Discussion | High；可进入正常质量评估 |
| Indexed Discussion | Medium；需确认摘要未丢失关键上下文 |
| Aggregated Summary | Low；只能作为提示或 Research Lead |
| Unavailable | Unknown；不得影响核心 Planning |

这些是访问层的初始信号，最终 Confidence 仍由 `source-quality.md` 和 `evidence-schema.md` 规则决定。

## 6. Trace Requirement

每次社区访问失败或降级都应记录：

- Original Source：原始候选来源
- Access Failure：失败原因，例如拦截、登录限制、超时或内容缺失
- Alternative Source：实际使用的替代入口；没有则标记 None
- Source Level：最终取得的来源层级
- Confidence Change：因降级产生的置信度变化
- Final Result：Evidence、Incomplete Evidence 或 Unavailable

## 7. 与已有文件关系

- `social-provider.md`：描述社区平台能力。
- `provider-selection.md` / `provider-router.md`：决定是否需要社区研究和调用哪个 Provider。
- `source-discovery.md`：发现候选社区来源。
- `community-source-access.md`：定义社区来源访问与降级边界。
- `provider-adapter.md`：将可用 Content Package 转换为 Evidence Object。
- `source-quality.md`：最终判断来源质量与可信度。
- `social-research.md`：分析社区体验。
- `social-to-planning.md`：将有效 Evidence 转为规划影响。

核心原则：

**Access failure lowers certainty; it never authorizes invention.**


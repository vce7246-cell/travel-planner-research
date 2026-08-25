# Source Discovery

## 1. Source Discovery Purpose

Provider 不应绑定单一 URL。Provider 的职责之一是根据 Research Intent 找到最可能提供完整、权威、适用信息的 Evidence Source。

Source Discovery 只负责发现和选择候选来源，不负责访问页面内容、不生成 Evidence、不修改路线。

## 2. Discovery Flow

```text
User Intent
↓
Provider
↓
Source Discovery
↓
Candidate Sources
↓
Source Quality Evaluation
↓
Browser Fetch
↓
Evidence Object
```

Provider Router 先决定 Provider 和 Research Intent；Source Discovery 再决定应访问哪些候选来源。

## 3. Official Provider Source Candidates

Official Provider 按以下优先级发现候选来源：

1. **Level 1 — Official Website**：实际运营方或活动主办方官方网站。
2. **Level 2 — Official FAQ**：运营方官方 FAQ、注意事项或帮助页面。
3. **Level 3 — Official Ticket / Reservation Page**：官方售票、预约或购票说明页。
4. **Level 4 — Official Partner Page**：官方授权合作方或合作服务页面。
5. **Level 5 — Tourism Organization**：政府旅游机构、城市旅游局或官方目的地指南。

候选来源必须标记来源层级，不能因 Level 5 页面更容易访问就跳过可发现的 Level 1–3 页面。

## 4. Source Selection Rules

候选来源应综合比较：

- **Authority**：是否由实际运营方或授权机构发布。
- **Freshness**：是否覆盖当前或指定日期。
- **Accessibility**：是否能获取完整、可核验内容。
- **Completeness**：是否包含目标字段和适用条件。

不能只选择搜索结果中的第一个链接，也不能只因页面标题匹配就认为它是最佳来源。搜索摘要和聚合页面只能帮助发现候选，不是最终 Evidence Source。

## 5. Intent-to-Source Matching

Source Discovery 应根据目标字段选择候选页面：

- Opening Hours：运营方营业时间页、FAQ、指定日期公告。
- Price：官方票价页、售票页、票种说明。
- Reservation：官方预约页、购票规则、取消/迟到政策。
- Transport：运营方到达说明、官方交通页、车站/出口说明。
- Policy：官方注意事项、行李规则、安全和服务限制页。

如果候选页面只覆盖部分字段，应分别记录字段覆盖情况，不得用一个不完整页面推断全部事实。

## 6. Browser Relationship

Source Discovery 决定访问哪里；Browser 负责访问已选候选来源并返回 Source Package：

```text
Source Discovery → Selected Source
↓
Browser → Source Package
↓
Provider Adapter → Evidence Object
```

Browser 不负责选择来源质量，Provider 也不能把 Browser 返回的页面直接送入 Planning。

## 7. Failure Handling

如果选定来源访问失败，应按候选优先级和适用性尝试其他候选来源。所有候选来源都失败时：

```text
All Candidate Sources Failed
↓
Incomplete Evidence / Source Unavailable
```

此时禁止模型补全、猜测营业时间或票价，也不得把低质量攻略作为官方事实替代。缺失字段应标记 Unknown，并交由 `source-fallback.md` 处理。

## 8. Discovery Trace

Source Discovery 必须记录：

```text
Research Intent:
Candidate Sources:
Selected Source:
Failure Sources:
Selection Reason:
Final Evidence:
```

如果没有生成 Evidence，`Final Evidence` 应记录为 `None / Incomplete`，而不是填写推测结果。相关可验证摘要可关联 `research-trace.md`。

## 9. 与已有架构关系

- `provider-router.md`：决定需要哪个 Provider 和 Research Intent。
- `source-discovery.md`：发现并选择候选 Evidence Source。
- `source-quality.md`：评估候选来源的权威性、时效和可信度。
- `tools/browser/runtime.md`：定义 Browser Runtime 能力。
- `provider-adapter.md`：将 Browser Source Package 转换为 Evidence Object。
- `evidence-schema.md`：定义统一 Evidence 结构。

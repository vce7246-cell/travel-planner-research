# Research Trace

## 1. 职责与边界

Research Trace 记录可验证的 Research Evidence Summary，说明重要规划决策为什么成立。它不记录模型内部思考、Chain of Thought、隐含推理或逐步草稿。

Trace 位于结果记录层：

```text
Evidence Collection
↓
Evidence Evaluation
↓
Planning Decision
↓
Research Trace
```

Trace 不负责 Provider 选择、Evidence 判断或路线生成；这些分别由 Provider Router、`source-quality.md` 和 `planning-rules.md` 负责。

## 2. Trace Object

每个重要决策可记录：

| 字段 | 内容 |
|---|---|
| Decision | 当前决策 |
| Related Entity | 相关地点、区域或方案 |
| Supporting Evidence | Evidence ID 列表 |
| Evidence Summary | 关键证据摘要 |
| Decision Reason | 证据如何影响决策 |
| Alternative Considered | 考虑过的替代方案 |
| Risk | 仍存在的不确定性 |
| Confidence | High / Medium / Low |

没有 Supporting Evidence 的重要推荐不得伪装成已验证决策。

## 3. Trace Types

### POI Decision Trace

记录景点为什么保留、降级、删除或替换。例如：生活感证据与用户城市散步偏好匹配，且交通摩擦较低，因此保留某街区。

### Accommodation Trace

记录住宿区域比较中的地理便利、交通、夜间返程、用户需求、行李和成本权衡。

### Route Trace

记录路线组合和顺序依据，例如地理距离、体验互补、开放时间和总时间成本。

### Transport Trace

记录交通选择依据，例如门到门时间、换乘、行李、舒适度和末班限制。

### Budget Trace

记录 Verified Price、Calculated Estimate、Evidence-based Range、日期依赖和估算依据。

## 4. Evidence Linking

重要规划决策应形成：

```text
Decision
↓
Supporting Evidence
↓
Reason
```

禁止只写“推荐这个区域”或“这条路线更好”，而不提供可追溯的 Evidence Summary。Trace 不需要复制整篇来源，只保留足以核验决策的摘要。

## 5. Trace Detail Levels

### Internal Trace

供 Agent 或 Skill 调试使用，可包含 Evidence ID、Provider 和 Confidence；不包含 Chain of Thought，也不默认展示给用户。

### User Summary Trace

用户询问“为什么这样安排”时，展示关键依据、取舍和风险，不展示内部推理草稿。

### QA Trace

用于测试 Skill 是否真的基于 Research，检查决策是否关联实际 Evidence、替代方案是否真实比较过，以及是否暴露不确定性。

## 6. Re-Research Trace

发生 Re-Research 时记录可验证的变化：

```text
Original Assumption
↓
New Evidence
↓
Changed Decision
```

例如：原计划保留东京晴空塔；新增证据显示用户已安排 SHIBUYA SKY；因此降低晴空塔优先级。只记录假设、证据和决策变化，不记录内部思考过程。

## 7. Conflict Trace

Evidence 冲突时记录：

- Conflict：冲突的证据摘要和来源类型
- Resolution Basis：用户画像、来源质量、发布时间和适用场景
- Outcome：最终决策或 `Mixed Signal`

例如小红书推荐、Reddit 负面反馈并存时，记录两类证据和用户匹配结果，不强行伪造单一共识。

## 8. 输出方式

最终攻略不需要展示完整 Trace。需要说明依据时，提供简短的“规划依据”摘要：

```markdown
### 为什么这样安排？

- 住宿：{{关键依据与风险}}
- 景点：{{关键依据与取舍}}
- 交通：{{门到门依据}}
- 预算：{{价格证据或日期依赖}}
```

## 9. 与已有文件关系

- `evidence-schema.md`：定义 Evidence。
- `provider-router.md`：决定研究来源。
- `source-quality.md`：判断可信度。
- `social-to-planning.md`：转换社交证据影响。
- `research-trace.md`：记录决策依据。
- `planning-rules.md`：执行路线规划。

核心原则：

**Trace decisions, not thoughts.**

**Every important recommendation should have an evidence trail.**

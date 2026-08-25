# Social Evidence to Planning

## 1. 文件职责

`social-research.md` 负责收集和分析游客体验；本文件负责将 Social Evidence 转换为 Planning Decision。

Planning 阶段不得直接读取原始社交评论。必须经过：

```text
Social Evidence
↓
Pattern Extraction
↓
User Impact
↓
Planning Decision
```

可用决策：`Keep`、`Upgrade Priority`、`Downgrade`、`Optional`、`Drop`、`Replace`、`Reschedule`。

## 2. 排队与时间窗口

如果多个近期游客反馈排队，且拥堵集中在特定时间，或体验价值依赖某个时间点：

- 用户接受等待：保留地点，优先调整访问时间。
- 用户不喜欢排队：降低优先级，或寻找能解决等待问题的替代方案。

不要因为排队反馈就直接删除地点；先比较等待成本与体验价值。若排队 60 分钟、体验约 30 分钟，应评估总耗时是否符合用户偏好。

## 3. 商业化与网红地点

商业化明显、价格偏高或宣传与实际有落差时，不直接等同于“不值得”。通常转换为：

- 第一次旅行、想体验经典地点：`Keep but Limit Time` 或 `Keep`。
- 深度旅行、寻找生活感或高性价比：`Downgrade`、`Optional` 或 `Replace`。

Social Popularity 不等于 Travel Value。若地点高度依赖拍照、等待成本高且替代性强，应降低权重，并比较是否值得消耗完整时间窗口。

## 4. 正负反馈冲突

正面评价与“游客多、商业化、价格高”等负面反馈并存时，不强行二选一，转换为 Segment Decision：

- 适合哪些用户
- 不适合哪些用户
- 对当前用户应如何调整时间、优先级或预期

同一 Social Evidence 必须结合用户画像判断。例如谷中银座可能适合第一次东京旅行者，对第三次东京旅行者只是 `Optional`；对只喜欢现代建筑的用户则可能 `Drop`。

## 5. 体验摩擦转换

将游客反馈抽象为 Experience Friction：

| 摩擦类型 | 常见信号 | Planning 处理 |
|---|---|---|
| 时间摩擦 | 排队、预约困难、等待 | 调整时间、降低优先级 |
| 移动摩擦 | 偏远、交通复杂 | 与附近区域组合，或删除 |
| 价格摩擦 | 高价低满意度 | 寻找更低摩擦替代 |
| 期待落差 | 照片好看但实际普通 | 降低营销影响、调整预期 |

## 6. 重复体验

当多个地点提供类似体验，例如多个东京观景台，时间有限时不要全部保留。比较：

- 体验差异
- 排队成本
- 交通成本
- 用户兴趣匹配

最终选择代表性和综合价值最高的一个或少数几个，而不是按热度全部加入。

## 7. 替代方案

地点被降级或删除时，先判断是否存在更符合用户需求、摩擦更低或价值更高的替代方案。替代必须解决原问题：

- 观景台排队严重 → 其他观景台、夜景街区或附近散步路线
- 地点偏远 → 同区域的相近体验
- 高价低满意度 → 更合适的餐饮或体验选项

如果没有真正解决原问题的替代方案，应明确写为“无合适替代”，不得为了填满行程硬塞地点。

## 8. Confidence 对决策的影响

- **High**：可以明显影响优先级、时间或是否保留。
- **Medium**：可以调整优先级或访问条件，但不应单独推翻核心行程。
- **Low**：只能作为提示，需其他证据支持。
- **Unknown**：不能影响核心路线，应标记待补充研究。

## 9. Decision 输出格式

内部转换结果使用：

```text
POI:
Evidence Summary:
Detected Pattern:
User Impact:
Decision:
Reason:
Alternative:
```

Planning Trace 只能记录实际完成的 Evidence Interpretation 和候选比较，不能事后补写理由。

核心原则：

**Social evidence changes priority, timing, and expectations — not just the inclusion list.**

**Do not optimize for popularity. Optimize for user value.**

# Reddit Evidence Extraction Rules

## 1. 不直接提取情绪结论

不要把“这个地方垃圾”“完全浪费时间”等情绪表达直接作为 Evidence。应转换为可分析的原因，例如：等待时间与体验价值不匹配、交通距离过长或替代方案更多。

## 2. 提取推荐与不推荐原因

重点回答：

- 为什么推荐？
- 为什么不推荐？
- 适用于什么用户或场景？

优先提取交通、排队、价格、替代性、商业化、体验深度和时间成本等具体原因。

同时标记：

- 支持观点
- 反对观点
- 讨论背景
- 可执行建议

“值得”或“不值得”只作为观点标签，不能替代原因提取。

## 3. Experience Pattern

将讨论转换为：

```text
Comment / Discussion
↓
Extracted Evidence
↓
Repeated Pattern
↓
Planning Impact
```

例如多个用户不建议东京一天往返镰仓，应提炼为“跨城市当天往返可能产生明显时间压力”，而不是直接写成“镰仓不值得去”。

只有单条或少量讨论时，使用“有用户提到”“部分讨论认为”，不得伪造共识。

如果支持和反对观点都具有具体依据，输出 `Mixed Signal`，并说明各自适用的用户或场景。

## 4. Alternative Handling

Reddit 提供的替代方案不能直接进入行程。必须进一步经过：

- 用户匹配
- 地理分析
- 实际交通和时间分析
- 必要的 Fact Research

未完成这些检查时，替代方案只能作为候选或 Research Lead。

## 5. Marketing and Community Bias

Reddit 可能比明显推广平台更少商业营销，但仍需识别：

- 社区偏好
- 资深游客偏见
- 英语用户群体偏差
- 极端或少数观点
- 反旅游或反热门地点倾向

不能默认 Reddit 观点高于小红书、Google Maps 或 Tripadvisor；应根据问题类型、时间、独立性和具体程度综合评估。

## 6. Planning Integration

Reddit Evidence 只能为以下规划因素提供输入：

- 优先级
- 预期管理
- 替代方案
- 访问时间

最终必须经过 `social-to-planning.md` 转换，不能从原始 Reddit 讨论直接修改路线。

## 7. 输出要求

只保留与规划有关的内容摘要、具体体验信号、重复 Pattern、用户适用场景和潜在 Planning Impact。每条 Evidence 应保留帖子或讨论 Reference，并符合 `evidence-schema.md`。

不要输出整篇帖子，也不要把单一长帖包装成社区共识。

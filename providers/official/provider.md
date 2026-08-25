# Official Provider

## 1. Provider Purpose

Official Provider 用于获取可由官方来源确认的事实：

- 营业时间
- 门票价格
- 预约规则
- 官方交通信息
- 行李政策
- 活动规则
- 服务限制

Official Provider 不负责游客体验、推荐程度、排队情况、商业化程度或“是否值得去”；这些内容应由 Social Provider 和 Experience Research 处理。

## 2. Capability

### Capabilities

- Opening Hours
- Ticket Information
- Reservation Rules
- Official Transport
- Policy Information

### Limitations

- 无法反映真实游客体验
- 无法判断实际排队情况
- 无法判断拥挤程度或商业化程度
- 不能单独判断地点是否值得去

## 3. Input Contract

Official Provider 接收 `Research Request`：

| 字段 | 内容 |
|---|---|
| Entity | 研究对象，例如 SHIBUYA SKY |
| Research Intent | 例如 Check Opening Hours |
| Required Evidence Type | 固定为 Fact |
| Time Requirement | 当前或指定日期 |

示例：

```text
Entity: SHIBUYA SKY
Research Intent: Check Opening Hours
Required Evidence Type: Fact
Time Requirement: 指定出行日期
```

如果请求缺少日期，而事实受日期影响，应将日期缺口保留在 Evidence 中，不自行假设适用日期。

## 4. Output Contract

Official Provider 必须将结果转换为符合 `evidence-schema.md` 的 Fact Evidence Object，至少包含：

```text
Evidence Type: Fact
Category: Opening Hours / Price / Reservation / Transport / Policy
Source Type: Official
Source: 官方网站名称
Reference: 页面链接或引用
Published Time: 页面显示的发布时间；未知则标记未知
Extracted Evidence: 官方事实摘要
Confidence Candidate: High / Unknown
Planning Impact: 该事实如何限制或支持路线
```

`Confidence Candidate` 只是 Provider 输出的候选值，最终可信度仍由 `source-quality.md` 评估。官方来源不能掩盖页面过期、日期不明或页面冲突。

## 5. Source Priority

按以下顺序寻找官方事实：

1. **Level 1**：景点运营方、交通运营方、活动主办方或官方售票网站。
2. **Level 2**：政府、城市旅游局或官方目的地指南。
3. **Level 3**：官方合作渠道。

只有较高层级无法获得所需信息时，才降级使用下一层级，并保留来源层级差异。普通博客、攻略网站或单个游客内容不能作为 Official Provider 的主要事实来源。

## 6. Failure Handling

如果官网无法访问、页面信息缺失、日期适用范围不明或不同官方页面冲突：

- 不猜测、不平均、不补全。
- 输出 `Unknown` 或标记信息冲突。
- 记录缺失的具体字段。
- 触发 Re-Research，重新判断是否需要其他官方层级或其他 Provider。

Official Provider 失败不应导致 Skill 失败，但在关键事实未核实前，不得把相关安排作为唯一可执行方案。

## 7. 与已有文件关系

- `provider-adapter.md`：定义 Adapter 架构、输入输出边界和失败处理。
- `official/provider.md`：定义 Official Provider 的能力和契约。
- `official/extraction-rules.md`：定义官方内容的字段提取规则。
- `evidence-schema.md`：定义 Fact Evidence Object 结构。
- `source-quality.md`：最终评估来源质量与置信度。
- `planning-rules.md`：消费 Fact Evidence 并完成路线规划。

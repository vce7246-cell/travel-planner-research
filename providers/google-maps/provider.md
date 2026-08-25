# Google Maps Provider

## 1. Provider Purpose

Google Maps Provider 用于获取 Experience Evidence：

- 游客体验
- 餐厅体验
- 服务评价
- 排队反馈
- 价格感受
- 人流情况
- 位置便利性

它不负责确认官方营业时间、官方票价或官方政策；这些事实由 Official Provider 负责。

Google Maps 属于 Map & Review Provider，在 Social Research 中更偏向 Experience Verification，而不是趋势发现。

## 2. Provider Capability

### Supported Intent

- Value Assessment
- Crowding
- Food Experience
- Accessibility
- User Experience

### Experience Review

- 用户评价
- 常见满意点
- 常见抱怨

### Crowding Signal

- 排队
- 拥挤
- 高峰时间体验

### Food Experience

- 味道评价
- 服务
- 性价比
- 等待时间

### Location Experience

- 到达便利性
- 周边环境
- 找路和入口体验

## 3. Limitations

Google Maps Reviews 可能存在：

- 用户偏差
- 短评论比例高
- 评论时间跨度大
- 评分不能直接代表旅行价值

评分数量和平均分只能作为辅助信号，不能直接转换为“必须推荐”或 `Keep`。

## 4. Input Contract

接收 `Research Request`：

| 字段 | 内容 |
|---|---|
| Entity | 地点、餐厅或酒店 |
| Research Intent | Crowding / Value Assessment / Food Experience 等 |
| Required Evidence Type | 固定为 Experience |
| Time Range | 优先近期评论或指定时期 |
| User Profile | 例如情侣、摄影、美食 |

## 5. Output Contract

必须输出符合 `evidence-schema.md` 的 Experience Evidence Object：

```text
Evidence Type: Experience
Category: Crowding / Service / Value / Atmosphere / Accessibility
Source: Google Maps
Platform Type: Map
Content Summary: 用户反馈摘要
Extracted Evidence: 结构化体验信息
Published Time: 评论时间
Confidence Candidate: High / Medium / Low
Planning Impact: 对时间、停留或备选方案的潜在影响
Reference: 评论或页面引用
```

`Confidence Candidate` 只是 Adapter 层的候选判断，最终可信度由 `source-quality.md` 评估。

Google Maps 输出的是 Experience Evidence，不得输出 Keep、Drop 或最终路线结论。

## 6. Review Selection

评论不等权处理。优先选择：

1. 近期评论。
2. 包含具体体验描述的评论。
3. 说明日期、时间、人流、消费金额或服务过程的评论。

“周六下午排队 40 分钟”属于高价值证据；“很好”或“推荐”只能作为低信息量信号。

## 7. Evidence Categories

### Crowding

提取排队、拥挤和等待时间。

### Service

提取服务质量、工作人员和处理过程。

### Value

提取价格是否匹配体验，以及游客对性价比的具体描述。

### Atmosphere

提取环境、氛围和实际体验感受。

### Accessibility

提取交通、找路、入口和到达便利性。

## 8. Conflict Handling

评论冲突时不要简单平均。比较：

- 日期和时间
- 季节与工作日/周末
- 用户类型和消费场景
- 评论是否包含具体细节

将冲突转换为 Conditional Signal，例如：“周末午后拥挤，但工作日上午体验较好。”

## 9. Planning Boundary

Google Maps Evidence 只能为以下内容提供输入：

- 时间安排
- 停留长度
- 餐厅筛选
- 是否准备备选方案

它不能直接决定 `Keep / Drop`。最终由 `social-to-planning.md` 解释，并由 `planning-rules.md` 完成路线决策。

## 10. 与已有文件关系

- `evidence-schema.md`：定义 Experience Evidence Object。
- `provider-adapter.md`：定义 Adapter 边界和规范化输出。
- `source-quality.md`：最终判断可信度、时间新鲜度和用户偏差。
- `social-research.md`：分析社区体验与证据模式。
- `social-to-planning.md`：将证据转换为规划影响。
- `planning-rules.md`：完成最终路线规划。

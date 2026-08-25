# Provider Adapter

## 1. 职责与边界

Provider Adapter 位于 External Tool 和 Evidence Layer 之间，负责：

- 调用外部数据源
- 接收返回内容
- 清洗格式
- 提取基础 Metadata
- 转换成 Evidence Object

Adapter 不判断地点是否值得去、不规划路线、不修改行程。来源可信度、社交证据解释和最终规划分别由 `source-quality.md`、`social-to-planning.md` 和 `planning-rules.md` 负责。

## 2. 数据流

```text
External Tool / Runtime
↓
统一 Source Package
↓
Provider Adapter
↓
Evidence Normalization
↓
Evidence Object
↓
Evidence Evaluation

Source Package 字段以 [runtime/runtime-interface.md](../runtime/runtime-interface.md) 为唯一规范。Provider Adapter 不重新定义 Runtime Response。
```

示例：

```text
Xiaohongshu Provider → XHS Adapter → Social Evidence Object
Google Maps Provider → Maps Adapter → Experience Evidence Object
Official Provider → Official Adapter → Fact Evidence Object
```

## 3. Adapter 输入

统一接收 `Research Request`：

| 字段 | 内容 |
|---|---|
| Destination | 目的地 |
| POI | 研究对象；可选 |
| Research Intent | Value Assessment / Crowding / Food Experience 等 |
| Required Evidence Type | Fact / Experience / Trend / Planning Signal |
| Time Range | 需要关注的发布时间或体验时期 |
| User Profile | 与研究相关的用户偏好 |

例如：

```text
POI: SHIBUYA SKY
Intent: Value Assessment
Evidence Type: Experience
User: Couple, Photography
```

Adapter 可使用这些字段选择查询范围，但不应自行生成最终规划结论。

## 4. Adapter 输出

所有 Adapter 必须输出符合 `evidence-schema.md` 的 Evidence Object，至少包含：

- Source
- Platform Type
- Evidence Type
- Published Time
- Content Summary
- Extracted Evidence
- Confidence Candidate
- Reference

`Confidence Candidate` 只是 Adapter 基于内容完整度、时间等信号提供的候选值，最终 Confidence 必须由 `source-quality.md` 判断。

Adapter 不应输出未经处理的大量原始网页、帖子、评论或媒体内容；只保留必要摘要和可追溯引用。

## 5. Capability 声明

每个 Provider Adapter 应声明能力和限制。

### Xiaohongshu Adapter

Capabilities：Trend Discovery、Photo Experience、Chinese Tourist Experience。

Limitations：不能确认官方事实，可能存在商业偏差和内容同质化。

### Google Maps Adapter

Capabilities：Reviews、Restaurant Experience、Recent User Feedback。

Limitations：短评论信息密度低，用户群体和评分可能存在偏差。

### Official Adapter

Capabilities：Opening Hours、Price、Reservation、Policy。

Limitations：主观体验和游客感受有限，不能单独回答“是否值得去”。

能力声明用于 Provider Selection 和质量评估，不代表 Adapter 可以直接做规划决策。

## 6. 与 Provider Selection 的关系

```text
Research Intent
↓
Provider Selection
↓
Adapter Invocation
↓
Evidence Object
```

`provider-selection.md` 决定调用哪个 Provider；本文件规定选定 Provider 后如何接收请求、规范化结果和输出 Evidence Object。

## 7. 失败处理

可能的失败包括页面无法访问、登录限制、接口不可用或返回信息为空。处理顺序为：

```text
Provider Failure
↓
尝试符合 Intent 的备用 Provider
↓
记录信息缺口并降低 Confidence
↓
继续 Research / Planning
```

单个 Provider 失败不得导致 Skill 失败。例如小红书不可用时，可改用 Reddit、Tripadvisor 或 Google Maps。不得把未获得的信息补写成已验证事实。

## 8. 成本与隐私

Adapter 遵循 `provider-selection.md` 的 Provider 组合、Search Depth、Stop Condition 和成本规则，不为普通问题调用所有 Provider。

Adapter 禁止保存账号密码、Cookie、私人数据或自动读取用户私密信息。需要授权时，由外部环境处理；本文件不定义登录、Browser、MCP、API 或爬虫实现。

## 9. 未来工具兼容

Browser Tool、MCP Server 和 API 都可以作为 Adapter 的外部执行能力：

```text
MCP Tool / Browser Action / API
↓
Provider Adapter
↓
Evidence Object
```

它们不得直接进入 Planning，也不得绕过 Evidence Evaluation。

未来可以按 Provider 划分目录，例如：

```text
providers/
├── official/
├── google_maps/
├── reddit/
├── tripadvisor/
├── xiaohongshu/
└── youtube/
```

目录只是架构建议，不是本轮新增实现要求。所有 Provider 共享 `evidence-schema.md`。

## 10. 与已有文件的关系

- `evidence-schema.md`：定义 Evidence 结构
- `provider-selection.md`：决定调用哪个 Provider
- `social-provider.md`：描述社交平台特点
- `provider-adapter.md`：定义技术接入边界与规范化输出
- `source-quality.md`：判断 Evidence 可信度
- `planning-rules.md`：生成最终路线

核心原则：

**Providers collect signals. Adapters normalize signals. Planning interprets signals.**

**No provider should directly influence itinerary decisions.**

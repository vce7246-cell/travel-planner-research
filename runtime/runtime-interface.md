# Runtime Interface

本文件是所有 Runtime 共享的唯一 Source Package Contract。Browser、Agent-Reach、MCP 和 API 适配器不得重新定义字段名称；外部结果必须在 Runtime Adapter 中映射到本文件的字段。

## 1. Runtime 职责

Runtime Layer 负责：

- 调用外部数据获取能力
- 访问目标平台或来源
- 返回可追溯的原始数据

Runtime 不负责：

- 判断 Evidence 可信度
- 提取 Community Evidence
- 判断地点是否值得去
- 生成推荐或 Planning Decision

统一边界：

```text
Runtime
↓
Raw Source Package
↓
Provider Adapter
↓
Evidence Object
```

## 2. Runtime Request

Runtime 接收结构化请求：

| 字段 | 内容 |
|---|---|
| Provider | 逻辑 Provider，例如 Reddit、Google Maps、Official |
| Capability | Provider 能力，例如 Community Search |
| Target Entity | 研究对象，例如 SHIBUYA SKY |
| Search Intent | Value Assessment、Crowding、Alternative 等 |
| Required Evidence | Fact、Experience、Community Evidence 等 |
| Time Range | 需要关注的发布时间或体验时期；可选 |
| User Context | 仅用于限定研究范围，不用于 Runtime 做推荐 |

示例：

```text
Provider: Reddit
Capability: Community Search
Target Entity: SHIBUYA SKY
Search Intent: Value Assessment
Required Evidence: Community Evidence
```

Runtime 不应接收或返回与规划结论绑定的字段，例如 Keep、Drop 或最终路线。

## 3. Runtime Response

成功时统一返回 `Raw Source Package`：

```text
Source:
Platform:
URL:
Title:
Content:
Published Time:
Visit Time:
Access Timestamp:
Metadata:
Status: Complete / Incomplete Source
```

字段说明：

- `Source`：来源名称或 Provider 来源。
- `Platform`：平台类型，例如 Social、Map、Official。
- `URL`：原始来源链接或可追溯引用。
- `Title`：页面、帖子或结果标题。
- `Content`：原始正文或与请求相关的内容摘要，不是 Evidence。
- `Published Time`：内容发布时间；未知时标记 Unknown。
- `Visit Time`：正文明确提及的实际到访时间；不能用发布时间代替。
- `Access Timestamp`：Runtime 获取该内容的时间。
- `Metadata`：来源 ID、作者、社区、评论数、评分、语言或访问状态等基础信息。
- `Status`：内容是否足够完整；不表示内容已经可信。

Runtime Response 不得包含最终推荐、置信度结论或路线调整。

## 4. Failure States

Runtime 无法提供数据时返回可识别状态：

- `ToolUnavailable`：Runtime 或外部工具不可用。
- `AccessBlocked`：目标来源被拦截、需要登录或权限不足。
- `Timeout`：访问超过允许时间。
- `Incomplete Source`：获取到内容，但缺少正文、时间或必要上下文。
- `Source Unavailable`：候选来源均无法获得有效内容。

失败状态只能进入 Source Fallback 或 Re-Research，不得进入 Evidence 或 Planning。

## 5. Runtime 与 Provider 边界

- Runtime 决定如何取得原始数据。
- Provider Adapter 决定如何将原始数据规范化并转换为 Evidence Object。
- `source-quality.md` 决定可信度。
- `social-to-planning.md` 和 `planning-rules.md` 决定规划影响。

任何 Runtime 都不得绕过 Provider Adapter 直接影响路线。

# Agent-Reach Runtime Adapter

## 1. Adapter 职责

Agent-Reach Adapter 位于 Agent-Reach Runtime 与 Provider Adapter 之间：

```text
Agent-Reach Raw Output
↓
Agent-Reach Runtime Adapter
↓
Normalized Source Package
↓
Reddit / 其他 Provider Adapter
```

它只负责字段规范化、时间转换、完整性判断和失败状态转换，不负责生成 Community Evidence、判断推荐或修改行程。

## 2. Input

Adapter 接收 Agent-Reach 的原始结果，例如：

```text
title
url
selftext
created_utc
id
subreddit
author
score
comments
post_hint
preview_image_url
gallery_urls
```

输入可能是单条记录或结果列表。列表中的每条记录必须独立规范化，不能因为结果数量多就自动形成共识。

## 3. Output Mapping

转换为 [runtime-interface.md](runtime-interface.md) 定义的 `Normalized Source Package`：

| Agent-Reach 字段 | Normalized Source Package 字段 | 规则 |
|---|---|---|
| `title` | `Title` | 原样保留标题文本 |
| `url` | `URL` | 保留原始 Reddit URL |
| `selftext` | `Content` | 保留正文；为空时标记内容缺失 |
| `created_utc` | `Published Time` | 转换为标准日期时间格式 |
| 当前获取时间 | `Access Timestamp` | 与内容发布时间分开记录 |
| `id` | `Metadata.source_id` | 保留平台对象 ID |
| `subreddit` | `Metadata.subreddit` | 保留社区名称 |
| `author` | `Metadata.author` | 保留公开作者标识 |
| `score` | `Metadata.score` | 仅作来源元数据，不作推荐依据 |
| `comments` | `Metadata.comment_count` | 记录评论数量，不等于评论内容 |
| `post_hint`、媒体字段 | `Metadata` | 记录内容类型或媒体引用 |

固定字段还应补充：

```text
Source: Reddit via Agent-Reach
Platform: Social
Status: Complete / Incomplete Source
```

## 4. Completeness Check

### Complete Source

至少满足：

- 有可追溯 URL
- 有正文或有效讨论内容
- 有内容发布时间或可解释的时间信息

### Incomplete Source

包括：

- 只有标题
- 只有搜索摘要
- `selftext` 为空且没有其他有效内容
- 缺少 URL
- 缺少时间且无法判断内容新鲜度
- 只有评分和评论数量，没有讨论正文

`Incomplete Source` 不得直接进入 Community Evidence。它最多作为 Source Discovery 线索或低强度 Research Lead。

## 5. Metadata Rules

允许保留：

- `author`
- `subreddit`
- `score`
- `comment_count`
- `source_id`
- 内容类型和媒体引用

这些字段只能帮助后续判断来源质量、内容独立性和讨论规模。

禁止：

- 将 score 直接转换为推荐优先级。
- 将 comment_count 直接转换为社区共识。
- 将作者身份或 Local Guide 类标识直接转换为高可信度。
- 将多个相似转载记录当成多个独立来源。

## 6. Timestamp Rules

必须区分：

- `Published Time`：内容发布时间，来源于 `created_utc` 或其他明确的发布时间字段。
- `Access Timestamp`：Adapter 获取或规范化内容的时间。
- `Visit Time`：只有正文明确提到实际到访时间时，才交给后续 Provider Adapter 提取。

不得用 Access Timestamp 冒充内容发布时间，也不得把帖子发布时间当成实际到访时间。

## 7. Failure Handling

| Agent-Reach 状态 | Adapter 输出 |
|---|---|
| 命令不可用或 Runtime 未启动 | `ToolUnavailable` |
| 登录、权限或网络拦截 | `AccessBlocked` |
| 请求超时 | `Timeout` |
| 返回记录但内容不足 | `Incomplete Source` |
| 所有候选来源失败 | `Source Unavailable` |

失败结果必须保留失败原因和访问路径，交由 `community-source-access.md`、`source-fallback.md` 或 Provider Router 决定下一步。

## 8. Adapter Boundary

Agent-Reach Adapter 的输出仍然只是 `Normalized Source Package`，不是 Community Evidence：

```text
Agent-Reach Output
↓
Normalized Source Package
↓
Reddit Provider Adapter
↓
Community Evidence
↓
Source Quality Evaluation
↓
Planning
```

Agent-Reach 不直接决定 Evidence Confidence、Consensus Pattern、Keep / Drop 或路线安排。

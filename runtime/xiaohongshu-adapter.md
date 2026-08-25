# Xiaohongshu Runtime Adapter

## 1. Adapter Position

```text
Agent-Reach Xiaohongshu Output
↓
Xiaohongshu Runtime Adapter
↓
Normalized Source Package
↓
Xiaohongshu Provider
↓
Trend Evidence
```

Adapter 负责字段规范化、完整性判断和基础 Metadata 保留；Provider 负责趋势分析、独立性判断和 Trend Evidence 生成。

Adapter 不负责推荐、热度结论或 Planning。

## 2. Input Schema

输入可能来自搜索结果或单篇内容：

```text
Title
Content
Author
Publish Time
Images
Videos
Tags
Likes
Favorites
Comments
URL
Metadata
```

搜索结果可能只有 `Title`、`Author`、`Publish Time`、`Likes` 和 `URL`；缺失字段必须明确保留为空或标记缺失，不能自行补全正文。

## 3. Output Schema

统一转换为 [runtime-interface.md](runtime-interface.md) 定义的 `Normalized Source Package`：

```text
Source: Xiaohongshu via Agent-Reach
Platform: Social
URL:
Title:
Content:
Published Time:
Access Timestamp:
Metadata:
Status: Complete / Incomplete Source
```

字段规则：

- `Publish Time` → `Timestamp`
- Runtime 当前获取时间 → `Access Timestamp`
- `Author`、`Tags`、互动数据和媒体引用 → `Metadata`
- 正文、搜索摘要或可访问的内容摘要 → `Content`
- 来源链接 → `URL`

## 4. Trend Signal Preparation

Adapter 可以保留以下原始信号，供 Xiaohongshu Provider 后续分析：

### Engagement Signals

- Likes
- Favorites
- Comments

### Content Signals

- Tags
- Keywords
- Media Type
- Images / Videos 引用

这些字段只能作为原始输入，禁止 Adapter 直接生成：

- Popularity
- Recommendation
- Trend Evidence
- Keep / Drop

互动数据表示传播或关注信号，不等于旅行价值。

## 5. Content Completeness

### Complete Source

至少包含：

- 内容正文或足够的原始内容摘要
- 明确时间
- 可追溯来源
- URL

### Incomplete Source

包括：

- 只有标题
- 只有搜索摘要
- 只有热度数字
- 缺少 URL
- 缺少时间且无法判断新鲜度
- 只有图片或视频引用而无可读内容

`Incomplete Source` 不得直接进入 Trend Evidence，只能作为 Source Discovery 线索或待补充研究项。

## 6. Marketing Risk Input

Adapter 可以保留供 Provider 后续分析的原始商业信号：

- Brand mention
- Sponsored content
- Promotion wording
- Purchase link
- 探店或合作标识

Adapter 不判断营销风险等级，也不删除疑似商业内容；质量判断由 `source-quality.md` 和 Xiaohongshu Provider 完成。

## 7. Authentication Boundary

Adapter 不管理：

- 用户账号
- 密码
- Cookie
- Token
- Session

认证和访问状态由 Runtime 负责。认证信息不得进入 Source Package、Trend Evidence 或 Research Trace。

## 8. 与 Reddit Adapter 的区别

- Reddit Adapter 重点规范化帖子正文、社区、作者、评论数和 `created_utc`，为 Community Evidence 提供讨论内容。
- Xiaohongshu Adapter 重点规范化搜索结果、笔记正文、媒体引用、标签和互动信号，为 Trend Evidence 提供趋势输入。
- 两者都不直接判断可信度、共识、推荐或路线。

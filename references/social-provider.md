# Social Provider

## 1. Provider Layer 目标

Social Provider 是 Social Research 的数据来源抽象层，负责提供用户体验内容、评论、帖子、图片/视频描述、热门趋势和时间信息。

Provider 不直接做事实判断、用户匹配或路线决策。所有结果统一转换为 `Social Evidence Object`：

```text
Platform:
Content Type:
Published Time:
Visit Time:
Author Signal:
Content:
Extracted Evidence:
Confidence:
```

`Content` 是原始内容的体验摘要；`Extracted Evidence` 只保留与研究和规划有关的信息。

## 2. 平台分类与适用范围

### 小红书

优势：中文游客经验、华人旅行趋势、拍照点和网红地点变化。

风险：商业推广较多、标题夸张、同质化攻略多、容易放大热门地点。

适合趋势发现、拍照体验和中文用户视角；不适合确认官方事实或单独判断长期价值。

### Reddit

优势：长文本讨论和较丰富的负面反馈。

适合避坑、长期体验和真实讨论；需注意用户群体偏差。

### Google Maps Reviews

优势：评价量大，覆盖本地商家和景点，且有时间跨度。

适合服务体验、排队和餐厅体验；短评论的信息密度可能较低。

### Tripadvisor

优势：国际游客视角和较多景点体验。

适合国际游客体验；需注意游客画像相对固定。

### YouTube

优势：可观察完整体验过程和路线。

适合路线理解和时间估算；需注意创作者选择性展示和个人偏见。

其他社区平台也可接入，但应按同样的对象格式和质量规则处理。

## 3. Provider 选择

Social Research 不固定调用所有平台，应根据 Research Intent 选择相关 Provider：

| Research Intent | 优先 Provider |
|---|---|
| 景点价值判断 | Reddit、Tripadvisor、Google Maps |
| 热门拍照趋势 | 小红书、Instagram、TikTok |
| 餐厅排队与服务 | Google Maps、近期小红书内容 |
| 情侣约会体验 | 小红书、Instagram、YouTube |
| 避坑与负面反馈 | Reddit、Google Maps |

平台优先级不是固定事实；应根据可访问性、内容新鲜度和问题类型调整。

## 4. Query Strategy

Provider 接收 `Research Intent` 和目的地/POI 上下文，而不是单一宽泛关键词。根据 Intent 扩展查询方向：

| Intent | 查询方向 |
|---|---|
| Crowding | 排队、拥挤、waiting time、crowded |
| Value Assessment | worth it、overrated、regret |
| Photo Experience | sunset、photo spot、best time |
| Food Experience | queue、price、local |

具体查询语言由 Provider 和目的地语境决定，可使用中文、英文或当地语言。

## 5. 统一处理链

所有 Provider 返回结果后，必须依次进入：

```text
Social Provider
↓
Social Evidence Object
↓
social-research.md
↓
source-quality.md
↓
social-to-planning.md
```

平台内容不能直接改变路线。例如小红书热门只能形成 Evidence，必须经过来源质量、独立性、营销风险和用户匹配判断后，才能产生 Planning Decision。

## 6. 多Provider融合

不得只比较来源数量。融合时至少考虑：

- 独立性
- 发布时间
- 用户群体
- 内容具体程度
- 商业风险
- 与当前用户的相关性

“小红书 100 篇推荐”不能自动压过“Reddit 10 篇负面”或 Google Maps 的长期反馈；需判断是否为重复转载、样本偏差或不同用户场景。

## 7. Provider失败与隐私边界

某个平台无法访问时，继续使用其他可用 Provider，并降低 Social Confidence 或标记信息缺口；不得因单个平台不可用而停止研究。

Provider 不应保存用户账号密码、自动获取私人数据或要求用户提供 Cookie。需要登录时，只使用用户主动提供的环境能力；本文件不定义登录、浏览器、MCP、爬虫或 API 实现。

## 8. 架构边界

- `research-rules.md`：什么时候需要研究
- `social-research.md`：如何分析社交体验
- `source-quality.md`：如何判断来源质量
- `social-to-planning.md`：如何影响路线
- `social-provider.md`：数据从哪里来，以及如何统一接入

核心原则：

**Platforms provide signals, not decisions.**

最终决定由 Evidence Evaluation、User Preference 和 Planning Rules 共同完成。

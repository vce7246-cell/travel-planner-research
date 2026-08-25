# Xiaohongshu Provider

## 1. Provider Purpose

Xiaohongshu Provider 主要用于：

- 华人游客趋势发现
- 中文旅行体验
- 拍照地点发现
- 网红地点变化
- 新兴路线发现
- 中文游客关注点

它不负责官方事实、精确价格、营业时间，也不能单独判断地点是否值得去。

## 2. Provider Position

Xiaohongshu 属于 **Social Trend Provider**：

- Google Maps：Experience Verification
- Reddit：Deep Discussion
- Xiaohongshu：Trend Discovery + Visual Experience

小红书可发现候选和趋势，但结果必须经过 `source-quality.md` 与 `social-to-planning.md`，不能直接改变路线。

## 3. Capability

### Supported Intent

- Trend Discovery
- Inspiration Search
- Emerging POI Discovery

### Trend Discovery

发现最近热门地点、新兴路线和游客关注变化。

### Photo Experience

提取拍照角度、最佳时间、场景特点和视觉效果信号。

### Chinese Tourist Experience

分析中文游客的常见需求、行程安排习惯和避坑经验。

### Route Inspiration

发现半日路线、街区组合和体验组合；这些只能作为候选灵感，仍需地理、时间和事实核验。

## 4. Limitations

小红书内容可能存在：

- 商业合作
- 标题夸张
- 同质化攻略
- 图片美化或选择性展示
- 流量偏差
- 收藏、点赞和曝光量偏差

点赞量、收藏量和热度不能直接转换为推荐优先级或 `Keep`。

## 5. Input Contract

接收 `Research Request`：

| 字段 | 内容 |
|---|---|
| Destination | 目的地 |
| POI | 研究对象；可选 |
| Research Intent | Trend Discovery / Photo Experience / Chinese Tourist Experience 等 |
| Required Evidence Type | Experience 或 Trend |
| User Profile | 例如情侣、摄影、第一次东京 |
| Time Range | 优先近期内容 |

## 6. Output Contract

必须输出符合 `evidence-schema.md` 的 Evidence Object：

```text
Evidence Type: Trend
Category: Popularity Signal / Photo Experience / Emerging POI 等
Source: Xiaohongshu
Platform Type: Social
Entity: 地点、路线或体验
Trend Signal: 近期关注或内容出现趋势
Popularity Reason: 拍照、独特体验、交通便利、新开业或特殊活动等
Audience: 主要内容受众或游客画像
Positive Signals: 可保留的正向趋势线索
Risk Signals: 排队、价格、体验落差或内容同质化
Marketing Risk: Low / Medium / High / Unknown
Published Time: 发布时间
Visit Time: 提及时记录
Confidence: High / Medium / Low / Unknown
Reference: 内容引用
```

Trend Evidence 只表示“最近受到关注”，不表示地点值得推荐。最终可信度由 `source-quality.md` 判断。

## 7. Social Popularity Boundary

**Social Popularity ≠ Travel Value**

热门内容可能说明传播强、拍照效果强或适合分享，但不一定说明体验好、值得花时间或适合所有游客。需要结合真实细节、独立性、用户匹配和其他 Provider 证据。

## 8. Marketing Risk

降低以下内容的影响：

- 明显商业合作、探店或品牌推广
- 购买链接、返佣或强烈行动号召
- 统一模板文案
- 夸张标题，例如“隐藏神店”“99%游客不知道”“一定要去”
- 只展示优点，缺少实际限制

营销内容不必直接删除，其中的客观细节可以作为待验证线索，但不能作为唯一推荐依据。

## 9. Content Diversity

不能把热门单篇或重复转载视为多个独立信号。判断独立性时检查：

- 是否来自多个不同用户
- 发布时间是否不同
- 内容角度是否不同
- 图片、文案和地点标签是否高度重复

20 篇使用相同图片和文案的内容不能视为 20 个独立来源。

## 10. Query Intent

根据 Intent 扩展查询，不只搜索“东京旅游”：

- **Trend**：东京 新晋、东京 最近火、东京 小众
- **Photo**：东京 拍照、东京 机位、东京 日落
- **Avoidance**：东京 避雷、不值得、后悔
- **Food**：东京 美食、排队、性价比

也可根据目的地语言和平台语境使用其他语言查询。

## 11. Planning Boundary

小红书 Evidence 主要影响：

- Candidate Discovery
- Photo Route
- Trend Awareness
- Alternative Discovery

不直接决定 `Keep / Drop`。需要经过 Google Maps 或 Reddit 的体验核验、Official Provider 的事实确认（如适用）、`source-quality.md` 和 `social-to-planning.md`。

## 12. 与已有文件关系

- `provider-selection.md`：决定什么时候调用小红书。
- `social-provider.md`：描述平台能力和风险。
- `provider-adapter.md`：定义接入边界和规范化输出。
- `evidence-schema.md`：定义 Evidence Object。
- `source-quality.md`：判断独立性、营销风险和可信度。
- `social-to-planning.md`：将证据转换为路线影响。

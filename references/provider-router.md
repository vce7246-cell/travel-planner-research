# Provider Router

## 1. Router 职责

Provider Router 接收 `research-strategy-engine.md` 生成的 Research Need，决定：

- 是否需要 Research
- Research Intent
- 调用哪些 Provider
- 调用顺序
- 是否需要交叉验证
- Provider 路由复杂度与交叉验证组合

Router 不提取 Evidence、不判断可信度、不修改路线；这些分别由 Provider Adapter、`source-quality.md`、`social-to-planning.md` 和 `planning-rules.md` 负责。

## 2. Routing Input

Router 读取 User Request 中的：

- Destination
- Travel Style
- User Preference
- Question Type
- Decision Needed

例如“东京哪里适合情侣拍照？”应识别为 `Photo Experience`，而不是泛化为“东京旅游攻略”。

## 3. Intent 与 Provider 路由

### Fact Intent

营业时间、票价、交通、预约和政策：

`Official`

### Value Assessment

是否值得去、是否踩雷：

1. Reddit
2. Google Maps
3. Xiaohongshu（可选，用于趋势背景）

### Trend Discovery

最近热门、新晋地点、小众发现：

1. Xiaohongshu
2. 未来可用的 Instagram / TikTok
3. Google Maps 验证实际体验

### Crowding

排队、人流和高峰时段：

1. Google Maps
2. Reddit
3. Xiaohongshu（可选，用于近期趋势）

### Food Experience

餐厅价值、排队、服务和性价比：

1. Google Maps
2. Xiaohongshu
3. Reddit 验证反向观点

### Photo Experience

拍照、机位和最佳时间：

1. Xiaohongshu
2. 未来可用的 Instagram
3. Google Maps 验证人流和近期体验

### Local Experience

当地生活感、小众体验：

1. Reddit
2. Xiaohongshu
3. Google Maps 验证可达性和实际反馈

平台不可用时，跳过该平台并根据 Intent 选择下一可用来源。

## 4. Routing Priority

优先选择最可能改变当前 Decision 的来源，而不是内容最多或最热门的来源。

例如“SHIBUYA SKY 是否值得去”应先调用 Reddit 和 Google Maps，而不是先调用小红书；热门度不等于旅行价值。

## 5. Provider 组合与顺序

### Single Provider

适用于简单事实问题，例如开放时间，调用 Official。

### Dual Provider

默认用于体验判断，例如 Google Maps + Reddit，或 Xiaohongshu + Google Maps。

### Triple Validation

适用于重要决策、半日以上时间成本、高预算项目或明显冲突：

`Trend Provider → Experience Provider → Official`

Official 只负责事实确认，不负责证明地点值得去。

推荐的基础顺序：

- Fact：Official
- Experience：Google Maps → Reddit
- Trend：Xiaohongshu → Google Maps
- Value Decision：Reddit → Google Maps → Xiaohongshu（必要时）

## 6. Routing Complexity

- **Single Route**：一个 Provider，适合简单事实或低影响问题。
- **Dual Route**：核心 Provider 加一个交叉验证 Provider，适合普通体验判断。
- **Triple Validation**：三个 Provider，仅用于高影响决策、明显冲突或策略引擎指定的探索研究。

不要为普通景点调用所有 Provider。具体查询深度、结果数量和 Provider 级停止条件由 `provider-selection.md` 决定。

## 7. Re-Research Routing

每一次 Re-Research 必须重新经过 Strategy Engine 和 Router：

```text
Research Failure
↓
重新生成 Research Need
↓
重新识别 Intent
↓
Provider Router
↓
Provider Selection
```

禁止固定重复调用上一轮 Provider。新的缺口可能需要 Official、Experience Provider 或 Trend Provider 中的不同来源。

## 8. Provider Conflict Routing

如果 Provider 观点冲突，例如小红书强烈推荐而 Reddit 不推荐，不要无限搜索。将冲突交给 `source-quality.md`，判断：

- 用户群体
- 内容类型
- 发布时间
- 独立性
- 商业风险

必要时标记 `Mixed Signal`，再由 `social-to-planning.md` 转换为用户分群或条件性决策。

## 9. Router Output

内部生成 `Research Plan`：

```text
Question: SHIBUYA SKY 是否值得情侣旅行加入？
Intent: Value Assessment
Providers:
1. Reddit — 获取真实评价和反向观点
2. Google Maps — 验证近期拥挤与体验
3. Official — 确认预约规则（如需要）
Routing Complexity: Dual Route
Cross-validation: Required
Provider Depth: 由 provider-selection.md 决定
```

## 10. 与已有文件关系

- `provider-router.md`：根据用户问题生成 Research Plan。
- `provider-selection.md`：在 Router 计划下，根据 Provider 能力、可用性和停止条件完成具体选择。
- `provider-adapter.md`：执行选定 Provider 的调用与 Evidence 规范化。
- `evidence-schema.md`：统一 Evidence。
- `source-quality.md`：评价 Evidence。
- `planning-rules.md`：完成最终规划。

核心原则：

**Route research by uncertainty, not by availability.**

**The router chooses sources. Evidence chooses decisions.**

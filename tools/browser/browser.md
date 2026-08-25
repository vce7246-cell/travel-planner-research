# Browser Tool

## 1. Browser Role

Browser 属于 Tool Layer，负责获取网页信息：

- 打开目标网页
- 获取页面内容
- 获取页面 Metadata
- 返回可追溯的 Source Package

Browser 不负责判断可信度、判断是否推荐、生成 Evidence 或修改路线。

## 2. Browser Input

Browser 接收 `Browser Request`：

| 字段 | 内容 |
|---|---|
| Target | 目标对象 |
| URL or Search Query | 目标 URL 或搜索请求 |
| Source Type | Official / Social / Map 等 |
| Research Intent | 研究意图 |
| Required Evidence Type | Fact / Experience / Trend / Planning Signal |

示例：

```text
Target: SHIBUYA SKY
Source Type: Official
Research Intent: Opening Hours
Required Evidence Type: Fact
```

Browser Request 必须来自 Provider Router 和 Provider Adapter 的研究计划，不能由 Planning 直接发起任意浏览。

## 3. Browser Output

Browser 只返回 `Raw Source Package`：

字段遵循 [runtime/runtime-interface.md](../../runtime/runtime-interface.md)；Browser 不另行定义字段名。

Browser 不得直接返回 Recommendation、Keep / Drop、Evidence Confidence 或路线方案。

## 4. Browser Limitations

可能出现：

- 页面不可访问
- 动态内容缺失
- 登录限制
- 地区限制
- 页面信息过期
- 页面内容与目标 Research Intent 不匹配

遇到这些情况，返回 `Incomplete Source`，记录具体缺口，不猜测、不补全、不把页面摘要当成完整事实。

## 5. Handoff Boundary

Browser 获取 Source Package 后，必须交给对应 Provider Adapter：

```text
Browser
↓
Raw Source Package
↓
Provider Adapter
↓
Evidence Object
```

Browser 不得绕过 Adapter 进入 Evidence Evaluation 或 Planning。

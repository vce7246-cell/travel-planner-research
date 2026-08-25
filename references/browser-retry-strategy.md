# Browser Retry Strategy

## 1. Purpose

Browser 单次访问失败时，不应立即结束 Research；应尝试符合原 Research Intent 的 Alternative Fetch Strategy。但重试不能降低 Evidence 标准，不能把搜索摘要、模型记忆或不完整页面当作已核实事实。

## 2. Retry Levels

### Level 1 — Direct Page Fetch

直接访问目标 URL，优先获取 Primary Official Source 的完整页面。

适用于已知官方运营方页面、官方售票页或官方政策页。

### Level 2 — Search-assisted Fetch

通过一次聚焦的搜索定位：

- 官方页面的正确 URL
- 官方索引页面
- 官方站点中的相关页面

搜索结果只是发现入口，最终仍需打开并核验官方页面。缓存、摘要或转载内容不能单独形成 Evidence。

### Level 3 — Alternative Official Source

如果 Primary Official Source 仍不可访问，可尝试：

- 政府机构页面
- 城市旅游局页面
- 官方目的地指南
- 官方公告或官方合作渠道

必须记录来源层级，并遵循 `source-fallback.md` 的 Confidence 影响规则。

### Level 4 — Source Unavailable

如果以上策略都不能获得可核验内容，返回：

```text
Source Status: Incomplete Source
Result: Source Unavailable
```

不得生成 Evidence，不得猜测或继续用未核实事实安排唯一 Primary Plan。

## 3. Retry Limit

默认最多进行 **3 次有效获取尝试**，对应 Level 1、Level 2 和 Level 3；同一 URL 或同一失败方式不得无意义重复。

如果某一层明确返回目标不存在、需要用户登录或受到不可绕过的访问限制，应记录失败并进入下一适用层级，不重复刷新。

如果重试不会改变最终决策，应提前停止；高价值或高风险事实可以在不超过上限的前提下完成全部适用层级。

## 4. Retry Trace

每次重试必须记录：

```text
Original URL:
Failure Reason:
Retry Level:
Retry Method:
Fallback Source:
Final Result:
```

最终结果必须明确为：

- Complete Source
- Incomplete Source
- Source Unavailable

这些记录可关联 `research-trace.md`，但不记录浏览器内部操作过程或 Chain of Thought。

## 5. Evidence Impact

- 重试成功并获得适用范围清楚的 Primary Official Source：按正常流程生成 Evidence，由 `source-quality.md` 最终评估。
- 使用 Level 2 或 Level 3 官方来源：可以生成 Evidence，但必须记录来源层级、适用范围，并按来源质量降低或保留 Confidence。
- 只有搜索摘要、缓存片段或转载内容：不能作为动态事实的唯一 Evidence。
- 所有重试失败：禁止生成 Evidence，标记 Unknown / Incomplete Source。

重试策略只处理访问问题，不改变 Evidence Schema、交叉验证规则或 Planning 决策规则。

## 6. 与已有架构关系

- `tools/browser/runtime.md`：定义 Browser Runtime 能力接口和 `ToolUnavailable`。
- `source-fallback.md`：定义来源层级降级与可信度影响。
- `browser-retry-strategy.md`：定义 Browser 访问失败后的有限重试顺序。
- `evidence-schema.md`：控制 Evidence 生成结构。
- `source-quality.md`：最终判断来源可信度。
- `research-trace.md`：记录失败、重试和最终依据。

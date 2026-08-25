# Source Fallback

## 1. Purpose

Primary Source 不可访问不能直接等同于 Research 失败。系统应尝试符合原 Research Intent 的 Alternative Source，但不能因为降级来源更容易获得就降低 Evidence 标准、猜测缺失事实或把营销内容当成官方事实。

## 2. Source Priority

事实类信息按以下层级降级：

1. **Level 1**：景点运营方、交通运营方、活动主办方或官方售票网站。
2. **Level 2**：政府机构、城市旅游局或官方目的地网站。
3. **Level 3**：官方合作渠道或授权售票/服务渠道。
4. **Level 4**：高可信第三方，且需说明无法获得 Primary Official Source。
5. **Level 5**：未知来源，只能作为待核验线索，不能作为动态事实最终依据。

低质量攻略、单篇游记或游客帖子不能替代官方营业时间、票价、预约规则或政策事实。

## 3. Fallback Flow

```text
Primary Source
↓ Access Failure / Incomplete Source
↓
Fallback Selection
↓
New Research Request
↓
Browser Retry 或其他可用访问方式
↓
Evidence Object
↓
Evidence Evaluation
```

每次降级都必须重新确认 Research Intent、目标字段和适用日期，不得只复制上一轮请求。

## 4. Fallback Rules

### Opening Hours

运营方页面失败时，可尝试政府旅游机构或官方目的地网站；若仍无法确认目标日期和特殊时段，输出 `Unknown` 或“建议出发前再次确认”。不得用旧攻略推算当前营业时间。

### Price

官方价格页面失败时，不得用游客攻略、博客或评论估算当前价格。可记录为 `Unknown / Date-dependent`，直到获得有明确适用条件的可靠来源。

### Reservation

官方预约规则失败时，不得从游客经验推测“需要预约”或“无需预约”。应标记 Unknown，并在 Planning 中避免把该活动作为唯一固定节点。

### Transport and Policy

官方交通或政策页面失败时，可尝试其他官方机构或授权渠道；若关键规则仍无法核实，不得猜测末班时间、行李限制、入场条件或路线可用性。

## 5. Confidence Impact

降级来源必须反映来源层级和适用范围：

- Level 1 Official：通常 High，但仍需检查时效和页面冲突。
- Level 2 Official Institution：High 或 Medium，取决于是否覆盖实际运营规则。
- Level 3 Official Partner：Medium，需确认授权关系和适用条件。
- Level 4 High-trust Third Party：Medium 或 Low，并明确未获得 Primary Source。
- Level 5 Unknown：Unknown，不能作为核心路线依据。

降级不意味着自动否定信息，但必须降低 Confidence 或标记不确定性。

## 6. Trace Requirement

每次 Fallback 必须记录：

```text
Original Source:
Failure Reason:
Fallback Source:
Fallback Level:
Confidence Change:
Remaining Uncertainty:
```

这些记录进入 `research-trace.md`，用于说明为什么使用替代来源，以及为什么某项事实仍然未核实。

## 7. Failure Boundary

如果所有符合条件的来源都不可用：

- 保留 `ToolUnavailable` 或 `Incomplete Source` 状态。
- 不生成看似精确的事实、价格或时间。
- 不把未核实事实排入唯一 Primary Plan。
- 允许继续处理其他已有充分 Evidence 的研究问题。

Source Fallback 的目标是提高可用性，不是强行制造完整答案。

## 8. 与已有文件关系

- `tool-integration.md`：定义工具失败和工具层边界。
- `provider-adapter.md`：执行来源结果的规范化转换。
- `source-quality.md`：判断降级来源的可信度和置信度。
- `research-trace.md`：记录原始来源、失败、替代来源和决策依据。
- `provider-router.md`：必要时重新选择符合 Research Intent 的 Provider。

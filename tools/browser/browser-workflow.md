# Browser Workflow

## 1. 完整流程

```text
Research Request
↓
Provider Router
↓
Provider Adapter
↓
Browser Request
↓
Browser 获取 Raw Source Package
↓
Adapter 解析与规范化
↓
Evidence Object
↓
Evidence Evaluation
↓
Planning
```

Browser 是数据访问步骤，不是独立的研究决策层。

## 2. Browser 调用原则

不是所有 Research 都需要打开网页。Browser 调用必须先经过 Provider Router 和 Provider Adapter。

例如用户询问“东京最近热门拍照点”时：

```text
Provider Router: Xiaohongshu / Trend Discovery
↓
Provider Adapter: Xiaohongshu Adapter
↓
Browser: 获取指定页面的 Source Package
```

v0.8.1 首阶段只支持 Official Browser Research，不支持通过 Browser 访问小红书、Reddit 或 Google Maps Provider。

## 3. Source Handling

Browser 内容必须回到 Provider Adapter：

错误：

```text
Browser → Planning
```

正确：

```text
Browser → Provider Adapter → Evidence Object → Evaluation → Planning
```

Adapter 应提取页面来源、时间、适用条件和与 Research Intent 相关的事实，再交给 Evidence Layer。

## 4. Failure Handling

Browser 失败时：

```text
Browser Failure
↓
记录失败类型与信息缺口
↓
尝试符合原 Research Intent 的备用来源
↓
重新评估 Evidence Completeness
↓
降低 Confidence 或标记 Unknown
```

例如 Official 页面不可访问时，可尝试政府或官方旅游机构来源；如果仍无法确认，不得猜测。备用来源不能改变原本的 Research Intent。

## 5. Research Trace

Browser 获取并被 Adapter 采用的信息，应保留：

- Source URL
- Provider
- Evidence ID
- Source Timestamp
- Incomplete Source 状态（如有）

这些信息供 `research-trace.md` 建立可验证的 Evidence Trail，不记录浏览器内部操作过程或 Chain of Thought。

## 6. 第一阶段范围

v0.8.1 只支持：

- Official Browser Research
- 官方网页 Source Package
- Official Adapter → Fact Evidence Object

暂不支持通过 Browser 执行：

- 小红书 Research
- Reddit Research
- Google Maps Research

后续 Provider 是否接入 Browser，应由 Provider Router、Provider Adapter 能力和工具可用性共同决定。

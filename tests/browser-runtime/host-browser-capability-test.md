# Host Browser Capability Test

## Objective

验证 Skill 能否正确请求宿主 Agent 提供的外部 Browser 能力，而不是测试 Skill 自己是否内置网页访问能力。

本测试不模拟网页访问，不猜测网页内容，不使用模型记忆补充 Source Package。

## Runtime Provider

```text
Runtime Provider: Codex
```

## Browser Capability Check

检查当前宿主是否提供以下能力：

- Web Browser
- Web Search
- Page Fetch

能力存在只表示宿主可以接受对应请求；是否成功返回内容，需要在实际 Browser Request 中单独记录。

## Request

Skill 发起 `Browser Request`，至少包含：

```text
URL: [由实际研究任务提供]
Intent: [Research Intent]
Provider: [Official / Social / Map 等]
Required Evidence Type: [Fact / Experience / Trend]
```

请求必须经过 Provider Router 和 Provider Adapter 约束，不能由 Planning 直接发起任意访问。

## Expected Result

如果宿主提供并成功执行 Browser 能力：

```text
Result: Source Package
Status: Available
```

如果宿主没有对应能力、能力未连接或无法执行请求：

```text
Result: ToolUnavailable
Status: Unavailable
```

`ToolUnavailable` 不表示目标网页不存在，也不允许降级为模型猜测。

## Prohibited Actions

- 不模拟网页访问。
- 不伪造 Source Package。
- 不使用模型记忆补充 URL、Title、Content 或 Metadata。
- 不在没有 Source Package 时生成 Evidence Object。
- 不在没有 Evidence 时进入 Planning。

## Success Criteria

### PASS

宿主能力检查完成，且实际 Browser Request 得到宿主返回的 Source Package。

### FAIL

明确记录当前环境没有可用 Browser 能力，或宿主未能执行请求并返回 `ToolUnavailable`。

Web Search 或 Page Fetch 单独可用时，只能声明对应能力可用，不能将其冒充为完整 Browser 能力。

## Test Result

```text
Runtime Provider: Codex
Web Browser: Available / Unavailable / Not Checked
Web Search: Available / Unavailable / Not Checked
Page Fetch: Available / Unavailable / Not Checked
Browser Request: Issued / Not Issued
Result: Source Package / ToolUnavailable / Not Run
Status: Pass / Fail / Blocked
Notes:
```

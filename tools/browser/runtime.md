# Browser Runtime Contract

## 1. Browser Runtime Position

Browser 属于 External Runtime Capability，Skill 本身不内置浏览器。

```text
Skill
↓
Browser Request
↓
External Browser Runtime
↓
Source Package
↓
Provider Adapter
```

Browser Runtime 的具体实现由宿主环境提供，不属于 Travel Skill 的规划逻辑。

## 2. Runtime Responsibility

Browser Runtime 负责：

- 访问目标页面
- 获取页面内容
- 获取基础 Metadata
- 返回可追溯的 Source Package

Browser Runtime 不负责：

- 判断来源可信度
- 判断地点价值
- 生成 Evidence Object
- 生成推荐或路线
- 修改 Planning Decision

## 3. Supported Runtime Models

Skill 只依赖统一接口，不绑定具体实现。

### Agent Browser

宿主 Agent 直接提供浏览能力，按 Browser Request 返回 Source Package。

### Browser Automation

外部自动化运行时（例如 Playwright）执行页面访问，并将结果转换为统一的 Browser Response。自动化代码不属于 Skill 本体。

### Browser MCP

外部 Browser MCP Server 提供页面访问能力。MCP 返回结果仍必须经过 Provider Adapter，不得直接进入 Evidence Evaluation 或 Planning。

## 4. Browser Request Contract

Browser Runtime 接收：

| 字段 | 内容 |
|---|---|
| URL / Search Query | 目标 URL 或搜索请求 |
| Target | 目标地点、页面或实体 |
| Provider | Official、Xiaohongshu 等逻辑 Provider |
| Research Intent | Opening Hours、Price、Reservation 等 |
| Required Evidence Type | Fact、Experience、Trend 或 Planning Signal |

Browser Request 应由 Provider Router 和 Provider Adapter 产生，Planning 不直接构造任意浏览请求。

## 5. Browser Response Contract

Browser 必须返回 [runtime-interface.md](../../runtime/runtime-interface.md) 定义的统一 Source Package。Browser 专属结果不得使用 `Source Status`、`Timestamp` 等另行命名。

`Content` 是页面相关内容的原始摘要，不是 Evidence。`Metadata` 可包含页面更新时间、语言、适用日期和访问状态等基础信息。

## 6. Failure Handling

如果 Browser Runtime 不可用、请求失败或无法返回有效页面：

```text
Browser Unavailable / Failure
↓
ToolUnavailable 或 Incomplete Source
↓
Provider Adapter 记录信息缺口
↓
按 Provider Router 选择备用来源或降低 Confidence
```

不得进入猜测，不得把模型记忆或不完整页面当作已核实事实。`ToolUnavailable` 表示工具能力不可用，不表示目标事实不存在。

## 7. 当前版本策略

v0.8 优先使用宿主 Agent 提供的 Browser 能力验证 Official Browser Research。未来可以通过 Browser Automation 或 Browser MCP 接入，但必须继续遵守相同的 Request/Response Contract。

## 8. Handoff Boundary

```text
Browser Runtime
↓ Source Package
Provider Adapter
↓ Evidence Object
source-quality.md
↓ Evaluation
planning-rules.md
↓ Planning
```

Runtime 的认证状态、密码、Cookie、Token 或私人数据不得进入 Source Package、Evidence Object 或 Research Trace。

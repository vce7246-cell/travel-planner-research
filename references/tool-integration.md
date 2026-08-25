# Tool Integration

## 1. Tool Layer 职责

Tool Layer 只提供外部数据访问能力，例如：

- Browser：访问网页和动态页面
- MCP：调用外部服务
- API：调用结构化数据接口

Tool Layer 不判断来源价值、不生成 Evidence、不修改路线。来源判断、Evidence 规范化和规划决策由 Provider Adapter、Evaluation 和 Planning 层负责。

## 2. Architecture

```text
Tool
↓
Provider Runtime / Adapter
↓
统一 Source Package
↓
Provider Adapter
↓
Evidence Object
↓
Evidence Evaluation
↓
Planning
```

示例：

```text
Browser → Source Package → Xiaohongshu Adapter → Social Evidence
API → Source Package → Google Maps Adapter → Experience Evidence
Official Page Tool → Source Package → Official Adapter → Fact Evidence
```

工具只能提供原始访问结果或结构化响应，不能直接影响 Planning。

## 3. Browser Integration

Browser 适合访问：

- 官方网页
- 小红书公开页面
- Reddit 页面
- YouTube 页面

优势是灵活、无需提前开发专用 API；限制是页面结构变化、速度较慢和稳定性有限。

Browser 返回内容后，必须先符合 [runtime/runtime-interface.md](../runtime/runtime-interface.md) 的 Source Package Contract，再交给对应 Provider Adapter 清洗、提取 Metadata 并转换为 Evidence Object。

## 4. MCP Integration

MCP 适合提供长期稳定的 Provider 能力，例如某个社交研究服务提供 search、extract 或 summarize。

MCP 输出必须先转换为统一 Source Package，再经过对应 Provider Adapter 转换为 Evidence Object，不能直接输出攻略、Planning Decision 或最终行程。

## 5. API Integration

API 适合结构化数据，例如：

- 天气
- 地图
- 酒店价格
- 交通

API Adapter 负责：

```text
API Response
↓
统一 Source Package
↓
字段规范化与适用条件提取
↓
Evidence Object
```

API 的结构化程度不等于事实自动可信，仍需经过 `source-quality.md` 和 Evidence 规则评估。

## 6. Tool Selection Boundary

Provider Adapter 根据 Provider 能力和可用环境选择合适工具；Planning 不感知具体工具。

例如需要小红书趋势时：

```text
Provider: Xiaohongshu
Adapter: Xiaohongshu Adapter
Tool: Browser 或 MCP
```

Provider Router 决定需要什么数据，Provider Adapter 决定如何通过可用工具获得这些数据。

## 7. Tool Failure

工具失败时：

```text
Tool Failure
↓
Provider Adapter 记录失败与缺口
↓
尝试符合同一 Research Intent 的备用 Tool 或 Provider
↓
降低 Confidence 或标记 Unknown
↓
继续 Research / Planning
```

单个工具或平台不可用不得导致整个旅行规划失败。未获取的信息不得补写成已验证事实。

## 8. Authentication and Privacy

Skill 和 Tool Layer 不保存或索取：

- 密码
- Cookie
- Token
- 私人数据

如果工具需要登录或授权，由用户环境提供。认证状态不得进入 Evidence Object 或 Planning Trace。

## 9. Cost Awareness

工具调用应考虑请求次数、时间和 API 成本，并遵循 `provider-router.md` 的 Provider 组合、研究深度和停止条件。

不要因为工具可用就调用全部 Provider；应优先获取最可能改变当前 Decision 的信息。

## 10. Version Plan

- **v0.8.1**：Browser Provider，验证网页内容到 Evidence 的链路。
- **v0.8.2**：Official / API Provider，验证结构化事实接入。
- **v0.8.3**：MCP Provider，验证稳定外部服务接入。
- **v0.9**：Multi-tool Router，处理同一 Provider 的多工具选择与降级。

以上是架构规划，不代表本轮实现任何工具。

## 11. 与已有文件关系

- `provider-router.md`：决定需要什么数据。
- `tool-integration.md`：定义如何通过工具获取数据。
- `provider-adapter.md`：将工具结果转换为 Evidence。
- `evidence-schema.md`：定义统一 Evidence 格式。
- `research-trace.md`：记录基于 Evidence 的决策依据。

核心原则：

**Tools collect information. Providers create evidence. Planning creates decisions.**

**Never couple planning logic with a specific tool.**

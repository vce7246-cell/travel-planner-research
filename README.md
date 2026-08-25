# travel-research-planner

Research-first travel planning for Codex.

`travel-research-planner` is a Codex Skill for building practical travel plans from current, traceable external information. It separates factual research, visitor experience, source evaluation, and itinerary planning instead of relying primarily on model memory.

---

## 中文说明

### 项目定位

本 Skill 用于：

- 多日和周末旅行规划
- 城市与多城市路线设计
- 景点筛选与路线优化
- 住宿区域比较
- 自驾、跨城和机场交通规划
- 现有旅游攻略合理性检查

核心流程：

```text
用户需求
↓
需求与约束分析
↓
Research Strategy
↓
Provider Routing
↓
外部信息获取
↓
Source Package
↓
Evidence Evaluation
↓
行程规划
↓
结构化攻略
```

### 设计原则

- 事实优先通过官方来源核验。
- 社区内容用于补充真实游客体验，不直接等于推荐。
- 趋势热度不等于旅行价值。
- 所有外部信息先转换为 Evidence，再进入 Planning。
- 规划真实旅行过程，而不仅是纸面上的景点顺序。
- 无法核实的信息标记为 `Unknown`、`Incomplete Source` 或建议出发前确认。

### 当前 Provider

| Provider | 主要 Evidence | 主要用途 | 状态 |
|---|---|---|---|
| Official | Fact Evidence | 营业时间、票价、预约、交通规则 | Frozen |
| Google Maps | Experience Evidence | 评价、排队、服务、餐饮体验 | Validated |
| Reddit | Community Evidence | 长文本讨论、避坑、替代方案 | Frozen |
| Xiaohongshu | Trend Evidence | 趋势发现、拍照体验、中文游客关注变化 | Validated Design |

### Runtime 说明

Runtime 是可替换的数据访问层，不是 Planning 逻辑的一部分。

当前架构支持：

- Browser Runtime
- Agent-Reach Runtime
- 未来可接入 MCP 或 API

Agent-Reach 是可选依赖，不是本 Skill 的硬依赖。没有 Agent-Reach 时，Skill 仍可执行官方事实研究和可用的体验研究；Reddit 或其他社区研究可能标记为 `ToolUnavailable` / `Incomplete Source`，但不会使用模型记忆补全内容。

Skill 不保存或要求用户提供密码、Cookie、Token 或私人数据。需要登录的平台由外部 Runtime 或用户环境处理。

### 目录结构

```text
travel-research-planner/
├── SKILL.md
├── references/
│   ├── research-strategy-engine.md
│   ├── research-rules.md
│   ├── source-quality.md
│   ├── provider-router.md
│   ├── provider-selection.md
│   ├── evidence-schema.md
│   ├── planning-rules.md
│   ├── social-research.md
│   └── social-to-planning.md
├── providers/
│   ├── official/
│   ├── google-maps/
│   ├── reddit/
│   └── xiaohongshu/
├── runtime/
├── tools/browser/
├── tests/
└── assets/itinerary-template.md
```

### 在 Codex 中使用

将本目录作为 Codex Skill 加载后，可以直接提出类似请求：

```text
帮我规划东京 5 天 4 晚情侣旅行，第一次去东京，喜欢美食和城市散步，不喜欢特种兵行程。
```

对于只询问单个动态事实的问题，例如当前票价或营业时间，Skill 会进行必要查证，但不会强行启动完整行程规划。

### 当前边界

本项目当前提供规则、Provider Contract、Runtime Contract、Evidence Schema 和测试规范，不包含：

- 小红书自动登录
- 爬虫实现
- Browser 自动化代码
- MCP Server
- API 实现
- 自动预订
- Word 文档生成

详细版本变化见 [`CHANGELOG.md`](CHANGELOG.md)。

---

## English

### What it is

`travel-research-planner` is a Codex Skill for research-first travel planning. It uses current and traceable external information to produce practical itineraries, while keeping facts, visitor experiences, source evaluation, and planning decisions separate.

### Core workflow

```text
User Request
↓
Requirement and Constraint Analysis
↓
Research Strategy
↓
Provider Routing
↓
External Data Access
↓
Source Package
↓
Evidence Evaluation
↓
Itinerary Planning
↓
Structured Travel Guide
```

### Design principles

- Verify dynamic facts with official sources whenever possible.
- Use community content to supplement real visitor experience, not as an automatic recommendation.
- Treat social popularity as a signal, not as travel value.
- Normalize external information into Evidence before Planning consumes it.
- Optimize the real journey, including luggage, transfers, queues, check-in/out, airport access, and uncertainty.
- Expose uncertainty instead of inventing missing facts.

### Current providers

| Provider | Evidence | Primary use | Status |
|---|---|---|---|
| Official | Fact Evidence | Hours, prices, reservations, transport rules | Frozen |
| Google Maps | Experience Evidence | Reviews, queues, service, food experience | Validated |
| Reddit | Community Evidence | Long-form discussion, pitfalls, alternatives | Frozen |
| Xiaohongshu | Trend Evidence | Trend discovery, photo experience, Chinese visitor signals | Validated Design |

### Runtime and privacy

Runtime is an interchangeable data-access layer. It does not make recommendations or modify itineraries.

The architecture supports:

- Browser Runtime
- Agent-Reach Runtime
- Future MCP or API adapters

Agent-Reach is optional. Without it, the Skill can still perform official fact research and any other research supported by the current environment. Community research may be reported as `ToolUnavailable` or `Incomplete Source`; the Skill must not fill the gap from model memory.

The Skill does not store or request passwords, cookies, tokens, or private user data. Authentication, when required, is handled by the external runtime or the user's environment.

### Repository layout

```text
travel-research-planner/
├── SKILL.md                 # Lightweight invocation and workflow entry point
├── references/              # Research, evidence, provider, and planning rules
├── providers/               # Provider contracts and extraction rules
├── runtime/                 # Runtime contracts and normalization adapters
├── tools/browser/           # Browser runtime contracts
├── tests/                   # Validation specifications and reports
└── assets/                  # Final itinerary template
```

### Usage in Codex

After loading this directory as a Codex Skill, ask for a travel planning task such as:

```text
Plan a relaxed 5-day Tokyo trip for a first-time couple who enjoy food and city walks but dislike rushed itineraries.
```

For a single dynamic fact, such as a current ticket price or opening time, the Skill performs the necessary verification without forcing a full itinerary workflow.

### Scope and non-goals

This repository currently provides rules, Provider Contracts, Runtime Contracts, an Evidence Schema, and validation specifications. It does not include:

- Xiaohongshu auto-login
- Web scrapers
- Browser automation code
- MCP Servers
- API implementations
- Automatic booking
- Word document generation

See [`CHANGELOG.md`](CHANGELOG.md) for version history.

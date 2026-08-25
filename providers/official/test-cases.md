# Official Provider Test Coverage

| Capability | Test Case |
|---|---|
| Opening Hours | Case 1 |
| Price | Case 2 |
| Reservation Rules | Case 3 |
| Official Transport | Case 4 |
| Policy / Luggage Restrictions | Case 5 |

## Coverage Rule

Official Provider 至少应覆盖以上五类 Fact Evidence。每个案例都必须验证：

1. Router 选择 Official Provider。
2. Browser 获取官方 Source Package。
3. Adapter 生成符合 `evidence-schema.md` 的 Fact Evidence Object。
4. Planning 只使用 Evidence 支持的事实。
5. Research Trace 能追溯来源、Evidence ID 和决策关联。

## Failure Categories

测试失败按以下类别记录，不直接修改规划规则：

- Router Failure
- Provider Failure
- Browser Failure
- Extraction Failure
- Evidence Failure
- Planning Handoff Failure
- Trace Failure

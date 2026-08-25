# Changelog

## v0.9 — Research Strategy and Architecture Stabilization

- 增加 Research Strategy Engine，统一研究缺口、Evidence 要求、优先级和动态 Research Loop。
- 收束 Research Strategy Engine、Provider Router、Provider Selection 的职责边界。
- 统一 Runtime 使用的 Source Package Contract。
- 明确 Runtime、Provider Adapter、Evidence Evaluation 与 Planning 的分层边界。
- 补充 Planning 对交通、价格、天气和行李证据的依赖及不可用时的降级规则。
- 补充 Xiaohongshu Provider 与当前 Provider Capability Matrix。

## v0.8.4 — Reddit Community Provider

- 增加 Reddit Provider 的 Community Research 能力。
- 接入 Agent-Reach Runtime，获取 Reddit 原始讨论结果。
- 通过 Runtime Adapter 将 Agent-Reach 输出规范化为 Source Package。
- 支持从 Source Package 生成 Community Evidence。
- 支持 Official、Google Maps 和 Reddit Evidence 的分层融合。
- 完成 Reddit Provider End-to-End Validation。

## 当前冻结范围

- Official Provider：已验证并冻结。
- Google Maps Provider：已验证并冻结。
- Reddit Provider：已验证并冻结。
- Agent-Reach Runtime 与 Adapter：作为可选 Runtime 能力使用。

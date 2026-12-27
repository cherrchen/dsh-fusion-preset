<div align="center">

# Changelog

中文 | [English](./CHANGELOG.en.md)

</div>

本文件记录每个**已发布**版本对使用者可见的变更。

- 格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。
- 安装方式、受支持的上游运行时与已知限制见 [README](./README.md)。
- 每个版本的实施证据、编号口径与发布状态见[路线图 §进度总账](./docs/roadmap/README.md#进度总账)；GitHub Release 的正文由 `scripts/release-notes.mjs` 从 commit 历史生成，是本文件之外的完整原始清单。

## [Unreleased]

## [0.0.0] - 2026-12-27

首个 `v0.0.0` bootstrap 版本（`0.x` 阶段不承诺 API 稳定性）。

### Added

- 异构双 Agent 协作插件 `dsh-fusion-preset`（Lead + Sidekick）：以 out-of-tree DSH bundle 形式提供 `dsh-fusion-preset-compat` 启动门禁、`dsh-fusion-preset-service` 宿主服务、`dsh-fusion-preset-mode` 原生 `fusion` / `fusion-sidekick` agent preset 与 `dsh-fusion-preset-client` 浏览器端入口。
- 私有 SQLite 领域权威与持久化状态：覆盖会话路由、通信池（Search/Query）、作用域引用与原始工具证据索引（`tool_evidence`）、Global Plan / Criteria / Batch / Continuation / 五类 Handoff、统一 Effect Journal、单写者锁与跨进程恢复。
- 原生权限与用户控制：独立审批（原生 `ask`）、Global Stop 与执行代际收敛、Steering、保守恢复、Runtime 兜底及非嵌套 Sandbox 强制；角色级 Native Subagent 封禁。
- 原生 Web UI 集成：双角色工作台、Sidekick 模型/推理强度/重置配置、交接与报告披露行、Status Dock 及统计信息展示；完整双语 README / CHANGELOG 与文档校验。
- 发布与供应链工程：tag 驱动 `release.yml` 流水线、artifact receipt、CycloneDX 1.6 SBOM、分层安全审计门禁与 `v0.0.0` 手动 bootstrap 流程。

### Changed

- DSH 运行时支持范围更新为 `0.3.0-rc.1` 至 `0.3.0-rc.5` 五个精确版本（开发 Pin 为 `0.3.0-rc.4`），Cordis `4.2.1`；停止支持 `0.2.2` 全线。
- 包名与服务标识统一为 `dsh-fusion-preset`（服务名 `dshFusionPreset` / `dshFusionPresetCompat`，Connection 通道 `/dsh-fusion-preset`）。
- 插件与开发工具链最低 Node.js 版本为 `>=24.22.3`。

### Known Limitations

- `v0.0.0` 为一次性手动 bootstrap 首发版本，无 npm provenance / trusted publisher（后续 `v0.0.1` 起走全自动 OIDC trusted publishing）。
- 仅在已记录的平台与测试替身矩阵内验证；`0.3.0-rc.1`～`rc.5` 中完整三平台 15-lane 联合证据仅属于 `0.3.0-rc.4`。

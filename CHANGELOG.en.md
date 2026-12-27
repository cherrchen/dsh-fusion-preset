<div align="center">

# Changelog

[中文](./CHANGELOG.md) | English

</div>

This file records the user-visible changes of every **released** version.

- Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/).
- Installation, supported upstream runtimes, and known limitations are in the [README](./README.en.md).
- Per-release implementation evidence, numbering, and release state live in the [roadmap progress ledger](./docs/roadmap/README.en.md#progress-ledger); GitHub Release bodies are generated from commit history by `scripts/release-notes.mjs` and are the complete raw list beyond this file.

## [Unreleased]

## [0.0.0] - 2026-12-27

Initial `v0.0.0` bootstrap release (`0.x` releases do not promise API stability).

### Added

- Heterogeneous dual-agent collaboration plugin `dsh-fusion-preset` (Lead + Sidekick): shipped as an out-of-tree DSH bundle providing the `dsh-fusion-preset-compat` boot gate, `dsh-fusion-preset-service` host service, `dsh-fusion-preset-mode` native `fusion` / `fusion-sidekick` agent presets, and `dsh-fusion-preset-client` browser entry.
- Private SQLite domain authority and durable state: session routing, isolated communication pool (Search/Query), scope-bound references and raw tool evidence index (`tool_evidence`), Global Plan / Criteria / Batch / Continuation / five handoff kinds, unified Effect Journal, single-writer lock, and cross-process recovery.
- Native permissions and user control: informed approval (native `ask`), Global Stop and execution-generation withdrawal, Steering, conservative recovery, runtime fallback, non-nested sandbox enforcement, and role-level native Subagent restriction.
- Native Web UI integration: dual-role workbench, Sidekick model/effort/reset controls, handoff disclosure row, Status Dock, and statistics view; bilingual README / CHANGELOG and documentation checks.
- Release and supply-chain engineering: tag-driven `release.yml` pipeline, artifact receipt, CycloneDX 1.6 SBOM, tiered security audit gate, and the `v0.0.0` manual bootstrap sequence.

### Changed

- Updated supported DSH runtimes to the five exact releases `0.3.0-rc.1` through `0.3.0-rc.5` (development pin `0.3.0-rc.4`) on Cordis `4.2.1`; ended support for the `0.2.2` line.
- Unified package and service identifiers to `dsh-fusion-preset` (`dshFusionPreset` / `dshFusionPresetCompat`, Connection channel `/dsh-fusion-preset`).
- Minimum Node.js version for both the plugin and toolchain is `>=24.22.3`.

### Known Limitations

- `v0.0.0` is the one-time manual bootstrap release without npm provenance / trusted publisher (automated OIDC trusted publishing begins with `v0.0.1`).
- Verification uses scripted test doubles within the recorded matrix; full three-platform 15-lane federated evidence applies only to `0.3.0-rc.4`.

# vibe-kanban-indie assessment

Reviewed 2026-12-22 against `7a6fe99c13ad98996056ca75ff10176363565664`. Static review only.

Self-hosted, single-developer fork of the open-source vibe-kanban agent board that removes cloud sync and auth and adds a terminal cockpit, Telegram control, an orchestrator and per-card agent pipelines. The file-based pipeline design in SPEC.md is implemented at this revision: bundled TOML pipelines are seeded to disk, served by a pipelines API, edited as raw TOML with reset actions in Settings, and the stage an agent reports is tracked on the workspace. Remaining gaps are the SPEC's own deferred items and a spec that no longer matches what shipped.

## Evidence

- `README.md`
- `SPEC.md`
- `docs/indie/whats-different.mdx`
- `assets/pipelines/basic.toml`
- `assets/pipelines/async.toml`
- `crates/services/src/services/pipelines/mod.rs`
- `crates/services/src/services/pipeline_stage.rs`
- `crates/server/src/routes/pipelines.rs`
- `packages/web-core/src/shared/dialogs/settings/settings/PipelineSettingsSection.tsx`
- `packages/web-core/src/pages/kanban/PipelineSection.tsx`

## Initial suggestions

- [Update SPEC.md to match shipped pipelines](cards/1066d15e-63b1-5763-ba52-c8b4ed10c1eb.md)
- [Support per-repo pipeline files layered over global ones](cards/43d823d7-1705-58e5-878f-6ad3f8a3f5bd.md)
- [Add a structured stage editor to Settings > Pipeline](cards/7979392b-2e61-5e14-a0a2-0badd3782c6e.md)

# Changelog

## v2.0.2 — 2026-08-09

- Fixed fatal browser parse error: `Identifier 'top' has already been declared`.
- Renamed the global specialized-workspace helper `top()` to `specializedWorkspaceHeader()`.
- No project data/schema changes.

## v2.0.2 — 2026-08-09

- Fixed a startup path that could leave only the static shell visible with a blank navigation/workspace.
- Added safe UI-preference parsing and self-healing preference reset on render failure.
- Added startup recovery diagnostics and visible fallback UI.
- Preserved project/autosave data during UI-preference recovery.
- Hardened reduced-motion preference parsing.

## v2.0.0 — 2026-08-09

Consolidation release completing the original thirteen-batch CITADEL roadmap.

- Promoted new projects to schema v3 with migration support for v1 projects.
- Added a Release Audit workspace for model readiness and implementation coverage without a security score.
- Added the canonical DEFINE → MAP → BOUND → IDENTIFY → ANALYZE → MITIGATE → VERIFY → SIGN workflow strip.
- Consolidated ZIP package generation into one v2 package builder with model, reports, registers, evidence, baselines, revisions, review state, reusable knowledge, interoperability history, public signature metadata, release audit, and SHA-256 manifest.
- Added a v2 package manifest containing canonical model SHA-256 and schema/application metadata.
- Refreshed the Overview with release/readiness indicators.
- Retained backward compatibility with existing CITADEL v1.0–v1.13 project data.
- Preserved the core design rule that coverage, risk, hashes, approvals, and signatures are evidence/status indicators rather than claims that a system is secure.
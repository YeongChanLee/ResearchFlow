# Changelog

## 0.2.0 — 2026-12-27

- Recommend a design, explain its closest alternative and continue after partial approval.
- Connect claims to available metadata, measurement time, linkage and access.
- Add a skeptical self-review, negative-result interpretation and before/after changes.
- Keep the five stages and expose the specification, pending decisions and revision history as needed.
- Require body text, an exact final condition set and a version-bound Stage 5 confirmation.
- Expose current and historical approval status separately. Preserve older snapshots.
- **Helper migration** — use `packet --stage 5 --version X.Y.Z` and include the same
  `target_version` in a new final receipt. No retroactive approvals.

## 0.1.0 — 2026-11-05

Initial development package, not an empirically validated research system.

- Five fixed stages with scientist-in-the-loop interaction and explicit confirmation.
- Literature discovery and paper workflow reconstruction within Stage 2.
- Cross-domain profiles, resource feasibility checks and agile amendment protocol.
- Living specification, evidence/decision records and versioned baseline templates.
- Optional local helper for scoped approval receipts, consistency checks and snapshots.
- Cross-platform local installer, deterministic ZIP builder, package lint and unit tests.
- English/Korean documentation, teaching example and behavioral evaluation scenarios.
- Publication helper with dry-run default and explicit authenticated execution.

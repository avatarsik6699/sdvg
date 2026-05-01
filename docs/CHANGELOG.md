# CHANGELOG — Spec & Architecture History

> Records changes to `docs/SPEC.md` and `docs/CONTEXT.md`. This is **NOT** a git commit log.
> Purpose: capture *why* the contract changed and which phases were affected.
> Format: newest entry at top.

---

## v1.1 — 2026-05-02 — Design Reference Added

**Type**: spec-change
**Author**: AI (spec-sync)
**Triggered by**: Architect provided preliminary platform screenshot for frontend/design specification

### Changes
- `SPEC.md` frontend contract now captures the workbench layout from the screenshot.
- Added concrete requirements for top navigation, left sidebar, tool header, tabs, calculator input panel, result panel, chart, step table, summary footer, and compact clinical visual density.
- Added screenshot-derived design reference notes to `SPEC.md` section 5.7.

### Affected Phases
- None — no `docs/PHASE_XX.md` files exist yet.

### Contract Updates
- No `CONTEXT.md` bump — design/frontend detail only; no DB, API, type, or env contract changed.

### Notes
Future frontend phase contracts should use this reference to preserve the clinical workbench structure and avoid drifting into a marketing-style page.

## v1.1 — 2026-05-02 — MedTools MVP Specification

**Type**: spec-change
**Author**: AI (spec-sync)
**Triggered by**: `tmp/PRE_SPEC.md` was consolidated into final `docs/SPEC.md` via spec-init

### Changes
- `SPEC.md` rewritten from template into MedTools platform specification.
- Added psychiatry antidepressant tapering calculator MVP scope.
- Added platform and psychiatry data model contracts.
- Added auth, history, export, i18n, SEO, frontend UX, infrastructure, backups, and observability requirements.
- Added six-phase delivery plan aligned with the SDD phase workflow.

### Affected Phases
- None — no `docs/PHASE_XX.md` files exist yet.

### Contract Updates
- `CONTEXT.md` bumped from `v1.0` to `v1.1`.
- Added core model list, API endpoint surface, database tables, UI page surfaces, environment keys, and seed-data summary.

### Notes
The preliminary uncertainty comments were resolved by preserving the existing backend/frontend/Docker/Nginx template as authoritative and treating heavier monitoring, route normalization, and expert clinical copy as deferred phase-level decisions.

## v1.0 — 2026-05-01 — Initial Setup

**Type**: initial-setup
**Author**: v.godlevskiy
**Triggered by**: Project initialization with SDD workflow

### Changes
- `SPEC.md` created: project goals, roles, data model, API/contract, phase plan
- `CONTEXT.md` v1.0 created: initial stack snapshot
- `STACK.md` populated with build/test/run commands

### Affected Phases
- None (initial state)

### Contract Updates
- `CONTEXT.md` initialized at `v1.0`

---

<!--
ENTRY TEMPLATE — copy this block when adding a new entry:

## [CONTEXT_VERSION] — [YYYY-MM-DD] — [Short Title]

**Type**: spec-change | arch-decision | breaking-change | phase-completion | addendum
**Author**: [name / AI skill]
**Triggered by**: [What caused this? User request, bug discovery, new requirement, etc.]

### Changes
- [bullet: what specifically changed in SPEC.md or the architecture]

### Affected Phases
- PHASE_XX — [why it is affected]

### Contract Updates
- `CONTEXT.md` bumped from `vX.Y` to `vX.Z`
- [list schema / endpoint / type changes]

### Notes
[Trade-offs, decisions, context not captured elsewhere]

-->

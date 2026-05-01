# Stack Guide

> **Source of truth for this project's concrete technologies, tools, and conventions.**
>
> The SDD pipeline (phases, gates, skills, contracts) is stack-agnostic. This file is the only
> place where the workflow learns what to actually run. The `phase-gate` playbook reads
> [`Gate Commands`](#gate-commands) below verbatim — keep that table accurate.
>
> **Stack status:** CONFIGURED

---

## Stack

| Layer | Technology |
|-------|-----------|
| Backend | FastAPI |
| Frontend | React 19 + React Router 7 (SSR) + Vite 7 + Tailwind CSS 4 |
| Database | PostgreSQL |
| Cache | Redis 8 |
| Infra | Docker Compose |
| Package managers | uv (backend), pnpm (frontend) |
| CI | Not configured in-repo |

---

## Prerequisites

```bash
docker --version
docker compose version
python --version   # 3.13.x expected (.python-version)
uv --version
node --version     # >=22 expected (frontend/package.json engines)
pnpm --version     # 10.x expected (frontend/packageManager)
```

---

## Initial setup

```bash
cp .env.example .env
uv sync --dev
cd frontend && pnpm install
docker compose up --build
```

---

## Gate Commands

This section is the human-readable command source for the [`phase-gate`](playbooks/phase-gate.md)
workflow. Fill every row that applies to this project. Mark `n/a` for rows that do not apply
(e.g. no frontend → frontend rows are `n/a`). The phase-gate playbook will report `SKIPPED — n/a in
STACK.md` for those.

| Gate check | Command | Preconditions / notes |
|------------|---------|-----------------------|
| Infrastructure / bootstrap | `uv sync --dev` | [e.g. needs `.env`, all services healthy] |
| Migrations | `uv run alembic upgrade head` | [e.g. run inside backend container] |
| Backend / unit tests | `uv run pytest tests/ -v` | [working dir, env requirements] |
| Frontend prep | `cd frontend && pnpm install && pnpm build` | [e.g. `pnpm nuxt prepare`; required before typecheck] |
| Frontend type-check | `cd frontend && pnpm typecheck` | |
| Frontend unit tests | `cd frontend && pnpm test` | |
| E2E lint / determinism | `n/a` | [e.g. fail on `waitForTimeout`] |
| E2E | `n/a` | |
| Smoke | `docker compose up --build` | [phase files may override] |

If the project ships a helper script, declare it:

```bash
n/a
```

---

## Testing

### Backend

```bash
uv run pytest tests/ -v
```

### Frontend (if applicable)

```bash
cd frontend && pnpm typecheck
cd frontend && pnpm test
cd frontend && pnpm test:e2e:lint
cd frontend && pnpm test:e2e
```

---

## Project structure

```
.
├── docs/                   # SPEC, CONTEXT, STATE, CHANGELOG, PHASE_XX, STACK (this file), playbooks
├── .claude/skills/         # Claude Code skill wrappers (5 SDD skills)
├── plugins/sdd-workflow/   # Codex plugin (skills, commands, MCP, hooks)
├── [your source dirs]
└── AGENTS.md / CLAUDE.md   # AI agent rules
```

---

## Common operations

```bash
docker compose up --build

# Stop everything
docker compose down

# Add a new migration / schema change
uv run alembic revision --autogenerate -m "describe change"
uv run alembic upgrade head

# Format / lint
uv run ruff check . && uv run ruff format --check .
cd frontend && pnpm lint
```

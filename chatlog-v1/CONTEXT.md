# ChatLog V1 — Context & Decisions

> The session-state file. Read this first when resuming work. Last updated: 2027-01-01 (planning docs complete).

## What this is

A working brief for building **ChatLog V1** — a git-backed chat memory app that survives ephemeral VMs. This file records the current state so a fresh session can pick up without re-explaining.

## Locked decisions

| # | Decision | Choice | Why |
|---|---|---|---|
| 1 | Product | **ChatLog** (git-backed chat memory/search/todos/topic map) | The current plan per repo README; survives VM wipes |
| 2 | Stack | Python + FastAPI + Pydantic + PostgreSQL + React + Docker Compose | Full-stack learning; decided in planning discussion |
| 3 | Database | **PostgreSQL** (in Docker), raw SQL first → SQLAlchemy swap later | Learn real DB concepts (joins, transactions, upsert); compose makes DB service painless |
| 4 | Frontend | **React (Vite)**, no build-step alternative | Learning value; React is a v1 learning topic (8–10h) |
| 5 | Sync | git subprocess + PAT, manual sync trigger | Simple; matches "single private repo" |
| 6 | Categorizer | Pluggable LLM: rule-based default (zero API), Groq optional | Interface design + env config; free-first |
| 7 | Nginx | **Deferred to v2** | One less moving part in v1; 🟢 Light topic |
| 8 | Deployment | Docker Compose locally (db/api/web) | Real deployment skills, free |
| 9 | Auth | None in v1 | Personal tool |

## Status

- [x] Planning docs complete (11/11 files in `chatlog-v1/`)
- [ ] Build phase — not started (Week 1 begins Mon Jan 4)
- [ ] `chatlog-data` private repo + PAT — not yet set up (user action, Week 2 Sat Jan 16)

## Next actions

1. Push `chatlog-v1/` planning docs to GitHub (this session)
2. User: create `chatlog-data` private GitHub repo + PAT (Week 2, Sat Jan 16)
3. Start build per `EXECUTION_PLAN.md` — **deadline Sun 31 Jan 2027** (~1h weekdays, ~3h weekends). Week 1: SQL & Python, Mon Jan 4.

## Decision log

- **2027-01-01** — Initial planning session. Chose ChatLog over markdown-docs; Postgres over SQLite; React over vanilla JS; deferred nginx to v2. See `TECH_STACK.md` for rationale.
- **2027-01-01** — Planning docs complete (11/11 files). Pace locked: ~1h weekdays, ~3h weekends, deadline Sun 31 Jan. See `EXECUTION_PLAN.md`.
# Learning Tests — `markdown-docs`

Ten tests, one per topic in `learning.md`, **weighted by depth tier**. Each test ends in a **Gate** — a timed, practical challenge that mirrors the real build task. Pass the gate and you are cleared to build that slice of the project. Fail it and you know exactly what to review.

## How to take a test

1. Read the topic's row in `learning.md` — the `Focus` column is your syllabus.
2. Do **Section A (Recall)** under the tier's rules (see below).
3. Do **Section B (Applied)** and **Section C (Debug)** — both are grounded in the real project.
4. Do **Section D — the Gate**. This is the real exam.
5. **Only then** open the answer key in `answers/` and grade yourself.
6. Pass → build that slice. Fail → focused read (escalation ladder in `learning_approach.md`), wait a day, retake.

## Tier rules

| Tier | Topics | Closed book? | Pass bar |
|---|---|---|---|
| 🔴 Core | 01 SQL, 02 Python | **Yes — no notes, no docs, no AI** | Gate passed **and** ≥ 80% on A/B |
| 🟡 Working | 03 FastAPI, 04 HTTP/REST, 05 Git/GitHub, 06 React, 07 Docker | Official docs allowed (no AI) | Gate passed **and** ≥ 70% on A/B |
| 🟢 Light | 08 Nginx, 09 SQLAlchemy, 10 Deployment | Docs + copy a working example allowed | Gate passed (recognition level) |

## Order

Do them in order — each gate assumes the previous slice exists:

`01 SQL → 02 Python → 03 FastAPI → 04 HTTP/REST → 05 Git/GitHub → 06 React → 07 Docker → 08 Nginx → 09 SQLAlchemy → 10 Deployment`

The spine is `01 → 02 → 03`. 04 can be done before 03; 05 before 03 if you prefer.

## Files

| # | Test | Tier | Gates this deliverable |
|---|---|---|---|
| 01 | [SQL & PostgreSQL](01_sql.md) | 🔴 | `md_files` schema + upsert + the API queries |
| 02 | [Python basics](02_python.md) | 🔴 | the sync script |
| 03 | [FastAPI + Pydantic](03_fastapi_pydantic.md) | 🟡 | `/api/sync`, `/api/tree`, `/api/file` |
| 04 | [HTTP & REST](04_http_rest.md) | 🟡 | endpoint contract (methods / status / URLs) |
| 05 | [Git + GitHub API](05_git_github.md) | 🟡 | tree + raw-content calls in sync |
| 06 | [React](06_react.md) | 🟡 | sidebar tree + page renderer |
| 07 | [Docker & Compose](07_docker_compose.md) | 🟡 | `db` / `api` / `web` compose |
| 08 | [Nginx](08_nginx.md) | 🟢 | serve build + proxy `/api` |
| 09 | [SQLAlchemy](09_sqlalchemy.md) | 🟢 | swap raw SQL for ORM models |
| 10 | [Deployment](10_deployment.md) | 🟢 | read-only overview |

Answer keys: [`answers/`](answers/) — **do not open before the Gate.**

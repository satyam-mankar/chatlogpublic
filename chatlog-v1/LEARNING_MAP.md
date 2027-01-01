# ChatLog V1 — Learning Map

> Topics re-mapped to ChatLog deliverables, sized for a **working professional: ~1h on weekdays, ~2–3h/day on weekends**. Follow the approach in `chatlog-main/chatlog-main/learning_approach.md`: copy-then-perturb, escalation ladder, independence test.

## Pace & deadline

- **Weekdays:** ~1h/day · **Weekends:** ~2–3h/day (a bit more) → **~11h/week**
- Total learning ≈ 40h → **deadline: Sun 31 Jan 2027 (~4 weeks)**. Adjust the weekend hours and the date shifts with it.
- Rule of thumb: if a day's 1h slice doesn't finish, **carry it to the weekend** — don't extend weekdays.
- Day-by-day tasks: see `EXECUTION_PLAN.md`.

## Project = syllabus

Every topic maps to a real ChatLog piece, so learning is just-in-time:

| Topic | ChatLog deliverable |
|---|---|
| SQL & PostgreSQL | `chats`/`messages`/`todos`/`categories` schema + upsert + the queries the API needs (incl. full-text search) |
| Python basics | the JSONL importer (walk dirs, parse `type:user`/`type:assistant`, de-dupe by UUID) |
| FastAPI + Pydantic | `/api/chats`, `/api/search`, `/api/todos`, `/api/topics`, `/api/sync`, `/api/ingest` + models |
| HTTP & REST | the design of those endpoints (methods, status codes, URLs) |
| Git + GitHub | `sync.py` — git pull/commit/push to `chatlog-data` |
| React | history page, search page, todos page, topic-map page |
| Docker Compose | `db` / `api` / `web` services |
| SQLAlchemy | swap raw SQL for ORM models — *after* raw SQL, so you see the mapping |
| Nginx | (v2) serve build + proxy `/api` |

## Week overview (details in `EXECUTION_PLAN.md`)

| Week | Dates | Topics |
|---|---|---|
| 1 | Jan 4–10 | SQL & PostgreSQL + Python basics |
| 2 | Jan 11–17 | Importer, HTTP/REST, FastAPI, Git + GitHub |
| 3 | Jan 18–24 | SQLAlchemy + React |
| 4 | Jan 25–31 | Docker + Compose + done check |

**Order matters:** SQL first (everything builds on it), React and Docker last (you'll see them pay off wiring the product together).

## Daily loop (1h weekday)

1. **Scope (5 min)** — 1–2 questions you should answer today.
2. **Learn (30 min)** — tutorial/docs/watch for today's topic; jot notes in your own words.
3. **Apply (20 min)** — smallest real slice of ChatLog that uses the topic. Copy-then-perturb.
4. **Recall (5 min)** — blank page, write what you learned from memory; gaps = tomorrow's start.

## Weekend block (3h)

1. **Scope (10 min)** → **Learn (60 min)** → **Build (90 min)** → **Recall (20 min)** → **Note (10 min)**.

## Resources (per topic)

| Topic | Resource |
|---|---|
| SQL & PostgreSQL | [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) · [pgexercises.com](https://pgexercises.com) · [FTS docs](https://www.postgresql.org/docs/current/textsearch.html) |
| Python | [Official tutorial](https://docs.python.org/3/tutorial/) |
| FastAPI + Pydantic | [fastapi.tiangolo.com/tutorial](https://fastapi.tiangolo.com/tutorial/) · [docs.pydantic.dev](https://docs.pydantic.dev/latest/) |
| HTTP & REST | [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) |
| Git + GitHub | [Pro Git](https://git-scm.com/book/en/v2) · [PAT docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) · [REST API](https://docs.github.com/en/rest) |
| React | [react.dev/learn](https://react.dev/learn) · [vite.dev](https://vite.dev/guide/) |
| Docker & Compose | [docs.docker.com/get-started](https://docs.docker.com/get-started/) · [compose](https://docs.docker.com/compose/) |
| SQLAlchemy | [docs.sqlalchemy.org/en/20](https://docs.sqlalchemy.org/en/20/) |

## Independence test

End of each 🔴 topic (SQL, Python) and end of the month: **blank file, rebuild the slice from memory — no AI, no notes.** Pass = you own it. Fail = you know exactly what to review.

## Learning log

| Date | Topic | Can do now | Still fuzzy |
|---|---|---|---|
| — | — | — | — |
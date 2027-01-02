# ChatLog V1 — Learning Map

> Topics re-mapped to ChatLog deliverables, sized for a **working professional: ~1h on weekdays, ~2–3h/day on weekends**. Follow the approach in `chatlog-main/chatlog-main/learning_approach.md`: copy-then-perturb, escalation ladder, independence test.

## Pace & deadline

- **Weekdays:** ~1h/day · **Weekends:** ~2–3h/day (a bit more) → **~11h/week**
- Total learning ≈ 40h + ~5h from the added testing/debugging/primer days → **end Jan 31**; the buffer weekend (Jan 30–31) absorbs any overflow. Adjust the weekend hours and the date shifts with it.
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
| **Testing (pytest)** | `tests/` — FastAPI `TestClient` hitting every endpoint (200s, one 404, search shape) + an importer round-trip on a tiny JSONL; "done" = tests pass |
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
| Testing | [pytest docs](https://docs.pytest.org/en/stable/) · [FastAPI Testing → TestClient](https://fastapi.tiangolo.com/tutorial/testing/) · [Python debugger (pdb)](https://docs.python.org/3/library/pdb.html) |

## CS fundamentals — rides along

> 🟡 Working depth: understand *why* the tool behaves the way it does, use with docs open — never grind these separately. Each primer is ~30min, sits in a weekend block, and pays for itself the same week it's scheduled. Specific days are marked `[CS]` in `EXECUTION_PLAN.md`.

| Concept | When | Why it pays off |
|---|---|---|
| Big-O + hash tables → *why indexes are fast* | Week 1 | You already know indexes and `ON CONFLICT`; now you see the hash/B-tree under them — and why an unindexed `WHERE` is slow. |
| TCP vs UDP · ports · DNS · TLS | Week 4 | Deployment stops being magic: `connection refused`, HTTP→HTTPS, container networking all read as legible layers. |
| Input validation & trust boundaries | v2 (when the API is public) | Your future **security** skill starts here: what can the client control, and where do you sanitize. |
| OS basics: processes, files, permissions | Before v2 | The real prerequisite for **troubleshooting** — you can't debug a dying container without these. |

> Why these four: they're the substrate under the skills you deferred (troubleshooting, security, code review). Naming them now is what turns "I'll pick it up in a future project" into a plan — and keeping them 🟡 stops them from eating v1's schedule.

## Independence test

End of each 🔴 topic (SQL, Python) and end of the month: **blank file, rebuild the slice from memory — no AI, no notes.** Pass = you own it. Fail = you know exactly what to review.

## Deferred to future projects (not in v1 by design)

> Note (Jan 2027): I know these skills are missing from the current map — covered in future projects, once there's real code to exercise them.

| Skill | Why deferred | Likely home |
|---|---|---|
| Code review | Needs something built worth reviewing | v1 done-check first pass · v2 PR review |
| Security & vulnerabilities | Auth, secrets, input sanitization matter once the app is deployed | v2 (auth + deployment hardening) |
| Troubleshooting | Grows on real failures (importer bugs, prod incidents) | Throughout v1 informally · v2 formally |
| **CI/CD (GitHub Actions)** | Automates the pytest suite — test on every push so a green `main` is provable | v2, first week after done-check |
| **Structured logging** | Reading logs is half of troubleshooting; v1 gets by with `print()` | v2, when the app runs unattended |
| **Browser devtools (Network tab)** | "Why did my API call fail?" is answered there before any code | 30min in React week if you hit CORS/404s · otherwise v2 |

## Learning log

| Date | Topic | Can do now | Still fuzzy |
|---|---|---|---|
| — | — | — | — |
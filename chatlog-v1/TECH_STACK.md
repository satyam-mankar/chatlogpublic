# ChatLog V1 — Tech Stack

> Why each piece, its learning value, and what was rejected. Depth key: 🔴 **Core** (can't build without, write from memory) · 🟡 **Working** (use with docs open) · 🟢 **Light** (know it exists, copy examples).

## The stack at a glance

| Layer | Choice | Depth |
|---|---|---|
| Language | Python 3 | 🔴 Core |
| Backend | FastAPI + Pydantic + Uvicorn | 🟡 Working |
| HTTP/REST | REST design on FastAPI | 🟡 Working |
| Database | PostgreSQL (in Docker) | 🔴 Core |
| ORM | SQLAlchemy — *after* raw SQL | 🟢 Light |
| Frontend | React (Vite) + JS | 🟡 Working |
| Sync/data | Git + GitHub (subprocess + PAT) | 🟡 Working |
| Categorizer | Pluggable LLM (rule-based / Groq) | 🟡 Working |
| Deploy | Docker + Docker Compose | 🟡 Working |
| Proxy | ~~Nginx~~ → **deferred to v2** | 🟢 Light |

## Why this stack (learning-first)

The stack is chosen to **teach the full product stack while building a real tool** — not because it's the "best" of each category.

- **Python + FastAPI** — fastest path to REST endpoints + auto `/docs`. Teaches HTTP/REST by doing (methods, status codes, JSON, URL design) without fighting a framework.
- **PostgreSQL (Core)** — every feature (search, todos, topic map) is a query. Postgres teaches real concepts: joins, transactions, `ON CONFLICT` upsert, full-text search, indexes. SQLite was rejected: too simple to learn from; Postgres in Docker is equally easy to run.
- **Raw SQL first, SQLAlchemy later** — you see the ORM's mapping by writing raw SQL first. SQLAlchemy is 🟢 Light: copy a working example, understand the shape.
- **React (Vite)** — the v1 learning map schedules 8–10h on React. Vanilla JS was rejected: you already know the basics; React adds state/components/`useEffect`/`fetch` — the modern frontend skill.
- **Git + GitHub API** — double duty: the *durability layer* (survives VM wipes) *and* the topic learned (clone/add/commit/push, PAT, REST API, rate limits).
- **Pluggable LLM categorizer** — an interface (`llm/base.py`) with concrete backends (rule-based, Groq). Teaches interface design + env-config, works with zero API.
- **Docker Compose** — "DevOps exposure from day one": image vs container, volumes, ports, env config, multi-service wiring (`db`/`api`/`web`).
- **Nginx deferred** — 🟢 Light topic; one less moving part in v1. Comes back for the v2 deployment pass (HTTPS, static build serving, `/api` reverse proxy).

## Topics covered (per layer)

| # | Topic | Depth | Est. time | Focus |
|---|---|---|---|---|
| 1 | SQL & PostgreSQL | 🔴 Core | 8–10h | CRUD, WHERE/LIKE, PKs, indexes, upsert `ON CONFLICT`, transactions, joins, NULL, full-text search |
| 2 | Python basics | 🔴 Core | 6–8h | Syntax, functions, classes, lists/dicts, venv, pip |
| 3 | FastAPI + Pydantic | 🟡 Working | 4–6h | Routes, request/response models, auto docs |
| 4 | HTTP & REST | 🟡 Working | 2–3h | Methods, status codes, JSON, URL design |
| 5 | Git + GitHub | 🟡 Working | 3–4h | clone/add/commit/push, PAT, REST API, rate limits |
| 6 | React (+ JS) | 🟡 Working | 8–10h | Components, props, state, `useEffect`, `fetch` |
| 7 | Docker & Compose | 🟡 Working | 4–6h | Image vs container, volumes, ports, env, `compose up` |
| 8 | SQLAlchemy (ORM) | 🟢 Light | 2–3h | Models, session, mapping to raw SQL |
| 9 | Nginx | 🟢 Light | 1–2h | (v2) serve static + reverse-proxy `/api` |
| 10 | Deployment basics | 🟢 Overview | 1h | Preview only — real work in v2 |

**Total ≈ 35–40h → one week at ~6h/day.**

## Environment config (`.env`)

- `GITHUB_DATA_REPO` — `owner/chatlog-data` (private store)
- `GITHUB_TOKEN` — PAT with repo scope
- `DATABASE_URL` — Postgres connection string
- `API_PORT`, `WEB_PORT`
- `LLM_BACKEND` — `rulebased` | `groq`
- `GROQ_API_KEY` — optional, for the Groq backend
# markdown-docs — Learning Topics

> You explore each topic yourself. Depth key: 🔴 **Core** (write from memory, can't build without) · 🟡 **Working** (understand + use with docs open) · 🟢 **Light** (know it exists, copy working examples).

## Topic list

| # | Topic | How much to know | Est. time | Focus |
|---|---|---|---|---|
| 1 | **SQL & PostgreSQL** | 🔴 Core | 8–10h | CRUD, WHERE/LIKE, PKs, indexes, upsert `ON CONFLICT`, transactions, joins, NULL |
| 2 | **Python basics** | 🔴 Core | 6–8h | Syntax, functions, classes, lists/dicts, venv, pip |
| 3 | **FastAPI + Pydantic** | 🟡 Working | 4–6h | Routes, request/response models, auto docs |
| 4 | **HTTP & REST** | 🟡 Working | 2–3h | Methods, status codes, JSON, URL design |
| 5 | **Git + GitHub** (incl. PAT & REST API) | 🟡 Working | 3–4h | clone/add/commit/push, PAT, tree + raw-content API calls, rate limits |
| 6 | **React** (+ basic JS) | 🟡 Working | 8–10h | Components, props, state, `useEffect`, `fetch` |
| 7 | **Docker & Docker Compose** | 🟡 Working | 4–6h | Image vs container, volumes, ports, env, `compose up` |
| 8 | **Nginx** | 🟢 Light | 1–2h | Serve static build + reverse-proxy `/api` |
| 9 | **SQLAlchemy (ORM)** | 🟢 Light | 2–3h | Models, session, mapping to your SQL knowledge |
| 10 | **Deployment basics** (VPS, HTTPS) | 🟢 Overview | 1h | Preview only — real work happens in v2 |

**Total ≈ 35–40h → one week at ~6h/day.**

## 7-day plan (suggested)

| Day | Topics | ~Hours |
|---|---|---|
| 1 | SQL #1 (CRUD, filters, PKs) | 5 |
| 2 | SQL #2 (indexes, upsert, joins, transactions) + psql hands-on | 5 |
| 3 | Python basics | 6 |
| 4 | FastAPI + Pydantic + SQLAlchemy | 6 |
| 5 | Git + GitHub API | 4 |
| 6 | React | 8 |
| 7 | Docker + Compose + Nginx, quick review | 6 |

Order matters: SQL first (everything builds on it), React and Docker last (you'll see them pay off when wiring the product together).

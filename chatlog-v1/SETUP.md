# ChatLog V1 — Setup

## Prerequisites

- Docker + Docker Compose
- Python 3.11+ (dev, outside Docker)
- Node 18+ (for the React dev server)
- Git + `gh` (optional)

## GitHub setup (you do this — Week 2, Sat Jan 16)

1. Create a **private** repo named `chatlog-data` (the durable data store).
2. Create a **PAT** (Personal Access Token): GitHub → Settings → Developer settings → Tokens → *Fine-grained* or *classic* with `repo` scope. Store it in `.env` only — never commit it.
3. Git identity on the VM:
   ```bash
   git config --global user.name "you"
   git config --global user.email "you@example.com"
   ```

## Env vars (`.env` — copied from `.env.example`, gitignored)

| Var | Purpose |
|---|---|
| `GITHUB_DATA_REPO` | `owner/chatlog-data` |
| `GITHUB_TOKEN` | PAT with repo scope |
| `DATABASE_URL` | Postgres connection string, e.g. `postgresql://chatlog:chatlog@db:5432/chatlog` |
| `API_PORT` | FastAPI port (default 8000) |
| `WEB_PORT` | React dev port (default 5173) |
| `LLM_BACKEND` | `rulebased` (default) \| `groq` |
| `GROQ_API_KEY` | optional — only for the Groq backend |

## Run (v1, Docker Compose)

```bash
cp .env.example .env   # then fill in real values
docker compose up      # brings up db / api / web
```

- App: http://localhost:WEB_PORT · API docs: http://localhost:API_PORT/docs

## Run (dev, without Docker)

1. Postgres up (Docker): `docker run -d --name chatlog-db -e POSTGRES_PASSWORD=chatlog -p 5432:5432 postgres`
2. API: `python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && uvicorn app.main:app --reload`
3. Web: `cd web && npm install && npm run dev`

## JSONL transcripts

Primary ingest reads from `/root/.claude/projects/-root/*.jsonl` (existing Claude Code transcripts). Nothing to set up — importer walks the dir.

## Troubleshooting

- **Auth fails on push** → PAT scope missing `repo`, or `.env` not loaded.
- **Port conflict** → change `API_PORT`/`WEB_PORT` in `.env`.
- **DB not ready** → compose `depends_on` + retry; Postgres needs a moment to accept connections.
# ChatLog V1 — Architecture

## Data flow

```
Claude Code JSONL transcripts          Manual paste
   /root/.claude/projects/*.jsonl            │
              │                              │
              ▼                              ▼
        ┌─────────────┐    ┌──────────────────────────┐
        │  importer   │───▶│  categorizer (pluggable)  │
        └─────────────┘    │  rulebased │ groq         │
                           └──────────────────────────┘
                                       │
                                       ▼
        ┌──────────────────────────────────────────┐
        │              PostgreSQL (Docker)          │
        │  chats · messages · todos · categories    │
        └──────────────────────────────────────────┘
                     │              ▲
             import /│              │ export
                     ▼              │
        ┌──────────────────────────────────────────┐
        │  Git sync  ──▶  private GitHub repo       │
        │  (sync.py)     chatlog-data  (durable)    │
        └──────────────────────────────────────────┘
                                       ▲
                                       │ reads only
                                       ▼
        ┌──────────────────────────────────────────┐
        │   FastAPI (REST)  ◀──  React (Vite)       │
        │   /api/* + /docs       history/search/    │
        │                        todos/topic map    │
        └──────────────────────────────────────────┘
```

## Core principle: VM is a thin client

- **Durable source of truth = GitHub repo `chatlog-data`** (JSON files), committed & pushed on each write, pulled on startup.
- **Local PostgreSQL = fast index/cache**, rebuilt from the repo on startup.
- The VM's local disk **never holds the only copy** — a VM wipe costs nothing but a fresh index.

## Components

| Component | Responsibility |
|---|---|
| `importer.py` | Walk JSONL transcripts; parse `type:user`/`type:assistant` turns; de-dupe by message UUID |
| `categorizer` | Pluggable: `llm/base.py` interface → `rulebased.py` (zero API) / `groq.py` (free tier) |
| `database.py` | SQLite→Postgres connection + schema |
| `models.py` | SQLAlchemy models (after raw SQL) |
| `sync.py` | git pull/commit/push to `chatlog-data` via subprocess + PAT |
| `services/` | `categorizer.py`, `todos.py`, `topicmap.py` |
| FastAPI `main.py` | REST endpoints, auto `/docs` |
| React `web/` | History, search, todos, topic-map pages |
| Docker Compose | `db` / `api` / `web` |

## Module layout (build target)

```
chatlog/
├── app/
│   ├── main.py          # FastAPI app + routes
│   ├── database.py      # Postgres setup + schema
│   ├── models.py        # Chat, Message, Todo, Category
│   ├── schemas.py       # Pydantic models
│   ├── llm/
│   │   ├── base.py      # interface
│   │   ├── rulebased.py
│   │   └── groq.py
│   ├── importer.py      # JSONL + paste ingest
│   ├── sync.py          # git pull/commit/push
│   ├── services/
│   │   ├── categorizer.py
│   │   ├── todos.py
│   │   └── topicmap.py
│   └── static/          # (or web/ for React)
├── data/                # SQLite + repo checkout (gitignored)
├── tests/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

## Key design decisions

1. **Manual sync trigger** — app always serves from Postgres; GitHub is touched only on `POST /api/sync`.
2. **Git-first, DB-second** — DB is rebuilt from repo on startup, so DB corruption ≠ data loss.
3. **De-dupe by message UUID** — idempotent import; re-running a sync never duplicates.
4. **No nginx in v1** — FastAPI serves; nginx returns for the v2 deployment pass.
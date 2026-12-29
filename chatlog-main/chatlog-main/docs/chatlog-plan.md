# ChatLog — git-backed chat memory, search, todos & learning map

## The problem
- The VM is **ephemeral**: its entire filesystem (incl. Claude Code's JSONL transcripts) is wiped when the session terminates.
- No clipboard (headless SSH), so manual copy-paste of chats is impractical.
- Goal: a durable, searchable, categorized memory of your chats that survives the VM, plus a learning/upskill map — and real end-to-end product + cloud-devops practice.

## Solution: git-backed storage
- **Durable source of truth = a private GitHub repo.** Chat data is stored as JSON files in the repo, committed & pushed each write, pulled on startup. Survives VM wipes.
- **Local SQLite = fast index/cache** for search, todos, and topic-map, rebuilt from the repo on startup.
- **VM is a thin client**: it imports → categorizes → syncs to GitHub. Its local disk never holds the only copy.

## Ingest (no clipboard needed)
- Primary: auto-import from `/root/.claude/projects/-root/*.jsonl` (parse `type:user` / `type:assistant` turns → Chat + Messages). Tracked by message UUID for de-dupe.
- Secondary: paste a raw block manually.

## LLM categorizer (pluggable, free-first)
- Interface in `llm/base.py`; concrete impls:
  - `rulebased.py` — offline keyword categorizer (works with zero API, immediately).
  - `groq.py` — free-tier connector (enable with a free key).
- Env config selects the backend. Categorizes each chat into predefined tags (Cloud/DevOps, Product, Career, etc.) and extracts topics for the map.

## App features
1. Chat history (browse all chats, read-only + tagged).
2. Full-text search across all chats.
3. Daily todos — action items extracted from chats (linked to source).
4. Topic map — overlapping topics across Cloud DevOps + product-engineering learning; shows what recurs / what to upskill next.

## Stack
- Backend: Python + FastAPI + SQLite, REST endpoints, auto `/docs`.
- Frontend: vanilla HTML/CSS/JS (no build step) — simple to run & learn.
- Sync: python `git` via subprocess + a GitHub token (or `gh`).
- DevOps exposure from day one: Dockerfile + docker-compose, env-based config, README, clean project layout.

## Project layout (in `/root/chatlog`)
```
chatlog/
├── app/
│   ├── main.py          # FastAPI app + routes
│   ├── database.py      # SQLite setup + schema
│   ├── models.py        # Chat, Message, Todo, Category
│   ├── schemas.py       # Pydantic models
│   ├── llm/
│   │   ├── base.py
│   │   ├── rulebased.py
│   │   └── groq.py
│   ├── importer.py      # JSONL + paste ingest
│   ├── sync.py          # git pull/commit/push to GitHub
│   ├── services/
│   │   ├── categorizer.py
│   │   ├── todos.py
│   │   └── topicmap.py
│   └── static/          # index.html, app.js, styles.css
├── data/                # SQLite + local repo checkout (gitignored)
├── tests/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

## Build order
1. Skeleton + SQLite schema (Chat/Message/Todo/Category) + FastAPI routes.
2. JSONL importer + git sync (GitHub) with de-dupe.
3. Pluggable LLM categorizer (rule-based working out of the box).
4. Services: categorizer, todos, topic map.
5. Frontend: history, search, ingest, todos, topic-map page.
6. Docker + compose + README + env config.

## GitHub setup you'll do (I'll guide)
- Create a private repo (e.g. `chatlog-data`).
- Provide a PAT (or run `gh auth login`); git identity.

## Out of scope for v1 (documented as v2)
- Auth/multi-user, managed production DB, React frontend.

## Risks / notes
- Requires internet to push/pull GitHub (VM has it).
- Token handling: kept in `.env`, `.gitignore`d, never committed.
- Search/index rebuilt on startup from repo (fast enough for personal scale).
# ChatLog — V1 Product Spec

**One-liner:** A personal web app that ingests Claude Code chat transcripts, categorizes them, and stores them durably in a private GitHub repo — with search, daily todos, and a learning topic map.

**Built for:** End-to-end product engineering practice (backend, frontend, database, GitHub API, Docker) on a tool that's genuinely useful to you. v1 is personal — no user accounts, no logins.

## Learning contract (applies every session)

This is a **project-based learning** project. Claude acts as instructor and guide — never a hand-holder.

- **I explore the tech myself.** Claude explains and quizzes; it never writes the thing I'm supposed to understand.
- **Claude instructs while building.** It points me to the next topic and deliverable, reviews my design decisions, and asks me to explain my own code.
- **Mechanical vs conceptual.** Claude handles mechanical work (boilerplate, generators, setup) but never makes conceptual decisions for me (schema design, architecture, why a status code).
- **When I'm stuck:** I struggle first → I check docs → Claude gives a hint → Claude explains the concept → reference solution → I retype from memory.
- **Every project is a new learning opportunity.** Treat it as one, and point me at what's new.

## The problem

- The VM is **ephemeral**: its filesystem (incl. Claude Code's JSONL transcripts) is wiped when the session terminates.
- No clipboard (headless SSH), so manual copy-paste of chats is impractical.
- Need: durable, searchable, categorized memory of chats that survives the VM — plus a learning/upskill map.

## Product decisions (locked)

| Decision | Choice | Why |
|---|---|---|
| Core experience | Browse chat history, search, todos, topic map | Covers all four features from the plan; teaches the full stack |
| Audience | Just me | Keeps scope tight so learning stays the focus |
| Durable source of truth | Private GitHub repo (`chatlog-data`), JSON files, commit+push on write, pull on startup | Survives VM wipes |
| Local index | PostgreSQL (in Docker), rebuilt from repo on startup | Fast search/todos/topic map; real DB learning |
| Data source | Claude Code JSONL transcripts at `/root/.claude/projects/-root/*.jsonl`, de-duped by message UUID | Primary ingest; no clipboard needed |
| Secondary ingest | Paste a raw block manually | Fallback for anything not on disk |
| Categorization | Pluggable LLM — rule-based default (zero API), Groq free tier optional | Works out of the box; env-config selects backend |
| Sync model | Manual trigger (`POST /api/sync` or button) | Simple; app always serves from Postgres |
| Frontend | React (Vite) | Learning value; React is a v1 topic |
| Deployment | Docker Compose locally (db/api/web), no nginx in v1 | Real deployment skills, free |

## V1 features (in)

1. **Chat history** — browse all chats, read-only, tagged with categories.
2. **Full-text search** — across all chats (Postgres full-text search).
3. **Daily todos** — action items extracted from chats, linked to source message.
4. **Topic map** — overlapping topics across Cloud/DevOps + product-engineering learning; shows what recurs / what to upskill next.
5. **Ingest** — auto-import from JSONL (de-duped), plus manual paste.
6. **Sync** — git pull/commit/push to `chatlog-data`.

## Deferred to v2

- Auth / multi-user, GitHub OAuth
- Managed production DB
- Nginx reverse proxy + HTTPS
- Cloud deployment
- Multiple repos / repo picker

## Tech stack (summary — details in `TECH_STACK.md`)

| Layer | Choice |
|---|---|
| Frontend | React (Vite) |
| Backend | Python + FastAPI + Uvicorn |
| Database | PostgreSQL (persistent volume) |
| Data source | Claude Code JSONL + GitHub (git-backed store) |
| Categorizer | Pluggable LLM (rule-based / Groq) |
| Deploy | Docker Compose: `db` / `api` / `web` |

## Definition of done (v1)

On a fresh VM: `docker compose up` → app is up → trigger one sync → browse chat history → search finds results → todos and topic map render → data pushed to `chatlog-data` and survives a VM wipe.
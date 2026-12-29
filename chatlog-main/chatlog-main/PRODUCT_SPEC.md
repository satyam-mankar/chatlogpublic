# markdown-docs — V1 Product Spec

**One-liner:** A personal web app that syncs every `.md` file from one GitHub repo into PostgreSQL and serves them as a clean, browseable documentation site.

**Built for:** Learning end-to-end product engineering (backend, frontend, database, GitHub API, Docker deployment). v1 is a personal tool — no user accounts, no logins.

## Product decisions (locked 2026-12-21)

| Decision | Choice | Why |
|---|---|---|
| Core experience | Browseable docs site (tree sidebar + rendered pages) | Fastest path to a genuinely useful product; teaches the full stack |
| Audience | Just me | Keeps scope tight so learning stays the focus |
| Source repo | One fixed repo, configured in env (`GITHUB_REPO=owner/repo`) | Matches "one single repo"; minimal API surface |
| Private repos | Yes — via a server-side PAT in env (`GITHUB_TOKEN`) | Personal tool → one token, **no OAuth flow** |
| Sync model | One-time **manual** sync at start | Simple; app always serves from Postgres, never GitHub at request time |
| Deployment | **Docker Compose locally** on the laptop (free) | Real deployment skills (containers, env vars, multi-service wiring) without spending money |
| Feature scope | Chosen by Claude (delegated) | See below |

## How content flows

1. You trigger a sync (`POST /api/sync` or a button in the UI).
2. FastAPI walks the repo tree via the GitHub REST API.
3. Every `.md` file's **path + raw markdown** is stored in Postgres (upsert on path).
4. Files that disappeared from the repo are removed from the DB.
5. The app reads **only from Postgres** — GitHub is never touched at request time.
6. Re-running sync updates changed files; it's idempotent.

## V1 features (in)

1. **Folder-tree navigation** — sidebar mirrors the repo structure; nested folders expand; click a file to read it.
2. **Markdown rendering + syntax highlighting** — `.md` → clean HTML, code blocks highlighted.
3. **README index pages** — a folder containing `README.md` shows that README as its index when you land on the folder.

## Deferred to v2

- Full-text search
- Multiple repos / repo picker
- User accounts + GitHub OAuth
- Cloud deployment
- Image/asset proxying and relative-link resolution

## Tech stack

| Layer | Choice |
|---|---|
| Frontend | React (Vite), served by nginx |
| Backend | Python + FastAPI + Uvicorn |
| Database | PostgreSQL (persistent volume) |
| Data source | GitHub REST API (raw .md content) |
| Deploy | Docker Compose: `db` / `api` / `web` |

## Configuration (`.env`)

- `GITHUB_REPO` — `owner/repo`
- `GITHUB_TOKEN` — PAT with repo read scope (needed for private repos)
- `DATABASE_URL` — Postgres connection string
- `API_PORT`, `WEB_PORT`

## Definition of done (v1)

On a fresh laptop: `docker compose up` → app is up → trigger one sync → browse the folder tree → open any page → see fully rendered markdown with highlighted code blocks.

## Open item

Which repo to use as the test data source for development (suggest: a markdown-heavy public repo, or their own docs repo once created).

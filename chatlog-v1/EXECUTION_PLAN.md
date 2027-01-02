# Execution Plan — deadline Sun 31 Jan 2027

Pace: **~1h weekdays, ~3h weekend days** (~11h/week). If a weekday slice doesn't finish, **carry it to the weekend** — never extend weekdays. If a weekend slice doesn't finish, carry to the buffer weekend (Jan 30–31). Start Mon Jan 4; if you start later, shift weeks, keep the deadline.

## Week 1 (Jan 4–10) — SQL & Python

**Mon Jan 4 · SQL #1 (1h)** — Learn: PostgreSQL tutorial ch. "Getting Started" (CREATE TABLE, INSERT, SELECT, WHERE). Apply: psql scratch DB, CRUD on a tiny `messages` table.
**Tue Jan 5 · SQL #2 (1h)** — Learn: joins (INNER/LEFT), NULL. Apply: join `chats`→`messages` in scratch DB. Output: paper sketch of the ChatLog schema v1.
**Wed Jan 6 · SQL #3 (1h)** — Learn: indexes, `INSERT ... ON CONFLICT` upsert. Apply: try both in psql. Output: annotated notes.
**Thu Jan 7 · SQL #4 (1h)** — Learn: full-text search (tsvector / tsquery). Apply: FTS query over scratch messages. Output: the 3 search queries ChatLog needs, in SQL. `[CS]` (15min): `EXPLAIN ANALYZE` on the FTS query — see the index do work instead of trusting it.
**Fri Jan 8 · SQL recall (1h)** — Independence test: from memory, write the ChatLog schema + search query. Output: `schema.sql` draft (first real project file).
**Sat Jan 9 · Python #1 (3h)** — Learn: Python tutorial — functions, lists, dicts, loops. Build: venv + pip; a script listing JSONL files in `/root/.claude/projects`. Output: `list_transcripts.py`. `[CS]` (30min): Big-O + hash tables — why Postgres indexes are fast.
**Sun Jan 10 · Python #2 (3h)** — Learn: classes, file I/O, JSON. Build: parse one transcript — extract `type:user`/`type:assistant` turns. Output: `parse_transcript.py` + **debugging session (30min)**: deliberately break it (a `KeyError`, a `TypeError`), read the traceback, isolate with a `print()`/`pdb.set_trace()`, fix. Debugging is a skill you practice, not a skill you wait for.

## Week 2 (Jan 11–17) — Importer, HTTP, FastAPI, Git

**Mon Jan 11 · Python #3 (1h)** — Learn: exceptions, datetime, pathlib (as needed). Build: finish importer — de-dupe by message UUID, write chats to JSON. Output: `importer.py`.
**Tue Jan 12 · HTTP & REST (1h)** — Learn: MDN — methods, status codes, URL design. Apply: draft the ChatLog endpoint list. Output: API sketch (feeds `API_DESIGN.md`).
**Wed Jan 13 · FastAPI #1 (1h)** — Learn: FastAPI first steps, path params, Pydantic. Build: app with `GET /api/chats`, `GET /api/chats/{id}` reading JSON files. Output: `main.py` working in `/docs`.
**Thu Jan 14 · FastAPI #2 (1h)** — Learn: query params, POST bodies. Build: `GET /api/search?q=` + `GET /api/todos`. Output: 2 more endpoints. (15min) TestClient: assert `GET /api/search?q=x` returns 200 + expected shape.
**Fri Jan 15 · FastAPI #3 (1h)** — Learn: error handling / 404s. Build: `GET /api/topics` + `POST /api/ingest`. Output: all endpoints live + recall notes. (20min) pytest: happy-path test for `/api/search` + one 404 → you now have a `tests/` dir that runs.
**Sat Jan 16 · Git #1 (3h)** — Learn: Pro Git ch. 1–3 (init/clone/add/commit/push/branch). Build: create private `chatlog-data` repo + PAT; git identity; commit + push your JSON chats. Output: `chatlog-data` with first commit. (15min) **secrets hygiene**: `.gitignore` the `.env`, never commit a token — the cheapest security skill there is.
**Sun Jan 17 · Git #2 (3h)** — Learn: GitHub REST API — list repo contents, rate limits. Build: `sync.py` round 1 — git add/commit/push on the data dir via subprocess. Output: `sync.py` pushing to GitHub.

## Week 3 (Jan 18–24) — SQLAlchemy & React

**Mon Jan 18 · SQLAlchemy (1h)** — Learn: SQLAlchemy 2.0 declarative models, session. Build: Chat/Message/Todo models matching your `schema.sql`. Output: `models.py`.
**Tue Jan 19 · React #1 (1h)** — Learn: react.dev — components, props, state; Vite create. Build: scaffold Vite app, "Hello chats" component. Output: `web/` running.
**Wed Jan 20 · React #2 (1h)** — Learn: `useEffect` + `fetch`. Build: history page — list chats from `/api/chats`. Output: history page rendering API data.
**Thu Jan 21 · React #3 (1h)** — Learn: forms + controlled inputs. Build: search page — input → `/api/search` → results. Output: search page.
**Fri Jan 22 · React #4 (1h)** — Learn: lists/keys, conditional rendering. Build: todos + topic-map pages (stub data ok). Output: 2 more pages + recall.
**Sat Jan 23 · React #5 (3h)** — Learn: CORS, error states. Build: connect Postgres — swap JSON reads for DB queries; wire all pages. Output: app reading from Postgres.
**Sun Jan 24 · React #6 (3h)** — Independence test: rebuild ONE page (history) from memory, then diff. Output: clean history page + notes.

## Week 4 (Jan 25–31) — Docker & done

**Mon Jan 25 · Docker (1h)** — Learn: images, containers, Dockerfile. Build: Dockerfile for the API. Output: api image builds.
**Tue Jan 26 · Compose #1 (1h)** — Learn: compose — services, volumes, ports, env. Build: `docker-compose.yml` with `db` + `api`. Output: `compose up` brings up both.
**Wed Jan 27 · Compose #2 (1h)** — Learn: static serving / multi-stage (as needed). Build: `web` service serving the React build. Output: `compose up` → full app.
**Thu Jan 28 · End-to-end (1h)** — Fresh-state run: `compose up` → sync → browse → search → todos → topic map. Output: definition-of-done checklist passed.
**Fri Jan 29 · Done check (1h)** — Learning-log review, gaps list, v2 scratch notes.
**Sat Jan 30 · Tests & done-check (3h)** — Build: full `tests/` suite — pytest + FastAPI TestClient for `/api/chats`, `/api/search`, `/api/todos` + an importer round-trip on a tiny JSONL. v1's "done" is only as real as the tests that pass against it. `[CS]` (30min): TCP vs UDP · ports · DNS · TLS — the deployment stack stops being magic.
**Sun Jan 31 · Buffer #2 + final test (3h)** — Final independence test: rebuild schema + one endpoint from memory. **Output: v1 done ✅**
# 07 — Docker & Docker Compose 🟡 Working

**Time:** ~45–60 min · **Docs allowed** (Docker docs; no AI)
**Gates:** the `db` / `api` / `web` compose stack
**Answer key:** `answers/07_docker_compose.md` (open only after the Gate)

---

## Section A — Recall / understand

1. **Image vs container** — one line each. What is a Dockerfile for?
2. Name the core Dockerfile instructions and what each does: `FROM`, `WORKDIR`,
   `COPY`, `RUN`, `CMD`, `EXPOSE`. Why does instruction **order** matter (layer
   caching)?
3. **Volume vs bind mount** — what's the difference, and why does Postgres need
   one?
4. **Ports:** what does `-p 8000:8000` / `ports: ["8000:8000"]` actually do?
   Which side is host, which is container?
5. **Env:** how do you pass secrets/config into a container? Why must they never
   be baked into the image?
6. **Service DNS:** why does the api connect to the db at host `db` (not
   `localhost`)?

## Section B — Applied (project task, docs allowed)

1. Write a **Dockerfile** for the FastAPI backend: python base, copy
   `requirements.txt`, install, copy the app, run `uvicorn`.
2. Write **docker-compose.yml** with three services:
   - `db` — postgres image, a named volume, env for user/password/db,
   - `api` — `build:`, `depends_on: db`, env (`DATABASE_URL` pointing at `db`),
   - `web` — build the React app + nginx, publish its port, `depends_on: api`.
3. Explain the startup order, and why `depends_on` alone doesn't guarantee the
   db is *ready* (healthcheck).

## Section C — Debug / predict (docs allowed)

1. `api` can't reach `db` — the connection string says `localhost:5432`. Why
   does it fail, and what's the fix?
2. DB data vanishes after `docker compose down && up` — what's missing?
3. `bind: address already in use` — cause and fix?
4. You `COPY .env` into the image — why is that dangerous, and what stops it?
5. You changed `requirements.txt` but the running container still has old
   packages — why, and what command fixes it?

## Section D — The Gate (docs open, 40 min)

Write a 3-service compose + backend Dockerfile for markdown-docs. It must:

- `docker compose up` start `db` and `api`,
- `api` reach `db` **by service name**,
- a **volume** persist db data across `down` / `up`.

**Pass:** compose validates and runs; wiring is correct; you can explain
image / container / volume / port / env / service-DNS.

**If you fail:** re-read `learning.md` row 7, work the escalation ladder, retake.

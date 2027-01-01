# ChatLog V1 — API Design

> HTTP & REST is 🟡 Working (Tue Jan 12 in `EXECUTION_PLAN.md`). You draft the endpoint list first; this file records the agreed contract. Status codes: 200 OK · 201 Created · 404 Not Found · 422 Validation.

## Endpoints

| Method | Path | Purpose | Request | Response |
|---|---|---|---|---|
| GET | `/api/chats` | List all chats | — | `[{id, title, created_at, category}]` |
| GET | `/api/chats/{id}` | One chat + its messages | path param | `{id, title, messages: [...]}` |
| GET | `/api/search?q=` | Full-text search | query `q` | `[{chat_id, message_id, snippet}]` |
| GET | `/api/todos` | Daily todos | — | `[{id, text, done, message_id}]` |
| POST | `/api/todos/{id}/toggle` | Mark todo done/undone | path param | `{id, done}` |
| GET | `/api/topics` | Topic map | — | `[{name, count, chats: [...]}]` |
| POST | `/api/sync` | Git pull + push to `chatlog-data` | — | `{pulled, pushed, chats_imported}` |
| POST | `/api/ingest` | Manual paste ingest | JSON `{text}` | `{chat_id, message_count}` |

## Design questions for you (Tue Jan 12)

1. **RESTfulness** — is `/api/todos/{id}/toggle` the right shape, or should it be `PATCH /api/todos/{id}` with `{done: true}`?
2. **Search response** — return full messages or snippets? (Snippets = less payload, more client work.)
3. **Sync response** — what does the frontend actually need back after a sync?
4. **Errors** — what should a 404 body look like? `{detail: "..."}` is FastAPI's default — keep or change?
5. **Pagination** — v1 is personal scale; do you paginate `/api/chats` or not?

## Conventions (locked)

- All routes under `/api/`; JSON bodies; FastAPI auto `/docs` at `/docs`.
- The frontend (React) only ever talks to these endpoints — it never touches Postgres or git directly.
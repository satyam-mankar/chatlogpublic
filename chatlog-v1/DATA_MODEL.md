# ChatLog V1 — Data Model

> 🔴 Core topic (SQL). The schema is yours to design on paper (Tue Jan 5 + Fri Jan 8 in `EXECUTION_PLAN.md`). This file records the **agreed shape**, not the final answer — update it after your design session.

## Entities

| Table | Purpose | Key fields (starter) |
|---|---|---|
| `chats` | One row per conversation | `id` (PK), `title`, `created_at`, `source` (jsonl\|paste), `category_id` (FK) |
| `messages` | One row per turn | `id` (PK), `chat_id` (FK), `uuid` (de-dupe key), `role` (user\|assistant), `content`, `created_at` |
| `todos` | Action items extracted from chats | `id` (PK), `message_id` (FK), `text`, `done`, `created_at` |
| `categories` | Tag list from the categorizer | `id` (PK), `name`, `color` |
| `topics` | Topic-map entries (recurring themes) | `id` (PK), `name`, `chat_id` (FK) |

## Key decisions to make yourself (starter questions)

1. **UUID** — message `uuid` from the JSONL: unique per message? Used for de-dupe upsert — where does the unique constraint live?
2. **Upsert** — `ON CONFLICT (uuid) DO UPDATE` — which columns get updated on re-import?
3. **Full-text search** — Postgres `tsvector` column + `to_tsvector`/`to_tsquery`, or a generated column, or a query-time cast? (Small data → simplest that works.)
4. **Indexes** — which columns get queried in `WHERE`/`JOIN`? (`chat_id` on `messages`, `message_id` on `todos`, `created_at` for ordering, FTS index.)
5. **Category ↔ chat** — one category per chat (FK) vs many-to-many (join table)? A chat could span Cloud + DevOps.

## De-dupe rule (locked)

Import is idempotent: a message is keyed by its **message UUID** from the transcript. Re-importing the same file updates existing rows, never duplicates.

## Migration approach (v1)

- v1: raw `schema.sql` applied at startup (or via compose init script). No migration tooling yet — table creation is part of the SQL learning.
- SQLAlchemy models (`models.py`) come later (Week 3) and mirror this schema — seeing the mapping is the point.
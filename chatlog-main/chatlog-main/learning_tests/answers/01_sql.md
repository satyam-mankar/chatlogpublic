# 01 — SQL & PostgreSQL — Answer Key

## Section A — Recall

1. Canonical schema (accept reasonable variants):

```sql
CREATE TABLE md_files (
    id          BIGSERIAL PRIMARY KEY,
    path        TEXT NOT NULL UNIQUE,        -- repo-relative path, e.g. docs/intro.md
    content     TEXT NOT NULL,               -- raw markdown
    content_sha TEXT,                        -- optional: git blob sha for change detection
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
- `path` is `UNIQUE` because the upsert's `ON CONFLICT (path)` depends on it.
- `content` is `TEXT` (not `VARCHAR(n)`) — no length limit needed.
- `updated_at` `TIMESTAMPTZ` so sync time is timezone-correct.
- `id` is optional; `path` alone could be the PK. Either is fine if justified.

2. **PK vs UNIQUE:** PK = the row identity, NOT NULL, one per table, usually the
   clustered index. UNIQUE = a constraint that no two rows share the value; can
   have many per table, allows one NULL (in Postgres, NULLs are distinct).
   **Index:** makes lookups/filters on a column faster by letting the engine find
   rows without a full scan. It won't help when the query returns most of the
   table, when the column has very low cardinality (e.g. boolean), or when you
   filter with a leading wildcard `LIKE '%x'`.

3. Upsert:

```sql
INSERT INTO md_files (path, content, content_sha)
VALUES ($1, $2, $3)
ON CONFLICT (path) DO UPDATE
SET content    = EXCLUDED.content,
    content_sha = EXCLUDED.content_sha,
    updated_at = now();
```
`EXCLUDED` is the row you tried to insert.

4. Folder prefix:

```sql
SELECT path FROM md_files WHERE path LIKE 'docs/%' ORDER BY path;
```

5. `NULL` is "unknown", and `unknown = anything` is never true — so `= NULL`
   matches nothing. Use `IS NULL` / `IS NOT NULL`. `COALESCE(content_sha, '')`
   returns the first non-NULL argument.

6. Transaction:

```sql
BEGIN;
-- upserts ...
-- deletes ...
COMMIT;
```
If the sync dies mid-way, `ROLLBACK` (automatic on disconnect) leaves the DB at
the last committed state — no half-synced tree. Without it, a crash between
upserts and deletes leaves stale/missing rows.

## Section B — Applied

1. (a) is the upsert above. (b):

```sql
DELETE FROM md_files WHERE path <> ALL($1::text[]);
-- or: DELETE FROM md_files WHERE path NOT IN ($1, $2, ...);
```
They must share a transaction so the DB never shows a tree that is half old and
half new (a reader could see deleted files still present or new files missing).

2. API queries:

```sql
SELECT path FROM md_files ORDER BY path;                      -- tree
SELECT path, content FROM md_files WHERE path = $1;           -- one file
SELECT path FROM md_files WHERE path LIKE 'docs/%' ORDER BY path;  -- folder
```

3. Index `path` — it's the lookup key for `get file`, the `LIKE 'docs/%'` prefix
   scan, and the `ON CONFLICT (path)` check. **No**, a separate index on `path`
   is redundant: `UNIQUE` already creates a unique index on `path`.

## Section C — Debug

1. `DO NOTHING` means a re-sync never updates changed content → **stale files**.
   Use `DO UPDATE`.
2. `= NULL` is never true (NULL is unknown). Fix: `IS NULL`.
3. Leading `%` means the engine can't use the B-tree index (no fixed prefix) →
   full scan.
4. DB is in a **partial** state: 99 files committed, file 100 failed → half-synced.
   One transaction makes the whole sync atomic (all-or-nothing).
5. Expected: `TEXT` sorts by byte/collation order, so `a/b.md` (after `a/`) can
   come before `a.md` depending on collation. Not a bug — know that sorting is
   lexicographic.

## Rubric

| Section | Points |
|---|---|
| A (6 items) | 30 |
| B (3 items) | 30 |
| C (5 items) | 20 |
| **Gate** | pass/fail |

**Pass:** Gate passed **and** ≥ 80% on A+B (≥ 48/60).

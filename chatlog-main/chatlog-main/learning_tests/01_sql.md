# 01 — SQL & PostgreSQL 🔴 Core

**Time:** ~60–75 min · **Closed book:** no notes, no docs, no AI (Section A)
**Gates:** the `md_files` schema + upsert + the queries the API needs
**Answer key:** `answers/01_sql.md` (open only after the Gate)

---

## Section A — Recall (closed book, 20 min)

1. Write the `CREATE TABLE` for `md_files` from memory. You choose the columns —
   but justify each one. It must hold: a file's repo path, its raw markdown, and
   when it was last synced. Path must be unique. Use `TIMESTAMPTZ`.
2. In two sentences each:
   - What is the difference between a **PRIMARY KEY** and a **UNIQUE** constraint?
   - What does an **index** actually make faster, and name one case where it
     won't help.
3. Write the **upsert**: insert a file, and if the path already exists, update its
   content and `updated_at`. Use `ON CONFLICT`.
4. Write the query that returns every path under a folder, e.g. `docs/%`, sorted.
5. `SELECT * FROM md_files WHERE content_sha = NULL;` returns nothing. Why? How do
   you check for NULL correctly? Give a `COALESCE` example.
6. Wrap the two sync writes (upsert all files, delete disappeared files) in a
   **transaction**. What does `ROLLBACK` protect you from if the sync dies halfway?

## Section B — Applied (project task, docs allowed)

1. The sync flow is: fetch the repo → upsert every `.md` file → delete rows whose
   path is no longer in the repo. Write:
   - (a) the upsert statement for one file,
   - (b) the delete statement given a list of current paths.
   Then explain why (a) and (b) must be in the **same transaction**.
2. Write the three queries the API needs:
   - list the whole tree (paths only, sorted),
   - fetch one file by path (path + content),
   - (optional) all files under a folder prefix.
3. Index design: which column(s) would you index, and which query does each index
   speed up? Is a separate `CREATE INDEX` on `path` needed if `path` is already
   `UNIQUE`? Explain.

## Section C — Debug / predict (docs allowed)

1. A teammate wrote `ON CONFLICT (path) DO NOTHING`. You edit a file in the repo
   and re-run sync. What happens? Name the bug.
2. `WHERE path = NULL` — why does it match nothing? What's the fix?
3. `WHERE path LIKE '%readme%'` — why can this **not** use the index on `path`?
4. A sync inserts 100 files one-by-one, committing after each, then crashes at
   file 100. What state is the database in, and how does a single transaction
   change that?
5. You `SELECT` with `ORDER BY path` and see `a/b.md` before `a.md`? Is that
   expected? (Hint: how does `TEXT` sort?) — short answer.

## Section D — The Gate (closed book, 45 min)

From a blank `psql` session (no notes):

1. Create the `md_files` table.
2. Insert 3 files.
3. Upsert one of them with new content — prove the row updated (not duplicated).
4. Delete one file by path.
5. Run the tree query and the get-file query.
6. Do steps 2–4 once inside `BEGIN … ROLLBACK`, show the data is unchanged, then
   run it again and `COMMIT`.

**Pass:** every statement runs, the upsert updates instead of duplicating, the
queries return the right rows, and you can **explain** PK / UNIQUE / index /
upsert / NULL / transaction without notes.

**If you fail:** re-read `learning.md` row 1, work the escalation ladder on the
specific section you missed, retake tomorrow.

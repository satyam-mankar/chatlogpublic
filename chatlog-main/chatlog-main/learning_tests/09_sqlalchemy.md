# 09 — SQLAlchemy (ORM) 🟢 Light

**Time:** ~30–45 min · **Docs + copy a working example allowed**
**Gates:** swapping your raw SQL for ORM models
**Answer key:** `answers/09_sqlalchemy.md` (open only after the Gate)

> 🟢 Light: do this **after** raw SQL. The point is mapping ORM ↔ SQL you already
> know — not memorising ORM APIs.

---

## Section A — Recognise / map

1. Define a declarative model for `md_files` (base class, columns, PK, unique
   `path`, `content`, `updated_at`). Which column types?
2. What is an **engine** and what is a **session**? Why do you need a session?
3. Map each raw-SQL operation to its ORM call:
   - `SELECT path FROM md_files` →
   - `INSERT INTO md_files ...` →
   - `INSERT ... ON CONFLICT DO UPDATE` →
   - `DELETE FROM md_files WHERE path = ...` →
4. Why learn raw SQL first? Explain one thing the ORM hides that you now
   understand.

## Section B — Copy and understand

Show your raw SQL and its ORM equivalent side by side. Annotate. Then predict
what SQL a given ORM call emits (e.g. `session.query(MdFile).filter_by(path=p).first()`).

## Section C — The Gate (docs open, 30 min)

Given your working raw-SQL code, rewrite the **read** and the **upsert** with
SQLAlchemy models + session, and confirm identical behavior.

**Pass:** the ORM version runs and matches; you can map each ORM call back to the
SQL it produces.

**If you fail:** re-read `learning.md` row 9, work the escalation ladder, retake.

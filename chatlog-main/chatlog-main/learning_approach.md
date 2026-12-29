# Learning Approach — `markdown-docs`

> The question this answers: how to learn everything in `learning.md` **without depending on AI**, keeping the productive struggle, but without wasting time on mechanical typing.

**Core idea: learn by building the product. Use AI to remove typing, never to remove thinking.**

## The split: mechanical vs conceptual

- **Mechanical** — typing that teaches nothing by repetition: writing out a `CREATE TABLE` you already designed, import lines, boilerplate route signatures, Dockerfile/compose keys. → **Delegate** (AI, generator, or copy a working example). But read every line and be able to explain it — reading + explaining is the learning; typing isn't.
- **Conceptual** — decisions and mental models: which tables exist, which column is the key, why an index helps, where a transaction boundary goes, why this status code. → **Never delegate.** Design it yourself, break it, fix it.

Schema example: *designing* the schema (tables, columns, keys, relationships) is conceptual — do it on paper by hand. *Typing* the `CREATE TABLE` statements is mechanical — generate them, then read every line and explain it. That's the split that lets you struggle where it counts and skip the tax.

## The technique: copy-then-perturb

When you don't want a blank-page tax, don't start from nothing:

1. Copy a working example (docs or AI-generated).
2. Annotate every line with what it does.
3. **Predict** what happens if you change X.
4. Change X. Observe. Explain the delta.

You get the struggle (prediction + debugging) without the boilerplate. This is the main tool for "struggle without waste."

## Daily loop (per topic, ~4–6h)

1. **Scope (10 min)** — turn the `Focus` column in `learning.md` into 3–5 questions you should be able to answer by end of day. That column is your syllabus.
2. **Build (60–90 min)** — build the smallest real slice of `markdown-docs` that uses the topic (mapping below). Copy-then-perturb.
3. **Struggle (timebox 25 min per blocker)** — use the escalation ladder below.
4. **Recall (20 min)** — close everything, blank page, write the cheat sheet from memory. Then diff against the docs. The gaps are tomorrow's study list.
5. **Note (5 min)** — one line in a learning log: what I can now do, what's still fuzzy.

Start each day with a 10-min recall of yesterday (spaced repetition), and don't do 8h of one topic — interleave.

## Escalation ladder (so struggle is productive, not infinite)

```
10 min  alone, re-read the error/traceback
        ↓ official docs (not a blog, not AI)
25 min  AI: "what concept am I missing?" — a hint, not code
40 min  AI: explain the concept / error, not the solution
60 min  read a reference solution → close it → retype from memory
```

Log every escalation. If the same concept keeps escalating, that's your signal to do a focused read — not a character flaw.

## AI usage contract (the dependency-breaker)

| | Use AI for | Don't use AI for |
|---|---|---|
| ✅ Green | boilerplate generation, "explain this error", "quiz me", "grade my from-memory answer", "what's this concept called" | — |
| 🟡 Yellow | "show me a minimal example" → then close it and retype from memory | — |
| 🔴 Red | — | writing your schema/function/component, fixing your bug before you've read the traceback, "how do I…" before you've opened the docs |

Rule of thumb: **AI explains and quizzes; it never writes the thing you're supposed to understand.** If you catch yourself asking for the solution, you've skipped the ladder.

## Project = syllabus (the leverage)

Every topic maps to a real deliverable, so every hour produces something and learning is just-in-time:

| Topic | Deliverable in `markdown-docs` |
|---|---|
| SQL | `md_files` schema + upsert + the queries the API needs |
| Python | the sync script (walk tree, fetch raw, parse) |
| FastAPI + Pydantic | `/api/sync`, `/api/tree`, `/api/file` + models |
| HTTP/REST | the design of those endpoints (methods, status codes, URLs) |
| Git + GitHub API | the tree + raw-content calls inside sync |
| React | sidebar tree + page renderer |
| Docker Compose | `db` / `api` / `web` |
| Nginx | serve the build + proxy `/api` |
| SQLAlchemy | swap your raw SQL for ORM models — *after* raw SQL, so you see the mapping |
| Deployment | read-only overview |

## Effort allocation (maximize learning per effort)

- **80% of time** on 🔴 core + the spine: SQL, Python, FastAPI.
- **🟡 Working**: enough to build the slice with docs open — don't memorize syntax.
- **🟢 Light**: hard-cap at the estimate. Copy a working example, understand the shape, move on. Don't over-learn it — the depth key is the guardrail, and the temptation is always to over-learn the easy stuff.

## The independence test

End of each 🔴 topic, and end of the week: **blank file, rebuild the slice from memory — no AI, no notes.** Pass = you own it. Fail = you now know exactly what to review. This is the thing that makes you independent of AI: the skill lives in your head, not in a chat log.

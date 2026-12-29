# 03 — FastAPI + Pydantic 🟡 Working

**Time:** ~45–60 min · **Docs allowed** (FastAPI / Pydantic official docs; no AI)
**Gates:** `/api/sync`, `/api/tree`, `/api/file` + their models
**Answer key:** `answers/03_fastapi_pydantic.md` (open only after the Gate)

---

## Section A — Recall / understand

1. Write a minimal FastAPI app with one route `GET /api/tree` that returns a
   Python dict. Show the `uvicorn` command to run it.
2. Define two Pydantic models: `FileOut(path, content)` and a tree node
   `TreeNode(name, type, path, children)`. What does Pydantic validate for you?
3. Path param vs query param: how would you fetch a file whose path contains
   slashes (e.g. `docs/guide/intro.md`)? Give the route that works and explain
   why the naive `/api/file/{path}` breaks.
4. How do you return a 404 when the file doesn't exist? Show the line.
5. What is at `/docs`, and where does it come from? Why is it free?
6. What does `response_model=...` on a route do?

## Section B — Applied (project task, docs allowed)

1. Write the three endpoints (mock data is fine — no DB yet):
   - `POST /api/sync` → triggers a sync, returns something like `{"synced": n}`,
   - `GET /api/tree` → returns the nested folder tree,
   - `GET /api/file` → returns `{path, content}` or 404.
   Use Pydantic response models on all three.
2. Write the exact JSON shape the React frontend will consume for the tree.
3. Hit each endpoint with `curl` and paste the responses.

## Section C — Debug / predict (docs allowed)

1. A route `/api/file/{path}` 404s for `docs/guide/intro.md` — why? Fix it.
2. You return a SQLAlchemy object (or a plain dict) directly and `response_model`
   is set — what happens on a field mismatch? Why is that useful?
3. `POST /api/sync` does a slow GitHub walk. What happens to other requests
   while it runs with a plain `def` vs `async def`? (short, conceptual)
4. You forgot to declare a field in the response model — the API silently drops
   it. Explain why.
5. A client sends `{"path": 123}` to a model expecting `str` — what status does
   FastAPI return, and why?

## Section D — The Gate (docs open, 40 min)

Build a tiny FastAPI app (mock data, no DB) with all three endpoints above. It
must:

- run under `uvicorn`,
- show all routes in `/docs`,
- return a nested tree from `/api/tree`,
- return `{path, content}` from `/api/file` and **404** for an unknown path,
- validate responses through Pydantic models.

**Pass:** the app runs, all endpoints respond correctly, models validate, and you
can explain path-vs-query params, the catch-all path, and `response_model`.

**If you fail:** re-read `learning.md` row 3, work the escalation ladder on the
missed section, retake tomorrow.

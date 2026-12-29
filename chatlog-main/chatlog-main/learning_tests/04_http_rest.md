# 04 — HTTP & REST 🟡 Working

**Time:** ~30–45 min · **Docs allowed** (MDN HTTP docs; no AI)
**Gates:** the endpoint contract (methods, status codes, URLs)
**Answer key:** `answers/04_http_rest.md` (open only after the Gate)

---

## Section A — Recall / understand

1. For each markdown-docs operation pick the **method**, **URL**, and **success
   status**:
   - list the tree,
   - get one file,
   - trigger a sync.
2. Explain **idempotent**. Which methods are idempotent? Is `POST /api/sync`
   idempotent *in effect*? (It re-runs to the same state — but is POST idempotent
   by the HTTP contract? Discuss.)
3. What do these mean: `200`, `201`, `204`, `400`, `404`, `422`, `500`?
4. What's the difference between a request **header** and a request **body**?
   What is `Content-Type: application/json` for?
5. Critique: `/getFile?path=docs/a.md` vs `/api/files/{path}`. Which is more
   RESTful and why? When are query params the right tool?

## Section B — Applied (project task, docs allowed)

Write the **API contract** for markdown-docs v1 as a table: endpoint, method,
request (params/body), response JSON, status codes (success + errors). Cover the
tree, file, and sync. This table *is* the design deliverable.

## Section C — Debug / predict (docs allowed)

1. An API returns `200 OK` with body `{"error": "file not found"}`. Why is that
   bad? What should it be?
2. A `GET` request with a JSON body — why is that discouraged?
3. `PUT` vs `PATCH` — what's the semantic difference? Which would you use to
   "re-sync one file"?
4. `401` vs `403` vs `404` — one line each. (v1 has no auth, but know the words.)
5. A slow sync makes the client time out at 30s. What status/pattern fits better
   than blocking? (short, conceptual)

## Section D — The Gate (docs open, 25 min)

Write the endpoint contract table for markdown-docs v1 from the spec, with
methods, URLs, request/response JSON, and status codes — and defend each choice
in one line.

**Pass:** methods/status/URLs are correct and RESTful; you can explain idempotency
and the 2xx/4xx/5xx families without notes.

**If you fail:** re-read `learning.md` row 4, work the escalation ladder, retake.

# 04 — HTTP & REST — Answer Key

## Section A

1.
- list tree → `GET /api/tree` → `200`
- get one file → `GET /api/file?path=...` (or `/api/files/{path:path}`) → `200`
- trigger sync → `POST /api/sync` → `200` (or `202` if async)

2. **Idempotent** = repeating the request leaves the same server state. `GET`,
   `PUT`, `DELETE` are; `POST` is not by contract. `POST /api/sync` is idempotent
   *in effect* (re-running converges to the same DB state), but HTTP still treats
   POST as non-idempotent — that's fine; just know the difference.

3. `200` OK · `201` Created · `204` No Content (success, empty body) · `400` Bad
   Request (malformed) · `404` Not Found · `422` Unprocessable (validation) ·
   `500` Server Error.

4. Headers = metadata (auth, content type, caching). Body = the payload.
   `Content-Type: application/json` tells the server how to parse the body.

5. `/api/files/{path}` is more RESTful: a resource noun, the path is the
   identifier. Query params are for filtering/pagination/optional modifiers
   (`?search=...`, `?limit=20`).

## Section B — Contract table (model answer)

| Operation | Method | URL | Request | Success | Errors |
|---|---|---|---|---|---|
| List tree | GET | `/api/tree` | — | `200` `{tree:[...]}` | `500` |
| Get file | GET | `/api/file?path=...` | query `path` | `200` `{path,content}` | `404`, `422` |
| Trigger sync | POST | `/api/sync` | — | `200` `{synced:n}` | `500` |

## Section C

1. `200` says "success" — clients/retries/telemetry all misread it. Use `404`
   with an error body.
2. `GET` is supposed to be safe and cacheable; bodies aren't defined/used by
   caches and proxies — use query params.
3. `PUT` replaces the whole resource; `PATCH` partially updates. Re-sync one file
   → `PATCH`/`PUT` on that resource (or a POST action).
4. `401` = not authenticated; `403` = authenticated but not allowed; `404` = no
   such resource.
5. A long sync shouldn't block the request — return `202 Accepted` and do it in
   the background, or keep the v1 "manual sync, small repo" and accept the wait.

## Rubric

| Section | Points |
|---|---|
| A (5 items) | 30 |
| B (contract) | 30 |
| C (5 items) | 20 |
| **Gate** | pass/fail |

**Pass:** Gate passed **and** ≥ 70% on A+B (≥ 42/60). Docs allowed.

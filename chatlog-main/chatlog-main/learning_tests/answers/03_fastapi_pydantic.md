# 03 — FastAPI + Pydantic — Answer Key

## Section A

1.

```python
from fastapi import FastAPI
app = FastAPI()

@app.get("/api/tree")
def tree():
    return {"tree": []}
```
Run: `uvicorn main:app --reload --port 8000`.

2.

```python
from pydantic import BaseModel

class FileOut(BaseModel):
    path: str
    content: str

class TreeNode(BaseModel):
    name: str
    type: str            # "blob" | "tree"
    path: str
    children: list["TreeNode"] = []
```
Pydantic validates types, coerces where safe, raises 422 on bad input, and
serialises the response.

3. Slashes in a path break the normal `{path}` param (it stops at the first `/`).
   Use the **path converter**: `@app.get("/api/file/{path:path}")`, or pass the
   path as a query param: `@app.get("/api/file")` with `def file(path: str)`.

4. `from fastapi import HTTPException` → `raise HTTPException(status_code=404,
   detail="not found")`.

5. `/docs` is the auto-generated Swagger UI, built from your route signatures and
   Pydantic models. It's free because FastAPI inspects the annotations.

6. `response_model=` filters/validates the return value against the model before
   sending — it strips extra fields and enforces the contract.

## Section B

1.

```python
@app.post("/api/sync")
def sync() -> dict:
    return {"synced": 0}

@app.get("/api/tree", response_model=list[TreeNode])
def tree():
    return []

@app.get("/api/file", response_model=FileOut)
def file(path: str):
    if path not in STORE:
        raise HTTPException(404, "not found")
    return FileOut(path=path, content=STORE[path])
```

2. Tree JSON shape:

```json
[{"name": "docs", "type": "tree", "path": "docs",
  "children": [{"name": "intro.md", "type": "blob", "path": "docs/intro.md", "children": []}]}]
```

3. `curl -X POST localhost:8000/api/sync`, `curl localhost:8000/api/tree`,
   `curl 'localhost:8000/api/file?path=docs/a.md'`.

## Section C

1. `{path}` matches one segment only; `docs/guide/intro.md` has slashes → 404.
   Fix: `{path:path}`.
2. A field mismatch raises a validation error (500 / `ResponseValidationError`),
   which surfaces bugs early instead of leaking the wrong shape to the client.
3. A plain `def` route runs in a threadpool, so other requests still run; a slow
   `async def` that calls blocking I/O blocks the event loop. Keep blocking work
   in `def` or offload it.
4. `response_model` is a filter — fields not in the model are dropped from output.
   Declare every field you want to send.
5. `422 Unprocessable Entity` — Pydantic validation failed (wrong type for `str`).

## Rubric

| Section | Points |
|---|---|
| A (6 items) | 30 |
| B (3 items) | 30 |
| C (5 items) | 20 |
| **Gate** | pass/fail |

**Pass:** Gate passed **and** ≥ 70% on A+B (≥ 42/60). Docs allowed.

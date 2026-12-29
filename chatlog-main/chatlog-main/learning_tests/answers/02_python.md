# 02 — Python basics — Answer Key

## Section A — Recall

1. venv + pip:

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install requests
pip freeze > requirements.txt
```

2. `md_paths`:

```python
def md_paths(entries):
    return [e["path"] for e in entries
            if e.get("type") == "blob" and e["path"].endswith(".md")]
```

3. **list** = ordered, indexable, duplicates ok. **dict** = key→value lookup.
   **set** = unique items, fast membership. For `path -> content` use a **dict**:
   O(1) lookup by path and natural key/value fit.

4. Class:

```python
class GitHubClient:
    def __init__(self, repo, token):
        self.repo = repo
        self.token = token

    def headers(self):
        return {"Authorization": f"Bearer {self.token}",
                "Accept": "application/vnd.github+json"}
```

5. Catch `requests.RequestException` (or `Exception`), log the message, and
   either retry or raise/return an error — don't silently swallow it.

6. JSON:

```python
import json
data = json.loads('{"tree": [{"path": "a.md"}]}')
print(data["tree"][0]["path"])
with open("cache.json", "w") as f:
    json.dump(data, f)
```

## Section B — Applied

1.

```python
import requests

def fetch_raw(repo, path, token):
    url = f"https://raw.githubusercontent.com/{repo}/main/{path}"
    r = requests.get(url, headers={"Authorization": f"Bearer {token}"}, timeout=10)
    r.raise_for_status()
    return r.text
```

2.

```python
def fetch_all(repo, entries, token):
    out = {}
    for e in entries:
        if e["type"] == "blob" and e["path"].endswith(".md"):
            out[e["path"]] = fetch_raw(repo, e["path"], token)
    return out
```

3.

```python
import os
repo = os.environ.get("GITHUB_REPO")
token = os.environ.get("GITHUB_TOKEN")
if not repo or not token:
    raise SystemExit("GITHUB_REPO and GITHUB_TOKEN must be set")
```

4. `json.load(f)` to read, `json.dump(obj, f)` to write (see A6).

## Section C — Debug

1. The default `[]` is created **once** at function definition and shared across
   calls — the second call returns `[first, second]`. Fix: `acc=None` then
   `acc = [] if acc is None else acc`.
2. `config.get("token")` returns `None` instead of raising `KeyError`; or
   `config.get("token", "")` for a default.
3. You read the error page's HTML/text as if it were the file — 404/401 bodies
   look like content. Always check `status_code` (or `raise_for_status()`).
4. `RuntimeError: dictionary changed size during iteration`. Fix: iterate
   `list(d.keys())` or build a new dict.
5. `is None` — `is` compares identity (the singleton `None`); `==` calls
   `__eq__` which can be overridden. `is None` is the idiom.

## Rubric

| Section | Points |
|---|---|
| A (6 items) | 30 |
| B (4 items) | 30 |
| C (5 items) | 20 |
| **Gate** | pass/fail |

**Pass:** Gate passed **and** ≥ 80% on A+B (≥ 48/60).

# 02 — Python basics 🔴 Core

**Time:** ~60–75 min · **Closed book:** no notes, no docs, no AI (Section A)
**Gates:** the sync script (walk tree, fetch raw, parse)
**Answer key:** `answers/02_python.md` (open only after the Gate)

---

## Section A — Recall (closed book, 20 min)

1. **venv + pip** — write the commands to: create a venv, activate it, install
   `requests`, and freeze installed packages to `requirements.txt`.
2. Write a function `md_paths(entries)` that takes a list of dicts shaped like
   GitHub tree entries (`{"path": ..., "type": "blob" | "tree", "sha": ...}`) and
   returns the list of paths that are `.md` files (`type == "blob"` and end in
   `.md`). Use a loop **or** a comprehension.
3. In one line each: list vs dict vs set — and which would you use to hold
   `path -> content` and why.
4. Write a class `GitHubClient` with `__init__(self, repo, token)` and a method
   `headers(self)` that returns the auth header dict. You may use a plain class.
5. Wrap a network call in `try/except`. Which exception do you catch, and what do
   you do on failure?
6. JSON: parse a JSON string into Python, pull a nested key, and write the object
   to a file.

## Section B — Applied (project task, docs allowed)

1. Write `fetch_raw(repo, path, token)` using `requests`: GET the raw file URL,
   send the auth header, raise on a bad status, return the text.
2. Write the loop that takes tree entries → filters `.md` blobs → returns a dict
   `path -> content` (call `fetch_raw` for each).
3. Read `GITHUB_REPO` and `GITHUB_TOKEN` from the environment with
   `os.environ`, with a clear error if either is missing.
4. Read and write a JSON file (e.g. a local cache of the last sync).

## Section C — Debug / predict (docs allowed)

1. `def add(x, acc=[]): acc.append(x); return acc` — why is the default list a
   bug? What happens on the second call?
2. `config["token"]` raises `KeyError` when the env var is missing — fix it with
   a default and explain `.get`.
3. `r = requests.get(url)` and then `r.text` without checking `r.status_code` —
   what goes wrong on a 404 or 401?
4. You iterate a dict while adding keys to it — what happens? Name the fix.
5. `if x == None` vs `if x is None` — which is correct and why?

## Section D — The Gate (closed book, 45 min)

From a blank file, write a script that:

1. reads `GITHUB_REPO` and `GITHUB_TOKEN` from env,
2. defines a `GitHubClient` class with a method that calls a JSON URL,
3. parses the returned tree, filters `.md` blob paths, and prints them,
4. uses a venv and a `requirements.txt`.

**Pass:** the script runs, uses functions + dicts + a class sensibly, the venv/pip
flow is correct, and you can **explain every line** without notes.

**If you fail:** re-read `learning.md` row 2, work the escalation ladder on the
missed section, retake tomorrow.

# 05 — Git + GitHub — Answer Key

## Section A

1. `git init` / `git clone <url>` · `git add .` · `git commit -m "..."` ·
   `git push` · `git pull` · `git status` · `git log` · `git diff`. `.gitignore`
   lists paths git should never track (e.g. `.env`, `.venv/`).

2. PAT = Personal Access Token, a password-like credential for the API. For a
   private repo reader: `repo` scope (or fine-grained `Contents: Read`). Store it
   in `.env` (gitignored) and send `Authorization: Bearer <token>`.

3. Tree URL:
   `GET https://api.github.com/repos/{owner}/{repo}/git/trees/{branch}?recursive=1`
   `recursive=1` returns the whole tree, not just the top level. `tree[]` entries:
   `{"path", "type": "blob"|"tree", "sha"}`. Filter `type == "blob"` and
   `path.endswith(".md")`.

4. Raw content:
   - raw URL: `https://raw.githubusercontent.com/{owner}/{repo}/{branch}/{path}`
     (send the auth header for private repos) → plain text.
   - contents API: `GET /repos/{owner}/{repo}/contents/{path}` → JSON with
     `content` **base64-encoded** → must `base64.b64decode`.

5. Unauthenticated: **60 req/hr** per IP; authenticated: **5,000 req/hr**. A
   limit shows as `403` with `X-RateLimit-Remaining: 0` (and `Retry-After`).
   Sending a token raises the limit to the authenticated bucket.

## Section B

1.

```bash
curl -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/repos/OWNER/REPO/git/trees/main?recursive=1"
curl -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://raw.githubusercontent.com/OWNER/REPO/main/docs/intro.md"
```

2. Sync flow: (1) GET recursive tree → (2) filter `.md` blobs → (3) GET raw text
   for each → (4) upsert into `md_files` → (5) delete paths not in the tree.

3.

```
.env
.venv/
__pycache__/
data/
```

## Section C

1. **Rotate the token** (it's compromised), and remove it from history
   (`git rm --cached .env`, rewrite history / new commit + force-push) — then add
   `.env` to `.gitignore`.
2. Without `recursive=1` the tree only lists the top-level entries — you miss
   nested `.md` files.
3. Base64 text (`IyBIZWxsby...`) instead of markdown. Fix:
   `base64.b64decode(data["content"]).decode()`.
4. Rate limit hit — add auth (PAT) to get 5,000/hr, or back off / cache.
5. Remote has commits you don't — `git pull --rebase` (or merge), then push.

## Rubric

| Section | Points |
|---|---|
| A (5 items) | 30 |
| B (3 items) | 30 |
| C (5 items) | 20 |
| **Gate** | pass/fail |

**Pass:** Gate passed **and** ≥ 70% on A+B (≥ 42/60). Docs allowed.

# 05 — Git + GitHub (incl. PAT & REST API) 🟡 Working

**Time:** ~45–60 min · **Docs allowed** (Git + GitHub REST docs; no AI)
**Gates:** the tree + raw-content calls inside sync
**Answer key:** `answers/05_git_github.md` (open only after the Gate)

---

## Section A — Recall / understand

1. Git commands: write the command for each — start a repo, stage all, commit,
   push to a remote, pull, show status, show the log, show a diff. What does
   `.gitignore` do?
2. What is a **PAT**? Which scope does a private-repo reader need? Where do you
   store it (hint: `.env`, gitignored) and how do you send it on a request?
3. **Tree API:** write the URL that returns the repo's full recursive tree. What
   is the `recursive=1` query param for, and what does the response's `tree[]`
   look like (`path`, `type`, `sha`)? How do you filter to `.md` blobs?
4. **Raw content:** how do you fetch a file's text for a given path? Name two
   ways (raw URL vs contents API) and the base64 gotcha with the contents API.
5. **Rate limits:** what are the unauthenticated vs authenticated limits, how do
   you detect you're limited (status + headers), and how does auth raise it?

## Section B — Applied (project task, docs allowed)

1. Write the two requests (curl or Python) against a real repo, with the auth
   header:
   - fetch the recursive tree,
   - fetch one `.md` file's raw text.
2. Write the sync flow in numbered steps (tree → filter → fetch raw → upsert).
3. Write the `.gitignore` entries that keep `.env` out of git.

## Section C — Debug / predict (docs allowed)

1. You accidentally committed `.env`. What do you do **now** (two things)?
2. You forgot `recursive=1` — what does the tree return?
3. You used the contents API and didn't decode base64 — what does the content
   look like? Fix it.
4. You hit `403` and the body mentions rate limit — why, and what's the fix?
5. `git push` is rejected ("rejected — fetch first") — what happened, what now?

## Section D — The Gate (docs open, 35 min)

Against a real (or given) repo:

1. fetch the recursive tree and list every `.md` blob path,
2. fetch one file's raw text with your PAT,
3. make a commit with a `.gitignore` that excludes `.env`,
4. prove the token is **not** in git history.

**Pass:** both API calls return correct data, token handling is safe (`.env` +
`.gitignore`, header not URL), and you can explain tree-vs-raw and rate limits.

**If you fail:** re-read `learning.md` row 5, work the escalation ladder, retake.

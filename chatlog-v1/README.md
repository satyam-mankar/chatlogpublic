# ChatLog V1

A git-backed chat memory, search, todos & learning map that survives ephemeral VMs.

ChatLog saves Claude Code chat transcripts, categorizes them, and stores them durably in a private GitHub repo — with PostgreSQL acting as the local index and search layer. It's a personal web app (no accounts, no logins), built to practice end-to-end product engineering: backend, database, frontend, GitHub API, Docker.

## This folder

`chatlog-v1/` is the **working brief** for building ChatLog V1. It holds every decision, spec, and plan needed to continue work in a fresh session without re-explaining anything. It contains **no source code** — code lives in `chatlog/` once the build starts.

### Read order

1. `CONTEXT.md` — current status, locked decisions, next actions (start here if you've been away)
2. `PRODUCT_SPEC.md` — what we're building and what's in/out of v1
3. `TECH_STACK.md` — the stack, why each piece, and its learning value
4. `ARCHITECTURE.md` — how the components fit together
5. `BUILD_ORDER.md` — milestones and acceptance criteria (the execution plan)

### Reference docs

- `DATA_MODEL.md` — database schema
- `API_DESIGN.md` — REST endpoint contract
- `LEARNING_MAP.md` — 7-day learning plan mapped to ChatLog deliverables
- `SETUP.md` + `.env.example` — env vars, tokens, running the app

## Status

Planning phase — docs in progress. Build starts when the brief is approved.
# 10 — Deployment basics (VPS, HTTPS) 🟢 Overview

**Time:** ~15–25 min · **Docs allowed**
**Gates:** read-only overview — real work is v2
**Answer key:** `answers/10_deployment.md` (open only after the Gate)

> 🟢 Overview: you need a coherent mental model, not hands-on config.

---

## Section A — Concepts

1. What is a **VPS**? What runs on it for this stack (docker, compose, your
   three services)?
2. **Domain + DNS:** what record points your domain at the VPS IP?
3. **HTTPS:** what is a TLS certificate, and what issues one for free
   (Let's Encrypt / Caddy)? Which port serves it?
4. **Firewall:** which ports do you open, and which do you keep closed (5432,
   8000)?
5. Where do secrets live on the server? What do you back up?

## Section B — "What would it take" exercise

Write the 5–7 step checklist to deploy markdown-docs to a VPS with HTTPS (from
the concepts — no real config needed). Then list the top 3 risks (e.g. exposed DB
port, secrets in git, no volume backup).

## Section C — The Gate (docs open, 15 min)

Explain in your own words (about a page) how markdown-docs would run on a VPS
behind HTTPS: what's on the box, how DNS / TLS / firewall fit, what could leak.

**Pass:** a coherent end-to-end mental model; you can name the moving parts and
the top risks. No deployment required.

**If you fail:** re-read `learning.md` row 10, work the escalation ladder, retake.

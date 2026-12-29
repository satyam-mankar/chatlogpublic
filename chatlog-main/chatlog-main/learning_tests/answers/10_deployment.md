# 10 — Deployment basics — Answer Key

## Section A

1. **VPS** = a rented virtual server you control. It runs Docker + Compose and
   your three services (`db`, `api`, `web`).
2. An **A record** maps `docs.example.com` → the VPS IP.
3. A TLS certificate encrypts HTTPS traffic; **Let's Encrypt** (via Caddy or
   certbot) issues one free. Served on port **443**.
4. Open **80** and **443**. Keep **5432** (Postgres) and **8000** (api) closed —
   they're internal to the compose network.
5. Secrets live in a server-side `.env` (not in git). Back up the Postgres volume.

## Section B — Checklist

1. Point DNS A record at the VPS IP.
2. Install Docker + Compose on the VPS.
3. Clone the repo, create `.env` with real secrets.
4. `docker compose up -d`.
5. Put a TLS-terminating reverse proxy (Caddy / nginx + certbot) in front.
6. Open firewall 80/443 only.
7. Set up volume backups.

**Top risks:** DB port exposed publicly · secrets committed to git · no backup of
the Postgres volume.

## Section C — Gate

A coherent ~1-page explanation covering: VPS runs compose (`db`/`api`/`web`);
DNS A record → IP; TLS via Let's Encrypt on 443; firewall only 80/443; secrets in
server `.env`; risks as above.

**Pass:** end-to-end mental model + the moving parts + top risks. No deployment
needed.

# 08 — Nginx — Answer Key

## Section A

1. (a) serve the built React static files, (b) reverse-proxy `/api` to the
   backend.
2. `root` points at the directory containing the Vite build (`dist/`).
   `try_files $uri $uri/ /index.html` serves the requested file if it exists,
   else falls back to `index.html` so client-side routes work on refresh.
3. `location /api/` forwards matching requests to the `api` service on port 8000.
   Proxying puts the frontend and API on one origin → no CORS, one port.
4. Port `443` (HTTPS) in production; `80` for HTTP.

## Section B — Predict

- Remove `try_files` → a deep link like `/docs/intro` 404s on refresh (no such
  file on disk); only `/` works.
- `proxy_pass http://api:8000;` (no trailing slash) keeps the full URI
  (`/api/tree`); with `/` it strips the `/api/` prefix. Pick the one matching
  your FastAPI routes.
- `localhost:8000` inside the web container points at the web container itself →
  connection refused. Use the service name `api`.

## Section C — Gate

A working config has: `root` at the build, `try_files ... /index.html`,
`location /api/` with `proxy_pass http://api:8000` (correct trailing slash).

**Pass:** config works; you can explain `root`, `try_files`, `location`,
`proxy_pass`; docs were allowed (no memorisation needed).

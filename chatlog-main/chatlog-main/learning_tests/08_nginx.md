# 08 — Nginx 🟢 Light

**Time:** ~20–30 min · **Docs + copy a working example allowed**
**Gates:** serve the React build + reverse-proxy `/api`
**Answer key:** `answers/08_nginx.md` (open only after the Gate)

> 🟢 Light: you need to **recognise** the shape and copy/adapt a working config —
> not write it from memory.

---

## Section A — Recognise

1. What is nginx used for in this stack? (two jobs)
2. What does `root` point at for a Vite build? What is `try_files $uri /index.html;`
   for (hint: client-side routing)?
3. What does `location /api/ { proxy_pass http://api:8000; }` do, and why proxy
   `/api` at all (think: single origin, no CORS)?
4. Which port does the browser hit for HTTPS later? (overview only)

## Section B — Copy and understand

Take this minimal config, annotate every line, then predict what breaks:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://api:8000/;
        proxy_set_header Host $host;
    }
}
```

Predict:
- remove `try_files` → what happens when you open a client-side route directly?
- `proxy_pass http://api:8000;` (no trailing slash) vs `.../;` → what changes?
- point `proxy_pass` at `localhost:8000` inside the web container → what breaks?

## Section C — The Gate (docs open, 20 min)

Copy a working nginx config, adapt it to serve the React build and proxy `/api`
to the `api` service. It must:

- serve `index.html` for unknown routes,
- forward `/api/*` to the backend,
- be explained directive-by-directive.

**Pass:** config works; you can explain `root`, `try_files`, `location`,
`proxy_pass`; you did **not** need to memorise syntax (docs allowed).

**If you fail:** re-read `learning.md` row 8, work the escalation ladder, retake.

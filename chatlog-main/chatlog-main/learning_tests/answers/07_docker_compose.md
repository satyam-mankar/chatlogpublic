# 07 — Docker & Docker Compose — Answer Key

## Section A

1. **Image** = immutable filesystem+metadata built from a Dockerfile. **Container**
   = a running instance of an image. Dockerfile = the build recipe.

2. `FROM` base image · `WORKDIR` set cwd · `COPY` files in · `RUN` run at build
   time · `CMD` default command at run time · `EXPOSE` document the port. Order
   matters because each layer is cached — put rarely-changing steps (install deps)
   before frequently-changing ones (copy source).

3. **Volume** = Docker-managed persistent storage; **bind mount** = a host path
   mapped in. Postgres needs a volume so data outlives the container.

4. `-p 8000:8000` maps host port 8000 → container port 8000.

5. Env vars / env_file (`.env`). Never bake secrets into the image because anyone
   with the image can read the layers.

6. Containers on the same compose network resolve each other by **service name**
   (`db`); `localhost` inside the api container is the api container itself.

## Section B

1.

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

2.

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: docs
      POSTGRES_PASSWORD: docs
      POSTGRES_DB: docs
    volumes:
      - pgdata:/var/lib/postgresql/data

  api:
    build: ./backend
    depends_on: [db]
    environment:
      DATABASE_URL: postgresql://docs:docs@db:5432/docs
    ports: ["8000:8000"]

  web:
    build: ./frontend
    depends_on: [api]
    ports: ["8080:80"]

volumes:
  pgdata:
```

3. Compose starts services in dependency order, but `depends_on` only waits for
   the container to **start**, not for Postgres to be ready to accept
   connections — add a `healthcheck` on `db` and `condition: service_healthy`.

## Section C

1. `localhost` inside the api container is the api container, not the db. Fix:
   host `db` (service name).
2. No volume on the db — data lives in the container's writable layer and is
   lost on `down`. Add a named volume.
3. Another process (or an old container) already holds the host port. Stop it or
   change the host port.
4. Secrets baked into the image leak to anyone with the image. Add `.env` to
   `.dockerignore` and pass env at runtime.
5. Layer cache — `COPY requirements.txt` didn't change before the install step,
   or you didn't rebuild. Fix: `docker compose build --no-cache api`.

## Rubric

| Section | Points |
|---|---|
| A (6 items) | 30 |
| B (3 items) | 30 |
| C (5 items) | 20 |
| **Gate** | pass/fail |

**Pass:** Gate passed **and** ≥ 70% on A+B (≥ 42/60). Docs allowed.

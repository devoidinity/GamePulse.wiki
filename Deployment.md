# Deployment

  ## Docker Compose (all-in-one)

  ```bash
  cp .env.example .env
  docker compose up -d
  ```

  Brings up: **postgres**, **redis** (both healthchecked), a one-shot **migrate**, **api**, **worker**, and **dashboard**. The
  `migrate` service applies the schema (`prisma migrate deploy`, with a `db push` fallback) before `api`/`worker` start.

  Images:
  - **Backend** (`Dockerfile`) — multi-stage; builds `shared` + `api` + `worker`. The same image runs the API, the worker, and
  migrations (command overridden per service).
  - **Dashboard** (`apps/dashboard/Dockerfile`) — Next.js standalone output.

  ## Scaling out
  - Run multiple `api` and `worker` replicas — the rate limiter and BullMQ queue are Redis-backed and shared.
  - Increase `INGEST_CONCURRENCY` for worker throughput.

  ## The `NEXT_PUBLIC_API_URL` caveat
  Next inlines `NEXT_PUBLIC_*` at **build** time. The dashboard image accepts it as a build arg (default `http://localhost:4000`):

  ```bash
  docker build -f apps/dashboard/Dockerfile \
    --build-arg NEXT_PUBLIC_API_URL=https://api.example.com -t gamepulse-dashboard .
  ```

  Compose passes it through:

  ```yaml
  dashboard:
    build:
      args:
        NEXT_PUBLIC_API_URL: ${NEXT_PUBLIC_API_URL:-http://localhost:4000}
  ```

  ## Migrations
  - Apply: `npm run db:deploy -w @gamepulse/shared` (or the compose `migrate` service).
  - Create new: `npm run db:migrate -w @gamepulse/shared -- --name your_change` and commit the generated SQL.

  ## Health & graceful shutdown
  - `/health` (liveness) and `/ready` (DB + Redis) for orchestration probes.
  - API and worker drain in-flight work on `SIGINT`/`SIGTERM` before exiting.
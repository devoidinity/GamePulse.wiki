# Getting Started

  ## Prerequisites

  - **Docker** + Docker Compose v2 (one-command path), **or**
  - **Node.js ≥ 24**, **npm ≥ 9**, plus local PostgreSQL 14+ and Redis 6+ (from source).

  ## Option A — Docker (recommended)

  ```bash
  git clone https://github.com/devoidinity/GamePulse.git
  cd GamePulse
  cp .env.example .env          # adjust secrets for non-local use
  docker compose up -d          # postgres, redis, migrate, api, worker, dashboard
  ```

  `docker compose` reads `.env` automatically. The one-shot `migrate` service applies the schema before `api`/`worker` start.

  | Service | URL |
  | ------- | --- |
  | Dashboard | http://localhost:3000 |
  | API | http://localhost:4000 |
  | OpenAPI docs | http://localhost:4000/docs |
  | Health | http://localhost:4000/health |

  ### Seed demo data

  A 45-day synthetic idle game so every dashboard lights up (retention, economy, insights):

  ```bash
  docker compose run --rm migrate npm run db:seed -w @gamepulse/shared
  ```

  Login with **`demo@gamepulse.dev` / `password123`**. The project API key is printed once at the end of the seed output.

  ## Option B — From source

  ```bash
  npm install
  cp .env.example .env
  docker compose up -d postgres redis

  export DATABASE_URL=postgresql://gamepulse:gamepulse@localhost:5432/gamepulse
  npm run db:deploy            # apply migrations
  npm run db:seed              # optional demo data

  npm run dev -w @gamepulse/api        # :4000
  npm run dev -w @gamepulse/worker
  npm run dev -w @gamepulse/dashboard  # :3000
  ```

  > **Gotcha:** the `db:*` scripts run inside `packages/shared`, so Prisma reads its `.env` from there or from the shell. Either copy
  `.env` into `packages/shared/`, or `export DATABASE_URL=...` before running them.

  ## First events

  1. Sign in to the dashboard and create a project (or use the seeded one).
  2. Copy the project **API key** (`gp_live_…`).
  3. Send an event:

  ```bash
  curl -X POST http://localhost:4000/api/v1/events \
    -H "x-api-key: gp_live_…" -H "content-type: application/json" \
    -d '{"events":[{"eventName":"ore_mined","playerId":"player-123","properties":{"amount":25}}]}'
  ```

  You’ll get `202 Accepted`. The worker persists it asynchronously; it appears in the dashboard within seconds.

  Next: [[Event Tracking Guide]] and [[SDK Guide]].
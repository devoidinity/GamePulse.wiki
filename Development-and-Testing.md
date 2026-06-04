# Development and Testing

  ## Setup

  ```bash
  npm install
  cp .env.example .env
  docker compose up -d postgres redis
  export DATABASE_URL=postgresql://gamepulse:gamepulse@localhost:5432/gamepulse
  npm run db:deploy
  npm run db:seed
  ```

  ## Run in dev

  ```bash
  npm run dev -w @gamepulse/api
  npm run dev -w @gamepulse/worker
  npm run dev -w @gamepulse/dashboard
  ```

  ## Quality gates (run before a PR)

  ```bash
  npm run typecheck --workspaces --if-present
  npm test --workspaces --if-present
  ```

  Integration tests need a live stack:

  ```bash
  docker compose up -d postgres redis
  npm run db:deploy
  RUN_INTEGRATION=1 npm test -w @gamepulse/api
  ```

  ## What’s tested
  - **Unit (Vitest):** SDK batching/offline/retry, insight rules, shared contracts/roles, API key + JWT + analytics util.
  - **Integration (Supertest):** register → project → ingest → overview, gated behind `RUN_INTEGRATION` with a live DB + Redis.

  ## Conventions
  - **TypeScript strict** everywhere.
  - **Wire contracts live once** in `@gamepulse/shared` (Zod) — change shapes there so API, OpenAPI, and SDK stay in sync.
  - **Layering:** routes (HTTP) → services (domain) → Prisma. Keep SQL out of route handlers.
  - **DB changes** via Prisma migrations; new analytical indexes lead with `(projectId, timestamp)`.
  - **Commits:** Conventional Commits (`feat(api): …`, `fix(worker): …`, `docs: …`).
  - Pure functions (e.g. insight rules) are unit-tested without a database.

  See [`CONTRIBUTING.md`](https://github.com/devoidinity/GamePulse/blob/main/CONTRIBUTING.md).
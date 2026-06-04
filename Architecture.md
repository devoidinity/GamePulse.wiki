# Architecture

  GamePulse separates a **cheap write path** (ingestion) from a **cheap read path** (analytics), so each scales independently.

  ```
                  +------------------+         +------------------+
    Game / SDK -->|  API (Fastify)   |  enqueue|  Redis / BullMQ  |
                  |  validate + 202  |-------->|  ingest queue    |
                  +--------+---------+         +---------+--------+
                           | query                       | consume
                           v                             v
                  +------------------+         +------------------+
     Dashboard -->|  PostgreSQL      |<--------|  Worker          |
     (Next.js)    |  events (JSONB)  | upsert  |  persist + rollup|
                  |  + aggregates    |         |  nightly analyzer|
                  +------------------+         +------------------+
  ```

  ## Components

  - **API (`apps/api`)** — Fastify. Validates ingestion with Zod and returns `202` after enqueuing to BullMQ (no DB write on the hot
  path). Serves auth + analytics queries + OpenAPI.
  - **Worker (`apps/worker`)** — BullMQ consumers. Persists each batch with set-based operations, maintains the `PlayerDay`
  aggregate, and runs a nightly job that recomputes rollups and generates insights.
  - **Dashboard (`apps/dashboard`)** — Next.js App Router SPA, TanStack Query + Recharts.
  - **Shared (`packages/shared`)** — the single source of truth: Prisma schema/client and the Zod wire contracts used by **both** the
  API and the SDK.
  - **SDK (`packages/sdk-js`)** — batching, offline queue, retry/backoff.

  ## Key design decisions

  - **Ingestion is write-cheap.** `POST /events` only validates + enqueues. All heavy work (player/session upsert, event insert,
  aggregation) happens in the worker. Throughput is bounded by Redis, not Postgres write contention.
  - **Reads are pre-aggregated.** `PlayerDay` (one row per active player per day) makes DAU and retention `O(active-days)` instead of
  `O(events)`. `DailyRollup` powers the Overview without scanning raw events.
  - **One contract, no drift.** The SDK and API import the same Zod schemas from `@gamepulse/shared`, which also generate the OpenAPI
  spec.
  - **Index-aligned reads.** Every analytical query leads with `(projectId, timestamp)`; indexes match.
  - **Idempotency at two levels.** Batch-level via an `Idempotency-Key` header (unique constraint) and event-level via per-event
  `idempotencyKey`, so retries never double-insert.

  ## Request lifecycle (ingestion)

  1. SDK batches events and `POST`s them with `x-api-key`.
  2. API authenticates the key (prefix-indexed lookup + SHA-256 verify), validates the batch, optionally dedupes by
  `Idempotency-Key`, enqueues an `IngestJobData` job, returns `202`.
  3. Worker consumes the job: upserts players, upserts sessions (start/end shape the window), `createMany` events, upserts
  `PlayerDay`.
  4. Dashboard queries hit pre-aggregated tables + indexed raw events.

  See [[Database and Scaling]] for the schema and partitioning strategy.
# Database and Scaling

  Prisma + PostgreSQL. Designed for 100M+ events.

  ## Core models
  - **Organization / User / Membership** — multi-tenant identity + RBAC.
  - **Project / ApiKey** — a project = a game; keys stored hashed.
  - **Player** — `(projectId, externalPlayerId)` unique; `firstSeenAt` drives cohorts.
  - **Session** — `(projectId, externalId)` unique; start/end shape duration.
  - **Event** — `projectId, playerId, sessionId?, eventName, properties (JSONB), timestamp`.
  - **IdempotencyKey** — `(projectId, key)` unique; batch + event dedupe.
  - **PlayerDay** — one row per active player per day (DAU + retention backbone).
  - **DailyRollup** — one row per project/day (Overview series, maintained nightly).
  - **Funnel / Insight** — saved funnels; insights upserted by `(projectId, fingerprint)`.

  ## Indexing strategy
  Every hot read path leads with `(projectId, timestamp)`. Events carry three composite indexes:
  - `(projectId, timestamp)`
  - `(projectId, eventName, timestamp)`
  - `(projectId, playerId, timestamp)`

  Aggregates are indexed on `(projectId, date)`.

  ## Why pre-aggregation
  - **DAU/WAU/MAU & retention** read `PlayerDay` (distinct players per day) — `O(active-days)`, not `O(events)`.
  - **Overview series** reads `DailyRollup` — no raw-event scans.
  - **Percentiles & cohort day-diffs** run as parameterized raw SQL (`PERCENTILE_CONT`, JSONB extraction) where the ORM would be
  slow.

  ## Event partitioning (100M+)
  The Prisma model keeps `events` flat for portability. At scale, convert it to a **native monthly range-partitioned** table on
  `timestamp` — see `packages/shared/prisma/partitioning.sql`. Because all indexes already lead with `(projectId, timestamp)`,
  monthly pruning aligns naturally. The conversion is a one-time, manual maintenance task (create partitioned twin → backfill →
  swap), ideally automated with `pg_partman`.
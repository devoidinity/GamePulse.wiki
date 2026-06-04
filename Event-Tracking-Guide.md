# Event Tracking Guide

  GamePulse stores arbitrary events (`eventName` + JSONB `properties`), but it understands a set of **conventional events** natively
  — send these to unlock the game-specific dashboards.

  ## Event shape

  ```json
  {
    "eventName": "ore_mined",
    "playerId": "player-123",
    "sessionId": "session-456",
    "timestamp": "2026-01-01T12:00:00Z",
    "properties": { "amount": 25 }
  }
  ```

  - `eventName` — `^[a-zA-Z0-9_.:-]+$`, ≤ 128 chars.
  - `playerId` — your stable external player id (required).
  - `sessionId` — optional; ties events to a session.
  - `timestamp` — optional ISO-8601; the server stamps `now()` if absent.
  - `properties` — flat object of `string | number | boolean | null` (no nested objects/arrays).
  - `idempotencyKey` — optional; de-duplicates a single event across retries.

  ## Conventional events

  | Event | Required properties | Powers |
  | ----- | ------------------- | ------ |
  | `session_start` / `session_end` | (send with `sessionId`) | Sessions, avg duration |
  | `level_started` | `level` (int) | Progression: reached |
  | `level_completed` | `level` (int) | Progression: completed, drop-off |
  | `currency_earned` | `currency`, `amount`, `source` | Economy sources, balances |
  | `currency_spent` | `currency`, `amount`, `sink` | Economy sinks, balances |
  | `generator_bought` | `generator` | Idle generator adoption |
  | `upgrade_bought` | `upgrade` | Upgrade adoption / balance |
  | `item_used` | `item` | Item usage |

  ### Examples

  ```ts
  telemetry.track("level_started", { level: 8 });
  telemetry.track("level_completed", { level: 8 });

  telemetry.track("currency_earned", { currency: "gold", amount: 500, source: "quest" });
  telemetry.track("currency_spent",  { currency: "gold", amount: 300, sink: "upgrade" });

  telemetry.track("generator_bought", { generator: "drill_mk2" });
  telemetry.track("upgrade_bought",   { upgrade: "drill_speed", cost: 100 });
  ```

  ## Conventions & tips

  - **Levels are integers** in `properties.level`. Send both `level_started` and `level_completed` for accurate drop-off; if you only
  send `level_completed`, drop-off is derived from the previous level’s completions.
  - **Currencies are lowercase strings** (`gold`, `gems`). Always include `amount` and a `source`/`sink` so the sources/sinks
  breakdown is meaningful.
  - **Use one `currency` value per economy.** Balances are computed per currency as `Σ earned − Σ spent` per player.
  - **Sessions:** send `session_start` and `session_end` with the same `sessionId` to record duration; otherwise the session window
  is inferred from the first/last event in a batch.

  ## Batch ingestion

  Send up to **500 events** per request:

  ```json
  { "events": [ { "eventName": "ore_mined", "playerId": "p1", "properties": { "amount": 10 } } ] }
  ```

  Add an `Idempotency-Key` header to make HTTP retries safe at the batch level.

  See [[Analytics Explained]] for how these events become metrics, and [[SDK Guide]] for the client.
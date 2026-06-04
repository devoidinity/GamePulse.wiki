# SDK Guide

  `@gamepulse/sdk-js` — telemetry client for **browsers and Node.js**. Batching, offline queue, retry/backoff. Zero runtime
  dependencies. Dual ESM/CJS build.

  ## Install

  ```bash
  npm install @gamepulse/sdk-js
  ```

  ## Usage

  ```ts
  import { GamePulse } from "@gamepulse/sdk-js";

  const telemetry = new GamePulse({
    apiKey: "gp_live_xxx",
    endpoint: "https://telemetry.example.com",
    playerId: "player-123", // optional; auto-generated + persisted if omitted
  });

  telemetry.track("ore_mined", { amount: 10 });
  telemetry.track("upgrade_bought", { upgrade: "drill_speed", cost: 100 });

  telemetry.setPlayer("user-42"); // after login
  await telemetry.shutdown();      // flush before process exit (Node)
  ```

  ## Options

  | Option | Default | Description |
  | ------ | ------- | ----------- |
  | `apiKey` | — | Project API key (required) |
  | `endpoint` | — | API base URL (required) |
  | `playerId` | anon id | Stable player id |
  | `sessionId` | — | Current session id |
  | `flushAt` | `20` | Flush when this many events are queued |
  | `flushIntervalMs` | `10000` | Periodic flush interval (0 disables) |
  | `maxQueueSize` | `1000` | Offline queue cap (oldest dropped past this) |
  | `maxRetries` | `5` | Backoff retries per batch |
  | `fetchImpl` | global | Inject a `fetch` (tests / non-global envs) |
  | `storage` | auto | Inject a `localStorage`-like store |
  | `debug` | `false` | Log debug output |

  ## Behavior

  - **Batching** — events flush at `flushAt`, on the interval timer, on `flush()`, and on page unload (browser, via `keepalive`).
  - **Offline queue** — persisted to `localStorage` (browser) or memory (Node). Survives reloads and drains when connectivity
  returns.
  - **Retries** — network errors, `429`, and `5xx` retry with exponential backoff; other `4xx` are dropped to avoid poison loops.

  ## Methods

  - `track(eventName, properties?, opts?)` — `opts`: `{ playerId?, sessionId?, timestamp?, idempotencyKey? }`
  - `setPlayer(playerId)` / `setSession(sessionId)`
  - `flush(): Promise<void>` — send everything queued
  - `shutdown(): Promise<void>` — flush and stop timers

  ## Future SDKs
  The ingestion endpoint is contract-first. A **Unity** or **Godot** SDK only needs to `POST /api/v1/events` with the `x-api-key`
  header and the batch body — mirror the batching/offline/retry behavior of the JS SDK. See [[Event Tracking Guide]].
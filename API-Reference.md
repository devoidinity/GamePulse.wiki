# API Reference

  Base path: `/api/v1`. Interactive docs (OpenAPI 3): **http://localhost:4000/docs** (raw spec at `/docs/json`).

  ## Authentication
  - **Ingestion** uses the project **API key**: header `x-api-key: gp_live_…`.
  - **Everything else** uses a **user JWT**: header `Authorization: Bearer <accessToken>`.

  Access tokens are short-lived (default 15 min); use the refresh token to rotate.

  ## Roles (RBAC)
  `OWNER` > `ADMIN` > `ANALYST` > `READONLY`. Analytics reads require `READONLY`+, creating funnels / changing insights requires
  `ANALYST`+, project management requires `ADMIN`+.

  ## Health
  | Method | Path | Purpose |
  | ------ | ---- | ------- |
  | GET | `/health` | Liveness (no deps) |
  | GET | `/ready` | Readiness (DB + Redis) |

  ## Auth
  | Method | Path | Body |
  | ------ | ---- | ---- |
  | POST | `/api/v1/auth/register` | `email, password, organizationName, name?` |
  | POST | `/api/v1/auth/login` | `email, password` |
  | POST | `/api/v1/auth/refresh` | `refreshToken` |
  | POST | `/api/v1/auth/logout` | `refreshToken` |
  | GET | `/api/v1/auth/me` | — (JWT) |

  Auth responses return `{ accessToken, refreshToken, expiresIn }`.

  ## Projects
  | Method | Path | Notes |
  | ------ | ---- | ----- |
  | GET | `/api/v1/projects` | List projects in your orgs |
  | POST | `/api/v1/projects` | `{ organizationId, name }` → returns `apiKey` **once** |
  | POST | `/api/v1/projects/:projectId/rotate-key` | New key, revokes old |

  ## Ingestion & data
  | Method | Path | Auth | Notes |
  | ------ | ---- | ---- | ----- |
  | POST | `/api/v1/events` | apiKey | Batch ingest, returns `202`; `Idempotency-Key` header optional |
  | GET | `/api/v1/events` | JWT | Query events; `projectId, eventName?, playerId?, from?, to?, cursor?, limit?` |
  | GET | `/api/v1/players` | JWT | Cursor-paginated players |

  ## Analytics (all require `projectId`)
  | Method | Path | Key query params |
  | ------ | ---- | ---------------- |
  | GET | `/api/v1/overview` | `from?, to?` |
  | GET | `/api/v1/retention` | `from?, to?` |
  | GET | `/api/v1/funnels` | `steps=a,b,c` **or** `funnelId`, `from?, to?` |
  | POST | `/api/v1/funnels` | `{ projectId, name, steps[] }` (ANALYST+) |
  | GET | `/api/v1/progression` | `eventName?=level_completed`, `levelProperty?=level` |
  | GET | `/api/v1/economy` | `currency?, from?, to?` |
  | GET | `/api/v1/idle` | `from?, to?` |
  | GET | `/api/v1/insights` | `status?` |
  | PATCH | `/api/v1/insights/:id` | `{ projectId, status }` (ANALYST+) |

  ## Error envelope
  All errors share one shape:

  ```json
  { "error": { "code": "VALIDATION_ERROR", "message": "…", "details": [] } }
  ```

  Common codes: `VALIDATION_ERROR` (400), `UNAUTHORIZED` (401), `FORBIDDEN` (403), `NOT_FOUND` (404), `CONFLICT` (409),
  `RATE_LIMITED` (429).

  ## Rate limiting
  `POST /events` is rate-limited per API key (default 10,000 / minute), backed by Redis so limits are shared across API replicas.
  Configurable via `INGEST_RATE_LIMIT_MAX` / `INGEST_RATE_LIMIT_WINDOW`.
# Configuration

  All services validate their environment at boot with Zod — a bad config fails fast. See `.env.example` for the full list.

  ## Core
  | Variable | Default | Notes |
  | -------- | ------- | ----- |
  | `DATABASE_URL` | — | PostgreSQL connection string (required) |
  | `REDIS_URL` | — | Redis connection string (required) |
  | `NODE_ENV` | `development` | `development` / `test` / `production` |
  | `LOG_LEVEL` | `info` | pino level |

  ## API
  | Variable | Default | Notes |
  | -------- | ------- | ----- |
  | `API_PORT` / `API_HOST` | `4000` / `0.0.0.0` | bind |
  | `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` | dev placeholders | **change for production** |
  | `JWT_ACCESS_TTL` / `JWT_REFRESH_TTL` | `900` / `1209600` | seconds |
  | `CORS_ORIGIN` | `*` | comma-separated allowlist; **restrict in production** |
  | `INGEST_RATE_LIMIT_MAX` | `10000` | per API key |
  | `INGEST_RATE_LIMIT_WINDOW` | `1 minute` | window |
  | `INGEST_MAX_BATCH` | `500` | max events per request |

  ## Worker
  | Variable | Default | Notes |
  | -------- | ------- | ----- |
  | `INGEST_CONCURRENCY` | `8` | parallel ingest jobs |
  | `ANALYZER_HOUR_UTC` | `3` | nightly balance-analyzer hour |

  ## Dashboard
  | Variable | Default | Notes |
  | -------- | ------- | ----- |
  | `NEXT_PUBLIC_API_URL` | `http://localhost:4000` | **inlined at build time** — see [[Deployment]] |

  ## Production checklist
  - Generate strong JWT secrets: `openssl rand -hex 48`.
  - Restrict `CORS_ORIGIN` to your dashboard origin(s).
  - Terminate TLS at a reverse proxy in front of `api` and `dashboard`.
  - Rebuild the dashboard image with `--build-arg NEXT_PUBLIC_API_URL=https://…` for non-localhost.

  Secrets at rest: API keys are stored as SHA-256 hashes, passwords as bcrypt, refresh tokens are hashed, rotated on use, and
  revocable.
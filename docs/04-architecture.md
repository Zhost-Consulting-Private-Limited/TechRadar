# Architecture

## Guiding constraints

- No Docker, no Kubernetes, no message broker/queue infrastructure — the system must run as a small number of plain OS processes managed by a process manager (PM2, systemd, or a PaaS equivalent).
- SQLite as the datastore for MVP, but every schema/query decision must remain portable to PostgreSQL without a rewrite (see [05-data-model.md](05-data-model.md)).
- Two application languages by design: TypeScript (NestJS + Next.js) for the product surface, Python for scanning/AI work, because that's where the strongest libraries and the team's stated preference both point.

## Components

```
┌───────────────┐        HTTPS        ┌───────────────────────┐
│  Next.js      │◀───────────────────▶│   NestJS API           │
│  Dashboard    │                      │  - Auth (JWT)          │
│  (frontend)   │                      │  - Dependency CRUD     │
└───────────────┘                      │  - ScanResult read API │
                                        │  - Alert dispatch      │
                                        └──────────┬─────────────┘
                                                   │ internal HTTP
                                                   ▼
                                        ┌───────────────────────┐
                                        │ Python Agent Service   │
                                        │ (FastAPI)              │
                                        │  - Scanners:           │
                                        │    npm / PyPI / GitHub │
                                        │    / OpenAPI diff      │
                                        │  - AI classifier +     │
                                        │    summarizer          │
                                        │  - In-process scheduler│
                                        │    (APScheduler)       │
                                        └──────────┬─────────────┘
                                                   │
                                                   ▼
                                        ┌───────────────────────┐
                                        │ SQLite (shared file or │
                                        │ per-service, same      │
                                        │ logical schema)         │
                                        └───────────────────────┘
```

## Component responsibilities

### Next.js dashboard
- Renders dependency list, health status, recent scan results, alert history.
- Talks only to the NestJS API (never directly to the Python service or the database).
- Server-side rendering for the dashboard views; client-side interactivity for registering dependencies and reviewing suggested fixes.

### NestJS API
- Owns authentication, authorization, and all product-facing CRUD (dependencies, users, alert preferences).
- Owns the canonical `Dependency`, `Alert`, and user-facing read models.
- Triggers scans by calling the Python service (either on-demand for "scan now," or the Python scheduler runs independently and NestJS just reads results).
- Sends alert emails (or delegates to a simple transactional email provider).
- This is the only component with public internet exposure beyond the dashboard.

### Python agent service (FastAPI)
- Runs scanners on a schedule (APScheduler, in-process — no external cron dependency needed, though OS cron is an acceptable alternative for the scheduler itself).
- Each scanner type (npm, PyPI, GitHub releases, OpenAPI diff) is an isolated module producing a normalized `ScanResult` record.
- Calls out to an LLM provider (abstracted behind an internal interface — see [09-ai-agent-design.md](09-ai-agent-design.md)) to classify risk and draft summaries/fixes.
- Writes results to the shared datastore; does not itself serve the dashboard.
- Exposes a small internal API (not public) for NestJS to trigger on-demand scans and check agent health.

### Datastore (SQLite → PostgreSQL path)
- MVP: a single SQLite file (or one per service if easier operationally, kept schema-compatible), accessed through an ORM that supports both SQLite and PostgreSQL dialects (Prisma or TypeORM on the Node side, SQLAlchemy on the Python side).
- Migration path: swap the connection string/provider and run migrations against Postgres — no application code changes required if raw SQLite-only SQL features are avoided (no reliance on SQLite-specific functions).

## Communication

- Dashboard ↔ NestJS: HTTPS/REST, JWT-authenticated.
- NestJS ↔ Python agent: internal HTTP (REST), same-host or same-private-network — no queue needed at MVP scale (scan frequency is low: hourly/daily, not real-time).
- No shared in-memory state between NestJS and Python — all coordination goes through the datastore or explicit HTTP calls, so either service can be restarted independently.

## Deployment topology

- **MVP**: both services (NestJS, Python agent) plus the Next.js app run as three OS processes on a single small VM or PaaS instance (e.g. a single Render/Railway/Fly.io box, or a basic VPS), managed by PM2 (Node processes) and a systemd unit or PM2's Python support for the agent. SQLite file lives on that same disk with regular file-level backups.
- **Phase 4-5 scaling**: if scan volume or user count grows enough to need it, the Python agent can move to a small worker pool (still no k8s required — a few extra process instances behind a simple scheduler lock, or a lightweight queue like a Postgres-backed job table, is enough before justifying heavier infra).
- Explicitly deferred: containerization, orchestration, service mesh, managed queue services — none of these are needed at the traffic levels this product will see through Phase 4.

## Why this split (not a monolith)

Python has materially better libraries for HTTP scraping/diffing, package registry clients, and LLM SDK ecosystems. NestJS has materially better structure for auth, RBAC, and CRUD APIs that the frontend team will iterate on quickly. Keeping them as two processes communicating over HTTP is the smallest amount of complexity that lets each side use its best tools, without needing a queue or container orchestration to coordinate them.

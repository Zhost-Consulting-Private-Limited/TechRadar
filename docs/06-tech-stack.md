# Tech Stack

## Constraints given

- NestJS, Next.js, Python required.
- SQLite for MVP, must be easy to port to PostgreSQL.
- No Docker, no Kubernetes, no other heavy infra.

## Stack detail

### Frontend — Next.js
- Framework: Next.js (App Router), TypeScript.
- Data fetching: server components for dashboard reads, client-side calls to NestJS for mutations (register dependency, dismiss alert, etc.).
- Auth: JWT issued by NestJS, stored in an HTTP-only cookie.
- UI: any lightweight component/styling approach (e.g. Tailwind) — not prescribed further, low risk to decide later.

### Backend API — NestJS
- Modules: `AuthModule`, `DependencyModule`, `ScanResultModule` (read-only, populated by the Python service), `AlertModule`.
- ORM: Prisma (preferred) or TypeORM — both support SQLite and PostgreSQL with the same schema definitions and a migration path that's a config change, not a rewrite. Prisma is recommended for its stronger migration tooling and type-safe client generation.
- Auth: JWT (`@nestjs/jwt`) + `bcrypt`/`argon2` for password hashing. No third-party auth provider needed for MVP.
- Validation: `class-validator`/`class-transformer` (standard NestJS pattern) for all DTOs.
- HTTP client to Python service: NestJS's `HttpModule` (axios-based).
- Email sending: any transactional email API (e.g. Resend, Postmark, or SMTP) — pick based on the account/budget the user already has; not a technical constraint.

### Scanning / AI agent service — Python
- Web framework: FastAPI (async, typed, minimal — matches NestJS's DX philosophy).
- Scheduler: APScheduler running in-process (cron-like schedules, no external broker).
- HTTP: `httpx` for outbound calls to npm registry, PyPI JSON API, GitHub API, provider changelog pages.
- Diffing: `deepdiff` (or hand-rolled) for OpenAPI spec structural diffs; plain text diff (`difflib`) for changelog text.
- Package version comparison: `packaging` library (PyPI) and `semver` for npm-style versions.
- LLM integration: abstracted behind a single internal `AISummarizer` interface so the underlying model/provider can change without touching scanner code. Use the latest Claude models (e.g. Claude Sonnet 5) via the Anthropic API for summarization/classification — strong at reading unstructured changelog text and producing structured, reliable output.
- ORM: SQLAlchemy (supports SQLite and PostgreSQL dialects natively) + Alembic for migrations, kept schema-aligned with the Node side's Prisma/TypeORM schema (same tables, one side may own migrations if a single shared DB file is used).

### Database
- MVP: SQLite, single file, WAL mode enabled for better concurrent read/write behavior under the two-service setup.
- Migration target: PostgreSQL — both ORMs chosen above support this natively; migration is a connection string change plus running the ORM's migration tool against the new database with the same migration history replayed.

### Scheduling & background work
- APScheduler (Python, in-process) for periodic scans — interval or cron-style triggers, no external queue.
- If/when scan volume outgrows a single process (Phase 4+), the next step up is a simple database-backed job table (poll-based), still without introducing a message broker or container orchestration.

### Deployment
- No Docker/Kubernetes. Each service runs as a plain OS process:
  - Next.js: `next start` (or a PaaS's native Next.js support).
  - NestJS: compiled to JS, run with Node directly, managed by PM2 or systemd.
  - Python agent: run with `uvicorn`, managed by systemd or PM2 (PM2 supports non-Node processes via its process API).
- Suitable low-effort hosts: a single VPS (e.g. a small cloud VM), or PaaS options that run plain processes without requiring containers (many support "build + start command" deploys directly).

### Why not X

- **Docker/Kubernetes**: explicitly excluded by requirement; also unnecessary at the scan frequencies and user counts expected through Phase 4.
- **A message queue (RabbitMQ/SQS/etc.)**: scan cadence (hourly/daily per dependency) doesn't need real-time task distribution; APScheduler + a single worker process is sufficient until well past MVP.
- **A separate search/analytics database**: not needed until dashboard query patterns demand it (Phase 5 territory at the earliest).

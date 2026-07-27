# Deployment

## Constraint

No Docker, no Kubernetes. Deployment must be achievable with plain OS processes and a process manager.

## MVP deployment topology

- **Single host** (a small VPS, or a PaaS that runs native build/start commands without requiring a container image — many PaaS options support this directly).
- Three long-running processes:
  1. Next.js (`next start`, or the PaaS's native Next.js runtime).
  2. NestJS API (compiled JS run via `node dist/main.js`).
  3. Python agent service (`uvicorn app:app`).
- Process management: PM2 for the Node processes (auto-restart on crash, log rotation); the Python process managed either by PM2 (it supports arbitrary interpreters) or a systemd unit if the host is a plain Linux VPS.
- SQLite database file stored on local disk with a defined backup job (see below).

## Configuration

- All secrets/config (LLM API key, email provider key, JWT secret, DB file path, internal API shared secret) via environment variables, loaded through a `.env` file per service in development and the host's native environment-variable mechanism in production — never committed to the repo.
- One `.env.example` per service documenting required variables without real values.

## Scheduling

- APScheduler runs in-process inside the Python agent service — no separate cron infrastructure needed. If the host also offers native cron (most VPS/Linux hosts do), it's a viable fallback/alternative for triggering scan cycles, but in-process scheduling is simpler to reason about and keeps the "system" self-contained to two deployable services.

## Backups

- SQLite file backed up on a schedule (e.g. nightly) via a simple file copy to off-host storage (any object storage bucket, or even a separate host) — this is a single `cp`/upload command in a cron job, no specialized backup tooling required at this scale.
- Test the restore path at least once before relying on it — a backup that's never been restored is unverified.

## Zero-downtime-ish deploys (best effort, MVP scale)

- PM2 supports graceful reload for Node processes; the Python service can accept a brief restart window given scan cycles are not real-time-sensitive (a few minutes of scheduler downtime during a deploy is acceptable at MVP scale).
- No blue/green or rolling deployment infrastructure needed yet — that's a Phase 5+ concern once uptime SLAs matter commercially.

## Scaling path (deferred, not needed for MVP/Phase 2-3)

- If scan volume or dashboard traffic grows enough to need more than one host: move the Python agent's scheduled work to a small pool of worker processes coordinated via a simple database-backed job table (claim-a-row pattern), and put the Next.js/NestJS pair behind a basic load balancer if the PaaS/host supports it natively.
- Containerization/orchestration is only reconsidered if the team's own operational burden (not raw scale) makes it worthwhile — it is not a default destination for this project.

## PostgreSQL migration (Phase 5)

- Stand up a managed PostgreSQL instance (a managed service is fine — this is a stateful database, unlike the stateless application processes, so managed hosting is worth the small added complexity here).
- Run the ORM's migration history against the new database, cut over the connection string, verify against a copy of production data before final cutover, keep the SQLite file as a cold backup for a defined retention window after cutover.

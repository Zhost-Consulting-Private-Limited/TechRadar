# Contributing

> Placeholder — this doc should be filled in once the actual repository structure exists (Phase 1 build start). Captured here now so the documentation set is complete from day one.

## Expected repo layout (proposed)

```
/
├── apps/
│   ├── web/          # Next.js dashboard
│   └── api/           # NestJS backend
├── services/
│   └── agent/         # Python FastAPI scanning/AI service
├── docs/              # This documentation set
└── README.md
```

A monorepo layout is recommended (even without Docker/K8s) so the NestJS↔Python API contract and shared data model stay easy to keep in sync during early development. A tool like Turborepo/pnpm workspaces can manage the two TypeScript apps; the Python service lives alongside as its own directory with its own dependency management (e.g. `uv` or `poetry`).

## Development setup (to be finalized in Phase 1)

- Node version and package manager pinned via `.nvmrc`/`package.json` engines field.
- Python version pinned via `pyproject.toml`.
- `.env.example` per service (`apps/api`, `services/agent`) documenting required environment variables — see [11-security.md](11-security.md) for what belongs there.
- Local dev: run all three processes directly (no Docker) — `npm run dev` for web/api, `uvicorn` for the agent — a root-level script can start all three together for convenience.

## Conventions

- Commit messages: conventional style (`feat:`, `fix:`, `docs:`, `chore:`) to keep history scannable as the project grows.
- Branching: short-lived feature branches off `main`, PR review required before merge.
- Schema changes: always via an ORM migration file (Prisma Migrate / Alembic), never a manually edited SQLite file in a shared environment.
- Documentation: when a decision recorded in `docs/` changes (e.g. a scope change, a new phase deliverable), update the relevant doc in the same PR that makes the change — treat `docs/` as living, not historical.

## How to propose a change to scope or architecture

Open a PR modifying the relevant doc in `docs/` (e.g. [03-product-scope.md](03-product-scope.md), [04-architecture.md](04-architecture.md)) with the reasoning in the PR description, rather than discussing scope changes only in chat/issues — keeps the documentation set authoritative.

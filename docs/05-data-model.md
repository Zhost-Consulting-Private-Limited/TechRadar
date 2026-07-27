# Data Model

## Design principles

- Every table has a surrogate integer/UUID primary key and explicit foreign keys — no reliance on SQLite-only features (no `ROWID` tricks, no dynamic typing shortcuts) so a Postgres migration is a connection-string and migration-provider change, not a schema rewrite.
- Timestamps stored as UTC ISO-8601 strings or epoch integers (both portable); avoid SQLite's date functions in application logic — do date math in the ORM/application layer.
- Use an ORM migration tool from day one (Prisma Migrate or TypeORM migrations on the Node side; Alembic if the Python side owns any tables directly) so schema evolution is scripted, not manual.

## Entities

### User
*(MVP: effectively single-tenant, but modeled for future multi-tenancy)*

| Field | Type | Notes |
|---|---|---|
| id | UUID/int PK | |
| email | string, unique | |
| password_hash | string | bcrypt/argon2 |
| created_at | datetime | |
| org_id | FK → Organization, nullable in MVP | added meaningfully in Phase 5 |

### Organization *(introduced in Phase 5, modeled as a stub earlier so the FK exists)*

| Field | Type | Notes |
|---|---|---|
| id | UUID/int PK | |
| name | string | |
| plan | string | free/pro/enterprise — Phase 5 |
| created_at | datetime | |

### Dependency

| Field | Type | Notes |
|---|---|---|
| id | UUID/int PK | |
| owner_id | FK → User (or Organization in Phase 5) | |
| name | string | e.g. `stripe`, `lodash`, `express` |
| type | enum | `npm`, `pypi`, `api` |
| source_url | string | changelog URL, GitHub repo, or OpenAPI spec URL |
| current_version | string, nullable | applies to package types |
| last_scanned_at | datetime, nullable | |
| created_at | datetime | |

### ScanResult

| Field | Type | Notes |
|---|---|---|
| id | UUID/int PK | |
| dependency_id | FK → Dependency | |
| previous_version | string, nullable | |
| new_version | string, nullable | |
| raw_diff | text | raw changelog text or structured OpenAPI diff (JSON stored as text) |
| ai_summary | text | plain-language summary |
| risk_level | enum | `breaking`, `deprecation`, `minor`, `patch`, `security` |
| confidence_score | float | 0.0–1.0 |
| created_at | datetime | |

### SuggestedFix

| Field | Type | Notes |
|---|---|---|
| id | UUID/int PK | |
| scan_result_id | FK → ScanResult | |
| description | text | human-readable suggestion (MVP) |
| diff_patch | text, nullable | actual code patch (Phase 3+) |
| status | enum | `pending`, `applied`, `dismissed` |
| created_at | datetime | |

### Alert

| Field | Type | Notes |
|---|---|---|
| id | UUID/int PK | |
| scan_result_id | FK → ScanResult | |
| user_id | FK → User | |
| channel | enum | `email` (MVP), `slack`/`webhook` (Phase 2+) |
| sent_at | datetime, nullable | |
| status | enum | `pending`, `sent`, `failed` |

## Relationships

```
User (1) ──▶ (N) Dependency ──▶ (N) ScanResult ──▶ (0..1) SuggestedFix
                                          │
                                          └──▶ (N) Alert
```

## SQLite → PostgreSQL migration notes

- Enum fields: represent as `TEXT` with an application-level enum/check constraint in SQLite; map to native Postgres `ENUM` or a `CHECK` constraint at migration time — the ORM migration script handles this, not application code.
- UUID generation: generate UUIDs in the application layer (not relying on a DB-native function) so behavior is identical on both databases.
- JSON fields (e.g. structured OpenAPI diffs inside `raw_diff`): store as `TEXT` in SQLite, migrate to native `JSONB` in Postgres for queryability — plan this as a deliberate Phase 5 migration step, not a day-one requirement.
- Concurrency: SQLite's single-writer limitation is a known ceiling; this is the primary functional trigger for the Postgres migration in Phase 5, not a performance nice-to-have.

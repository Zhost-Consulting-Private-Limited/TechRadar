# API Specification

Two API surfaces exist: the **public API** (NestJS, used by the Next.js dashboard and any future external integration) and the **internal API** (Python agent service, called only by NestJS, never exposed publicly).

## Public API (NestJS)

Base path: `/api/v1`. All endpoints except `/auth/*` require a valid JWT (HTTP-only cookie or `Authorization: Bearer` header).

### Auth

| Method | Path | Description |
|---|---|---|
| POST | `/auth/register` | Create a user account |
| POST | `/auth/login` | Authenticate, returns JWT |
| POST | `/auth/logout` | Invalidate session |

### Dependencies

| Method | Path | Description |
|---|---|---|
| GET | `/dependencies` | List all dependencies for the current user |
| POST | `/dependencies` | Register a single dependency (`name`, `type`, `source_url`) |
| POST | `/dependencies/import` | Bulk import from an uploaded/pasted `package.json` or `requirements.txt` |
| GET | `/dependencies/:id` | Get a single dependency with its latest scan status |
| DELETE | `/dependencies/:id` | Remove a dependency from tracking |
| POST | `/dependencies/:id/scan` | Trigger an on-demand scan (proxies to the Python agent's internal API) |

### Scan results

| Method | Path | Description |
|---|---|---|
| GET | `/dependencies/:id/scan-results` | List scan result history for a dependency |
| GET | `/scan-results/:id` | Get a single scan result (raw diff, AI summary, risk level, confidence) |

### Suggested fixes (Phase 2+)

| Method | Path | Description |
|---|---|---|
| GET | `/scan-results/:id/suggested-fix` | Get the suggested fix for a scan result, if one was generated |
| PATCH | `/suggested-fixes/:id` | Update status (`applied`/`dismissed`) |

### Alerts

| Method | Path | Description |
|---|---|---|
| GET | `/alerts` | List alerts for the current user |
| PATCH | `/alerts/:id` | Acknowledge/dismiss an alert |
| GET | `/alerts/preferences` | Get current alert threshold/channel preferences |
| PUT | `/alerts/preferences` | Update alert threshold (e.g. minimum risk level) and channels |

## Internal API (Python agent service, FastAPI)

Base path: `/internal`. Not exposed to the public internet — reachable only from the NestJS host (bind to localhost/private network, or protect with a shared internal secret header at minimum).

| Method | Path | Description |
|---|---|---|
| POST | `/internal/scan/:dependency_id` | Run a scan for one dependency immediately, return the resulting `ScanResult` (or "unchanged") |
| POST | `/internal/scan/all` | Trigger a scan pass across all dependencies (used for manual "scan everything now") |
| GET | `/internal/health` | Health check — scheduler status, last successful scan cycle timestamp |

## Notes

- The internal API deliberately mirrors as little REST ceremony as needed — it's a private control surface, not a product-facing contract, so it can evolve faster than the public API.
- All public endpoints follow standard REST conventions and return consistent error shapes (`{ "error": { "code": ..., "message": ... } }`) so the Next.js frontend has one error-handling path.
- Rate limiting and request validation (`class-validator` DTOs) apply to all public endpoints from day one, even pre-multi-tenant, since dependency registration involves outbound calls (e.g. scan-now) that could be abused.

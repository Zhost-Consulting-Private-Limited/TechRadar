# Security

## Authentication & authorization

- JWT-based auth issued by NestJS (`@nestjs/jwt`), stored in an HTTP-only, `Secure`, `SameSite=Strict` cookie — never in `localStorage`.
- Passwords hashed with argon2 or bcrypt; never logged, never stored in plaintext anywhere (including error logs/stack traces).
- MVP is single-tenant per account (no cross-user data access paths to worry about yet); design the query layer so every dependency/scan-result read is scoped by `owner_id` regardless, so multi-tenancy in Phase 5 doesn't require retrofitting access checks.

## Secrets handling

- LLM provider API key (Anthropic) and any transactional email provider key live in environment variables, never committed to the repository, never logged.
- If a user connects a GitHub repository (Phase 3), the GitHub App installation token is scoped to the minimum permissions needed (read code, create PRs) and stored encrypted at rest, not in plaintext in SQLite/Postgres.
- Internal API calls between NestJS and the Python agent are protected by a shared secret header at minimum, even though both run on a private network — defense in depth against local misconfiguration.

## Third-party data handling

- The platform reads *public* signal sources (package registries, public changelogs, public OpenAPI specs) for the core MVP loop — no user secrets are required to scan npm/PyPI/public API changelogs.
- When repo access is introduced (Phase 3), only the minimum GitHub App scopes are requested (contents: read, pull requests: write) — never broad admin/org-level scopes.
- No user code is sent to the LLM provider until Phase 3, and even then only the specific snippets relevant to drafting a suggested patch, not the full repository.

## Data retention

- Scan results and raw diffs are retained indefinitely by default (they're small, and history has product value — trend of a dependency's change frequency), but the user can delete a dependency and its history at any time (`DELETE /dependencies/:id` cascades).
- No sensitive personal data is collected beyond account email/auth credentials in MVP — this keeps the initial compliance surface small.

## Application-level protections

- Standard OWASP-relevant practices: parameterized queries via the ORM (no raw string-interpolated SQL), input validation on every DTO (`class-validator`), output encoding handled by React/Next.js by default (avoid `dangerouslySetInnerHTML` for any AI-generated summary text — always render as plain text/escaped markdown, since AI output is untrusted input from the frontend's perspective).
- Rate limiting on public endpoints, particularly `/dependencies/:id/scan` (on-demand scan triggers should not allow a user to hammer external registries or the LLM API).
- CORS restricted to the known Next.js origin(s).

## Operational security (MVP, no Docker/K8s)

- Since services run as plain OS processes on a single host, keep the host's exposed surface minimal: only the Next.js/NestJS public ports open; the Python agent's internal API bound to localhost or a private network interface, not the public internet.
- Regular OS and dependency (yes, this product's *own* dependencies) patching — dogfood the product's own concern on itself once it exists.
- SQLite file permissions restricted to the service user; regular encrypted backups (see [13-deployment.md](13-deployment.md)).

## Phase 5 additions

- SSO (SAML/OIDC) for enterprise buyers.
- Per-organization data isolation audits as multi-tenancy is introduced.
- Formal security review / pen test before any enterprise sales motion, once there's revenue to justify it.

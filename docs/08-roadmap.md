# Roadmap: MVP to SaaS

## Phase 0 — Spec (1-2 weeks)

**Goal**: de-risk the build before writing product code.

- Finalize data model ([05-data-model.md](05-data-model.md)).
- Pick 5-10 pilot dependencies to validate scanners against (e.g. a couple of npm packages with active changelogs, Stripe, Twilio, OpenAI).
- Design and test the AI classification/summarization prompt against real changelog samples from the pilot list ([09-ai-agent-design.md](09-ai-agent-design.md)).
- **Exit criteria**: a documented prompt + a handful of manually verified example outputs (input changelog → expected risk level + summary) that look good enough to build the pipeline around.

## Phase 1 — MVP (4-6 weeks)

**Goal**: the full detect → summarize → alert loop works end-to-end for packages and manually-registered APIs.

- NestJS: auth, `Dependency` CRUD, `ScanResult` read API, alert dispatch.
- Next.js: registration flow, dashboard, alert history.
- Python: npm + PyPI scanners, GitHub release/changelog fetch, AI summarizer/classifier, APScheduler wiring.
- SQLite schema + migrations in place on both sides.
- Email alerting.
- **Exit criteria**: matches [07-mvp-spec.md](07-mvp-spec.md) acceptance criteria; running continuously against the pilot dependency list for at least one full scan cycle without manual intervention.

## Phase 2 — API/OpenAPI coverage (3-4 weeks)

**Goal**: cover third-party API changes properly, not just packages.

- OpenAPI/Swagger spec diffing (structural: added/removed/changed fields, params, response codes).
- Changelog scraping/RSS ingestion for a curated list of major providers.
- Improved AI risk scoring with confidence thresholds tuned from Phase 1 alert-feedback data.
- Slack/webhook alert channels alongside email.
- **Exit criteria**: at least 3 API dependencies from the pilot list are tracked via spec diffing (not just changelog text), with alert precision measured and acceptable.

## Phase 3 — AI patch drafting + PR automation (4-6 weeks)

**Goal**: reduce the manual work of *acting* on a detected change, without removing the human from the loop.

- Connect a user's repository (read + PR-create scoped GitHub App permissions).
- AI drafts an actual code patch (not just a text description) based on the diff and the relevant code found in the connected repo.
- Automated PR creation with the suggested patch and a plain-language description; CI (the user's existing pipeline) runs as normal on the PR.
- Human review/merge required — no auto-merge, ever (see [15-risks.md](15-risks.md)).
- **Exit criteria**: at least one real, correct, mergeable PR generated automatically from a genuine upstream change during the pilot.

## Phase 4 — Live contract drift monitoring (ongoing effort, ~6-8 weeks initial)

**Goal**: catch changes that were never announced anywhere.

- Synthetic/shadow calls against tracked APIs on a schedule, diffing actual responses against previously observed schemas.
- Schema drift detection independent of vendor changelogs.
- At this point, scan volume may justify moving from a single Python process to a small worker pool — still no container orchestration required, a simple database-backed job table is sufficient.
- **Exit criteria**: at least one real drift detected that had no corresponding public changelog entry.

## Phase 5 — Multi-tenant SaaS

**Goal**: turn a working single-tenant tool into a sellable product.

- Migrate SQLite → PostgreSQL (schema and ORM already designed for this — see [05-data-model.md](05-data-model.md)).
- Multi-tenant data model: organizations, teams, roles/permissions.
- Billing/subscription management (see [14-business-model.md](14-business-model.md)).
- SSO for enterprise buyers.
- Production-grade observability of the platform itself (logging, error tracking, uptime monitoring) — note this is monitoring *the product*, distinct from the product's own function of monitoring *dependencies*.
- **Exit criteria**: first paying multi-seat customer onboarded without manual intervention from the founding team.

## Sequencing notes

- Phases 1-2 should be validated against real pilot users before starting Phase 3 — automated PR generation is high-trust-cost if the underlying detection/summarization isn't already earning trust.
- Phase 4 (live contract testing) is technically the most valuable long-term differentiator but is sequenced after Phase 3 deliberately: it requires more infrastructure maturity and is less urgent than getting the core detect-and-alert loop trusted first.
- Phase 5 should not start until there's a validated reason to believe multiple paying customers want this — don't build multi-tenancy speculatively.

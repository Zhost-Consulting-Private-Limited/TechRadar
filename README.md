# TechRadar

> A platform that watches your app's third-party dependencies (packages and external APIs), detects when providers change something, and helps your team adapt before it breaks production.
>
> Built by [Zhost Consulting Private Limited](https://github.com/Zhost-Consulting-Private-Limited).

## Table of contents

- [Problem statement](#problem-statement)
- [Definitions](#definitions)
- [Product scope](#product-scope)
- [How it works](#how-it-works)
- [MVP definition](#mvp-definition)
- [Tech stack](#tech-stack)
- [Architecture snapshot](#architecture-snapshot)
- [Roadmap snapshot](#roadmap-snapshot)
- [Documentation index](#documentation-index)
- [Repository](#repository)
- [Status](#status)

## Problem statement

Every application — backend, frontend, or mobile — is built on top of third-party dependencies: open-source packages (npm, PyPI, etc.) and external APIs/SDKs (payments, messaging, auth, AI providers, cloud services). These dependencies change on their own schedule, not the consuming team's:

- A package ships a breaking major version.
- An API provider deprecates an endpoint, changes a response shape, or rotates an auth mechanism.
- A changelog entry nobody read quietly changes default behavior.

Teams typically find out **after** production breaks — an error spike, a failed payment, a silent data mismatch — because nobody was watching the provider's side of the contract. The fix costs far more in an incident than it would have as a scheduled code change, and the same failure mode repeats across every team that depends on the same providers.

There is no widely adopted, affordable system that continuously watches "the things my app depends on that I don't control" and tells a team, in plain language and before deployment, *"this changed, here's the risk, here's what to do about it."*

See [docs/01-problem-statement.md](docs/01-problem-statement.md) for the expanded version (impact, root causes, why now, existing alternatives and their gaps).

## Definitions

| Term | Meaning |
|---|---|
| **Dependency** | Anything external to the team's own codebase that the application relies on to function: a package/library, or a third-party API/SDK. |
| **Provider** | The maintainer/vendor of a dependency (e.g. Stripe, an npm package author). |
| **Signal source** | Where change information comes from for a given dependency: registry metadata, changelog, GitHub releases, or an OpenAPI/Swagger spec. |
| **Scan** | A single check of a dependency's signal source(s) for changes since the last known state. |
| **Diff** | The structured difference between two scans of the same dependency (old version/spec vs. new). |
| **Risk level** | AI-assigned classification of a diff: `breaking`, `deprecation`, `minor`, `patch`, or `security`. |
| **Suggested fix** | AI-drafted description (and, later, code patch) describing how to adapt the team's code to a detected change. |
| **Agent** | The Python service component that performs scans, diffing, and AI classification/drafting. |
| **Contract drift** | A change in an API's real behavior that was never announced in a changelog — detected only by observing live/synthetic traffic (Phase 4+). |

Full glossary: [docs/02-glossary.md](docs/02-glossary.md)

## Product scope

**In scope (eventually):**
1. Package/library dependency tracking (npm, PyPI first) — version and changelog monitoring.
2. Third-party API/SDK dependency tracking — changelog and OpenAPI/Swagger spec diffing.
3. Live contract drift detection — synthetic calls diffed against expected schema (post-MVP).
4. AI-generated human-readable risk summaries and code-adaptation suggestions.
5. Human-reviewed automated pull requests for suggested fixes (post-MVP).

**Out of scope (for the foreseeable roadmap):**
- Fully autonomous auto-merge/auto-deploy of fixes without human review.
- Being a general-purpose APM/observability tool — this product watches *providers*, not the user's own infrastructure.
- Supporting every possible ecosystem on day one — MVP targets npm + PyPI + a small set of well-known APIs.

Full detail, including phase-by-phase in/out-of-scope tables and target users: [docs/03-product-scope.md](docs/03-product-scope.md)

## How it works

```
Register dependency ──▶ Identify signal source(s) ──▶ Scheduled scan
                                                              │
                                                              ▼
                                          Diff against last known state
                                                              │
                                                              ▼
                              AI classifies risk: breaking / deprecation / minor / patch / security
                                                              │
                                                              ▼
                  AI drafts: plain-language summary + suggested code fix (description, later a real patch)
                                                              │
                                                              ▼
                          Notify (dashboard / email) + optional PR for human review
```

## MVP definition

Register dependencies (npm/PyPI packages, or a manual entry with a changelog/OpenAPI URL), have the system scan them on a schedule, get an AI-written summary of what changed and how risky it is, and get alerted before it becomes a production incident. No auto-merge, no live contract testing, no multi-tenant billing in v1.

Full spec, user stories, and acceptance criteria: [docs/07-mvp-spec.md](docs/07-mvp-spec.md)

## Tech stack

| Layer | Choice |
|---|---|
| Frontend | Next.js |
| Backend API | NestJS |
| Scanning / AI agent service | Python (FastAPI) |
| Database | SQLite (MVP), designed for a drop-in move to PostgreSQL |
| Scheduling | In-process scheduler (e.g. APScheduler) — no queue/broker in MVP |
| Deployment | Single process(es) per service, process manager (e.g. PM2/systemd) — **no Docker, no Kubernetes** |

Rationale and full stack detail: [docs/06-tech-stack.md](docs/06-tech-stack.md)

## Architecture snapshot

```
Next.js dashboard  ──▶  NestJS API (auth, CRUD, alerts)  ──▶  SQLite (Postgres-ready)
                                   │
                                   ▼
                     Python agent service (FastAPI)
                     - scanners (npm / PyPI / GitHub / OpenAPI)
                     - AI classification + summarization
                     - in-process scheduler
```

Full architecture, component responsibilities, and deployment topology: [docs/04-architecture.md](docs/04-architecture.md)

## Roadmap snapshot

| Phase | Goal |
|---|---|
| 0 | Spec: data model, pilot dependency list, AI prompt design |
| 1 (MVP) | Register + detect + summarize + alert |
| 2 | OpenAPI/API changelog coverage |
| 3 | AI patch drafting + human-reviewed PR automation |
| 4 | Live contract drift monitoring |
| 5 | Multi-tenant SaaS: Postgres, billing, teams, SSO |

Full roadmap with deliverables and exit criteria: [docs/08-roadmap.md](docs/08-roadmap.md)

## Documentation index

| Doc | Purpose |
|---|---|
| [01-problem-statement.md](docs/01-problem-statement.md) | Expanded problem, impact, root causes, why now, alternatives |
| [02-glossary.md](docs/02-glossary.md) | Full term definitions used across the product and docs |
| [03-product-scope.md](docs/03-product-scope.md) | In/out of scope by phase, target users, non-goals |
| [04-architecture.md](docs/04-architecture.md) | System components, responsibilities, communication, deployment topology |
| [05-data-model.md](docs/05-data-model.md) | Entities, fields, relationships, SQLite→Postgres migration notes |
| [06-tech-stack.md](docs/06-tech-stack.md) | Full stack choices and justification |
| [07-mvp-spec.md](docs/07-mvp-spec.md) | MVP features, user stories, acceptance criteria, success metrics |
| [08-roadmap.md](docs/08-roadmap.md) | Phase-by-phase plan from MVP to SaaS |
| [09-ai-agent-design.md](docs/09-ai-agent-design.md) | Scanner design, AI classification/prompting, guardrails |
| [10-api-spec.md](docs/10-api-spec.md) | REST endpoints (NestJS public API + internal Python service API) |
| [11-security.md](docs/11-security.md) | Auth, secrets handling, third-party token storage, data retention |
| [12-testing-strategy.md](docs/12-testing-strategy.md) | Test levels, fixtures, AI-output evaluation approach, CI |
| [13-deployment.md](docs/13-deployment.md) | MVP deployment (no Docker/K8s), config, backups, scaling path |
| [14-business-model.md](docs/14-business-model.md) | Monetization, pricing, target customers, competitors |
| [15-risks.md](docs/15-risks.md) | Technical/product/legal risks and mitigations |
| [16-contributing.md](docs/16-contributing.md) | Dev setup, conventions, how to propose changes |
| [17-changelog.md](docs/17-changelog.md) | Redirects to the root [CHANGELOG.md](CHANGELOG.md) |

## Repository

- [LICENSE](LICENSE) — Apache License 2.0
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to contribute
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — community standards
- [SECURITY.md](SECURITY.md) — how to report a vulnerability
- [CHANGELOG.md](CHANGELOG.md) — release history

## Status

Pre-code, planning stage. This README and the linked docs are the current source of truth until a repository structure exists.

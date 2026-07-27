# Product Scope

## Target users

- **Primary (MVP):** small-to-mid engineering teams (2-50 engineers) shipping a production app with a moderate-to-large set of external dependencies, without a dedicated platform team to manually track vendor changes.
- **Secondary (post-MVP):** teams with heavy reliance on a small number of critical third-party APIs (fintech on payments, comms platforms on messaging/telephony APIs, AI-native products on model provider APIs) — these teams have the highest willingness to pay because the blast radius of a missed change is largest.
- **Not targeted (for now):** large enterprises needing SSO/compliance/on-prem from day one; those are Phase 5+ concerns.

## In scope by phase

| Capability | Phase introduced |
|---|---|
| Register npm/PyPI package dependencies (manual or via manifest upload) | 1 (MVP) |
| Scheduled scanning for version bumps + changelog text | 1 (MVP) |
| AI-generated plain-language change summary | 1 (MVP) |
| AI risk classification (breaking/deprecation/minor/patch/security) | 1 (MVP) |
| Dashboard showing dependency health + recent changes | 1 (MVP) |
| Email alerting above a risk/confidence threshold | 1 (MVP) |
| Manual registration of an API dependency with a changelog/OpenAPI URL | 1 (MVP, basic) |
| OpenAPI/Swagger spec diffing | 2 |
| Changelog scraping for major known providers (curated list) | 2 |
| AI-drafted code-level suggested fix (text description) | 2 |
| Slack/webhook alert channels | 2 |
| AI-drafted actual code patch | 3 |
| Automated PR creation via GitHub API (human review required to merge) | 3 |
| CI test-run hook on suggested PRs | 3 |
| Live/synthetic contract monitoring against real API responses | 4 |
| Schema drift detection independent of vendor announcements | 4 |
| Multi-tenant accounts, teams, roles | 5 |
| Billing/subscription management | 5 |
| SSO | 5 |
| PostgreSQL as the primary datastore | 5 (migration-ready from day one) |

## Explicitly out of scope (no current plan to build)

- Fully autonomous auto-merge or auto-deploy without human review, at any phase. This is a deliberate, permanent constraint — see [15-risks.md](15-risks.md).
- General application performance monitoring / observability (this product watches *providers*, not the user's own infrastructure or code health).
- Being a package manager or registry itself.
- On-premise/self-hosted enterprise deployment (unless demand clearly justifies it well past Phase 5).
- Supporting arbitrary/every language ecosystem in MVP — start with npm + PyPI, expand deliberately (e.g. Maven, RubyGems, Cargo) only once the core loop is validated.

## Non-goals for the AI specifically

- The AI does not need to be right 100% of the time; it needs to be **useful and trustworthy enough that a human wants to keep the alerts on**. Precision is prioritized over recall in risk classification (see [09-ai-agent-design.md](09-ai-agent-design.md)).
- The AI is not expected to autonomously understand a user's entire codebase in MVP — code-level suggested fixes start generic (based on the diff alone) and only become codebase-aware in later phases once a repo connection exists.

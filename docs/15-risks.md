# Risks & Mitigations

## Product risks

### False positives erode trust fast
- **Risk**: a noisy alerting system (too many low-value alerts) gets its notifications muted within days, killing the product's entire value proposition.
- **Mitigation**: bias the AI classifier toward precision over recall — a missed low-risk patch note is far cheaper than crying wolf on every semver bump ([09-ai-agent-design.md](09-ai-agent-design.md)). Track user dismissals as false-positive signal and feed back into prompt/golden-dataset iteration ([12-testing-strategy.md](12-testing-strategy.md)).

### False negatives (missed breaking changes)
- **Risk**: the exact failure mode the product exists to prevent — if it misses a real breaking change, it's worse than not having the tool (false confidence).
- **Mitigation**: deterministic scanning (version comparison, diff detection) is never allowed to depend on AI correctness — see the hard separation between scanning and interpretation in [09-ai-agent-design.md](09-ai-agent-design.md). Low-confidence AI classifications are surfaced, not suppressed.

### Coverage breadth pressure
- **Risk**: pressure to support "every ecosystem" too early dilutes engineering effort and quality.
- **Mitigation**: deliberate phased scope ([03-product-scope.md](03-product-scope.md), [08-roadmap.md](08-roadmap.md)) — npm + PyPI + a curated API list first, expand only based on validated pilot/customer demand.

## Technical risks

### SQLite concurrency ceiling
- **Risk**: SQLite's single-writer model could become a bottleneck as scan volume and dashboard traffic grow.
- **Mitigation**: WAL mode for MVP concurrency headroom; schema and ORM choices made explicitly Postgres-portable from day one ([05-data-model.md](05-data-model.md)) so the migration (Phase 5) is a planned, low-drama event, not an emergency rewrite.

### Single-host deployment fragility (no Docker/K8s)
- **Risk**: a single-host, process-manager-based deployment has less built-in resilience (no automatic failover) than a container-orchestrated setup.
- **Mitigation**: acceptable tradeoff at MVP scale given the explicit no-heavy-infra constraint; PM2/systemd auto-restart covers the common failure mode (process crash); scan cadence is not real-time-critical, so brief downtime during restarts/deploys has low user impact ([13-deployment.md](13-deployment.md)).

### LLM provider dependency (ironic but real)
- **Risk**: the product itself depends on a third-party AI provider API — the exact category of risk it's built to help others manage.
- **Mitigation**: abstract the AI layer behind a single internal interface ([09-ai-agent-design.md](09-ai-agent-design.md)) so a provider/model change doesn't require a rewrite; graceful degradation on AI-call failure (raw diff still recorded, flagged for manual review) rather than silent failure.

## Legal / trust risks

### Autonomous code modification liability
- **Risk**: if the product ever auto-merged or auto-deployed AI-suggested fixes and one was wrong, the liability and trust damage would be severe — and no team should reasonably accept an agent silently rewriting production code.
- **Mitigation**: this is a **permanent product stance, not a temporary MVP limitation** — human review is required before any suggested fix is merged, at every phase including Phase 3's PR automation ([03-product-scope.md](03-product-scope.md), [09-ai-agent-design.md](09-ai-agent-design.md)).

### Repository access scope creep
- **Risk**: once repo access exists (Phase 3), requesting overly broad permissions increases both security exposure and customer hesitation to connect.
- **Mitigation**: request the minimum GitHub App scopes needed (read code, create PRs) — never broad admin/org scopes ([11-security.md](11-security.md)).

### Third-party terms of service (scraping changelogs/specs)
- **Risk**: some providers' changelog pages or terms may restrict automated scraping.
- **Mitigation**: prefer official APIs/feeds (npm registry API, PyPI JSON API, GitHub API, published OpenAPI specs) over scraping arbitrary HTML wherever an official source exists; review each curated provider's terms before adding it to the Phase 2 tracked list.

## Business risks

- **Trust ramp gates revenue**: covered in [14-business-model.md](14-business-model.md) — the business model only works once the product is demonstrably accurate, so pilot-phase precision matters more than early growth metrics.
- **Premature scaling investment**: building multi-tenancy/billing (Phase 5) before validated demand wastes effort that should go into proving the core loop's value first.

# Problem Statement

## The problem

Every modern application — web backend, frontend, mobile app — is assembled from dependencies the building team does not control:

- **Package dependencies**: open-source libraries pulled from npm, PyPI, and similar registries.
- **API/SDK dependencies**: third-party services consumed over HTTP or an SDK — payments, messaging, auth, cloud infrastructure, AI providers, analytics, etc.

These dependencies evolve on the provider's timeline, not the consumer's. A provider can, at any time and without asking:

- Ship a breaking major version of a package.
- Deprecate or remove an API endpoint or field.
- Change a response shape, a default value, a rate limit, or an auth mechanism.
- Sunset an entire API version on a fixed date.

The consuming team usually learns about this in one of two ways: they proactively read every changelog for every dependency they use (unrealistic at scale), or **production breaks first** — a spike in errors, a failed payment flow, silently corrupted data — and the team reverse-engineers what changed only after the incident.

## Why this is expensive

- **Incident cost > scheduled-change cost.** The same code change costs an order of magnitude more when done as an emergency fix during an outage (on-call time, customer impact, postmortem overhead) than it would as a planned ticket discovered a week in advance.
- **It repeats across every team using the same provider.** When Stripe or a popular npm package changes something, thousands of teams independently discover it the same way — by breaking — instead of once, centrally.
- **It scales with dependency count.** A "complex application with multiple dependencies" (the stated scenario) might depend on 10-50+ external packages and 5-15 external APIs. No engineer manually watches that many changelogs continuously.
- **Detection is invisible work.** Nobody gets credit for "the incident that didn't happen because someone read a changelog." This is exactly the kind of unrewarded vigilance that AI-assisted continuous monitoring is well suited to replace.

## Root causes

1. **No single place aggregates "things I depend on that can change under me."** Dependency lists exist (`package.json`, `requirements.txt`) but they describe *what version you're pinned to*, not *what changed since*.
2. **Changelogs and API deprecation notices are unstructured and scattered** — a blog post, an email, a GitHub release, a Slack announcement from the vendor. There's no consistent, queryable feed.
3. **No automated translation from "provider changed X" to "here's what that means for your code."** Even when a team does see a changelog, connecting it to the specific lines of their codebase that are affected is manual, slow work.

## Why now

- LLMs are now good enough to read a changelog/diff and produce an accurate, specific "does this affect me, and how" summary — this was previously only possible with expensive manual review.
- The number of external dependencies per application keeps growing (more SaaS, more micro-APIs, more AI providers), making manual tracking increasingly infeasible.
- Existing dependency tooling (Dependabot, Renovate, Snyk) solves *security* and *version bumps* for packages well, but does not cover third-party API/SDK behavioral changes at all, and doesn't explain business-logic impact — see gap analysis below.

## Existing alternatives and their gaps

| Tool | What it covers | Gap |
|---|---|---|
| Dependabot / Renovate | Package version bumps, opens PRs | Packages only, no external API coverage, no AI-explained business impact, mostly "here's a diff," not "here's the risk" |
| Snyk / security scanners | Known vulnerabilities in packages | Security only, not behavioral/breaking changes, not APIs |
| Provider status pages / changelogs | Raw change data | No aggregation across providers, no relevance filtering to *your* code, manual reading required |
| Manual changelog subscriptions (RSS/email) | Raw change data | Same as above — signal exists but isn't triaged, summarized, or connected to your codebase |

**The gap this product fills**: aggregation + AI triage + code-level relevance, across both packages *and* third-party APIs, in one continuously running system.

## Who is affected

Any team shipping production software with external dependencies — most acutely: small-to-mid engineering teams without a dedicated platform/DevEx function to own this manually, and teams whose product depends heavily on a handful of critical third-party integrations (fintech on payment APIs, comms apps on messaging APIs, AI-native apps on model provider APIs).

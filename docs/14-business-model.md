# Business Model

## Value proposition

Avoid production incidents caused by unannounced or unnoticed third-party dependency changes, and reduce the engineering time spent manually watching changelogs. The value is easiest to quantify in terms of incidents avoided and engineer-hours saved — both directly translatable to cost savings for a buyer.

## Target customers (by phase)

- **MVP/early**: small-to-mid engineering teams (2-50 engineers) with a moderate-to-large external dependency footprint and no dedicated platform team to own this manually.
- **Higher willingness to pay**: teams whose product is critically dependent on a small number of high-stakes third-party APIs — fintech (payment APIs), communications platforms (messaging/telephony APIs), AI-native products (model provider APIs) — because the cost of a missed change is highest there.
- **Later (Phase 5)**: larger organizations needing multi-team accounts, SSO, and compliance guarantees.

## Pricing model (directional, to validate with pilot users)

- **Free tier**: a small number of tracked dependencies (e.g. up to 5), daily scan cadence, email alerts only — enough to prove value and drive word-of-mouth adoption.
- **Pro tier (per seat or per org, flat monthly)**: unlimited tracked dependencies, faster scan cadence, Slack/webhook alerts, suggested-fix drafting.
- **Team/Enterprise tier**: automated PR generation, live contract drift monitoring, SSO, priority support, potentially custom scan cadence/SLAs.

Exact price points should be set from pilot user willingness-to-pay conversations, not guessed in the abstract — the roadmap's Phase 1-2 pilot period is the right time to have those conversations.

## Competitors and positioning

| Category | Examples | How this product differs |
|---|---|---|
| Package dependency bots | Dependabot, Renovate | Those cover package version bumps only; this product also covers third-party API/SDK behavioral changes and gives AI-explained business impact, not just a raw diff |
| Security scanners | Snyk | Security-vulnerability focused, not behavioral/breaking-change focused, and doesn't cover APIs |
| Manual changelog subscriptions | RSS/email from vendors | No aggregation, no AI triage, no connection to the user's own code |

**Positioning statement**: "Dependabot tells you a package has a new version. We tell you — across every package *and* API you depend on — what actually changed, whether it'll break you, and what to do about it, before it does."

## Go-to-market (directional)

- Start with a small number of hand-picked pilot teams (ideally ones already experiencing this pain acutely — ask in developer communities, past colleagues' teams) during Phase 1-2, trading free/discounted access for detailed feedback and case-study rights.
- Content/inbound: the problem statement itself is relatable and shareable ("we broke prod because Stripe changed X and nobody knew") — postmortem-style content and a public changelog of "changes we caught before they broke something" build credibility.
- Avoid heavy outbound sales motion until Phase 5 — this is a product-led, developer-adopted tool in its early life.

## Key risks to the business model

- **Trust ramp**: the product only earns its keep once alerts are proven accurate — see [15-risks.md](15-risks.md) on false positives killing adoption. Business model success is gated on product trust, not the other way around.
- **Coverage breadth vs. depth tradeoff**: covering fewer providers very well (Phase 1-2 pilot list) beats covering many providers shallowly — expand deliberately based on what paying users actually ask to track.

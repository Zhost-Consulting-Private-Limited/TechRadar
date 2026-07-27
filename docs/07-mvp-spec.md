# MVP Specification

## Goal

A user can register the dependencies their application relies on, the system scans them on a schedule, and the user gets an AI-written, plain-language alert before an unnoticed provider change turns into a production incident.

## User stories

1. **As a user, I can sign up and log in** so my dependency registry is private to me.
2. **As a user, I can register a package dependency** by name + ecosystem (npm or PyPI), or by uploading/pasting a `package.json`/`requirements.txt` so multiple are added at once.
3. **As a user, I can register an API dependency manually** by giving it a name and a changelog URL and/or an OpenAPI spec URL.
4. **As a user, I can see a dashboard** listing all registered dependencies, their current known version, and when they were last scanned.
5. **As a user, the system scans my dependencies automatically on a schedule** (e.g. daily) without me having to trigger it.
6. **As a user, I can trigger an on-demand scan** of a single dependency or all dependencies.
7. **As a user, when a scan detects a change, I see a plain-language AI summary** of what changed and an assigned risk level (breaking/deprecation/minor/patch/security).
8. **As a user, I get emailed when a change is classified as `breaking`, `deprecation`, or `security`** (configurable threshold), so I don't have to check the dashboard constantly.
9. **As a user, I can see the history of past scan results** for a dependency, not just the latest.
10. **As a user, I can dismiss or acknowledge an alert** so my dashboard reflects what I've already dealt with.

## Acceptance criteria

- Registering a dependency persists it and triggers an initial baseline scan within a defined time window (e.g. a few minutes).
- A scheduled scan runs at a configurable interval per dependency type (sensible default, e.g. daily for packages, every few hours for high-priority APIs) without manual intervention.
- Every `ScanResult` that represents an actual change has a non-empty `ai_summary` and a `risk_level` populated by the AI classifier, not left blank on failure — on AI-call failure, the system must still record the raw diff and flag it for manual review rather than silently dropping it.
- An email alert is sent within a defined time window (e.g. minutes) of a `breaking`/`deprecation`/`security` classification.
- Dashboard reflects new scan results without requiring a page-reload race (standard polling or refresh-on-load is sufficient — no real-time infra required for MVP).
- False "no change" is never produced when a version number has actually changed (version comparison correctness is a hard requirement — an AI summary being imperfect is acceptable, a scanner missing a version bump is not).

## Explicitly excluded from MVP

- Auto-generated code patches or automated PRs (Phase 3).
- OpenAPI spec diffing beyond a best-effort initial check (full diffing lands Phase 2) — MVP can treat "changelog text changed" as the primary signal even for API dependencies.
- Slack/webhook alerting (email only in MVP).
- Multi-user teams, roles, billing.
- Live/synthetic contract testing.

## Success metrics for MVP

- **Detection latency**: time from a provider publishing a change to the platform surfacing it — target under 24 hours for MVP.
- **Precision of `breaking`/`security` classification**: proportion of alerts at these levels that the user agrees were actually worth an alert (track via the dismiss/acknowledge action plus optional feedback) — target high precision even if it costs some recall, per the false-positive risk noted in [15-risks.md](15-risks.md).
- **Time-to-awareness**: does the user report finding out about a dependency change from the platform *before* it caused a production issue, at least once, within the first weeks of use — this is the core value proposition and worth explicitly asking pilot users about.

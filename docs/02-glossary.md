# Glossary

| Term | Definition |
|---|---|
| **Dependency** | Anything external to a team's own codebase required for the application to function correctly: a package/library pulled from a registry, or a third-party API/SDK integration. |
| **Package dependency** | A dependency resolved through a language package manager/registry (npm, PyPI, etc.), identified by name + version. |
| **API dependency** | A dependency consumed over HTTP (REST/GraphQL/webhook) or via a vendor SDK, not versioned through a package registry in the same way — e.g. Stripe, Twilio, OpenAI. |
| **Provider** | The maintainer or vendor responsible for a dependency (a package author/org, or a SaaS/API company). |
| **Registry** (product feature) | The user-facing record of all dependencies a team has registered with the platform, along with their current known state. Not to be confused with a *package registry* (npm/PyPI), which is an external signal source. |
| **Signal source** | The specific place the platform reads change information from for a given dependency: package registry metadata, a changelog file/page, GitHub releases, or an OpenAPI/Swagger specification URL. |
| **Scan** | One execution of a scanner against a dependency's signal source(s), producing either "no change" or a new `ScanResult`. |
| **Scanner** | The Python-side component responsible for fetching and normalizing a signal source for a given dependency type (npm scanner, PyPI scanner, OpenAPI-diff scanner, etc.). |
| **Diff** | The structured difference computed between the previous known state and the newly scanned state of a dependency (e.g. version 2.3.0 → 3.0.0, or OpenAPI spec field additions/removals). |
| **Risk level** | The AI-assigned classification of a diff's likely impact: `breaking`, `deprecation`, `minor`, `patch`, or `security`. |
| **Confidence score** | A numeric estimate (0-1) of how certain the AI classification/summary is, used to decide whether to alert loudly or just log quietly. |
| **Suggested fix** | An AI-generated artifact describing how to adapt the consuming codebase to a detected change — in MVP a text description, in later phases an actual code patch/diff. |
| **Agent** | The Python service (or a logical unit within it) responsible for scanning, diffing, and invoking AI classification/drafting. Distinct from "AI agent" in the autonomous-tool-use sense; here it primarily means a scheduled background worker. |
| **Contract drift** | A change in an API's real runtime behavior that was never announced anywhere — only detectable by comparing live/synthetic call results against a previously observed or declared schema. A Phase 4+ capability. |
| **Alert** | A notification (email, dashboard entry, later Slack/webhook) sent to the user about a `ScanResult` above a risk/confidence threshold. |
| **Tenant** | An isolated customer/organization account in the multi-tenant SaaS phase (Phase 5). MVP is effectively single-tenant. |
| **Breaking change** | A change that is highly likely to require code modification to avoid failure (removed field, renamed endpoint, incompatible major version). |
| **Non-breaking change** | A change unlikely to require action (patch release, additive-only API change, doc clarification). |

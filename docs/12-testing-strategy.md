# Testing Strategy

## Test levels

- **Unit tests**
  - NestJS: standard Jest unit tests for services/controllers (business logic, DTO validation, auth guards).
  - Python: `pytest` for scanner logic (version comparison, diff normalization) and for the AI-layer's parsing/validation of model output (structured-output schema conformance), independent of actually calling the LLM.
- **Integration tests**
  - NestJS ↔ SQLite: repository-layer tests against a real (test) SQLite database, not mocked ORM calls, to catch query correctness issues that would otherwise surface only against Postgres later.
  - NestJS ↔ Python internal API: contract tests using recorded/mocked responses so the internal API shape is verified without needing the AI to actually run.
- **End-to-end tests**
  - A small number of full-flow tests: register a dependency → scanner detects a (fixture) change → AI classifies it (using a recorded/mocked LLM response) → alert is created. Run against fixture data, not live external services, so CI doesn't depend on npm/PyPI/GitHub uptime or cost LLM tokens on every run.

## Fixture-based scanner testing

- Maintain a small library of recorded real-world signal-source samples (a real npm registry response for a version bump, a real changelog snippet with a breaking change, a real OpenAPI spec diff) as test fixtures.
- Scanners are tested against these fixtures for deterministic correctness (version comparison, diff extraction) — this is the layer that must never be wrong, per [09-ai-agent-design.md](09-ai-agent-design.md)'s separation of concerns.

## Evaluating AI output quality

Because LLM output isn't deterministic, treat it as its own testable surface, separate from standard unit tests:

- Build a small **golden dataset**: real changelog/diff samples paired with a human-reviewed expected `risk_level` and summary quality judgment (from the Phase 0 prompt-design work in [08-roadmap.md](08-roadmap.md)).
- Run the golden dataset through the classifier periodically (on prompt changes, on model version changes) and track: classification accuracy against the expected `risk_level`, and a manual/spot-check pass on summary quality.
- Track real-world precision post-launch: when a user dismisses a `breaking`/`security` alert as not actually relevant, that's a labeled false positive — feed this back into golden-dataset expansion and prompt iteration (referenced in [07-mvp-spec.md](07-mvp-spec.md) success metrics).
- This eval loop is not "testing" in the CI-gate sense for every commit (LLM calls are slow/costly to run on every push) — run it on a schedule and before any prompt/model change ships.

## CI

- Standard CI pipeline (whatever the team already uses, e.g. GitHub Actions): lint + unit tests + integration tests on every PR; e2e fixture-based tests on every PR; the AI golden-dataset eval runs separately (not blocking every PR, but required before merging changes to the prompt or classifier logic).
- No Docker required for CI — Node and Python jobs can run directly on the CI runner's native environment (both NestJS/Next.js and the Python service are plain processes).

## Manual/pilot testing

- Before Phase 1 exit, run the full system continuously against the Phase 0 pilot dependency list for at least one full scan cycle, with a human reviewing every generated alert for accuracy — this is the closest thing to a true acceptance test the MVP has, since the product's core value (accurate, timely detection) can't be fully validated by unit tests alone.

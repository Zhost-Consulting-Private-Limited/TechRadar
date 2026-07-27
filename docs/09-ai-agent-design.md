# AI & Agent Design

## Overview

The Python agent service is responsible for two distinct jobs that should stay architecturally separate:

1. **Scanning** — deterministic, non-AI code that fetches and normalizes signal sources into a diff.
2. **AI interpretation** — takes a normalized diff and produces a risk classification, a plain-language summary, and (later) a suggested fix.

Keeping these separate matters: scanning correctness (did the version actually change?) must never depend on the AI being right — the AI's job is *interpretation*, not *detection*.

## Scanners (deterministic layer)

Each scanner type implements a common interface: given a `Dependency`, fetch its current state from the relevant signal source, and return either "unchanged" or a normalized `RawDiff`.

| Scanner | Signal source | Change detection method |
|---|---|---|
| npm | npm registry API (`/<package>`) | compare latest version string (semver) to stored `current_version`; fetch changelog/release notes if version changed |
| PyPI | PyPI JSON API | compare latest release version (PEP 440) to stored version |
| GitHub releases/changelog | GitHub API `/repos/{owner}/{repo}/releases` | compare latest release tag/date to last seen; fetch release body text |
| OpenAPI diff (Phase 2) | OpenAPI/Swagger JSON/YAML URL | structural diff (added/removed/changed paths, params, schemas) between stored spec snapshot and freshly fetched one |

Version comparison uses established libraries (`semver` for npm-style, `packaging` for PyPI) — never string equality or naive lexicographic comparison, since that misclassifies plenty of real version strings.

## AI layer

### Interface

A single internal abstraction, e.g. `AISummarizer.classify(raw_diff: RawDiff) -> ScanResultDraft`, so the underlying LLM provider/model can be swapped without touching scanner code. Use the latest available Claude model (e.g. Claude Sonnet 5 via the Anthropic API) as the default provider given its strength at structured extraction from unstructured text.

### Input to the model

- The raw diff/changelog text (or structured OpenAPI diff, serialized).
- The dependency's name, type, and (if available) a short description of what it's used for, if the user provided one at registration — this improves relevance judgment.
- A fixed instruction set (see prompt shape below) asking for structured output only.

### Output contract (structured, not free text)

```json
{
  "risk_level": "breaking | deprecation | minor | patch | security",
  "confidence": 0.0,
  "summary": "one or two sentences, plain language",
  "affected_surface": "short description of what part of typical usage this touches, if identifiable",
  "suggested_action": "short description of what the user should check or change"
}
```

Enforce this via the model provider's structured-output/tool-use feature (not by hoping the model returns valid JSON in free text) so parsing failures are rare and explicit when they do happen.

### Classification guidance embedded in the prompt

- `breaking`: removed/renamed fields, endpoints, or parameters; incompatible major version per semver; a stated deprecation with a hard removal date already reached or imminent.
- `security`: anything explicitly flagged as a CVE/security advisory by the source.
- `deprecation`: a feature/field/endpoint marked deprecated but not yet removed.
- `minor`: additive, backward-compatible changes (new optional field, new endpoint).
- `patch`: bug fixes, no interface change.
- When the source text is ambiguous or too sparse to classify confidently, the model should return a low `confidence` score rather than guessing — the system treats low-confidence results as "flag for manual review," not as a suppressed non-event.

## Guardrails against hallucination

- The model is never asked to invent what changed — it only interprets a `raw_diff` that was deterministically fetched. If a scanner produces no diff, the AI layer is not invoked at all.
- Every `ScanResult` retains the original `raw_diff` alongside the AI's `ai_summary`, so a user can always verify the summary against source truth ([05-data-model.md](05-data-model.md)).
- Low-confidence outputs are surfaced distinctly in the UI (e.g. "AI is unsure — review the raw changelog") rather than presented with false certainty.
- On AI-call failure (timeout, malformed output, rate limit), the raw diff is still stored and flagged `needs_review` — the pipeline degrades to "here's the raw change, no summary yet," never to silent data loss.

## Suggested fix drafting (Phase 3+)

Once a repository connection exists, the fix-drafting prompt additionally receives relevant code snippets (found via a simple search for usages of the affected package/API in the user's repo) so the suggested patch is grounded in the user's actual code rather than generic advice. This is explicitly out of scope until Phase 3 — MVP's "suggested fix" is a text description only, not a code patch, precisely because grounding a patch in unseen code without repo access would be low-quality and risk misleading the user.

## Human-in-the-loop principle

At every phase, the AI's output is advisory. Automated PR creation (Phase 3) still requires human review before merge. This is a permanent product stance, not a temporary MVP limitation — see [15-risks.md](15-risks.md) for why.

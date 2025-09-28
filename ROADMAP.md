# ROADMAP

## Purpose
- Direction and sequencing for the CLI‑only, SDK‑first background agent.
- See `docs/SPEC.md`, `docs/DECISIONS.md`, `docs/TASKS.md`.

## Current Status
- Now: MVP focus — dry‑run CLI with strict guardrails.
- Next: Execute TASK 1 in `docs/TASKS.md`.

## Phases
- v0 (MVP): Dry‑run CLI; artifacts only; caps/allowlists enforced.
- v1: Real SDK session; bounded retries; local validation (install/test/lint).
- v2: PR adapter; summary/report polish; branch naming.
- v3+: Additional profiles; runners/tools growth; optional batching.

## Milestones (entry/exit)
- M1: Patch (`artifacts/changes.patch`) and report (`artifacts/report.md`) generated deterministically.
- M2: SDK events streaming; limits/timeouts applied.
- M3: Validation outputs (`artifacts/test-report.json`) and pass/fail gating.
- M4: PR creation/update with artifacts and summary.

## Deliverables by Phase
- v0: `cli/index.ts`, `adapters/git.ts`, `adapters/diff.ts`, `artifacts/*`.
- v1: `sdk/session.ts` (real), two‑stage tools gate, timeouts.
- v2: `adapters/vcsHost.ts`, PR summary, branch/PR conventions.
- v3+: `profiles/*` additions, `tools/registry.json` growth.

## Guardrails (fixed)
- File allowlist; command whitelist; caps (files/diff/timeouts); dry‑run default.
- Schema validation; secrets redaction; bounded retries; ephemeral workspace; SDK bound to repo path.

## Dependencies / Assumptions
- Claude Code TS SDK and keys; git and package manager installed.

## Risks & Mitigations
- SDK/API drift → pin versions; smoke tests.
- Large diffs/timeouts → strict caps; kill‑switch.
- Flaky tests → bounded retries only.

## Metrics / KPIs
- Success rate, time per phase, files changed, no‑change runs.
- Optional: tokens/cost if available.

## Rollout
- Local → sandbox repo → internal → public.
- "doctor" gating before `--apply`.

## Cadence
- Weekly roadmap review; update after each milestone.



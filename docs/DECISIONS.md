# Architectural Decision Records (ADR)

## Decisions

# DECISIONS (locked)
- Engine: Claude Code TypeScript SDK (primary). Fallback engine=cli allowed later; default is SDK.
- Scope (MVP): test fixes only; edit allowlist = **/*.test.*, __tests__/**, jest.config.*, vitest.config.*.
- Guardrails: command whitelist (install, test, lint, format); caps (≤20 files, ≤~2000 diff lines); per-phase timeouts.
- Loop: PREPARE → PLAN → APPLY → VALIDATE → PR (bounded retries).
- Surfaces: CLI only (no web service).
- Dry-run default; no commit/push unless --apply.
- Ephemeral workspace per job; bind SDK session to repo path.
- Two-stage tools gate (PLAN → ENABLE), policy enforced per call.
- Validate jobs against /schemas/job.schema.json at intake.
- Repo layout: /agent/{core,adapters,profiles,tools,sdk,schemas,cli,tests,docs,examples,sandbox}.
- Telemetry: artifacts, logs, run record; redact secrets.


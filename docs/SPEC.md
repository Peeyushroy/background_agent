# Custom Claude Code CLI — Background Agent (SDK‑first)

## Overview
Build a deterministic, profile‑driven CLI (no web service, IDE‑agnostic) using the Claude Code TypeScript SDK. MVP: take a repo, generate or fix unit tests within test‑scoped paths, enforce guardrails, emit artifacts, and open a PR. Future tasks are enabled via profiles without changing the core.

## Interfaces & Job Contract
- Input: repo path or git URL (and branch), plus optional target paths/globs.
- Output: PR created on target branch when apply is enabled.
- Artifacts (always):
  - `artifacts/changes.patch`
  - `artifacts/report.md`
  - `artifacts/run.json`
  - `artifacts/test-report.json`

- See `README/CLI.md` for commands.

- Job contract (JSON):
```json
{
  "goal": "fix unit tests",
  "repo": { "url": "<git-url>", "branch": "<branch-name>" },
  "targets": ["src/foo.ts", "tests/foo.test.ts"],
  "profile": "test-fixer",
  "mode": "auto",
  "limits": { "maxFilesChanged": 20, "timeoutSec": 900 }
}
```
Notes: New tasks use profiles; core unchanged. Validate against `/schemas/job.schema.json` at intake.

## Profiles & Guardrails
- Profiles define tools, file globs, command whitelist, and limits per task.
- MVP profile: `/profiles/test-fixer.json`. Add new profiles later without changing core.
- Guardrails: enforce profiles’ file allowlist, command whitelist, and diff/time caps; no secrets; audit logs (see `docs/CURSOR_RULES.md`).

## Architecture & Orchestration
- State machine: PREPARE → PLAN → APPLY → VALIDATE → PR (bounded retries).
- Workspace: ephemeral per job; SDK session bound to repo path; wrapper enforces policy and writes approved edits.
- Tools gate: PLAN (list intended tools/commands) → ENABLE (mount approved tools); policy enforced on each call.

## Architecture Strategy (Scalable)
**Core / Adapters / Profiles / CLI**
- **Core (engine):** state machine, orchestrator, policy enforcement.
- **Adapters:** VCS/git, FS/workspace, testRunner (Jest/Vitest), pkgMgr (npm/pnpm/yarn), PR hosting.

**Repo layout (starter, scalable):**
```
/agent
  /core        # state machine, runner, policies
  /adapters    # git, fs, testRunner, pkgMgr, vcs-host PR
  /profiles    # *.json capability bundles (test-fixer, ...)
  /tools       # in-process tools + MCP bindings, registry
  /sdk         # Claude Code TS SDK session helpers
  /schemas     # JSON Schemas (job, profile)
  /cli         # command-line interface
  /tests       # policy/contract tests; fixtures/sandbox
  /docs        # SPEC/DECISIONS/TASKS/RULES (source of truth)
  /examples    # sample jobs
  /sandbox     # tiny repo to dry-run locally
```

## Repositories & Docs to Reuse (inspiration)
- [Official Claude Code TS SDK docs](https://docs.claude.com/en/docs/claude-code/sdk/sdk-typescript) — session lifecycle, tool calls, API correctness
- [anthropics/claude-code-sdk-demos](https://github.com/anthropics/claude-code-sdk-demos) — sessions, repo context, tools, event streaming
- [yokomotod/claude-code-sdk-samples](https://github.com/yokomotod/claude-code-sdk-samples) — small SDK snippets for sanity/unit tests
- [kstonekuan/docs-check](https://github.com/kstonekuan/docs-check) — multi-command CLI skeleton, reporters, exit codes
- [0xkaz/claude-auto-commit](https://github.com/0xkaz/claude-auto-commit) — minimal SDK CLI: auth, session, dry-run/apply

> **Note:** Use these for patterns and scaffolding—not as strict dependencies unless evaluated.

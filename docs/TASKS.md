# TASKS

## TASK 1 — Minimal diff-only CLI (dry-run)

Deliverables:
- /cli/index.ts : command `gen-tests --repo <path-or-url> --branch <branch> --paths "<globs>" --out ./artifacts [--promptsVersion test-fixer@v1]`
- /sdk/session.ts : SDK seam (stub OK) returning **proposed test-only edits**: `{ path, newContent }[]`
- /core/policy.ts : enforce test-scoped allowlist; reject others; enforce caps (files/lines)
- /adapters/git.ts : local path or clone-to-tmp; checkout `<branch>`; expose workspace path
- /adapters/diff.ts : produce `artifacts/changes.patch` via git; ensure **new files appear** in patch (e.g., `git add -N` before diff)
- /docs/SPEC.md honored; cite line numbers when asking questions

Flow:
1) PREPARE: resolve workspace (local or clone), checkout branch; normalize `--paths` (globs → file list)
2) PLAN: call `/sdk/session.ts` with `{ repoPath, targets, promptsVersion, timeoutSec }` to get **proposed edits (test-only)**
3) POLICY: filter edits by allowlist `**/*.test.*`, `__tests__/**`, `jest.config.*`, `vitest.config.*`; hard-fail violations
4) APPLY: write allowed edits to workspace (do **not** commit); for newly created files run `git add -N <file>` so they show in diff
5) DIFF: write `artifacts/changes.patch` (unified patch vs HEAD) + `artifacts/report.md` (edits count, files changed, lines +/- and short rationale)

Rules:
- **Dry-run only**: no commit/push/PR; no non-whitelisted commands; network allowed only for `git clone` when `--repo` is a URL
- **Engine**: SDK seam only (no CLI/PTY); keep code minimal & typed; follow repo layout from SPEC

Constraints (from SPEC):
- Profiles & guardrails enforced; **only test-scoped files**
- Caps: ≤ 20 files changed, ≤ ~2000 diff lines; per-phase timeout; bounded retries (if any)
- Ephemeral workspace; SDK session bound to repo path; two-stage tools gate (PLAN then APPLY)

Acceptance criteria:
- Generates `artifacts/changes.patch` and `artifacts/report.md` (with: editsCount, filesChanged, linesAdded/linesRemoved, brief rationale)
- No non-test edits; violations are clearly reported and excluded
- Returns appropriate exit code: `0` success; `10` no-changes; `20` policy-denied; `40` unexpected error
- **Idempotent**: multiple runs overwrite artifacts without side effects; no git state mutated beyond `add -N` (intent-to-add)

Notes (implementation details to avoid ambiguity):
- Treat `--paths` as **focus hints** for the SDK and as a **filter** for which test files can be produced/edited
- Count “diff lines” as total added + removed lines from the generated patch
- Default `--promptsVersion` to `test-fixer@v1`; pass through to `/sdk/session.ts`


## TASK 2 — Wire real Claude Code SDK
- Replace stub with real SDK session bound to repoPath.
- Stream progress; capture tokens/cost if available.

## TASK 3 — Validation (local)
- Add whitelisted runners (install/test/lint); produce test-report.json.

## TASK 4 — PR (later)
- Branch, commit, push, open PR with summary/artifacts.

Notes:
- Tasks 2–4 are later phases; see ROADMAP.md for sequencing.
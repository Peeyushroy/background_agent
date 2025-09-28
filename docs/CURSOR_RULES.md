# CURSOR RULES
DO: Use Claude Code TypeScript SDK (no headless CLI/PTY for main engine).
DO: Enforce allowlist: **/*.test.*, __tests__/**, jest.config.*, vitest.config.*.
DO: Only whitelisted commands (install, test, lint, format) when needed.
DO: Keep changes minimal; follow repo layout in SPEC.
DO: Honor /profiles/test-fixer.json and validate jobs against /schemas/job.schema.json.
DO: Enforce caps: ≤20 files changed, ≤~2000 diff lines, per-phase timeouts.
DO: Default to dry-run; no commit/push unless --apply.
DO: Emit artifacts/changes.patch and artifacts/report.md for every run.
DO: Redact secrets in logs; never add secrets to code.
DO: Use an ephemeral workspace per job; bind the SDK session to that repo path.
DO: Two-stage tools gate: PLAN (list intended tools/commands) → ENABLE (mount approved tools); enforce policy per call.

DON’T: Edit non-test files. DON’T: run arbitrary shell commands. DON’T: add extra deps unless required.
DON'T: Loop indefinitely; use bounded retries and kill-switch.

If unclear, ask one question at a time and cite SPEC line numbers.
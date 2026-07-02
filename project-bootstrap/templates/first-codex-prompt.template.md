# Bootstrap repo skeleton + author AGENTS.md — scaffold only, then STOP

## Context
New project. Claude has authored the `CLAUDE.md` operating contract + the memory scaffold (the
Claude-side cognition layer). This task sets up the **code side**.
<!-- FILL: greenfield vs existing repo; language/stack; mission one-liner; any infra (HPC/GPU). -->

## Scope
1. Create the directory contract: `src/`, `configs/`, `tests/`, `runs/`, `others/codex_prompts/done/`
   (adapt the names to the stack, but **keep `others/codex_prompts/`** for task prompts).
2. Author **`AGENTS.md`** — the developer spec (NOT a strategy/cognition log). Sections:
   - **Hard boundaries** — don't modify `third_party/`/inputs; **don't create cognition/log docs**
     (`PROGRESS.md`, `DECISIONS.md`, `ASSUMPTIONS.md`, `codex_tasks/`, `CHANGELOG_*`, `RUNBOOK*`,
     `FAILURE_MODES*` — history lives in `git log`); never claim tests passed without running them.
   - **Directory contract** — the layout above.
   - **Technical rules** — stack/domain invariants where a wrong setting silently corrupts results.
     <!-- FILL: list known ones, or "start minimal, accrue as discovered." -->
   - **Run / build conventions** — env setup, how to run/test/build, batch/seed invariants if any.
   - **Run artifact contract** — if experiment-heavy: each run writes `runs/<run_id>/` with a
     `manifest.json` (run id, command, git commit, git diff hash, seed, config/dataset hash,
     library versions) + logs; `runs/` is ephemeral.
   - **Commands** — the canonical doctor / test / build commands (must actually run).
3. Add a minimal smoke/test so the `## Commands` section is real and green.

## Done when
- Directory skeleton exists; `AGENTS.md` present and **terse** (developer spec only — no
  mission/strategy/rationale).
- The `## Commands` in `AGENTS.md` actually run green.

## Out of scope (DO NOT)
- No mission/strategy/decision narrative in `AGENTS.md` or any new `.md` (that lives in Claude's
  memory, not the repo).
- No feature work yet — skeleton + `AGENTS.md` + smoke only. Extra ideas → list as "Next steps".

## Report (objective facts only)
- What dirs/files were created, which commands ran and their result. Reference paths only, no file
  dumps. No trend narrative, no verdict.

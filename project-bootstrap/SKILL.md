---
name: project-bootstrap
description: >-
  Scaffold the Claude+Codex collaboration framework for a NEW long/complex project: the CLAUDE.md
  operating contract, the three-tier memory system (cache/working/storage + MEMORY.md index +
  _handoff_state.md), and the first Codex bootstrap prompt. Use ONLY when the user explicitly declares
  a project long+complex and asks to set up the workflow — simple projects skip Claude entirely.
  Triggers: "bootstrap this project", "set up the Claude+Codex workflow", "initialize the workflow",
  "初始化这个项目", "搭一套 memory + CLAUDE.md", "set up the framework for a new project".
---

# project-bootstrap

One-time scaffolder that ports the Claude+Codex working setup to a new project. Run it at project
init. It does **not** write any project source — it sets up the **cognition layer** (CLAUDE.md +
memory) and hands the **code layer** (repo skeleton + AGENTS.md) to Codex via a first prompt.

**Fixed premises (don't re-ask):** Codex is always the implementer; the memory ceremony is always
full (you are only invoked for projects the user has *declared* long+complex).

**Core principle — chassis vs payload.** The *chassis* (division of labor, the loop, memory
discipline, methodology discipline) is generic and ships verbatim from `templates/`. The *payload*
(mission, red lines, gotchas) is project-specific and comes from the interview. **Start the
project-specific hard-rules near-EMPTY** — red lines are earned from real scars, never cargo-culted
from another project.

## Step 1 — enter plan mode and interview
Call `EnterPlanMode` first. Auto-detect what you can (greenfield vs existing repo via `git`/`ls`;
any HPC/GPU intent) so you only ask what can't be inferred. Then interview — use `AskUserQuestion`
for the multiple-choice items, free conversation for mission/strategy:

1. **Mission / north star** — what are we building, the win condition, the *explicit trade-off* (if
   any). Are the current techniques understood as replaceable MEANS, not the goal? → `## Mission`.
2. **Analysis-vs-run split** — confirm: Codex reports objective facts only; trend analysis / verdicts
   = Claude + user. Note any project nuance.
3. **Known red lines** — any *already-verified* day-0 invariants (a metric never to trust, a frozen
   component)? Expect "few/none"; set the expectation that this section accrues from scars and do
   **NOT** pre-fill speculation.
4. **Infrastructure** — HPC? (→ wire in the `xdu-hpc` skill + seed an infra memory) GPUs / remote /
   data paths? Greenfield or existing code? → shapes the first Codex prompt + Gotchas.
5. **Domain flavor** — research/experiment-heavy vs product/feature-build → how much
   methodology-discipline rigor to keep.

## Step 2 — propose the scaffold, then ExitPlanMode
Summarize what you'll write (the files below + the filled payload) and call `ExitPlanMode` for
approval. Do not write anything before approval.

## Step 3 — on approval, write the scaffold
Copy each `templates/*` to its destination and fill the `<!-- FILL ... -->` slots from the interview.
**Strip every placeholder marker — leave no `<!-- FILL -->` behind.**

- **`CLAUDE.md`** (repo root) ← `templates/CLAUDE.md.template`. Fill `## Mission` and `## Gotchas`;
  leave `## Hard technical rules` near-empty. Reference `codex-prompt` always; reference `xdu-hpc`
  only if HPC was chosen.
- **Memory** (your per-project memory dir — the path is in your **Memory** system-prompt section; it
  already exists on first run):
  - `MEMORY.md` ← `templates/MEMORY.md.template` (index skeleton; add a pointer line per seed memory).
  - `_handoff_state.md` ← `templates/_handoff_state.md.template` (seed initial state: mission
    one-liner, "awaiting first Codex scaffold", branch). **NOT a memory — no frontmatter.**
  - **1–3 seed `storage` memories** ← `templates/seed-memory.template.md`, capturing the settled
    decisions from the interview (mission rationale, analysis-vs-run split, initial strategy). Add a
    `MEMORY.md` pointer line for each.
- **First Codex prompt** ← `templates/first-codex-prompt.template.md`, saved to
  `others/codex_prompts/<name>.md`. This sets up the code side — Codex scaffolds the repo skeleton
  and authors `AGENTS.md`. **You do NOT author AGENTS.md yourself** (it's Codex's doc).

## Hand-off
Tell the user: review `CLAUDE.md` + the seed memories, then run the first Codex prompt via `/goal`.
After Codex reports, archive the prompt to `others/codex_prompts/done/` and commit — the loop is live.

## Self-check before finishing
1. No placeholder markers left in any written file (grep `FILL`).
2. No leakage from another project — the hard-rules section is near-empty, not cargo-culted.
3. Memory frontmatter schema correct (`name`, `description`, `metadata.{node_type,type,tier}`);
   `_handoff_state.md` has **no** frontmatter.
4. `codex-prompt` referenced; `xdu-hpc` referenced only if HPC was chosen.
5. The first Codex prompt is in `codex-prompt` format and tells Codex to write `AGENTS.md`.

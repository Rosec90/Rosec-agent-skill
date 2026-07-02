---
name: codex-prompt
description: >-
  Author a Codex prompt for this repo (the prompt the user runs in Codex via /goal).
  Use whenever Claude is about to write a task for Codex to implement/run — feature work,
  config + smoke, an HPC training launch, an eval/fetch task, a fixed-baseline screening arm.
  Holds the template skeleton, workflow recipes, scope-clamp phrasings, length rule, and
  steering knobs. Triggers: "write a prompt for codex", "author the codex task", "起一份提示词",
  "让 codex 实现", before saving anything to others/codex_prompts/*.md.
---

# codex-prompt

How I build a Codex prompt. The **hard red lines** (division of labor, real-bitstream rule,
qp63, etc.) live in `CLAUDE.md` (loaded every session) — this skill does NOT copy them, it
**points** at them so there is one source of truth. This skill holds the *procedure + template*.

## The division this skill exists to keep (OpenAI-sanctioned)
OpenAI's own named anti-pattern: *"Overloading the prompt with durable rules instead of moving
them into AGENTS.md or a skill."* So:
- **Durable repo rules → `AGENTS.md`** (dir layout, run conventions, tech rules). Don't restate
  them in the prompt — point: "follow AGENTS.md."
- **My standing cognition/decisions → my memory + `CLAUDE.md`.** Not the prompt.
- **The prompt carries ONLY the task-specific ask.** Pointers over re-explanation.

## Template skeleton (= OpenAI's Goal/Context/Constraints/Done-when + our scope guards)
Use these literal headers — the model is tuned on them:

```
# <short task title> — <one-line what+mode (e.g. "config + smoke + HPC launch, then STOP")>

## Workflow            # only if non-obvious (launch-and-stop, fetch, etc.) — see recipes below
<the operational shape: what to do, when to STOP, what is a SEPARATE later task>

## Context             # @-mention the real files/ckpts/configs; cite paths, don't re-explain
<the few load-bearing facts + pointers; "follow AGENTS.md" for conventions>

## Scope               # the concrete steps to do (numbered)
1. ...

## Done when           # acceptance — testable conditions, not vibes
- tests green; smoke reaches frame N finite; job in RUN state (id+queue); artifact X exists

## Out of scope (DO NOT)
<everything tempting-but-wrong: sleep/poll, eval-when-this-is-launch, low qp, new .md docs,
 trend narrative, BD-rate claims, scope creep>

## Report (objective facts only)
<exact facts to return: what ran, counts, job id+queue, errors, paths — NO trend/verdict>
```

## Scope-clamp phrasings (paste these to fight scope-creep + keep analysis ours)
GPT-5-class models over-build; clamp explicitly. Sanctioned phrasings:
- **"Implement EXACTLY and ONLY what this task specifies. Extra ideas → list as optional
  'Next steps', do NOT build them."**
- **"Report OBJECTIVE FACTS ONLY** (what ran, job/queue, counts, errors, artifact paths).
  **NO trend narrative, NO verdict, NO 'this looks better'** — trend analysis is done by the
  user, not Codex." (enforces CLAUDE.md division of labor)
- **"Don't dump file contents in the report — reference paths only."** (OpenAI's own advice)
- For launches: **"Do NOT sleep/poll-wait.** Confirm RUNNING, report job id, then END.
  <X> is a SEPARATE later task." (our Codex-long-sleep token-burn workaround)

## Length rule (UPDATED 2026-06-22 — old ≤4000 hard cap is gone, but)
- Codex no longer **hard-rejects** a >4000-char `/goal` — it auto-spills overflow to a file
  under `$CODEX_HOME`. **BUT that spill file can be UNREADABLE under a workspace-only sandbox**
  (it lives outside the workspace). So don't rely on auto-spill for our restricted runs.
- **Keep prompts tight by pointers-over-re-explanation** (still the right instinct). If a task
  genuinely needs a long spec, **put it in a repo file inside the workspace** (e.g. a config or
  `others/codex_prompts/<name>_spec.md`) and have the short prompt `@`-point at it — guaranteed
  readable under any sandbox. `wc -c` is no longer a gate, but bloat is still a smell.

## Steering knobs (tell the user when it matters)
- `reasoning_effort` is Codex's primary lever (none→xhigh). **Long autonomous work (training
  launch, long rollout, multi-step refactor) → suggest the user run at `high`/`xhigh`.**
  Well-scoped quick edits → low/medium is fine. (Set in Codex, not in the prompt text.)
- `/plan` (Codex plan mode) for genuinely ambiguous tasks — but our prompts are usually precise
  enough to skip it. Don't ask Codex to end with only a plan.

## Workflow recipes (the recurring shapes in this repo)
- **launch-and-stop** (HPC training): implement → local smoke (tiny, finite, bounded mem,
  warm-load sane) → submit via xdu-hpc → CONFIRM RUN state → report job id+queue → **END**.
  Eval is always a separate later task. (Codex CLI long-sleep burns tokens.)
- **eval / fetch**: run the cached eval harness under the FROZEN protocol hash → write JSON/CSV
  + figure → **rsync raw artifacts back to local** → report paths + the protocol hash. No verdict.
- **fixed-baseline screening arm**: fork from the SAME Phase-1 ckpt, same budget/seed/data-order,
  **only the one factor differs**; compare vs the cached control under its protocol hash. Config
  diff = the factor only. (See `project_fs_s2_stage3_blueprint`.)
- **config + verify-composition**: when the machinery already exists, the task is a config that
  inherits the substrate + a smoke that proves composition — say "don't rebuild, AGENTS.md:
  no reinventing wheels."

## Before handing the prompt to the user — self-check
1. Does it violate any CLAUDE.md red line? (real-bitstream not e_bpp; Codex runs/reports facts,
   I+user analyze; qp63; no new repo `.md` governance docs.)
2. Are Scope / Done-when / Out-of-scope all present and concrete?
3. Is every durable rule a POINTER (AGENTS.md / "don't reinvent"), not a restatement?
4. Long spec? → in a workspace file, `@`-pointed, not pasted past 4000 inline.
5. Scope-clamp + objective-facts-only phrasings present?
6. Save to `others/codex_prompts/<name>.md`; archive to `done/` + commit after the user runs it.

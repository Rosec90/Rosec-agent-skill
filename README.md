# Rosec-agent-skill

Personal Claude Code skills for the Claude + Codex collaboration workflow.

## Skills

- **`codex-prompt/`** — Author a Codex prompt (the task the user runs in Codex via `/goal`).
  Holds the prompt template skeleton, workflow recipes, scope-clamp phrasings, and steering knobs.
- **`project-bootstrap/`** — Scaffold the Claude+Codex collaboration framework for a new
  long/complex project: the `CLAUDE.md` operating contract, the three-tier memory system
  (cache / working / storage + `MEMORY.md` index + `_handoff_state.md`), and the first Codex
  bootstrap prompt. Templates live in `project-bootstrap/templates/`.

## Install

Copy the skill directories into your user-level skills folder:

```bash
cp -r codex-prompt project-bootstrap ~/.claude/skills/
```

Claude Code picks them up automatically on the next session.

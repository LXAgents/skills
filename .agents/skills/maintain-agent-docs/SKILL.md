---
name: maintain-agent-docs
description: Keep this repository's AGENTS.md, .agents/ and wiki accurate after adding, renaming or changing a skill or the plugin files. Use it only when AGENTS.md or another agent doc in this repository names it.
metadata:
  tags: agents/skill area/agent-docs
  updated: "2026-12-17"
---

# Maintain Agent Docs

Keep this repository's docs true; the general procedure is the installed `maintenance` skill, and this file names only what is specific here.

## When to Use

- A commit adds, renames or removes a folder under `skills/`.
- A commit changes `.claude-plugin/`.

## Steps

1. Follow the installed `maintenance` skill for the order of work.
2. New, renamed or removed skill: update the skill list in `AGENTS.md`, the table in `README.md`, the table in `wiki/reference/skills.md`, and the Related skills sections of the other skills.
3. Plugin name or marketplace change: update `wiki/guides/install.md` and keep both JSON files in step.
4. Version change (owner's approval only): `.claude-plugin/plugin.json` alone, then `.agents/state/project-status.md`.

## Verification

- `python -c "import json; [json.load(open(f)) for f in ['.claude-plugin/plugin.json', '.claude-plugin/marketplace.json']]"` succeeds.
- `ls skills` matches the tables in `README.md` and `wiki/reference/skills.md`.

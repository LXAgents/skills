---
name: Multiple Chats
description: Task record for skills 0.4.0 - the repo field of a task and one repository per slave.
tags: [agents/history]
date: 2026-12-18
updated: 2026-12-18
---

# Multiple Chats

Goal: the slave API skills describe slave 0.4.0: a `task` may name the one repository the slave works in, the slave clones it itself and refuses work for another repository. Asked for by the owner.

Order across repositories: `LXAgents/libs` 0.4.0 and `LXAgents/slave` 0.4.0 (the source of truth) first, then this repository.

| # | Task | Branch | PR |
|---|---|---|---|
| 1 | The record | `plan/multi-chat` | |
| 2 | One repository per slave in the skills | `docs/slave-repo` | |
| 3 | Release 0.4.0 | `release/0.4.0` | |

## Tasks

### Task 1 — plan/multi-chat

- This record, its line in the history index, the open-work item.

### Task 2 — docs/slave-repo

- `slave-api-work`: the optional `repo` field of `task`; one repository per slave, cloned by the slave; `failed` for another repository.
- `slave-api-status`: choose a slave by its repository. `wiki/reference/skills.md` names the field.

### Task 3 — release/0.4.0

- Version 0.4.0 in `.claude-plugin/plugin.json`, changelog `wiki/logs/0/4/0/CHANGELOG.md`, project status; open-work item removed. The tag `v0.4.0` is made on the merged default branch. The PR column is filled once the pull requests exist.

---
name: Project Status
description: What is true right now in the LXAgents skills repository.
tags: [agents/state]
updated: 2026-12-19
---

# Project Status

- Release 0.5.0 ([[2026-12-19-repo-chat]]): the skills describe slave 0.6.0: `query` and `reply` for questions about other repositories, `repo` in status.
- Release 0.4.0 ([[2026-12-18-multi-chat]]): the skills describe slave 0.4.0, one repository per slave through the `repo` field of `task`.
- Release 0.3.0 ([[2026-12-17-one-brain]]): plugin `lxagents-slave-api` with four skills for slave API version 2: connect, work, status, console. They describe slaves with one brain (slave 0.3.0) and say what earlier slaves do differently.
- Agents work here only when all six LXAgents repositories are cloned side by side (see `AGENTS.md`).

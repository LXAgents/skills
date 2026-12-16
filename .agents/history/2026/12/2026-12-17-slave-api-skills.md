---
name: Slave API Skills
description: Task record for the skills plugin that teaches a developer's agent to build a server for LXAgents slaves - plugin files, one skill per part of the slave API (connect, work, status, console), human docs; release 0.1.0.
tags: [agents/history]
date: 2026-12-17
updated: 2026-12-17
---

# Slave API Skills

Goal: another developer's agent can build its own server that takes LXAgents slaves, by following these skills.

Objective:

- A skill plugin laid out like the shared-instruction plugin: `.claude-plugin/plugin.json` (the only version), `.claude-plugin/marketplace.json`, `skills/{skill-name}/SKILL.md`, `README.md`, `wiki/`.
- One skill per part of the slave API: connect (join URL, TLS, WebSocket, hello and welcome), work (tasks, reports, questions, closing), status (load, ping), console. Each skill is the agent's instructions; no prompt to copy (owner's change at the release).
- No code. Facts come from the slave's public API page and `libs`.
- Written to `SKILL-CREATOR.md`. Test cases follow once the owner provides `references/schemas.md`.

Decided with the owner: decision 8 of the servers plan (version 0.1.0); the repository is on GitHub, worked through `gh` and pull requests.

## Task list

| # | Title | Branch | PR |
|---|---|---|---|
| 1 | Task record | `plan/skills` | |
| 2 | Plugin files | `feat/plugin` | |
| 3 | Connect skill | `feat/connect` | |
| 4 | Work skill | `feat/work` | |
| 5 | Status and console skills | `feat/status` | |
| 6 | Human docs | `docs/wiki` | |
| 7 | Release 0.1.0 | `release/0.1.0` | |

## Progress

### Task 2 — feat/plugin

- Plugin `lxagents-slave-api` in marketplace `lxagents-skills`, version 0.0.0 until the release. No `license` field: the repository has no license, and choosing one is the owner's call.

### Task 3 — feat/connect

- `slave-api-connect`, checked against `libs` `api::hello`, `api::token` and `pq`: pure ML-DSA-65 (empty context), 1952-byte keys, padded base64, exporter label `lxagents slave api v1`, `lxs1` plus 128 hex digits.

### Task 4 — feat/work

- `slave-api-work`, checked against `libs` `api::message`, `forge::slave_keys` and the slave's `work` module: ask ids are `{prompt id}.{n}`; a message to an unknown task comes back as a `tell`; kept messages are sent first after a rejoin.

### Task 5 — feat/status

- `slave-api-status` and `slave-api-console`, checked against `libs` `work::Load`, `platform::console` (lines masked before the tap) and the slave's session (first status on join, then every 60 s).

### Task 6 — docs/wiki

- `README.md` and wiki pages: overview, install (as a plugin, as plain skills, or by copying the prompts), the skills and the API version. No product names of any particular agent.

### Task 7 — release/0.1.0

- Version 0.1.0 in `plugin.json` (decision 8 of the servers plan). Changelog in `wiki/logs/0/1/0/CHANGELOG.md`. Repository skills: check against the API, maintain agent docs.
- Test cases are not in this release: they wait for `references/schemas.md` from the owner (known issue).
- Owner's change at the release: removed the "Prompt for your agent" copy box from every skill. The skill itself instructs the agent, so the box only repeated it.

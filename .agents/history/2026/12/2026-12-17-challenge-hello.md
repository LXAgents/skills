---
name: Challenge Hello
description: Task record for skills 0.2.0 - the connect skill teaches slave API version 2 (challenge handshake, CA certificate, proxies allowed, address and token as two slave settings).
tags: [agents/history]
date: 2026-12-17
updated: 2026-12-17
---

# Challenge Hello

Goal: a developer following these skills builds a server that version 2 slaves can join, including behind a proxy that ends HTTPS.

Objective:

- `slave-api-connect` describes slave API version 2 as libs 0.2.0 and slave 0.2.0 implement it: tokens issued per slave with a name, the slave's two settings `MASTER_URL` and `MASTER_AUTH_TOKEN`, TLS 1.3 with X25519MLKEM768 and a public CA certificate, the challenge, hello and welcome, deleting tokens.
- Overview, install guide, reference table and plugin description follow.

Decided with the owner: version 0.2.0; plugin stays without a license field. Depends on libs `v0.2.0` and slave 0.2.0.

## Task list

| # | Title | Branch | PR |
|---|---|---|---|
| 1 | Task record | `plan/challenge-hello` | #8 |
| 2 | Connect skill v2 | `docs/connect` | #9 |
| 3 | Release 0.2.0 | `release/0.2.0` | #10 |

## Progress

### Task 1 — plan/challenge-hello

Record and open-work item written.

### Task 2 — docs/connect

- `skills/slave-api-connect/SKILL.md` rewritten for version 2: named tokens and deleting them, `MASTER_URL` and `MASTER_AUTH_TOKEN`, TLS with a public CA certificate, proxies that end HTTPS, the challenge, hello and welcome (`N || K || "master"`), checks.
- Overview, install guide, skills reference, plugin and marketplace descriptions, `AGENTS.md`, and the `check-against-api` steps follow. Checked against libs 0.2.0: every `"type"` the skills name exists in `api`; `VERSION` 2, `DEFAULT_PATH` `/api/slave`, hello timeout 30 s in master.

### Task 3 — release/0.2.0

- `plugin.json` version 0.2.0, changelog `wiki/logs/0/2/0/CHANGELOG.md`. Open-work item removed; project status updated. GitHub release `v0.2.0` after the merge.

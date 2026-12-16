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
| 1 | Task record | `plan/challenge-hello` | |
| 2 | Connect skill v2 | `docs/connect` | |
| 3 | Release 0.2.0 | `release/0.2.0` | |

## Progress

### Task 1 — plan/challenge-hello

Record and open-work item written.

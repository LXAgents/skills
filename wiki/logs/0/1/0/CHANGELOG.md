# 0.1.0 — 2026-12-17

First release: four skills that teach an AI coding agent to build a server that takes LXAgents slaves, for slave API version 1.

**What you need to do:**

- Install the plugin `lxagents-slave-api`, or copy the skill folders. See [Install the skills](../../../../guides/install.md).
- Follow the skills in order: connect, work, status, console.

## Added

- `slave-api-connect`: join URLs, the server's ML-DSA-65 key, TLS 1.3 with X25519MLKEM768 only, the TLS exporter, hello and welcome.
- `slave-api-work`: tasks with keys for one prompt, reports, failures, questions and answers, steering and closing tasks, reports after a reconnect.
- `slave-api-status`: the status message every minute, choosing a slave, ping.
- `slave-api-console`: live console lines and a safe scrollback.
- Each skill is the agent's own instructions; nothing to copy.

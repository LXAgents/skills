# 0.5.0 — 2026-12-19

The work and status skills describe slave 0.6.0: its brain can ask the server about another repository, and its status names the repository it works in.

**What you need to do:**

- Update the plugin `lxagents-slave-api`.
- A server that wants slaves to learn about other repositories answers `query` with `reply`. A server that does not answer loses nothing: the brain gets no answer after 30 minutes and goes on.

## Added

- `slave-api-work`: `query` and `reply`, with who may be asked, no secrets in answers, and no questions that wait for each other.
- `slave-api-status`: `repo` in the status message.

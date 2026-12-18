# 0.4.0 — 2026-12-18

The work and status skills describe slaves that work in one repository, as slave 0.4.0 does: a `task` may name its `repo`, the slave clones it itself and refuses work for another repository.

**What you need to do:**

- Update the plugin `lxagents-slave-api`.
- A server that sends one slave work for several repositories: from slave 0.4.0 on, send `repo` with each task and use one slave per repository. Without `repo` nothing changes.

## Added

- `slave-api-work`: the optional `repo` field of `task`, how a slave binds to it and clones it, and the `failed` for another repository.

## Changed

- `slave-api-status`: choose a slave by the repository it is bound to.

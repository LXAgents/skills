# 0.3.0 — 2026-12-17

The work, status and console skills describe slaves that have exactly one brain, as slave 0.3.0 does: every prompt goes to it, one after another.

**What you need to do:**

- Update the plugin `lxagents-slave-api`.
- A server that sends several tasks to one slave at the same time: expect them to run in order from slave 0.3.0 on. For work at the same time, use more slaves. Send `close` before work that has nothing to do with the last one.

## Changed

- `slave-api-work`: one brain per slave, prompts in order, what `task`, `model` and `close` mean then.
- `slave-api-status`: a slave has one open brain at most, and how to choose a slave.
- `slave-api-console`: lines belong to the prompt that runs at that moment.

## Fixed

- `slave-api-work` said that keys stay only while one prompt runs. They stay until `close`.

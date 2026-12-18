---
name: slave-api-status
description: Read how busy a joined LXAgents slave is - the status message it sends right after joining and every minute (CPUs, free memory and disk, running and open tasks, how long each task has run) - and check it is alive with ping and pong. Use this skill whenever someone's server needs to show slaves as available or busy, pick which slave gets the next task, spot stuck or idle tasks, build a slaves dashboard, or notice that a slave went quiet, even if they only ask about "worker health" or "load balancing" for LXAgents slaves.
---

# Slave API: status

Know what each joined slave can take on. This assumes the slave already joined (see `slave-api-connect`); every message is one JSON object in a WebSocket text frame.

## The status message

The slave sends one right after it joins, then every 60 seconds:

```json
{"type":"status",
 "load":{"cpus":8,"memory_free":5368709120,"memory_total":17179869184,"disk_free":107374182400,"running":1,"open":1},
 "tasks":[{"task":"t-1","running_seconds":95}],
 "repo":"github/acme/api"}
```

| Field | Meaning |
|---|---|
| `load.cpus` | Logical CPUs the slave sees. |
| `load.memory_free`, `load.memory_total`, `load.disk_free` | Bytes, or `null` when the slave cannot tell. Show `null` as unknown, never as 0. |
| `load.running` | 1 while the slave's brain works on a prompt, else 0. |
| `load.open` | 1 while the slave has a brain that remembers earlier prompts, 0 before its first prompt and after a `close`. |
| `tasks` | That brain, if it is open. `running_seconds` is how long its current prompt has run, or `null` when it is idle. Keep reading it as a list: slaves before 0.3.0 can have several. |
| `repo` | The repository the slave is bound to, or `null` before its first (slave 0.6.0 and later; older slaves leave it out). |

Keep the latest status per slave and replace it on each message; nothing in it is a delta.

## Using it

- **Available or not.** A slave is available while its connection is open. Status says how busy it is, not whether it is there; a slave with no recent status but an open connection may simply be under heavy load.
- **Choosing a slave.** Follow-up work goes to the slave that did the earlier work, because only its brain remembers it. From slave 0.4.0 a slave works in one repository (`repo` in `slave-api-work`): keep which repository each slave is bound to (from 0.6.0 its status says so in `repo`), send work for a repository to its slave, and bind a new repository only to a slave that has none. New work goes to a slave with `running` 0 and enough free memory and disk; a busy slave makes it wait. Remember that a prompt you just sent shows up only in the next status.
- **Stuck work.** A brain whose `running_seconds` keeps growing far past what the job needs may be stuck. Look at its console (`slave-api-console`), steer it with a `message`, or `close` it (`slave-api-work`).
- **Finished work.** A brain that stays idle keeps its memory and your keys. Close it when nobody will continue the work.
- **Work from before a restart.** `tasks` can show a brain from before your server restarted. Its report still arrives (see `slave-api-work`).

## Ping

```json
{"type":"ping"}
```

The slave answers `{"type":"pong"}`. Use it to check a connection you suspect is dead, for example when no status has arrived for more than two minutes. WebSocket-level pings work too and are answered by the WebSocket layer; the JSON ping also proves the slave's message loop is running.

If neither a status nor a pong arrives, close the connection. The slave joins again by itself within a minute of noticing.

## Check your server

- Right after a slave joins, its status is on record.
- One minute later it has been replaced by a newer one.
- Sending a prompt makes `running` and `open` 1 in the next status; `close` makes `open` 0.
- A `null` memory or disk value shows as unknown.
- A ping gets a pong.

## Related skills

- `slave-api-connect`: how the slave joins.
- `slave-api-work`: sending tasks, closing them.
- `slave-api-console`: what a task is doing right now.

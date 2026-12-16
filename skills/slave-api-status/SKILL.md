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
 "load":{"cpus":8,"memory_free":5368709120,"memory_total":17179869184,"disk_free":107374182400,"running":1,"open":2},
 "tasks":[{"task":"t-1","running_seconds":95},{"task":"t-2","running_seconds":null}]}
```

| Field | Meaning |
|---|---|
| `load.cpus` | Logical CPUs the slave sees. |
| `load.memory_free`, `load.memory_total`, `load.disk_free` | Bytes, or `null` when the slave cannot tell. Show `null` as unknown, never as 0. |
| `load.running` | Tasks whose brain is working on a prompt now. |
| `load.open` | Tasks open on the slave: running, or idle and waiting for a follow-up prompt. |
| `tasks` | One entry per open task. `running_seconds` is how long its current prompt has run, or `null` when the task is idle. |

Keep the latest status per slave and replace it on each message; nothing in it is a delta.

## Using it

- **Available or not.** A slave is available while its connection is open. Status says how busy it is, not whether it is there; a slave with no recent status but an open connection may simply be under heavy load.
- **Choosing a slave.** Prefer slaves with fewer `running` tasks relative to `cpus`, and enough free memory and disk for the job. Remember that a task you just sent shows up only in the next status.
- **Stuck tasks.** A task whose `running_seconds` keeps growing far past what the job needs may be stuck. Look at its console (`slave-api-console`), steer it with a `message`, or `close` it (`slave-api-work`).
- **Idle tasks.** Tasks that stay `null` for a long time hold memory on the slave. Close the ones nobody will continue.
- **Tasks you did not send.** `tasks` lists everything open on the slave, including tasks from before your server restarted. Their reports still arrive (see `slave-api-work`).

## Ping

```json
{"type":"ping"}
```

The slave answers `{"type":"pong"}`. Use it to check a connection you suspect is dead, for example when no status has arrived for more than two minutes. WebSocket-level pings work too and are answered by the WebSocket layer; the JSON ping also proves the slave's message loop is running.

If neither a status nor a pong arrives, close the connection. The slave joins again by itself within a minute of noticing.

## Check your server

- Right after a slave joins, its status is on record.
- One minute later it has been replaced by a newer one.
- Sending a task changes `running` and `open` in the next status; closing it lowers `open`.
- A `null` memory or disk value shows as unknown.
- A ping gets a pong.

## Prompt for your agent

```text
My server accepts LXAgents slaves over a WebSocket (one JSON object per text frame). Add slave
status, following the LXAgents slave API:

- The slave sends {"type":"status","load":{"cpus","memory_free","memory_total","disk_free",
  "running","open"},"tasks":[{"task","running_seconds"}]} right after joining and every 60 s.
  Memory and disk are bytes or null (unknown). running_seconds is null for an idle task.
- Keep only the latest status per slave. Show each slave as available while its connection is
  open, with its CPUs, free memory and disk, and running/open task counts.
- When choosing a slave for new work, prefer fewer running tasks per CPU and enough free memory.
- Send {"type":"ping"} if no status arrived for 2 minutes; the slave answers {"type":"pong"}.
  Close the connection if nothing comes back; the slave rejoins by itself.
- Ignore message types I do not know.
```

## Related skills

- `slave-api-connect`: how the slave joins.
- `slave-api-work`: sending tasks, closing them.
- `slave-api-console`: what a task is doing right now.

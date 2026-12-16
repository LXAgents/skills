---
name: slave-api-work
description: Send work to a joined LXAgents slave and handle everything it sends back - task messages with per-prompt keys, started, report, failed, tell, ask and answer, message, close and closed, and what to do when the connection drops mid-task. Use this skill whenever someone's server, bot, scheduler or agent needs to give an LXAgents slave a prompt, continue or close a slave task, approve or deny what a slave's agent wants to do, pass GitHub, GitLab or model keys to a slave, or match slave reports to the prompts that caused them, even if they only say "run this on a slave" or "dispatch to a worker".
---

# Slave API: work

Give a joined slave prompts and collect the results. This assumes the slave already joined your server (see `slave-api-connect`): you hold its WebSocket, and every message is one JSON object in a text frame.

A slave runs each **task** with its own AI agent (a "brain"). A task stays open after it answers, so later prompts can continue the same conversation, until you close it.

## The exchange at a glance

```
server                                   slave
  task {id:"p1", prompt, keys}  ───────▶
                                ◀───────  started {id:"p1", task:"t-1", model}
                                ◀───────  tell {task:"t-1", message}      (any number)
                                ◀───────  ask {id:"p1.1", task:"t-1", question}
  answer {id:"p1.1", yes:true}  ───────▶
                                ◀───────  report {id:"p1", task:"t-1", text}
  task {id:"p2", task:"t-1", prompt} ──▶  (continues the same brain)
  close {task:"t-1"}            ───────▶
                                ◀───────  closed {task:"t-1", text}
```

## Sending a prompt

```json
{"type":"task","id":"p1","prompt":"Clone https://github.com/acme/api and make the failing tests pass","model":"<platform>/<model>","keys":{"github":"...","models":{"openrouter":"..."}}}
```

- `id`: your id for this prompt, unique for the connection's lifetime and beyond (reports can arrive after a reconnect). Every answer about this prompt carries it.
- `task`: leave it out to start a new task with a new brain. Set it to a task id from an earlier `started` to continue that brain with its memory of earlier prompts.
- `model`: optional, `{platform}/{model}` in lowercase. Without it the slave uses its default.
- `keys`: the credentials for this one prompt. The slave keeps none of its own, so a prompt that needs a model, a repository or an API gets its keys here:
  - `github`, `gitlab`: tokens as strings.
  - `models`: an object from provider name to key, for remote providers (for example `{"openrouter": "..."}`).
  - `custom`: a list of custom model providers, each `{"name","base_url","format","auth_header","auth_prefix","path","headers","models","api_key"}`.
  - Anything else is ignored. The slave holds the keys only while this prompt runs and masks them in everything it prints.

Send keys only over the authenticated connection, never in a join URL, and only the ones the prompt needs: each key you send is usable by that slave's agent for the length of the prompt.

## What comes back

| `type` | Fields | Do this |
|---|---|---|
| `started` | `id`, `task`, `model` | Remember `task` for this prompt. Show the person which model runs it. |
| `tell` | `task`, `message` (object) | Something the brain wants the person to see while it works: progress, a finding, a question it cannot ask through `ask`. Show it; no reply is expected. |
| `ask` | `id`, `task`, `question` | The brain wants approval before an action. Reply with `answer` (below). |
| `report` | `id`, `task`, `text` | The final answer to prompt `id`. The task stays open. |
| `failed` | `id`, `error` | Prompt `id` did not start (for example: unknown `task`, no usable model key) or did not finish. No `started` may have come before it. |
| `closed` | `task`, `text` or `error` | The result of your `close`. |

Expect exactly one `report` or `failed` for each prompt `id`. Match on `id`, never on arrival order: two prompts in two tasks run at the same time and finish in any order.

## Answering questions

```json
{"type":"answer","id":"p1.1","yes":true}
```

- Use the `id` from the `ask`. Ask ids are their own namespace (the slave builds them from the prompt id), so do not mix them with prompt or task ids.
- The brain is blocked until it gets an answer. With no answer in 10 minutes, or if the connection drops, the slave takes it as **no** and the brain carries on without the action.
- Put the question in front of a person if a person is responsible for what the slave does. Answering `yes` automatically to everything turns off the slave's last safety check.

## Steering and closing a task

```json
{"type":"message","task":"t-1","text":"Use the staging database, not production"}
{"type":"close","task":"t-1"}
```

- `message` reaches the running brain of `task` at its next step. If the task does not exist, the slave sends back a `tell` saying the message was not delivered.
- `close` ends the brain once it is idle and frees its memory on the slave. The slave answers `closed` with the brain's closing text, or an `error`. Close tasks you no longer need; open tasks count against the slave's capacity (see `slave-api-status`).

## When the connection drops

- Brains keep running on the slave. Their `report`, `failed`, `tell` and `closed` messages are kept (the newest 1000) and sent first when the slave joins again. So a report can arrive on a *new* connection: keep pending prompt ids per slave, not per connection.
- `ask` messages are not kept. An open question is answered **no** when the connection drops.
- Decide what your server does with a prompt whose slave is gone: wait for the slave to come back, or tell the person it failed. If you mark it failed, a late `report` for it may still arrive; ignore it or attach it to the old prompt, but do not treat it as an answer to a newer one.

## Check your server

- A new prompt gets `started` and then one `report` or `failed` with the same `id`.
- A prompt with `task` set to that task's id continues it: the brain remembers the first prompt.
- A prompt with an unknown `task` gets `failed`.
- An `ask` left unanswered for 10 minutes ends as no; one answered `yes` lets the action happen.
- Restart your server while a long prompt runs: after the slave joins again, its `report` arrives.
- No key appears in your logs, your database, or any page.

## Prompt for your agent

Copy this into your own coding agent once the handshake works:

```text
My server already accepts LXAgents slaves over a WebSocket (one JSON object per text frame).
Add sending work to a slave and handling its replies, following the LXAgents slave API:

- Send {"type":"task","id":<unique prompt id>,"prompt":<text>,"task":<optional open task id>,
  "model":<optional "{platform}/{model}">,"keys":{"github","gitlab","models":{provider:key},
  "custom":[...]}}. Include only the keys this prompt needs. Never log keys.
- Track each prompt id per slave (not per connection) until one "report" {id,task,text} or
  "failed" {id,error} arrives. "started" {id,task,model} tells me which task runs it; keep the
  task id so later prompts can continue it with "task".
- "tell" {task,message}: show message to the user; no reply.
- "ask" {id,task,question}: show the question to a person and send {"type":"answer","id","yes"}.
  Unanswered after 10 minutes or on disconnect, the slave treats it as no.
- "message" {task,text} steers a running task; "close" {task} ends it and the slave replies
  "closed" {task, text or error}.
- After a reconnect the slave first sends the report, failed, tell and closed messages it kept;
  match them to pending prompts by id.
- Ignore message types I do not know.
```

## Related skills

- `slave-api-connect`: how the slave joins.
- `slave-api-status`: which tasks are open and how busy the slave is.
- `slave-api-console`: the slave's live console, useful to watch a task run.

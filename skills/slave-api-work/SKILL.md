---
name: slave-api-work
description: Send work to a joined LXAgents slave and handle everything it sends back - task messages with per-prompt keys, started, report, failed, tell, ask and answer, query and reply, message, close and closed, and what to do when the connection drops mid-task. Use this skill whenever someone's server, bot, scheduler or agent needs to give an LXAgents slave a prompt, continue or close a slave task, approve or deny what a slave's agent wants to do, answer a slave's question about another repository, pass GitHub, GitLab or model keys to a slave, or match slave reports to the prompts that caused them, even if they only say "run this on a slave" or "dispatch to a worker".
---

# Slave API: work

Give a joined slave prompts and collect the results. This assumes the slave already joined your server (see `slave-api-connect`): you hold its WebSocket, and every message is one JSON object in a text frame.

A slave has exactly one AI agent (its "brain"). Every prompt you send reaches it, and it remembers the earlier ones until you close it. `task` in the messages is that brain's id. Slaves before 0.3.0 opened a new brain for each prompt without `task`; always sending the id from the last `started` works with both.

## The exchange at a glance

```
server                                   slave
  task {id:"p1", prompt, keys}  ───────▶
                                ◀───────  started {id:"p1", task:"t-1", model}
                                ◀───────  tell {task:"t-1", message}      (any number)
                                ◀───────  ask {id:"p1.1", task:"t-1", question}
  answer {id:"p1.1", yes:true}  ───────▶
                                ◀───────  query {id:"p1.q1", task:"t-1", repo, question}
  reply {id:"p1.q1", text}      ───────▶
                                ◀───────  report {id:"p1", task:"t-1", text}
  task {id:"p2", prompt}        ───────▶  (the same brain, after p1)
  close {task:"t-1"}            ───────▶
                                ◀───────  closed {task:"t-1", text}
```

## Sending a prompt

```json
{"type":"task","id":"p1","prompt":"Make the failing tests pass","model":"<platform>/<model>","keys":{"github":"...","models":{"openrouter":"..."}},"repo":"github/acme/api"}
```

- `id`: your id for this prompt, unique for the connection's lifetime and beyond (reports can arrive after a reconnect). Every answer about this prompt carries it.
- `task`: optional. It does not choose a brain, because there is only one; an unknown or old id is fine. To start with an empty memory, `close` first.
- `model`: optional, `{platform}/{model}` in lowercase. It moves the brain to that model from this prompt on. Without it the brain keeps its model, at first the slave's default.
- `keys`: the credentials for the work. The slave keeps none of its own, so a prompt that needs a model, a repository or an API gets its keys here:
  - `github`, `gitlab`: tokens as strings.
  - `models`: an object from provider name to key, for remote providers (for example `{"openrouter": "..."}`).
  - `custom`: a list of custom model providers, each `{"name","base_url","format","auth_header","auth_prefix","path","headers","models","api_key"}`.
  - Anything else is ignored. The slave keeps the keys in memory until you close the brain, never on disk, and masks them in everything it prints.
- `repo`: optional, `github/{owner}/{name}` or `gitlab/{group}/.../{name}` (slave 0.4.0 and later). A slave works in exactly one repository. The first `repo` it gets binds it for good, also after a restart; it clones the repository with the `github` or `gitlab` key of the task when the clone is missing, and tells its brain to work only there. A `task` with another `repo` gets `failed` ("this slave works only in ..."). Without `repo`, a bound slave still works in its repository; an unbound one works as before. Send work for several repositories to several slaves. Older slaves ignore the field.

Send keys only over the authenticated connection, never in a join token, and only the ones the prompt needs: each key you send is usable by that slave's agent until `close`. Because all prompts share one brain, send a slave work for one person or one trust level only, and close it before it works for another.

## What comes back

| `type` | Fields | Do this |
|---|---|---|
| `started` | `id`, `task`, `model` | Remember `task` for this prompt. Show the person which model runs it. |
| `tell` | `task`, `message` (object) | Something the brain wants the person to see while it works: progress, a finding, a question it cannot ask through `ask`. Show it; no reply is expected. |
| `ask` | `id`, `task`, `question` | The brain wants approval before an action. Reply with `answer` (below). |
| `query` | `id`, `task`, `repo`, `question` | The brain asks about another repository (slave 0.6.0 and later). Reply with `reply` (below). |
| `report` | `id`, `task`, `text` | The final answer to prompt `id`. The brain stays open and remembers. |
| `failed` | `id`, `error` | Prompt `id` did not start (for example: an unusable `model`, no usable model key) or did not finish. No `started` may have come before it. |
| `closed` | `task`, `text` or `error` | The result of your `close`. |

Expect exactly one `report` or `failed` for each prompt `id`. Match on `id`. Prompts to one slave run one at a time in the order they arrive, and `started` comes when a prompt's turn has come, so a waiting prompt has no `started` yet. For work at the same time, use several slaves.

## Answering questions

```json
{"type":"answer","id":"p1.1","yes":true}
```

- Use the `id` from the `ask`. Ask ids are their own namespace (the slave builds them from the prompt id), so do not mix them with prompt or task ids.
- The brain is blocked until it gets an answer. With no answer in 10 minutes, or if the connection drops, the slave takes it as **no** and the brain carries on without the action.
- Put the question in front of a person if a person is responsible for what the slave does. Answering `yes` automatically to everything turns off the slave's last safety check.

## Answering questions about other repositories

A slave works in one repository. When its brain needs facts from another one, such as the port a service listens on or the shape of an API, it calls its tool `ask_repository` and the slave (0.6.0 and later) sends:

```json
{"type":"query","id":"p1.q1","task":"t-1","repo":"github/acme/web","question":"Which port does the web service listen on?"}
```

Answer with the text, or with the reason there is none:

```json
{"type":"reply","id":"p1.q1","text":"8080, set by PORT in deploy/web.yaml"}
{"type":"reply","id":"p1.q1","error":"you cannot open github/acme/web"}
```

- Use the `id` from the `query`; query ids are their own namespace, like ask ids.
- Find the answer where the person whose prompt the slave works on may look: check that they can open `repo` now, and answer from that repository only. Never answer with secrets. Refusing is fine; the brain goes on without the answer.
- Questions can chain: the answer may need another slave, whose brain asks again. Do not let two questions wait for each other: while you answer one question, refuse further questions from the work that answers it.
- The brain waits up to 30 minutes for the reply, and gets no answer if the connection drops. The slave refuses a question about its own repository and asks nothing while it is not joined, so a `query` never arrives late.

## Steering and closing

```json
{"type":"message","task":"t-1","text":"Use the staging database, not production"}
{"type":"close","task":"t-1"}
```

- `message` reaches the brain at its next step, while it works on a prompt. If the brain is idle or closed, the slave sends back a `tell` saying the message was not delivered; send a prompt instead.
- `close` clears the brain: its conversation, the keys you sent, and the repository folders only it used. The slave answers `closed` with a text, or an `error` while prompts still run or wait. The next prompt starts a brain with an empty memory and a new `task` id. Close before unrelated work, so old work does not confuse the new one.

## When the connection drops

- Brains keep running on the slave. Their `report`, `failed`, `tell` and `closed` messages are kept (the newest 1000) and sent first when the slave joins again. So a report can arrive on a *new* connection: keep pending prompt ids per slave, not per connection.
- `ask` and `query` messages are not kept. An open question is answered **no** when the connection drops; an open query gets no answer.
- Decide what your server does with a prompt whose slave is gone: wait for the slave to come back, or tell the person it failed. If you mark it failed, a late `report` for it may still arrive; ignore it or attach it to the old prompt, but do not treat it as an answer to a newer one.

## Check your server

- A new prompt gets `started` and then one `report` or `failed` with the same `id`.
- A second prompt reaches the same brain, with or without `task`: it remembers the first prompt, and its `started` carries the same `task`.
- Two prompts sent at once are answered in the order you sent them.
- After `close`, the next prompt has a new `task` id and remembers nothing.
- An `ask` left unanswered for 10 minutes ends as no; one answered `yes` lets the action happen.
- A prompt that makes the brain ask about another repository gets a `query`; your `reply` text shows up in its `report`.
- Restart your server while a long prompt runs: after the slave joins again, its `report` arrives.
- No key appears in your logs, your database, or any page.

## Related skills

- `slave-api-connect`: how the slave joins.
- `slave-api-status`: whether the brain is open and how busy the slave is.
- `slave-api-console`: the slave's live console, useful to watch a task run.

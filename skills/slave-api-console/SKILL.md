---
name: slave-api-console
description: Show a joined LXAgents slave's live console - the console messages it streams for everything it prints, with secrets already masked - and keep a scrollback for people who open the page later. Use this skill whenever someone's server needs live logs, a terminal view, a log tail or a debugging view of an LXAgents slave or of a task running on it, or asks why a slave task is slow or stuck and wants to watch it, even if they only say "show me what the worker is doing".
---

# Slave API: console

Let people watch a slave work. This assumes the slave already joined (see `slave-api-connect`); every message is one JSON object in a WebSocket text frame.

## The console message

```json
{"type":"console","line":"cloning https://github.com/acme/api into t-1/api"}
```

- The slave sends one for everything it prints: its own start-up and connection messages, and what each task's brain prints while it works.
- Secrets are already masked: keys the slave holds appear as their labels, never as values. Mask again anyway if your server adds anything to the line.
- `line` can hold more than one line of text. Split on newlines if you show or count lines.
- There is no task field: lines from several tasks running at once interleave. Use the task ids that appear in the text, or the timing of `started` and `report` (see `slave-api-work`), to relate a line to a task.
- Lines are not kept while the slave is disconnected. After it joins again you see only what it prints from then on.

## Showing it

- **Keep a bounded scrollback per slave**, for example the last 1000 lines, so a person who opens the console sees recent history first, then new lines as they come. Never keep it unbounded: a busy slave prints a lot.
- **Stream to the browser** with server-sent events or a WebSocket. Send the scrollback first, then live lines, in order.
- **Treat every line as untrusted text.** It comes from an agent that read repositories and web pages. Escape it before putting it in HTML (or set it as text, not markup), and never run anything it contains.
- **Protect the page.** A console shows file paths, repository names and the agent's reasoning. Put it behind the same login as the rest of your server.
- Use a monospace font and keep the view pinned to the bottom unless the person scrolled up.

## Check your server

- Starting a task on the slave shows its first lines within a second or two.
- Opening the console page later shows the earlier lines, then live ones.
- A line containing `<script>` shows as text.
- The scrollback stops growing at its limit.
- No key value ever appears in a line (send a task with a test key and search the scrollback for it).

## Prompt for your agent

```text
My server accepts LXAgents slaves over a WebSocket (one JSON object per text frame). Add a live
console for each slave, following the LXAgents slave API:

- The slave sends {"type":"console","line":<text>} for everything it prints. Secrets are already
  masked. A line may contain newlines; there is no task field.
- Keep the last 1000 lines per slave in memory.
- Add a page per slave, behind my login, that shows the kept lines and then new ones live (server-
  sent events or a WebSocket), in a monospace view that stays at the bottom unless scrolled up.
- Treat lines as untrusted: insert them as text, never as HTML.
- Ignore message types I do not know.
```

## Related skills

- `slave-api-connect`: how the slave joins.
- `slave-api-work`: tasks, reports and questions.
- `slave-api-status`: load and open tasks.

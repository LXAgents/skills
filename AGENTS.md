# Agent Entry File

LXAgents skills: a skill plugin that teaches a developer's agent to build a server that takes LXAgents slaves over the public slave API. Documentation only, no code. Written for AI agents, not human readers; human docs are `README.md` and `wiki/`.

## Workspace (strict)

This repository works only together with the five other LXAgents repositories. Before any task, all six must be cloned as sibling folders of this one:

| Folder | Repository |
|---|---|
| `libs` | https://gitlab.com/LXAgents/libs (private) |
| `cli` | https://gitlab.com/LXAgents/cli (private) |
| `prompts` | https://github.com/LXAgents/prompts (public) |
| `master` | https://gitlab.com/LXAgents/master (private) |
| `slave` | https://gitlab.com/LXAgents/slave (private) |
| `skills` | https://github.com/LXAgents/skills (public) |

1. From this repository's root, list what is missing: `for r in libs cli prompts master slave skills; do test -d ../$r/.git || echo "$r"; done`
2. Clone each missing one next to this repository: `git clone {Repository URL}.git ../{Folder}`. The private repositories need git credentials for gitlab.com, such as a credential helper that reads `GITLAB_API_KEY`. Never put a token in the URL or on a command line.
3. If any clone fails, stop: do no work in this repository, and tell the owner which repositories could not be cloned and the error git gave.

This rule comes from the owner and has no exceptions.

## Status

Current state: [project-status](.agents/state/project-status.md). In-flight work: [open-work](.agents/state/open-work.md).

## Repository Map

- `.claude-plugin/plugin.json` — the plugin `lxagents-slave-api`; holds the only version.
- `.claude-plugin/marketplace.json` — the marketplace `lxagents-skills` listing this plugin from `./`.
- `skills/{skill-name}/SKILL.md` — one skill per part of the slave API:
  - `slave-api-connect` — slave API version 2: named join tokens, the server key, TLS with X25519MLKEM768 and a public CA certificate (proxies allowed), the WebSocket, challenge, hello and welcome.
  - `slave-api-work` — task (with its repository), started, report, failed, tell, ask and answer, query and reply (questions about other repositories), message, close and closed; the one brain; keys; one repository per slave; reconnects.
  - `slave-api-status` — the status message (load, the open brain, the bound repository), ping and pong.
  - `slave-api-console` — console lines, scrollback, showing them safely.
- `.gitignore` — ignores `.agents/plans/`, `.env*`, skill test workspaces (`*-workspace/`).
- `.gitattributes` — every text file checks out with LF.
- `README.md` — short human summary and the skills table, linking into `wiki/`.
- `wiki/` — human docs: `information/overview.md`, `guides/install.md`, `reference/skills.md` (skills, messages, API version); release notes in `logs/{major}/{minor}/{patch}/CHANGELOG.md`.
- `.agents/` — agent docs, state, history, decisions.

## Agent Docs

- State: [project-status](.agents/state/project-status.md), [open-work](.agents/state/open-work.md), [known-issues](.agents/state/known-issues.md)
- History: [history-index](.agents/history/history-index.md)
- Decisions: [decisions-index](.agents/decisions/decisions-index.md)
- Skills: [Check Against the API](.agents/skills/check-against-api/SKILL.md) — before a release, and after the slave API changes in `libs` or `slave`. [Maintain Agent Docs](.agents/skills/maintain-agent-docs/SKILL.md) — after adding, renaming or changing a skill or the plugin files.

## Rules

- No code: no scripts, no source files, no code samples beyond protocol messages (JSON), URLs and shell commands a developer types.
- The slave API's source of truth is `../slave/wiki/reference/slave-api.md` and the `api` module of `../libs`. When they change, these skills change in the same release.
- The version lives only in `.claude-plugin/plugin.json`. `SKILL.md` frontmatter has `name` and `description` only.
- Skills follow `../SKILL-CREATOR.md` (the workspace root copy): pushy descriptions that say when to trigger, imperative instructions that explain why, `SKILL.md` under 500 lines.
- Public repository: never write tokens, private repository contents beyond the public protocol, or the owner's personal details.
- GitHub: work through `gh` and pull requests.

# LXAgents skills

Skills that teach an AI coding agent to build a server that takes LXAgents slaves. An LXAgents slave runs AI agent tasks on its own machine and dials one server over the public slave API; these skills explain that API step by step, so you can write that server yourself in any language.

The repository is a skill plugin (`lxagents-slave-api`) with four skills:

| Skill | Teaches |
|---|---|
| [slave-api-connect](skills/slave-api-connect/SKILL.md) | Join URLs, post-quantum TLS, the signed hello and welcome |
| [slave-api-work](skills/slave-api-work/SKILL.md) | Sending prompts to a slave's one brain, reports, questions and answers, closing it |
| [slave-api-status](skills/slave-api-status/SKILL.md) | The slave's load and whether its brain is busy; ping |
| [slave-api-console](skills/slave-api-console/SKILL.md) | The slave's live console |

Each skill is written for the agent itself: install the plugin and ask your agent to build the server. No code here.

- [What this is](wiki/information/overview.md)
- [Install the skills](wiki/guides/install.md)
- [The skills and the API version](wiki/reference/skills.md)

# The skills and the API version

| Skill | Messages it covers |
|---|---|
| `slave-api-connect` | `challenge`, `hello`, `welcome`, `refused` (version 2); the join token and the slave's `MASTER_URL` and `MASTER_AUTH_TOKEN` |
| `slave-api-work` | `task` (with an optional `repo`), `message`, `close`, `answer` (to the slave); `started`, `report`, `failed`, `tell`, `ask`, `closed` (from the slave) |
| `slave-api-status` | `status`, `ping`, `pong` |
| `slave-api-console` | `console` |

The skills describe slave API **version 1**, the `version` in the hello and welcome. Both sides ignore message types they do not know, so new message types can appear without a new version. A change to an existing message or to the handshake raises the version, and these skills change with it.

The plugin's own version is in `.claude-plugin/plugin.json`. Release notes are in `wiki/logs/{major}/{minor}/{patch}/CHANGELOG.md`.

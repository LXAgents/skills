---
name: check-against-api
description: Check every skill in this repository against the slave API as libs and the slave implement it - message types and fields, the handshake, timings and limits - before a release or after the protocol changes. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/accuracy
  updated: "2026-12-17"
---

# Check Against the API

The skills here are only useful while they match what real slaves do. The source of truth is code in sibling repositories, not this repository.

## When to Use

- Before a release branch.
- After a change in `../libs/src/api/`, `../libs/src/pq/`, `../slave/src/` or `../slave/wiki/reference/slave-api.md`.

## Steps

1. Message types and fields: compare each `type` and field named in `skills/*/SKILL.md` with `../libs/src/api/message.rs` (`to_json` and `from_json`) and `../libs/src/api/hello.rs`.
2. Handshake: what each side signs (`slave_hello` and `welcomed` in `../libs/src/api/hello.rs`), token prefix and length and the default path `DEFAULT_PATH` (`../libs/src/api/token.rs`), protocol version (`VERSION` in `../libs/src/api/mod.rs`), certificate check (`client_config` in `../libs/src/pq/tls.rs`).
3. Timings and limits: status interval (`../slave/src/master/session.rs`), retry schedule (`../libs/src/api/retry.rs`), kept messages and the answer timeout (`../slave/src/work/`).
4. Keys: field names in `for_slave` and `from_master` (`../libs/src/forge/slave_keys.rs`).
5. Fix every mismatch in the skill, and in `wiki/reference/skills.md` if a message moved between skills.

## Verification

- `grep -rhoE '"type":"[a-z]+"' skills | sort -u` lists only types that appear in `../libs/src/api/`.
- Every number a skill states (60 s, 10 minutes, 1000, 1 minute, 5 minutes, 50) appears in the code named above.

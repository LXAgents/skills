# Install the skills

The repository is a skill plugin: `.claude-plugin/plugin.json` names the plugin `lxagents-slave-api`, and `.claude-plugin/marketplace.json` lists it in the marketplace `lxagents-skills`.

## As a plugin

If your agent supports plugin marketplaces, add this repository (`LXAgents/skills` on GitHub) as a marketplace, then install the plugin `lxagents-slave-api` from it. The four skills load when a request matches their descriptions, for example "make my server accept LXAgents slaves".

## As plain skills

If your agent reads skills from a folder, copy the folders under `skills/` into it. Each folder holds one `SKILL.md` with a `name` and a `description`.

## Without skill support

Open a skill's `SKILL.md`, copy the prompt from its **Prompt for your agent** section, and give it to any coding agent. Do them in order: connect, work, status, console.

## Check it works

Ask your agent: "How does an LXAgents slave prove it owns its join token?" With the skills installed it explains the hello: an ML-DSA-65 signature over the TLS exporter bytes followed by `slave`, and the SHA3-256 of the join secret.

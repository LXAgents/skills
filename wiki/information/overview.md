# What this is

LXAgents has two server programs. A **master** runs an AI agent behind a website and hands work to **slaves**; each slave runs the tasks it is given with its own agent and reports back. Slaves dial the master; the master never connects to them.

The connection between them is the **slave API**, and it is public: any server that speaks it can take LXAgents slaves. These skills teach an AI coding agent to build such a server, in four parts that follow the order you need them:

1. **Connect.** The slave joins with your server's address and a token your server issued (`MASTER_URL` and `MASTER_AUTH_TOKEN`). The connection is TLS 1.3 with the post-quantum key exchange X25519MLKEM768 only and a public CA certificate, possibly at a proxy in front of your server, and both sides prove who they are with ML-DSA-65 signatures over a fresh challenge (protocol version 2).
2. **Work.** Your server sends prompts, with the keys each prompt needs; the slave answers with progress, questions for approval, and a report.
3. **Status.** Every minute the slave says how busy it is.
4. **Console.** The slave streams what it prints, with secrets masked.

The skills describe behaviour, messages and checks. They contain no code, so they work for a server written in any language.

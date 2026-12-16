---
name: slave-api-connect
description: Build the server side of the LXAgents slave API handshake - issue join URLs, accept a slave over TLS 1.3 with X25519MLKEM768 only, upgrade to a WebSocket, verify the slave's ML-DSA-65 hello bound to the TLS session, and answer with a signed welcome or a refusal. Use this skill whenever someone wants their own server, master, controller or dashboard to take LXAgents slaves, asks how a slave joins or why a slave cannot join, mentions MASTER_URL, join tokens, lxs1 tokens, the hello or welcome message, or post-quantum TLS for slaves, even if they never say "slave API".
---

# Slave API: connect

Build the part of a server that lets an LXAgents slave join. After this skill, the server holds an open, authenticated WebSocket to the slave; the `slave-api-work`, `slave-api-status` and `slave-api-console` skills cover what travels over it.

The slave always dials the server. The server never opens a connection to a slave, so it needs one reachable port and nothing on the slave's side.

## What you are building

1. A way to **issue join URLs**, one per slave.
2. A **TLS 1.3 listener** that accepts only the X25519MLKEM768 key exchange.
3. A **WebSocket endpoint** on that listener.
4. The **hello check** and the **welcome** answer, both bound to the TLS session.
5. A **long-lived server key** (ML-DSA-65), because every join URL names it.

Do these in order: each step depends on the one before it.

## 1. The server key

Generate one ML-DSA-65 key pair (FIPS 204) and keep it across restarts, for example as a 32-byte seed in a file only the server can read. Every join URL carries the SHA3-256 hash of the public key, so a new key breaks every URL already handed out, and every slave that joined with one.

- Public key: the standard 1952-byte encoding. Signatures: 3309 bytes, pure ML-DSA-65 with an empty context string.
- On the wire both are standard base64 (with padding).
- Use a reviewed library for ML-DSA and SHA3. Do not write either yourself.

## 2. Join URLs

```
wss://{host}[:{port}]{path}?join=lxs1{server key hash: 64 hex}{secret: 64 hex}
```

- The token is `lxs1` followed by 128 lowercase hex digits: 32 bytes of SHA3-256 of the server's public key, then 32 random bytes from the operating system.
- Keep only SHA3-256 of the secret, never the secret itself, so a leaked token list cannot be replayed.
- Show the URL to the person once. It is the slave's only setting (`MASTER_URL`).
- The token holds no private key and no API key, and must stay that way: anyone who sees the URL can join once with it.
- `host` must be the name the slave will dial. Default port 443. The LXAgents master uses port 8443 and path `/api/slave`.

The slave dials the URL **without** the `join` parameter. The secret reaches the server only inside the encrypted hello, so it never appears in access logs.

## 3. TLS

- TLS 1.3 only. Key exchange group **X25519MLKEM768 only**. A slave offers nothing else, and it refuses to downgrade, so a server without this group fails every handshake.
- Any certificate works, including a self-signed one made at start-up. The slave does not check the certificate chain; it proves the server's identity in step 5. A real certificate is still useful for browsers if the same port serves a website.
- Do not put a TLS-terminating proxy or load balancer in front of the endpoint. Step 5 binds both identities to *this* TLS session; through a proxy the two sides hold different sessions and every hello fails. Forward TCP instead.

After the handshake, export 32 bytes of keying material from the TLS session (RFC 8446, section 7.5) with the label `lxagents slave api v1` and no context. Call these bytes `E`. The slave computes the same `E` on its side. If your TLS library cannot export keying material, it cannot serve slaves.

## 4. WebSocket

Accept an HTTP/1.1 WebSocket upgrade on the path from the join URL. From then on every message, both ways, is one JSON object in one text frame. Let the WebSocket layer answer WebSocket-level pings.

Keep a handle from the WebSocket back to its TLS connection: the hello check needs that connection's `E`.

## 5. Hello and welcome

The slave speaks first:

```json
{"type":"hello","version":1,"key":"<slave public key, base64>","sig":"<base64>","join":"<secret, 64 hex>","name":"<host name>"}
```

Check, in this order, and refuse at the first failure:

1. `type` is `hello` and `version` is `1`.
2. `sig` verifies with `key` over the bytes `E` followed by the ASCII text `slave`.
3. SHA3-256 of the decoded `join` secret matches a token you issued and have not revoked.
4. The token is unused, or already bound to this slave: SHA3-256 of `key` equals the key hash stored with the token. On first use, store that hash with the token. This is what makes a join URL work for exactly one slave, and lets that slave come back after a restart (it keeps its key).

Treat `name` as untrusted text for people to read: strip control characters and cap its length.

Accept with:

```json
{"type":"welcome","version":1,"key":"<server public key, base64>","sig":"<sign(E || \"master\"), base64>","slave":"<an id you choose for this slave>"}
```

Or refuse, then close:

```json
{"type":"refused","reason":"<why, for the person running the slave>"}
```

Pick a `slave` id that stays the same for the same slave key, for example the first 12 hex digits of the key hash. The slave shows it to its operator and the id names the slave everywhere else in your server.

The slave accepts the welcome only when `sig` verifies over `E || "master"` and SHA3-256 of `key` equals the hash in its token. A refusal stops that slave for good: it does not retry, so refuse only for reasons a person must fix (unknown, revoked or taken token; wrong version).

## 6. After the join

- A slave that loses the connection tries again after 1 minute, waits 5 minutes after every 10 failed tries in a row, and stops after 50. The same hello arrives each time, with the same key.
- If the same slave key joins while an older connection is still open, close the older one: the newest connection is the slave.
- To remove a slave, revoke its token and close its connection. Its next hello is refused.

## Check your server

- A client that offers only classical key exchange (for example `openssl s_client -groups X25519`) fails the handshake.
- A real slave started with a fresh URL joins and prints `joined ... as {id}`.
- The same URL used by a second slave (another data folder, so another key) is refused.
- The first slave, restarted, joins again with the same id.
- A hello whose signature was made over a different `E` (replayed from another connection) is refused.

## Prompt for your agent

Copy this into your own coding agent to have it build the handshake in your server:

```text
Add an endpoint to my server that LXAgents slaves can join. Follow the LXAgents slave API:

- Keep one ML-DSA-65 key pair for the server across restarts (store the 32-byte seed with
  owner-only permissions). Use a reviewed library for ML-DSA-65 and SHA3-256.
- Issue join URLs: wss://{host}:{port}{path}?join=lxs1{64 hex: SHA3-256 of my public key}{64 hex:
  32 random bytes}. Store only SHA3-256 of the secret. Show each URL once.
- Serve TLS 1.3 with the X25519MLKEM768 key exchange only; a self-signed certificate is fine.
  After the handshake export 32 bytes of keying material, label "lxagents slave api v1", no
  context; call it E. Keep E with the connection.
- Accept a WebSocket upgrade on {path}. Every message is one JSON object in a text frame.
- The first message is {"type":"hello","version":1,"key","sig","join","name"}. Refuse unless:
  version is 1; sig (base64) verifies with key (base64, ML-DSA-65) over E || "slave";
  SHA3-256(join secret) matches an issued token; the token is unused or bound to SHA3-256(key).
  Bind the token to that key hash on first use.
- Answer {"type":"welcome","version":1,"key":<my public key>,"sig":<sign(E || "master")>,
  "slave":<stable id, e.g. first 12 hex of the key hash>} or {"type":"refused","reason"} and close.
- If the same slave joins again, close its older connection.
- Never put an API key or private key in a join URL. Never downgrade the key exchange.

Test it with a real slave (MASTER_URL set to a URL from my server) and with a classical-only TLS
client, which must fail.
```

## Related skills

- `slave-api-work`: send tasks and read reports, questions and results.
- `slave-api-status`: the slave's load and open tasks, every minute; ping.
- `slave-api-console`: the slave's live console lines.

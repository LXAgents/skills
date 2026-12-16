---
name: slave-api-connect
description: Build the server side of the LXAgents slave API handshake (version 2) - issue named join tokens, serve TLS 1.3 with X25519MLKEM768 and a public CA certificate (directly or behind a proxy that ends HTTPS), upgrade to a WebSocket, send a challenge, verify the slave's ML-DSA-65 hello and join token, and answer with a signed welcome or a refusal. Use this skill whenever someone wants their own server, master, controller or dashboard to take LXAgents slaves, asks how a slave joins or why a slave cannot join, mentions MASTER_URL, MASTER_AUTH_TOKEN, join tokens, lxs1 tokens, the challenge, hello or welcome message, or post-quantum TLS for slaves, even if they never say "slave API".
---

# Slave API: connect

Build the part of a server that lets an LXAgents slave join. After this skill, the server holds an open, authenticated WebSocket to the slave; the `slave-api-work`, `slave-api-status` and `slave-api-console` skills cover what travels over it.

The slave always dials the server. The server never opens a connection to a slave, so it needs one reachable address and nothing on the slave's side.

This is protocol **version 2**, spoken by slave 0.2.0 and later. Version 1 slaves cannot join a version 2 server, and the other way round.

## What you are building

1. A **long-lived server key** (ML-DSA-65), because every token names it.
2. A way to **issue join tokens**, one per slave, each with a name, and to delete them.
3. An **HTTPS listener** with TLS 1.3, X25519MLKEM768 only, and a certificate from a public CA, or a proxy in front that provides it.
4. A **WebSocket endpoint** behind it.
5. The **challenge**, the **hello check** and the **welcome** answer.

Do these in order: each step depends on the one before it.

## 1. The server key

Generate one ML-DSA-65 key pair (FIPS 204) and keep it across restarts, for example as a 32-byte seed in a file only the server can read. Every token carries the SHA3-256 hash of the public key, so a new key breaks every token already handed out, and every slave that joined with one.

- Public key: the standard 1952-byte encoding. Signatures: 3309 bytes, pure ML-DSA-65 with an empty context string.
- On the wire both are standard base64 (with padding).
- Use a reviewed library for ML-DSA and SHA3. Do not write either yourself.

## 2. Join tokens

```
lxs1{server key hash: 64 hex}{secret: 64 hex}
```

- The token is `lxs1` followed by 128 lowercase hex digits: 32 bytes of SHA3-256 of the server's public key, then 32 random bytes from the operating system.
- Ask the person for a **name** for each token (where the slave runs, for example `render slave 1`), so they can tell later which slave uses which token.
- Keep only SHA3-256 of the secret, with the name and the time, never the secret itself, so a leaked token list cannot be replayed.
- Show the token to the person once, together with the server's address. The slave takes them as two settings:
  - `MASTER_URL`: your server's address, `https://{host}[:{port}][{path}]` (or `wss://`). With no path the slave uses `/api/slave`. Default port 443.
  - `MASTER_AUTH_TOKEN`: the token.
- The token holds no private key and no API key, and must stay that way: anyone who sees an unused token can join once with it.
- Let the person **delete** a token. Deleting it must close the connection of the slave that used it; that slave's next hello is then refused.

The secret reaches the server only inside the hello (step 5), never in a URL, so it never appears in access logs.

## 3. TLS

- TLS 1.3 only. Key exchange group **X25519MLKEM768 only**. A slave offers nothing else, and it refuses to downgrade, so a server without this group fails every handshake.
- The certificate must chain to a public CA (the slave uses the Mozilla root list) and name the host in `MASTER_URL`. A self-signed certificate is refused. Let's Encrypt works.
- A proxy or platform edge that ends HTTPS may sit in front of your server (Render, for example), as long as it negotiates X25519MLKEM768 and has such a certificate. Nothing in step 5 depends on the TLS session, so your server can listen on plain HTTP behind it. Check the edge with `openssl s_client -groups X25519MLKEM768 -connect {host}:443`: it must print `Negotiated TLS1.3 group: X25519MLKEM768`.
- Behind a proxy, encryption ends at the proxy. Keep the hop from the proxy to your server on a private network.
- Plain `http://` and `ws://` are accepted by the slave only for `localhost`, `127.0.0.1` and `::1`, for testing on one computer.

## 4. WebSocket

Accept an HTTP/1.1 WebSocket upgrade on the path (default `/api/slave`). From then on every message, both ways, is one JSON object in one text frame. Let the WebSocket layer answer WebSocket-level pings. If a proxy sits in front, it must pass WebSocket upgrades and keep idle connections open for at least 60 seconds (the slave sends a status message every minute).

## 5. Challenge, hello and welcome

You speak first. Make 32 fresh random bytes `N` for this connection and send:

```json
{"type":"challenge","version":2,"nonce":"<N, 64 lowercase hex>"}
```

The slave answers:

```json
{"type":"hello","version":2,"key":"<slave public key, base64>","sig":"<base64>","join":"<secret, 64 hex>","name":"<host name>"}
```

Check, in this order, and refuse at the first failure:

1. `type` is `hello` and `version` is `2`.
2. `sig` verifies with `key` over the bytes `N` followed by the ASCII text `slave`.
3. SHA3-256 of the decoded `join` secret matches a token you issued and have not deleted.
4. The token is unused, or already bound to this slave: SHA3-256 of `key` equals the key hash stored with the token. On first use, store that hash with the token. This is what makes a token work for exactly one slave, and lets that slave come back after a restart (it keeps its key).

Give the slave 30 seconds to say hello, then close. Treat `name` as untrusted text for people to read: strip control characters and cap its length.

Accept with, where `K` is the 32-byte SHA3-256 of the slave's `key`:

```json
{"type":"welcome","version":2,"key":"<server public key, base64>","sig":"<sign(N || K || \"master\"), base64>","slave":"<an id you choose for this slave>"}
```

Or refuse, then close:

```json
{"type":"refused","reason":"<why, for the person running the slave>"}
```

Pick a `slave` id that stays the same for the same slave key, for example the first 12 hex digits of `K`. The slave shows it to its operator and the id names the slave everywhere else in your server.

The slave accepts the welcome only when `sig` verifies over `N || K || "master"` and SHA3-256 of `key` equals the hash in its token. A refusal stops that slave for good: it does not retry, so refuse only for reasons a person must fix (unknown, deleted or taken token; wrong version).

Use a new `N` for every connection. A reused nonce lets an old hello be replayed.

## 6. After the join

- A slave that loses the connection tries again after 1 minute, waits 5 minutes after every 10 failed tries in a row, and stops after 50. Each try gets a new challenge; the slave's key stays the same.
- If the same slave key joins while an older connection is still open, close the older one: the newest connection is the slave.
- To remove a slave, delete its token and close its connection. Its next hello is refused.

## Check your server

- A client that offers only classical key exchange (for example `openssl s_client -groups X25519`) fails the handshake, at your server or at your proxy.
- A real slave 0.2.0 started with `MASTER_URL` and a fresh `MASTER_AUTH_TOKEN` joins and prints `joined ... as {id}`; its own address shows **Connected**.
- The same token used by a second slave (another data folder, so another key) is refused.
- The first slave, restarted, joins again with the same id.
- After you delete the token, the slave is disconnected and its next try is refused.
- A hello signed over another connection's nonce is refused.

## Related skills

- `slave-api-work`: send tasks and read reports, questions and results.
- `slave-api-status`: the slave's load and open tasks, every minute; ping.
- `slave-api-console`: the slave's live console lines.

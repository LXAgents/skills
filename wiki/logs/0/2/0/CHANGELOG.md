# 0.2.0 — 2026-12-17

The connect skill teaches slave API version 2, spoken by slave 0.2.0 and master 0.2.0: a challenge handshake that works behind a proxy that ends HTTPS, and the address and token as two slave settings.

**What you need to do:**

- Update the plugin `lxagents-slave-api`.
- A server built with 0.1.0: follow `slave-api-connect` again. Send a `challenge` first, check the hello against its nonce, sign the welcome over the nonce and the slave's key hash, and serve a certificate from a public CA. Give slaves your address and a token instead of a join URL.

## Changed

- `slave-api-connect`: version 2 handshake; named join tokens that can be deleted; `MASTER_URL` and `MASTER_AUTH_TOKEN`; public CA certificates; proxies that end HTTPS allowed.
- Overview, install guide and skills reference follow.

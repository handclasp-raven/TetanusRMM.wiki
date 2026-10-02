## Compose settings

Put overrides in a `.env` file next to `docker-compose.yml`:

| Variable | Default | Purpose |
| -------- | ------- | ------- |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | `rmm` / `rmm-dev-password` / `rmm` | Database credentials. **Change the password outside local dev.** |
| `RMM_API_PORT` | `8443` | Host TCP port for the HTTPS API |
| `RMM_QUIC_PORT` | `4433` | Host UDP port for agents and viewers (QUIC) |
| `RMM_WS_PORT` | `4433` | Host TCP port for the WebSocket fallback. Publish it as `443` where firewalls only allow HTTPS out, and give clients `--ws-server host:443`. |
| `RMM_STUN_PORT` | `3478` | Host UDP port for the STUN responder (direct paths); also the port announced to clients |
| `RMM_METRICS_PORT` | `9464` | Prometheus `/metrics`, published on `127.0.0.1` only |
| `RMM_IMAGE` | `rmm-server:dev` | Server image. The install script sets it to the release's image, `ghcr.io/handclasp-raven/tetanusrmm:<version>`; unset, Compose uses the image built from the checkout. |
| `RMM_UID` / `RMM_GID` | `1000` / `1000` | User the server runs as. Must be able to read the `0600` keys in `./dev-certs` (use `id -u` / `id -g`). |
| `RMM_DB_MAX_CONNECTIONS`, `RMM_SESSION_TTL_SECS`, `RUST_LOG` | see below | Passed through to the server |

The database lives in the `pgdata` named volume. `./dev-certs` is mounted read-only at `/certs`.

## Server configuration

`server serve` reads each setting from a flag or an environment variable:

| Env var | Flag | Default | Purpose |
| ------- | ---- | ------- | ------- |
| `DATABASE_URL` | `--database-url` | *(required)* | Postgres URL, e.g. `postgres://rmm:pw@localhost:5432/rmm` |
| `RMM_DB_MAX_CONNECTIONS` | `--db-max-connections` | `10` | Pool size upper bound |
| `RMM_QUIC_LISTEN` | `--quic-listen` | `0.0.0.0:4433` | UDP address for agents and viewers (QUIC) |
| `RMM_WS_LISTEN` | `--ws-listen` | `0.0.0.0:4433` | TCP address for the [WebSocket fallback](Connectivity) |
| `RMM_NO_WEBSOCKET` | `--no-websocket` | off | Disable the WebSocket fallback |
| `RMM_STUN_LISTEN` | `--stun-listen` | `0.0.0.0:3478` | UDP address of the STUN responder for [direct paths](Direct-Connections). Clients use the server's address at this port. |
| `RMM_STUN_ANNOUNCE_PORT` | `--stun-announce-port` | *(the listen port)* | STUN port to tell clients, if it is published on another port |
| `RMM_NO_DIRECT` | `--no-direct` | off | Keep every session on the relay; no STUN responder |
| `RMM_METRICS_LISTEN` | `--metrics-listen` | *(unset: off)* | Plain-HTTP address for Prometheus [metrics](Metrics) at `/metrics` |
| `RMM_API_LISTEN` | `--api-listen` | `0.0.0.0:8443` | TCP address for the HTTPS API |
| `RMM_CERTS_DIR` | `--certs-dir` | `dev-certs` | Holds `ca.crt` + `ca.key` (CA that signs agent certs), `server.crt`, `server.key` |
| `RMM_API_TLS_CERT` | `--api-tls-cert` | *(unset)* | PEM chain for HTTPS, e.g. from a public CA. Set together with the key. If unset, HTTPS uses `server.crt` from the certs dir. |
| `RMM_API_TLS_KEY` | `--api-tls-key` | *(unset)* | PEM private key for HTTPS |
| `RMM_SESSION_TTL_SECS` | `--session-ttl-secs` | `43200` (12 h) | Login session lifetime |
| `RMM_PUBLIC_URL` | `--public-url` | `https://localhost:8443` | Base URL of the API as agents and users reach it. Used in download links and given to agents for updates. |
| `RMM_UPDATES_DIR` | `--updates-dir` | `updates` | Published agent builds (`publish-update` writes here) |
| `RUST_LOG` | | `info` | Log filter. Logs go to stderr. |

`server create-user` needs `DATABASE_URL` too.

## Agent settings

| Env var | Flag | Default | Purpose |
| ------- | ---- | ------- | ------- |
| `RMM_STATE_DIR` | `--state-dir` | `%ProgramData%\RMM\agent` / `agent-state` | Where the protected credential lives |
| `RMM_SERVER` | `enroll --server` | `127.0.0.1:4433` | Server QUIC (UDP) address (stored at enrollment) |
| `RMM_TRANSPORT` | `enroll --transport` | `auto` | `auto`, `quic` or `websocket` (stored at enrollment) |
| `RMM_WS_SERVER` | `enroll --ws-server` | *(the `--server` address)* | TCP address of the WebSocket fallback, if published elsewhere (stored at enrollment) |
| `RMM_SERVER_NAME` | `enroll --server-name` | `localhost` | Name the server certificate must match |
| `RMM_SERVER_CA` | `enroll --server-ca` | *(required)* | CA certificate that signed the server certificate |
| `RMM_ENROLL_TOKEN` | `enroll --token` | *(required)* | Token from the download link |
| `RMM_UPDATE_INTERVAL_SECS` | `run --update-interval-secs` | `3600` | Update check interval; `0` disables |
| `RMM_UPDATE_PUBKEY` | | *(unset)* | **Build time.** Hex ed25519 public key baked into the binary. Unset in released builds, which pin the key their server publishes (see [Signed Updates](Signed-Updates)). |

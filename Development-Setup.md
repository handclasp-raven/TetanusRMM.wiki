For production installs, see [Installing the Server](Installing-the-Server).

## Quick start with Docker Compose

For local development. Requires Docker and a Rust toolchain (for generating certs).

```bash
cargo run -p server -- gen-certs          # 1. dev CA + server cert into ./dev-certs
mkdir -p updates                          # 2. published agent builds live here
docker compose up --build -d              # 3. Postgres + server
curl --cacert dev-certs/ca.crt https://localhost:8443/api/health
# {"status":"ok"}
```

`gen-certs` writes `ca.crt`, `ca.key`, `server.crt` and `server.key`. The server uses `ca.key` to sign agent certificates at enrollment. Issued certificates carry subject and authority key identifiers, which strict verifiers such as Python 3.13+'s default TLS context require. Certificates generated before Phase 7 lack them: regenerate with `gen-certs --force` (and re-enroll agents) if a Python client reports "Missing Authority Key Identifier". If your `dev-certs/` predates Phase 3 it has no `ca.key`: run `gen-certs --force`, which replaces the CA, so re-enroll any existing agents.

Create the first user. The password is read from the first line of stdin. The command prints a TOTP secret and an `otpauth://` URL; add either to an authenticator app.

```bash
echo 'a long password here' | \
  docker compose run --rm -T server create-user --username admin --role admin
```

Roles: `admin` (can change device policies and create download links), `support_engineer` (can create download links), and `auditor` (read-only). Admins and support engineers can also view desktops and use the remote shell, script runner and file transfer; auditors cannot. See [Access Control](Access-Control) for grants and groups.

Stop with `docker compose down`, or `docker compose down -v` to also delete the database volume.

Compose overrides go in `.env`: see [Compose settings](Configuration#compose-settings).

## Running without Docker

```bash
cargo run -p server -- gen-certs
DATABASE_URL=postgres://... cargo run -p server -- serve
# create a user and a download link as above, then:
cargo run -p agent -- enroll --server-ca dev-certs/ca.crt --token <token>
cargo run -p agent -- run
```

Server heartbeat logs are at debug level (`RUST_LOG=info,server=debug`). If its connection drops, the agent reconnects after 5 seconds.

`gen-certs --force` replaces an existing CA. Every enrolled agent then has to enroll again.

The dev server certificate is valid for `localhost`, `127.0.0.1` and `::1`. Agents on other machines connect to the QUIC port with `--server-name localhost`, which works. The HTTPS API (updates, download links) is reached at `RMM_PUBLIC_URL`, so its host must also be in the certificate. Add names or IPs with `gen-certs --san 192.168.122.1 --san rmm.example.lan`.

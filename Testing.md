## Checks

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace        # needs a running Docker daemon
```

The database tests (`crates/server/tests/db.rs`, `api.rs`, `enrollment.rs`, `telemetry.rs`, `streaming.rs`, `consent.rs`, `remote.rs`, `rbac.rs`, `metrics.rs`, `direct.rs` and `nat.rs`) each start a throwaway `postgres:17-alpine` container with testcontainers. The container is removed when the test ends. `heartbeat.rs` (QUIC and the WebSocket fallback over loopback, including falling back from a UDP port that drops everything) and `updates.rs` (signed updates over HTTPS) need no database.

### streaming.rs

`streaming.rs` runs a real agent session with a synthetic two-monitor source (OpenH264 standing in for DXGI + Media Foundation), the real relay, and two real viewer clients. It checks:

- both viewers decode frames from **one** encode (one `Start`, byte-identical frames);
- a monitor switch applies to both;
- the agent stops capturing when both leave;
- viewer tokens are single-use and role-checked;
- the same over the WebSocket fallback;
- a viewer that stops keeping up makes the agent lower its bitrate.

### remote.rs

`remote.rs` drives the shell, script and file APIs with plain HTTPS and WebSocket clients against two real agents, one on QUIC and one on the WebSocket fallback. No viewer is used. It checks:

- an interactive shell with resize and exit code;
- a script fanned out to both agents, plus an offline one;
- a 24 MiB upload and download with hash checks;
- corrupted, short and conflicting transfers leave no file;
- an auditor is refused and audited on all three.

### rbac.rs and metrics.rs

`rbac.rs` covers roles, agent/group/all-agents grants, groups, user administration and group-assigning enrollment links; `metrics.rs` scrapes `/metrics` after real traffic.

### direct.rs

`direct.rs` runs end-to-end encryption and direct paths on loopback (a real agent, server with STUN, and viewers). It checks:

- a session starts on the relay and moves to a direct path with every frame delivered once and in order, no decode error and no keyframe; the same handshake throughout (no re-key); metrics and the audit log record `direct`; the relay stops receiving video; input and clipboard still arrive;
- the relay handles only ciphertext: no plaintext H.264, clipboard text or keystroke appears in anything it relayed;
- when punching fails (the agent advertises a black hole) the session stays on the relay and everything still works; `direct_failed` is recorded;
- a dropped direct path falls back to the relay without a new handshake;
- `--no-direct` on the server keeps sessions relayed.

### nat.rs

`nat.rs` (Linux) puts the agent and the viewer behind **two real NATs**: it re-runs itself in an unprivileged user + network namespace, builds two LANs (both `192.168.1.0/24`) behind nftables masquerade NATs, runs the server on the "internet" between them, and runs agent and viewer on threads inside their LANs' namespaces. Behind ordinary NATs the session must go direct to NAT A's public address, confirmed by the server's metrics, and video must leave the relay; behind symmetric NATs (`masquerade random,fully-random`) it must stay on the relay and keep streaming. It needs unprivileged user namespaces, `ip`, `nft` and `nsenter`, and prints `SKIPPED` without them.

It runs the agents' development fallbacks (`/bin/sh`), so it runs on Linux and macOS only.

## TUI checks

The TUI has its own checks (no server or Docker needed; the API is mocked):

```bash
cd tui
python -m venv .venv && .venv/bin/pip install -e '.[dev]'
.venv/bin/ruff check src tests && .venv/bin/ruff format --check src tests
.venv/bin/pytest
```

## On Windows

The Windows-only code (service, session helper, tray, named pipe, DPAPI, ACLs, detached relaunch, DXGI capture, Media Foundation encoding) is behind `#[cfg(windows)]`, so Linux builds don't compile it. Build, lint and test it on Windows (MSVC toolchain):

```powershell
cargo clippy --workspace --all-targets -- -D warnings
cargo test -p agent -p protocol -p common
cargo test -p server --lib --test heartbeat --test updates   # no Docker needed
```

The Windows agent tests include real ConPTY PowerShell (resize, exit code) and the PowerShell script runner (output, UTF-8, `throw`, timeout tree-kill).

The DPAPI credential tests need an account whose logon credentials are loaded: an interactive logon, or SYSTEM (as the service runs). Over *key-based* SSH they fail with "Access is denied", because Windows never receives the password that user-scope DPAPI keys derive from. To run them over SSH, run the test binary as SYSTEM, e.g. from a one-off scheduled task.

`agent capture-test --monitor N --seconds S --out file.h264` (hidden subcommand) captures and encodes without a server. Run it in an interactive session, then check the output with `ffprobe`/`ffplay`.

Service install, reboot survival, the helper in the user's session, the tray icon, service-mode self-update and live streaming (two viewers, monitor switching) are verified by hand on a Windows 11 24H2 VM (see the Phase 4 notes in the commit history).

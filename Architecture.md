## Workspace layout

| Crate              | Kind           | Purpose |
| ------------------ | -------------- | ------- |
| `crates/protocol`  | lib            | Wire `Message` enum, framing, close codes, update manifest and signed-message format |
| `crates/common`    | lib            | Logging init, PEM loading, quinn/rustls TLS configs, dev cert generation |
| `crates/transport` | lib            | Connections to the server: QUIC, or the WebSocket-over-TLS fallback (a small stream multiplexer), and dialing with fallback |
| `crates/peer`      | lib            | End-to-end encrypted sessions between agent and viewer (Noise), and direct peer-to-peer paths: candidate gathering (host + STUN), hole punching, pinned QUIC, merging video from two paths |
| `crates/server`    | bin + lib      | QUIC listener for agents, HTTPS API, Postgres, auth, audit log, enrollment CA, update publishing |
| `crates/agent`     | bin + lib      | Enrollment, heartbeats with telemetry, protected credential storage, signed self-update, Windows service + session helper + tray, remote shell / scripts / file transfer |
| `crates/viewer`    | bin + lib      | Cross-platform remote desktop viewer (Linux, macOS, Windows): QUIC (or the WebSocket fallback) to the server, straight to the agent when NAT allows, end-to-end encrypted, OpenH264 decode, winit + softbuffer window with a header (display mode, frame rate, monitors), a rail of tabs (vault and lent password, agent status, command buttons and file transfer) and a footer, drawn in the TUI's theme |
| `crates/assist`    | bin            | [Quick assist](Quick-Assist): a portable Windows client for one-time sessions by six-digit code, running the agent core with the desktop in-process |
| `crates/brand`     | lib            | The look: palette, light and dark themes, the mark, icons, `.ico` and SVG output; used by the agent, quick assist, the MSI and the server's pages |
| `tui/`             | Python project | Support TUI (Textual): sign in, live agent table, launch the viewer, shell console and script runner through the server ([tui/README.md](https://github.com/handclasp-raven/TetanusRMM/blob/main/tui/README.md)) |

## Server modules

`quic` (agent and viewer listeners: QUIC and the WebSocket fallback), `api` (HTTPS routes; `api::rbac` for users, grants and groups), `auth` (Argon2id, TOTP, sessions), `users`, `access` (RBAC: roles and per-agent grants), `groups` (agent groups), `audit` (hash chain), `registry` (agents, policies), `enroll` (tokens, internal CA), `updates` (signing, publishing), `relay` (video fan-out to viewers, adaptive-bitrate feedback, routing of sealed session records), `stun` (STUN responder for direct paths), `viewers` (viewer-session tokens), `remote` (shell, script and file-transfer relay to agents), `metrics` (Prometheus), `db` (pool, migrations), `config`.

## Agent modules

- `core`: the connect/heartbeat/update loop, shared by console and service mode.
- `enroll`
- `credstore`: DPAPI on Windows, a dev-only encrypted file elsewhere.
- `telemetry`: sysinfo.
- `session`: the helper supervisor state machine.
- `update` (download and verify) and `updater` (rename-and-replace).
- `media`: NV12 conversion, H.264 fix-ups, the source link used for streaming, and the adaptive-bitrate controller (`rate`).
- `remote`: the agent's end of the remote shell (`pty`, `shell`), the script runner (`script`) and file transfer (`transfer`).
- `peers`: end-to-end encrypted sessions with viewers (handshake, sealed records, the media key) and their direct paths.
- `paths`
- `win` (Windows only): `service`, `process` (spawn into a session), `pipe`, `helper` (tray), `flyout` (the tray's panel), `indicator` (on-screen session bar), `consent` and `credential` (the prompts), `ui` (the drawing toolkit they share), `system_helper` (SYSTEM: input injection, and capture on the secure desktop), `secret` (a lent password, encrypted in memory), `acl`, `capture` (DXGI, with `wgc` and `gdi` for software-rendered desktops), `encoder` (Media Foundation), `stream` (capture worker), `bridge` (service ↔ helper media), `conpty` (PowerShell on a pseudoconsole).

## Database migrations

Migrations live in `crates/server/migrations/` and are embedded in the binary. They run automatically when the server starts.

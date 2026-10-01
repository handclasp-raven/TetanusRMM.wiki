`tui/` is the support engineers' terminal app (Python + Textual). It talks only to the server's [HTTPS API](HTTPS-API):

- sign in with username, password and TOTP; the session token is kept in the OS keyring, so it stays signed in across launches;
- a live table of agents: hostname, status (`online (ws)` on the WebSocket fallback), groups, last seen, CPU, RAM, disk and active sessions;
- **remote desktop:** mints a viewer token and starts the native viewer (`crates/viewer`) as a separate process. The TUI doesn't render video;
- **shell console** and **script runner** (agents and/or whole groups), which use the server's shell WebSocket and `/api/script-runs` directly. **Neither needs the viewer**;
- actions follow the user's per-agent capabilities: an engineer only gets remote desktop, shell or scripts where a grant allows them;
- an audit-log view with chain verification for admins and auditors. Auditors see agents and the audit log but get none of the control actions;
- **new agent:** makes a download link (MSI for Windows) for a chosen server address, optionally into groups (admins), and can save the MSI locally;
- **groups:** everyone can view them and their members; admins create, rename, delete and set members. The agent table filters by group.

Install, configuration and usage: [tui/README.md](https://github.com/handclasp-raven/TetanusRMM/blob/main/tui/README.md).

## Setting staff up

Staff need no config file, no certificate and no viewer build. Send a new member of staff to the server's install page, `https://<server>:8443/install` (the site root redirects there): it has the TUI download, the install commands for Linux and Windows, the server address to type, and the CA fingerprint the TUI will show. To fill it:

```bash
scripts/build-clients.sh            # viewers and the TUI wheel → ./updates
```

That builds the viewer for `linux-x86_64` and `windows-x86_64` in Docker (Linux against Debian 12's glibc, so it runs on current desktops; Windows with the agent's cross toolchain) and publishes both with `server publish-viewer`, next to the agent builds: `updates/<platform>/{viewer, viewer.json}`. It also builds the TUI as a wheel and publishes it with `server publish-tui` as `updates/tui/<wheel>`. The wheel holds nothing about your server. The running server picks all of it up without a restart.

The page needs no sign-in (it holds nothing secret). With a private CA the browser warns about the certificate before showing it, so give staff the fingerprint yourself as well: `gen-certs` prints it, and the server logs it at start (`CA certificate fingerprint`).

### First sign-in

On first sign-in the TUI:

- fetches the server's CA certificate (`GET /api/ca`) and asks the user to accept its SHA-256 fingerprint, then pins it for that server, as SSH does with host keys;
- downloads the viewer for its platform (`GET /api/viewer/<platform>/…`), checks it against the manifest's SHA-256, and re-downloads whenever a new build is published, so viewers follow the server.

Viewer builds are not signed with the update key (a signature valid for a viewer would also pass an agent's update check). They are trusted as the server is: over TLS verified against the accepted CA.

The server certificate must cover the name staff type (`gen-certs --san`).

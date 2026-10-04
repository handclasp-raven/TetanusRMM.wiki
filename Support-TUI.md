`tui/` is the support engineers' terminal app (Python + Textual), installed as the `tetanus-rmm` command. It talks only to the server's [HTTPS API](HTTPS-API):

- sign in with username, password and TOTP; the session token is kept in the OS keyring, so it stays signed in across launches;
- a live table of agents with columns you choose (`c`): hostname, status (`online (ws)` on the WebSocket fallback), classification, OS, logged-in user, IP address, public IP, uptime, groups, last seen, CPU, RAM, disk, active sessions and agent ID;
- a **group list** beside the table that filters it, and a **search box** (`/`) that filters by hostname, IP address or group name;
- a **stats panel** (`p`) under the table: the selected agent's CPU, memory and system disk with graphs of the last hour (see [Telemetry](Telemetry#history));
- a **menu bar** (`m` or `F10`) that groups every hotkey into Agent, View, Manage and Session;
- **remote desktop** (`d`): mints a viewer token and starts the native viewer (`crates/viewer`) as a separate process, in the TUI's colour theme. The TUI doesn't render video. The viewer's command buttons are chosen here (`v`);
- **shell console** (`s`) and **script runner** (`r`; agents and/or whole groups), which use the server's shell WebSocket and `/api/script-runs` directly. **Neither needs the viewer**;
- actions follow the user's per-agent capabilities: an engineer only gets remote desktop, shell or scripts where a grant allows them;
- an **audit log** view (`a`) with chain verification for admins and auditors. Auditors see agents and the audit log but get none of the control actions;
- **new agent** (`n`): makes a single-use download link (MSI for Windows) for a chosen server address, optionally into groups (admins), and can save the MSI locally;
- **deployment MSI** (`i`): one MSI with a reusable, revocable key, for Group Policy and Intune (see [Deployment MSI](Deployment-MSI));
- **quick assist** (`h`): a six-digit code for helping someone whose computer has no agent (see [Quick Assist](Quick-Assist));
- **groups** (`g`): everyone can view them and their members; admins create, rename, delete and set members;
- **users** (`u`, admins): add and remove users, change roles, set a support engineer's grants, set passwords and reset TOTP secrets (see [Access Control](Access-Control));
- **Bitwarden** (`b`): unlock your vault once, and every viewer started afterwards can type usernames, passwords and one-time codes on the remote machine (see [Lent Password and Bitwarden](Lent-Password-and-Bitwarden#bitwarden));
- **company branding** (`B`, admins): your name, logo and accent colour on what the people you support see (see [Company Branding](Company-Branding));
- **themes** (`t`) and a theme editor (`e`);
- **updates itself** (`U`) when the server publishes a newer TUI.

![The agent table, group list and stats panel](images/tui/01-agents-and-stats.png)

Every screen is pictured on the [Screenshots](Screenshots#support-tui) page.

Install, configuration and usage: [tui/README.md](https://github.com/handclasp-raven/TetanusRMM/blob/main/tui/README.md).

## Setting staff up

Staff need no config file, no certificate and no viewer build. Send a new member of staff to the server's install page, `https://<server>:8443/install` (the site root redirects there): it has the TUI download, the install commands for Linux and Windows, the server address to type, and the CA fingerprint the TUI will show. To fill it:

```bash
scripts/build-clients.sh            # viewers and the TUI wheel → ./updates
```

That builds the viewer for `linux-x86_64` and `windows-x86_64` in Docker (Linux against Debian 12's glibc, so it runs on current desktops; Windows with the agent's cross toolchain) and publishes both with `server publish-viewer`, next to the agent builds: `updates/<platform>/{viewer, viewer.json}`. It also builds the TUI as a wheel, `tetanus_rmm-<version>-py3-none-any.whl`, and publishes it with `server publish-tui` as `updates/tui/<wheel>`. Keep the file's name as built: `uv` and `pipx` read the package and version from it, and refuse it with a hyphen in place of the underscore. The wheel holds nothing about your server. The running server picks all of it up without a restart.

The page needs no sign-in (it holds nothing secret). With a private CA the browser warns about the certificate before showing it, so give staff the fingerprint yourself as well: `gen-certs` prints it, and the server logs it at start (`CA certificate fingerprint`).

### First sign-in

On first sign-in the TUI:

- fetches the server's CA certificate (`GET /api/ca`) and asks the user to accept its SHA-256 fingerprint, then pins it for that server, as SSH does with host keys;
- downloads the viewer for its platform (`GET /api/viewer/<platform>/…`), checks it against the manifest's SHA-256, and re-downloads whenever a new build is published, so viewers follow the server.

Viewer builds are not signed with the update key (a signature valid for a viewer would also pass an agent's update check). They are trusted as the server is: over TLS verified against the accepted CA.

The server certificate must cover the name staff type (`gen-certs --san`).

### Coming from `rmm-tui`

Up to 0.1.1 the TUI was the `rmm-tui` package and command. Install the new wheel, then remove the old tool with `uv tool uninstall rmm-tui` (or `pipx uninstall rmm-tui`). The first run of `tetanus-rmm` moves the config and data directories from `rmm-tui` to `tetanus-rmm` and carries the saved sign-in over, so nobody has to sign in again. `RMM_TUI_CONFIG` is now `TETANUS_RMM_CONFIG`; the old name still works.

## Themes

`t` picks a colour theme; it is kept between runs. Besides Textual's own themes there are nine of TetanusRMM's: `tetanus` (the high-contrast default), `everforest`, `kanagawa`, `ayu-dark`, `github-dark`, `github-light`, `green-screen`, `amber-screen` and `high-contrast`. The theme editor (`e`) makes, changes and deletes themes of your own, with a live preview. Viewers started from the TUI [wear the same theme](Remote-Desktop#colours).

![The theme editor](images/tui/17-theme-editor.png)

![The Everforest theme](images/tui/18-theme-everforest.png)

## Updating

The server says which TUI wheel it publishes (`GET /api/tui/manifest`: file, version, SHA-256 and size; no sign-in). The TUI asks after signing in, and on `U`. If the wheel is newer than the TUI running, it offers to update: **Update and restart** downloads the wheel, checks it against the manifest, closes the TUI (and the viewers it opened), installs it the way the TUI was installed (`uv tool`, `pipx`, or `pip` in its environment) and starts the TUI again. **Later** leaves things as they are until the next sign-in.

On Windows (a running program cannot be replaced), from a source checkout, and if the install fails, the wheel is downloaded and the command to run by hand is printed instead. `check_updates = false` in the config turns the check at sign-in off. A server older than 0.1.7 has no manifest, which reads as nothing to update to.

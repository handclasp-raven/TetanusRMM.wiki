On Windows the agent runs as a service. From an elevated prompt, with the token from a [download link](Enrolling-an-Agent) and the server's `ca.crt`:

```powershell
rmm-agent.exe service install --server 203.0.113.10:4433 --server-name localhost `
  --server-ca C:\path\to\ca.crt --token 9f3c…
rmm-agent.exe service stop | start      # manual control
rmm-agent.exe service uninstall         # stops and removes the service; keeps files
```

(The [MSI Installer](MSI-Installer) does all of this for you.)

`service install`:

1. Copies the binary to `C:\Program Files\RMM\rmm-agent.exe`.
2. Creates `C:\ProgramData\RMM\agent\` with an ACL allowing only SYSTEM and Administrators (nothing inherited from `ProgramData`, which ordinary users can read).
3. Saves the token there as a pending enrollment request.
4. Registers the `RmmAgent` service:
   - runs as **LocalSystem** and starts automatically at boot;
   - restarts on failure after 5 s, 5 s, then 30 s;
   - failure restarts also apply to the agent's own non-zero exits.
5. Starts the service. Pass `--no-start` to skip this.

The service enrolls itself on first start. It does this rather than the installer because DPAPI ties the credential to the account that encrypts it: the admin running `install` is not the account that runs the service. So SYSTEM enrolls, encrypts the credential under SYSTEM, and deletes the request. Reinstalling later needs no token, because the existing credential is reused.

For the same reason, don't use `agent enroll`/`agent run` in the default state directory on a machine where the service is installed. Console mode is for development; point it at its own `--state-dir`.

## Service and helper model

```text
 Session 0 (no desktop)                 User's session (e.g. 1)
┌──────────────────────────────┐       ┌─────────────────────────────┐
│ rmm-agent.exe service run    │ spawn │ rmm-agent.exe helper        │
│ LocalSystem, auto-start      │──────▶│ runs as the logged-on user  │
│ - QUIC + heartbeat/telemetry │       │ - tray icon                 │
│ - signed updates             │◀─────▶│ - (later) capture + input   │
│ - supervises the helpers     │ pipe  │                             │
│                              │       └─────────────────────────────┘
│                              │ spawn ┌─────────────────────────────┐
│                              │──────▶│ rmm-agent.exe input-helper  │
│                              │◀─────▶│ runs as SYSTEM, no windows  │
└──────────────────────────────┘ pipe  │ - injects technician input  │
                                       └─────────────────────────────┘
```

Why a helper is needed: services run in **session 0**, which Windows isolates from users (its own window station and desktop, visible to no one). A SYSTEM service there can't capture the user's screen, inject input, or show a tray icon, and it would only ever see session 0's empty desktop. So the service starts a helper process *inside* the user's session:

- **Finding the session:** `WTSGetActiveConsoleSessionId` gives the console session. `WTSQueryUserToken` succeeds only if a user is logged on there; at the logon screen, nobody is.
- **Starting the helper:** it's launched with that user's token and environment block, via `CreateProcessAsUser` on `winsta0\default`. It runs **as the user, not SYSTEM**. (The secure desktop for UAC and the logon screen needs a SYSTEM token and is Phase 9.)
- **The input helper:** a second, window-less process that only injects the technician's input. Windows drops input from a lower integrity level aimed at a higher one (UIPI), so input from the user-level helper can't reach elevated windows, e.g. anything the user accepted a UAC prompt for. The input helper runs **as SYSTEM** in the user's session instead: the service duplicates its own token, moves it to that session, and starts `rmm-agent.exe input-helper` on `winsta0\default`. It's supervised like the helper. While it's connected, all input goes to it; if it isn't, input falls back to the user-level helper.
- **When nobody is logged on,** the service keeps running and heartbeating. It re-checks every 5 s, and immediately on session-change notifications (logon, logoff, user switch), then spawns the helper when a user appears.
- **If spawning fails or the helper crashes quickly,** retries back off exponentially: 1 s, 2 s, 4 s … up to 60 s. A helper that has run for 60 s resets the backoff.
- **If the console user changes,** the old helper is terminated and a new one is started for the new user.

This logic lives in `crates/agent/src/session.rs` as a pure state machine with unit tests; the Windows code only feeds it observations.

### Named pipe

The service and helper talk over the named pipe `\\.\pipe\rmm-agent-helper`. Only SYSTEM, Administrators and interactive users may open it, and remote clients are rejected. The service creates it with `first_pipe_instance`, so another process can't claim the name first. It also accepts a connection only from the exact process IDs it just spawned; each helper starts suspended until its ID is recorded. The input helper checks the other direction too: since interactive users may create instances of the pipe, it refuses a server that isn't the service's process ID (passed on its command line), so a user can't get SYSTEM to inject input for them. For now the pipe carries status for the tray; screen capture and input come in later phases.

### Tray icon

The **tray icon** is a green, amber or grey dot for connected, disconnected and not enrolled. Its tooltip is e.g. "RMM Agent 0.1.1 - connected". Its menu has the status line, *About*, and a disabled *Quit*: users can't stop the agent. Windows 11 puts new tray icons in the overflow (^) area until the user pins them.

The helper exits when the pipe closes, and the service restarts it.

See [Consent and Notifications](Consent-and-Notifications) for what the tray and on-screen indicator show during remote sessions.

### Updates in service mode

After a verified update is swapped in, the service exits with service-specific code 1, and the SCM's failure actions restart it on the new binary. See [Signed Updates](Signed-Updates).

### Logs

- service: `C:\ProgramData\RMM\agent\agent.log`
- helper: `%LOCALAPPDATA%\RMM\helper.log` for the logged-on user
- input helper: `C:\ProgramData\RMM\agent\input-helper.log`

All are appended to with no rotation yet.

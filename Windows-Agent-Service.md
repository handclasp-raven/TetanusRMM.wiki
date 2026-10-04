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
 Session 0 (no desktop)                 Console session (e.g. 1)
┌──────────────────────────────┐       ┌─────────────────────────────┐
│ rmm-agent.exe service run    │ spawn │ rmm-agent.exe helper        │
│ LocalSystem, auto-start      │──────▶│ runs as the logged-on user  │
│ - QUIC + heartbeat/telemetry │       │ - tray, bar, Ctrl+F12       │
│ - signed updates             │◀─────▶│ - capture + encode          │
│ - consent decisions          │ pipe  │ - clipboard                 │
│ - supervises the helpers     │       │ - consent prompt, toasts    │
│ - Ctrl+Alt+Del               │       └─────────────────────────────┘
│                              │ spawn ┌─────────────────────────────┐
│                              │──────▶│ rmm-agent.exe system-helper │
│                              │◀─────▶│ runs as SYSTEM, no windows  │
└──────────────────────────────┘ pipe  │ - injects technician input  │
                                       │ - capture + input on the    │
                                       │   logon and lock screens    │
                                       │   and UAC prompts           │
                                       └─────────────────────────────┘
```

Why a helper is needed: services run in **session 0**, which Windows isolates from users (its own window station and desktop, visible to no one). A SYSTEM service there can't capture the user's screen, inject input, or show a tray icon, and it would only ever see session 0's empty desktop. So the service starts a helper process *inside* the user's session:

- **Finding the session:** `WTSGetActiveConsoleSessionId` gives the console session. `WTSQueryUserToken` succeeds only if a user is logged on there; at the logon screen, nobody is.
- **Starting the helper:** it's launched with that user's token and environment block, via `CreateProcessAsUser` on `winsta0\default`. It runs **as the user, not SYSTEM**, so it cannot see the secure desktop; that is the system helper's job.
- **The system helper:** a second, window-less process, running **as SYSTEM** in the console session: the service duplicates its own token, moves it to that session, and starts `rmm-agent.exe system-helper` on `winsta0\default`. It exists whenever there is a console session, so also at the logon screen, and is supervised like the helper. It does two things the user-level helper cannot:
  - **Input into anything.** Windows drops input from a lower integrity level aimed at a higher one (UIPI), so input from the user-level helper can't reach elevated windows. While the system helper is connected, all input goes to it; if it isn't, input falls back to the user-level helper.
  - **The secure desktop.** The logon screen, the lock screen's password prompt and UAC prompts are on the `Winlogon` desktop, which only SYSTEM may attach to. The system helper checks every 250 ms which desktop is receiving input, moves its threads there (`OpenInputDesktop` + `SetThreadDesktop`), and tells the service. While the secure desktop is showing, or nobody is logged on, it captures the screen (Desktop Duplication, not Windows.Graphics.Capture) as well as injecting input; otherwise the user's helper captures. The service passes on frames only from whichever helper it has asked. On Windows 10 and 11 the lock screen's clock is still on the user's desktop; the hand-over happens when the password prompt appears.

  It has no windows, no clipboard and no prompts, to keep a SYSTEM process on the user's desktop small.
- **Ctrl+Alt+Del** is sent by the service itself (`SendSAS`); see [The logon and lock screens](Remote-Desktop#the-logon-and-lock-screens).
- **When nobody is logged on,** the service keeps running and heartbeating, with only the system helper. It re-checks every 5 s, and immediately on session-change notifications (logon, logoff, user switch), then spawns the helper when a user appears.
- **If spawning fails or the helper crashes quickly,** retries back off exponentially: 1 s, 2 s, 4 s … up to 60 s. A helper that has run for 60 s resets the backoff.
- **If the console session changes** (Switch user), the old helpers are terminated and new ones are started in the new session at once.

This logic lives in `crates/agent/src/session.rs` as a pure state machine with unit tests; the Windows code only feeds it observations.

### Named pipe

The service and helper talk over the named pipe `\\.\pipe\rmm-agent-helper`. Only SYSTEM, Administrators and interactive users may open it, and remote clients are rejected. The service creates it with `first_pipe_instance`, so another process can't claim the name first. It also accepts a connection only from the exact process IDs it just spawned; each helper starts suspended until its ID is recorded. The system helper checks the other direction too: since interactive users may create instances of the pipe, it refuses a server that isn't the service's process ID (passed on its command line), so a user can't get SYSTEM to inject input for them. The service also limits what each helper may say: only the user's helper can answer a consent prompt, send the clipboard or press the kill switch. The pipe carries tray status, capture control and encoded frames, input, clipboard and consent prompts.

### Tray icon

The **tray icon** is the TetanusRMM mark (or your [company's logo](Company-Branding)), with a badge for connected and for a remote session in progress. Its tooltip names the agent, its version and its state. A click opens a flyout drawn by the agent: the status line, who is connected, *End all remote sessions*, *About*, and a disabled *Quit* ("Managed by your administrator"): users can't stop the agent. Windows 11 puts new tray icons in the overflow (^) area until the user pins them.

<img src="images/agent/05-tray.png" alt="The tray flyout" width="720">

The helper exits when the pipe closes, and the service restarts it.

See [Consent and Notifications](Consent-and-Notifications) for what the tray and the on-screen session bar show during remote sessions.

### Updates in service mode

After a verified update is swapped in, the service exits with service-specific code 1, and the SCM's failure actions restart it on the new binary. See [Signed Updates](Signed-Updates).

### Logs

- service: `C:\ProgramData\RMM\agent\agent.log`
- helper: `%LOCALAPPDATA%\RMM\helper.log` for the logged-on user
- system helper: `C:\ProgramData\RMM\agent\system-helper.log` (before 0.1.4: `input-helper.log`)

All are appended to with no rotation yet.

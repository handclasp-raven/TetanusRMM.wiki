Every [remote desktop](Remote-Desktop) session is gated by the device's **consent policy**, read from the `device_policies` row for the agent (`GET`/`PUT /api/agents/{id}/policy`; changes are audited as `policy.update`). The server sends the agent a session request carrying the policy; the agent, which alone knows whether a user is there to ask, decides, and the session (video, input, clipboard) starts only if the outcome allows it.

| Mode | User logged on, screen unlocked | Nobody logged on, or screen locked |
| ---- | -------------- | ---------------- |
| `require` | Blocking Yes/No prompt naming the technician. **Yes** → `granted`; **No** → `denied`; no answer within `consent_timeout_secs` → `timeout`. | `on_no_user`: `deny` → `consent_unavailable` (refused), `allow` → `bypassed_no_user` (starts) |
| `notify` | Starts at once; a toast names the technician → `notify` | Starts → `notify_no_user` |
| `unattended` | Starts silently, no prompt or toast → `unattended` | `unattended` |

A user whose screen is locked can see neither a prompt nor a toast, so a locked console counts as nobody being there: `require` follows `on_no_user`, and `notify` is recorded as `notify_no_user`. That is what lets a technician reach the lock screen of a `require` machine at all, and only where `on_no_user` is `allow`.

## Defaults

A new device starts as `notify`. When the agent first connects it reports whether it is a workstation or a server (Windows product type): workstations stay `notify`, servers become `unattended` (audited as `policy.default` by `system`). Once an admin sets a device's policy, the reported kind no longer changes it. `on_no_user` defaults to `deny`, `consent_timeout_secs` to 30.

## What the user sees

On Windows, in the [session helper](Windows-Agent-Service#service-and-helper-model):

- A toast "*technician* connected to this computer" for each `notify` session, including concurrent ones.
- The tray tooltip and menu list every connected technician (`notify` and `require` sessions; `unattended` ones are silent). The tray icon turns blue while anyone is connected.
- An **on-screen session indicator**: a small always-on-top banner at the top of the primary screen, "● Remote support session: *names* · Ctrl+F12 to end", for as long as anyone is connected (same technicians as the tray). It is click-through and never takes focus, so it can't get in the user's way or be clicked by injected input, and it is excluded from screen capture (Windows 10 2004+) so it does not cover the technician's view.
- **Ctrl+F12** (or the tray's *End all remote sessions*) immediately ends every session. Viewers are closed with "the user ended the session", and each session is audited as `session.user_terminated` (outcome `user_terminated_session`). A technician cannot send Ctrl+F12 for the user: the agent drops that chord from remote input.

## Auditing and refusals

Every session's consent is audited as `session.start` with `mode`, `outcome` and `started`. Refused viewers see the reason ("the user declined the session", "the user did not respond to the consent prompt", "nobody is available to approve the session"). An agent older than protocol 8 cannot be viewed (it could not encrypt the session; before protocol 4 it could not enforce consent either).

The agent enforces this itself too: it only injects input, applies clipboard or streams for sessions it granted, and it releases any keys or buttons a technician was holding when their session ends.

## Clipboard

**Clipboard** syncs both ways while a session is active, sealed end to end like input (see [End-to-End Encryption](End-to-End-Encryption)): text, and a file list copied on the remote machine (sent as its paths, pasted as text on the viewer; the files themselves are not transferred). Content over 1 MiB is not synced, what was on either clipboard before connecting is never sent, and a loop guard stops the two sides echoing a copy back and forth.

## Elevated windows, the logon screen and known limits

Input reaches elevated windows too: it's injected by the SYSTEM system helper (see [Service and helper model](Windows-Agent-Service#service-and-helper-model)). The same helper shows and controls the secure desktop: the logon screen, the lock screen and UAC prompts (see [The logon and lock screens](Remote-Desktop#the-logon-and-lock-screens)).

Known limits: while the secure desktop is showing, the user's own helper is not on screen, so there is no session indicator or toast, the clipboard is not synced, and Ctrl+F12 does nothing until the user's desktop is back. The quick assist client has no service, so it reaches none of this.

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

On Windows, in the [session helper](Windows-Agent-Service#service-and-helper-model). Everything here is drawn in TetanusRMM's own look rather than stock Windows controls, follows Windows' light or dark setting, and can carry your [company's branding](Company-Branding).

**The consent prompt** (`require` mode): who is asking, what allowing them means, and a bar that runs down to the moment it declines by itself. **Allow** is the main button, but the keyboard starts on **Decline**, so Enter, or a stray key meant for another window, never lets anyone in.

<img src="images/agent/01-consent.png" alt="The consent prompt" width="720">

**The session bar:** at the top of the primary screen for as long as anyone is connected, "*name* is controlling this PC" with an **End session** button. After ten seconds without the pointer over it, it shrinks to a pill (a red dot, the name, and a cross that ends the session); a click on the pill brings the bar back. It shows for `notify` and `require` sessions; `unattended` ones are silent.

<img src="images/agent/03-bar.png" alt="The session bar" width="720">

It takes clicks only on its own pixels and is never activated, so the window the user is typing in keeps the keyboard, and all a click can do is end the remote sessions. It is excluded from screen capture (Windows 10 2004+) so it does not cover the technician's view.

**The tray:** the mark, with a badge for connected and for a session in progress. Its flyout lists every connected technician (`notify` and `require` sessions) and has *End all remote sessions*.

<img src="images/agent/05-tray.png" alt="The tray flyout" width="720">

**Toasts:** "*technician* connected to this computer" for each `notify` session, including concurrent ones.

**Ctrl+F12** (or **End session** on the bar, or the flyout's *End all remote sessions*) immediately ends every session. Viewers are closed with "the user ended the session", and each session is audited as `session.user_terminated` (outcome `user_terminated_session`). A technician cannot send Ctrl+F12 for the user: the agent drops that chord from remote input.

**The lend-a-password prompt** appears only when a technician asks for one: see [Lent Password and Bitwarden](Lent-Password-and-Bitwarden#lent-password).

## Auditing and refusals

Every session's consent is audited as `session.start` with `mode`, `outcome` and `started`. Refused viewers see the reason ("the user declined the session", "the user did not respond to the consent prompt", "nobody is available to approve the session"). An agent older than protocol 8 cannot be viewed (it could not encrypt the session; before protocol 4 it could not enforce consent either).

The agent enforces this itself too: it only injects input, applies clipboard or streams for sessions it granted, and it releases any keys or buttons a technician was holding when their session ends.

## Clipboard

**Clipboard** syncs both ways while a session is active, sealed end to end like input (see [End-to-End Encryption](End-to-End-Encryption)): text, and a file list copied on the remote machine (sent as its paths, pasted as text on the viewer; the files themselves are not transferred). Content over 1 MiB is not synced, what was on either clipboard before connecting is never sent, and a loop guard stops the two sides echoing a copy back and forth.

## Elevated windows, the logon screen and known limits

Input reaches elevated windows too: it's injected by the SYSTEM system helper (see [Service and helper model](Windows-Agent-Service#service-and-helper-model)). The same helper shows and controls the secure desktop: the logon screen, the lock screen and UAC prompts (see [The logon and lock screens](Remote-Desktop#the-logon-and-lock-screens)).

Known limits: while the secure desktop is showing, the user's own helper is not on screen, so there is no session bar or toast, the clipboard is not synced, and Ctrl+F12 does nothing until the user's desktop is back. The quick assist client has no service, so it reaches none of this.

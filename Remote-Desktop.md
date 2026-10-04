Agents sit behind NAT and only connect *out*, so a session starts on the **server's relay**: viewers connect to the server, which relays. Everything in the session is **end-to-end encrypted** between agent and viewer, so the relay forwards only ciphertext. When the network allows, the session then moves to a **direct** connection between the two (see [Direct Connections](Direct-Connections)).

```text
helper (user session)          service              server                viewers
DXGI capture ─▶ MF H.264 ─pipe─▶ seal once ─ QUIC ──▶ relay ──┬─▶ viewer A (Linux)
(dirty rects)   encode once      (media key)                   └─▶ viewer B (Windows)
                                    └──────── direct QUIC (hole-punched) ──▶ viewer C
```

The agent **encodes once**, whatever the number of viewers, and the server fans the one stream out. Other points:

- **Start and stop:** capture starts when the first viewer arrives and stops when the last one leaves.
- **Joining mid-stream:** a viewer that joins late starts at a keyframe the server asks the agent for.
- **Slow viewers:** a viewer that falls behind skips to the next keyframe rather than slowing anyone else (on the relay, and on a direct path).
- **Monitor choice is shared:** picking a monitor changes it for everyone watching that agent, because there is only one stream.

Related pages:

- [End-to-End Encryption](End-to-End-Encryption)
- [Direct Connections](Direct-Connections) (NAT traversal)
- [Adaptive Bitrate](Adaptive-Bitrate)
- [Consent and Notifications](Consent-and-Notifications)

## Launching the viewer

1. Get a short-lived viewer token (admin or support engineer; auditors can't view screens). It is valid for **60 seconds** and works **once**:

   ```bash
   curl --cacert dev-certs/ca.crt -X POST -H "Authorization: Bearer $SESSION" \
     https://localhost:8443/api/agents/agt-c77b3326d49696ef/viewer-sessions
   # {"token":"…","expires_at":"…","agent_id":"agt-…","online":true}
   ```

2. Start the viewer with it (the TUI does both steps, and downloads the viewer from the server: see [Setting staff up](Support-TUI#setting-staff-up)):

   ```bash
   viewer --server 203.0.113.10:4433 --server-name localhost \
     --ca dev-certs/ca.crt --token <token>
   # or: RMM_VIEWER_TOKEN=<token> viewer --ca dev-certs/ca.crt
   ```

In the window, mouse, wheel and keyboard go to the remote machine (keys are sent by physical position, so the remote keyboard layout applies).

![The viewer, with the Status tab open](images/viewer/03-status.png)

The window has a **header** across the top, the remote picture, a **rail of tabs** down the right edge that opens one panel at a time, and a **footer**. More pictures are on the [Screenshots](Screenshots#viewer) page.

### Header

On the left, the mark and the machine's name, then four select boxes:

- **Display:** **Scale** fits the picture keeping its shape, **Stretch** fills the area ignoring it, **Fill** fills the area keeping it, cropping the edges, and **Original size** shows one remote pixel per screen pixel. A remote screen larger than the window then pans when the pointer is held near an edge, with bars along the right and bottom edges showing which part is in view.
- **FPS:** **Auto**, **Max**, 120, 60, 30 or 15 frames a second; see below.
- **Monitor:** which of the remote machine's monitors to show.
- **Text:** the size of the header's and panels' text, 8-20 px; default 9.

On the right, the session's buttons: **Refresh** (a fresh keyframe), **Full screen**, **Ctrl+Alt+Del** (presses it on the remote machine) and **Disconnect**. In a narrow window, select boxes are left out from the end of the list (they have shortcuts).

![The Display menu](images/viewer/06-display-menu.png)

`--display scale|stretch|fill|original` picks the mode at startup, `--fps auto|max|N` (or `RMM_VIEWER_FPS`) the frame rate, `--no-panel` starts with no tab's panel open, and `--font-size PX` (6-32, or `RMM_VIEWER_FONT_SIZE`) the text size. With `--remember FILE` (`--remember-font-size` is an alias), what is changed in the viewer is saved there as `{"font_size": N, "display": "fill", "panel": "vault"}`: the next viewer starts in that display mode with that tab open, and the TUI starts each viewer at the text size last picked.

### Frame rate

The agent captures when the screen changes, at most at the frame rate asked for: a still screen sends nothing (so the fps shown drops, without any delay to the next change), a video as many frames as the cap allows. **Auto** lets the agent choose 15, 30 or 60 by how well the network carries the video (the button shows its choice, e.g. "FPS: Auto (60)"); it starts at 30, moves up after a few seconds of full quality on clear links, and down when the links congest. **Max** is every change the screen shows. With several technicians watching one machine, the stream runs at the fastest rate any of them asked for. The bitrate ceiling rises with the frame rate, and each frame gets its share of it whatever the screen's real pace. Agents older than this ignore the setting (and stream at 30).

On machines whose desktop is drawn in software (virtual machines, servers without a GPU), the agent captures with Windows.Graphics.Capture rather than Desktop Duplication, whose image there can be read while Windows is still writing it (video arrives torn). Windows.Graphics.Capture needs Windows 10 1903 or later; where it cannot start, the agent falls back to duplication with GDI reads, which is tear-free but slower. The helper's log names the adapter and the source it chose ("screen capture source").

### Tabs and panels

The rail down the right edge has three tabs. Each opens a panel beside the picture; click the open one to close it (or **Ctrl+Alt+Shift+P**). The panel scrolls with the mouse wheel, and the tab left open is remembered for the next viewer.

- **Vault:** your Bitwarden vault, and the password the remote user lends. Both have the agent type a credential on the remote machine, at the lock screen and UAC prompts too. See [Lent Password and Bitwarden](Lent-Password-and-Bitwarden).
- **Status:** hostname, signed-in user, internal IP (the agent's own address on its route to the server), external IP (the address the server sees), DNS servers, OS, and every fixed disk with a usage bar (amber from 80%, red from 90%), refreshed every 5 s.
- **Tools:** **command buttons**, each starting its command on the agent's desktop as the signed-in user (`cmd`, `ncpa.cpl`, `mstsc`, ...: anything the Run dialog takes), and **Upload file** / **Download file**, which ask for the path on the agent and use the local file dialog for the other end (an upload onto an existing file asks before replacing it). A file dropped on the window is uploaded too (not under Wayland).

![The Tools tab](images/viewer/04-tools.png)

The Status and Tools tabs work through the HTTPS API as the technician, so they need `--api-url https://host:8443` and the technician's session token in `RMM_API_TOKEN` (never on the command line). The TUI passes both, plus its command buttons as `--command "LABEL=COMMAND"` (repeatable; `--no-default-commands` for none; the buttons are chosen in the TUI with `v`). Without them the viewer works as before and the tabs say where to get it; the Vault tab needs no API. Command buttons need `desktop` on the agent and file transfer `file_transfer`; the server checks and audits both (`command.launch`, `file.upload`, `file.download`).

### Footer

How the session is carried (e.g. "encrypted · direct", see [Direct Connections](Direct-Connections)), the frames shown a second, who is signed in, the agent's address and OS, and how full the first disk is.

### Colours

The viewer is drawn in the [TUI's colour theme](Support-TUI#themes): the one picked when the viewer starts is passed to it in the `RMM_VIEWER_THEME` environment variable. A viewer already open keeps the colours it started with. Started by hand, or with a theme of the terminal's own colours (Textual's `ansi` themes), it wears the TUI's default theme.

![The viewer in the GitHub light theme](images/viewer/09-theme-github-light.png)

### Keyboard shortcuts

The viewer's own shortcuts all use **Ctrl+Alt+Shift**:

- **Ctrl+Alt+Shift+M** opens the monitor menu (then **1–9** picks, **Esc** closes it); **Ctrl+Alt+Shift+1–9** switches monitor directly.
- **Ctrl+Alt+Shift+P** closes the panel, or opens the tab open last; **Ctrl+Alt+Shift+F** toggles full screen.
- **Ctrl+Alt+Shift+B** opens the Vault tab with the keyboard in its search field (see [Bitwarden](Lent-Password-and-Bitwarden#bitwarden)).
- **Ctrl+Alt+Shift+-** / **Ctrl+Alt+Shift+=** make the text a pixel smaller or larger.
- **Ctrl+Alt+Shift+F5** requests a fresh keyframe.
- **Ctrl+Alt+Shift+Del** presses Ctrl+Alt+Del on the remote machine.
- **Ctrl+Alt+Shift+Q** (or closing the window, or **Disconnect**) quits.

While a menu or dialog is open, clicks and keys go to it rather than the remote machine; in a path prompt **Ctrl+V** pastes from the local clipboard.

### Other options

Under the `require` consent mode the viewer shows "Waiting for the remote user to accept" until the user answers (see [Consent and Notifications](Consent-and-Notifications)).

`--monitor N` picks a monitor at startup. `--snapshot out.ppm --frames N` is headless: it decodes N frames, writes the last one, and exits. Use it for checks and on machines without a display. `--no-direct` keeps the session on the relay.

### Auditing

The server audits `viewer.session_create`, `viewer.connect` and `viewer.disconnect` (the last with duration, frames the relay sent, and the final path), and `session.path` whenever the session changes path. A token that has expired or already been used is refused, as is a token for an agent that isn't connected ("agent is not connected").

## The logon and lock screens

An installed agent shows and controls whatever is on the machine's console, with or without anyone logged on: the logon screen, the lock screen, **Switch user**, and UAC prompts. So a technician can log in to a server nobody is signed in to, unlock a workstation, or sign in as another account while troubleshooting; the picture follows the console from one user's session to the next.

- **Ctrl+Alt+Del** cannot be typed: the technician's own machine takes that key combination. Use the header's button or **Ctrl+Alt+Shift+Del**. It brings up the security options on a desktop (Lock, Switch user, Sign out, Task Manager) and the credential prompt on machines that ask for Ctrl+Alt+Del before logging in.
- **Consent** still applies. A locked or logged-off console counts as nobody being there (see [Consent and Notifications](Consent-and-Notifications)).
- **Only the console.** Remote Desktop (RDP) sessions on the machine are not shown; log in at the console instead.
- **Agent version:** needs agent 0.1.4 or later. An older agent ignores the Ctrl+Alt+Del button and shows nothing on these screens.

How it works: these screens are on the *secure desktop*, which only SYSTEM can attach to. The agent's system helper follows whichever desktop is on screen and takes over capture and input there; the user's helper carries on with the normal desktop (see [Service and helper model](Windows-Agent-Service#service-and-helper-model)). Each hand-over starts with a keyframe. Ctrl+Alt+Del is sent by the service with `SendSAS`. Windows only honours that where the *software Secure Attention Sequence* policy (`SoftwareSASGeneration`) allows services, so if it does not, the agent enables it for that one call and puts it back as it was.

## Capture and encoding on the agent

- **Capture:** DXGI Desktop Duplication in the helper (the user's session), on any selected monitor. Only the regions DXGI reports as changed (dirty and move rectangles) are copied off the GPU and converted to NV12. Frames are encoded only when something changed, at up to 30 fps, so a static screen costs almost nothing.
- **Encoding:** H.264 through Media Foundation. **Hardware encoders are preferred** (NVENC, Quick Sync and AMF all register as MFTs). If none exists or none accepts the configuration, it **falls back to Microsoft's software "H264 Encoder MFT"**, and the helper log says which it used: `H.264 encoder ready encoder=… hardware=true|false`.
- **Stream format:** Constrained Baseline profile, low-latency mode, Annex B, with SPS/PPS repeated on every keyframe. Baseline keeps it decodable by the portable OpenH264 decoder the viewer uses.
- **Bitrate:** starts at full quality for the resolution (4 Mbit/s at 1080p) and follows the network from there ([Adaptive Bitrate](Adaptive-Bitrate)).
- **Display changes:** display switches (UAC, lock screen, resolution change) invalidate the duplication; capture restarts and resends the monitor list. On the secure desktop the system helper captures instead, always by duplication.
- **Backpressure:** if the network can't keep up, frames are dropped rather than queued, and the next one is a keyframe.
- **Not yet:** the mouse cursor isn't drawn into the stream.

Measured on the development VM (Windows 11, 4 vCPUs, **no GPU, so the software encoder**), at 1024×768:

| Screen | Helper CPU | Service CPU |
| ------ | ---------- | ----------- |
| Static | ~0.2% of one core | ~0% |
| Console scrolling 10 lines/s (~18 fps) | 16% of one core (4% of the VM) | 0.7% |

The hardware encoder path is implemented, including the asynchronous model hardware MFTs use, but it hasn't been exercised: the VM has no GPU encoder. Test it on a machine with an NVIDIA, Intel or AMD GPU.

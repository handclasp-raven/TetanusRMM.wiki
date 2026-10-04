What the person at a supported computer sees is drawn in TetanusRMM's own look: the request to allow a session, the prompt to lend a password, the bar at the top of the screen while someone is connected, the tray icon and its flyout, and [quick assist](Quick-Assist). All of it follows Windows' light or dark setting, and switches live. An admin can put the company's own name, logo and accent colour on it instead.

| TetanusRMM | With company branding |
| ---------- | --------------------- |
| ![Consent prompt](images/agent/01-consent.png) | ![Branded consent prompt](images/agent/07-consent-branded.png) |
| ![Tray flyout](images/agent/05-tray.png) | ![Branded tray flyout](images/agent/10-tray-branded.png) |

## Setting it

In the [TUI](Support-TUI), press `B` (Manage menu, admins only):

![Company branding in the TUI](images/tui/16-company-branding.png)

- **Name**, up to 48 characters. Requests then come "From *name*", and the agent is "*name* Support Agent" in the tray, its toasts and About.
- **Accent colour**, as `#RRGGBB`, in place of TetanusRMM's rust on buttons, icons and progress bars. It has to be dark enough for white text; the server says so if it is not. Red for a live session, and for ending one, is never replaced, and neither are the green checks.
- **Logo**, a PNG of 16 to 512 pixels a side and at most 128 KiB, in place of the TetanusRMM mark: in window title bars, the session bar, the tray and the flyout. Square works best. Leave its path empty to keep the one already set, or tick **No logo** to go back to the mark (on your colour).

**Save** applies it. There is one branding per server.

## Where it shows

- **Connected agents** show it at once and remember it for the next start; others pick it up when they next connect. Needs agent 0.1.8 or later (protocol 14).
- **Quick assist downloads** and **agent installers** made afterwards carry it. The installer's entry in Windows' Apps list takes the name and logo.
- The server's **`/install` and `/assist` pages** wear it.

**Reset to TetanusRMM** removes it.

Layout, type, icons and the safety wording are the same for everyone, and "Powered by TetanusRMM" stays in the tray flyout, About and the pages' foot. The programs' file names and their own icons are TetanusRMM's.

## API and auditing

| Method | Path | Auth | Description |
| ------ | ---- | ---- | ----------- |
| GET | `/api/branding` | none | `{name, accent, logo_png}` (`logo_png` is base64), or `null` for TetanusRMM's own |
| PUT | `/api/branding` | admin | The same body. `accent` and `logo_png` may be `null`. |
| DELETE | `/api/branding` | admin | Back to TetanusRMM's own |

Setting and resetting are audited as `branding.update`.

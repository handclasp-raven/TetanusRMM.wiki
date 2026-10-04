Quick assist is one-time support for a Windows computer that has **no agent installed**. The user downloads one portable program, types a six-digit code from the technician, and the technician's viewer opens. Nothing is installed.

![Quick assist in the TUI](images/tui/09-quick-assist.png)

## Using it

1. In the [TUI](Support-TUI), press `h` (Agent menu, Quick assist). It shows a page address and a six-digit code. The code is valid for **ten minutes** and works **once**; `Ctrl+G` makes a new one.
2. The user opens `https://<host>:8443/assist`, downloads `TetanusRMM-Assist.exe` and runs it. Windows asks whether to let it run as administrator; saying no still works, but administrator windows then cannot be controlled.
3. The program shows a warning about scams (never pay anyone with gift cards or cryptocurrency) that cannot be accepted for five seconds, then asks for the code.
4. When the code is typed, the viewer starts by itself and the user is asked, with the technician's username, whether to allow them.

The session lasts until the user closes the program; **Ctrl+F12** ends it too. While the program stays open the machine is in the agent table, so a closed viewer can be reopened with `d` (the user is asked again). The server forgets the machine two minutes after it disconnects.

## What the technician gets

Remote desktop (screen, input, clipboard) and file transfer, running as the user. There is **no shell, no scripts and no command buttons**: that is a ceiling for admins too, and the client refuses the rest itself. Only the technician who made the code, and admins, can reach the session. Its [consent policy](Consent-and-Notifications) is always `require`.

A [lent password](Lent-Password-and-Bitwarden) works here too; it is kept in the quick assist process.

## Limits

- **Windows only.**
- **No service**, so UAC prompts, the lock screen and Ctrl+Alt+Del cannot be seen or controlled. An installed agent can (see [The logon and lock screens](Remote-Desktop#the-logon-and-lock-screens)).
- **Warnings:** with the installer's own CA the user's browser warns about the page's certificate, and Windows SmartScreen warns about the unsigned program. A publicly trusted certificate on the API (`RMM_API_TLS_CERT`, see [Configuration](Configuration)) and a code-signing certificate remove them.

## How it works

The server's address and CA are appended to the executable when it is downloaded, so there is nothing to configure; with [company branding](Company-Branding) set, the download carries that too. Redeeming a code is an enrollment for a throwaway agent with a 24-hour certificate that is never stored. Wrong codes are limited per address, and too many overall void the outstanding codes.

The client is built by `scripts/build-clients.sh`, shipped in releases and published by `install.sh` (`server publish-assist`).

## API and auditing

| Method | Path | Auth | Description |
| ------ | ---- | ---- | ----------- |
| POST | `/api/assist-sessions` | admin, support\_engineer | → `{id, code, expires_at, url}` |
| GET | `/api/assist-sessions/{id}` | the code's maker, admin | → `{id, status, agent_id?, hostname?}`; the TUI polls it until the code is typed |
| GET | `/assist` | none | The page the user opens |
| GET | `/assist/download` | none | `TetanusRMM-Assist.exe`, configured for this server |

Audited as `assist.create`, `assist.redeem`, `assist.end` and `assist.lockout`.

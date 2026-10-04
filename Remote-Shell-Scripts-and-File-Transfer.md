These three are **server-mediated and viewer-independent**: any authorized client drives them through the [HTTPS API](HTTPS-API), with no viewer and no remote desktop session. The [Support TUI](Support-TUI) uses them the same way.

```text
client (TUI, curl, …)            server                          agent
WebSocket / HTTPS  ───────────▶  role check + audit  ──QUIC──▶  one new stream per operation
                                 (no files stored)              ConPTY, PowerShell, file IO
```

For each operation the server opens a new bidirectional QUIC stream on the agent's existing connection (agents are behind NAT and never accept connections). A large file transfer therefore never delays a shell, video or heartbeats. The wire formats are in `crates/protocol/src/{shell,script,transfer}.rs`.

On a Windows agent all three run in the **service, as LocalSystem in session 0**. They work with nobody logged on, need no session helper, and have full control of the machine. Everything typed, run or written happens as SYSTEM, and the logged-on user's desktop, mapped drives and profile are not visible. They are **not gated by the consent policy**, which governs remote desktop sessions only. They are gated by role and audited.

**Roles:** `admin` and `support_engineer` may use all three; `auditor` may not. A refused request gets `403` and is audited as `permission.denied` with the capability (`shell`, `script` or `file_transfer`), the user's role and the agent. An agent that isn't connected gives `409 agent is not connected`. An agent older than protocol 5 gives `409` and must update first. Support engineers also need the matching capability in a grant: see [Access Control](Access-Control).

## Interactive shell

![The TUI's shell console](images/tui/05-remote-shell.png)

`GET /api/agents/{id}/shell?cols=120&rows=30` with `Authorization: Bearer <session>`, upgraded to a **WebSocket**. The server starts the shell on the agent before completing the upgrade, so errors (offline, forbidden, no ConPTY) arrive as ordinary HTTP responses.

- **Binary messages** are raw terminal bytes both ways: keystrokes in, and VT-encoded output out (render it with a terminal emulator widget).
- **Text messages** are JSON control:
  - client → server: `{"type":"resize","cols":132,"rows":43}`
  - server → client: `{"type":"started"}` first, then at the end `{"type":"exit","code":3}` or `{"type":"error","message":"…"}`, after which the server closes the socket. A malformed control message closes it with code 1008.

The agent runs Windows PowerShell (`powershell.exe -NoLogo`, by full path) on a ConPTY, so colours, line editing and full-screen programs work. Closing the WebSocket, or losing the agent connection, kills the shell. When the shell ends, `ClosePseudoConsole` also ends any console programs it left running. Dimensions are 1–1000.

On Linux and macOS agents (development only), the shell is `/bin/sh` on a Unix pseudoterminal. That lets the whole path, resize included, be tested without Windows.

## Script runner

![The TUI's script runner](images/tui/06-script-runner.png)

`POST /api/script-runs`:

```bash
curl --cacert dev-certs/ca.crt -H "Authorization: Bearer $SESSION" \
  -H 'content-type: application/json' https://localhost:8443/api/script-runs \
  -d '{"agent_ids": ["agt-1", "agt-2"], "script": "Get-Service RmmAgent", "timeout_secs": 60}'
```

```json
{
  "run_id": 152,
  "summary": {"total": 2, "succeeded": 2, "failed": 0, "not_run": 0},
  "results": [
    {"agent_id": "agt-1", "status": "completed", "exit_code": 0,
     "stdout": "…", "stderr": "", "stdout_truncated": false,
     "stderr_truncated": false, "duration_ms": 431, "error": null},
    …
  ]
}
```

- `script` is a PowerShell script or a single command, up to 256 KiB. `timeout_secs` defaults to 300; the maximum is 3600. Up to 500 agents per run. Duplicate agent ids are dropped.
- The script runs on every agent at once, with no terminal. The call returns when every agent has finished, timed out or been found unreachable. Results come back in request order.
- `status`:
  - `completed`: see `exit_code`
  - `timed_out`: the process tree was killed; `exit_code` is null
  - `offline`
  - `unsupported`: the agent is too old
  - `failed`: it could not run; see `error`
- Summary: `succeeded` means exit 0, `failed` means it ran but exited non-zero or timed out, and `not_run` is everything else.
- stdout and stderr are kept up to 1 MiB each (marked `*_truncated`) and decoded as UTF-8.
- On Windows the script is written to a randomly named `.ps1` in the service's temp directory and run with `-NoProfile -NonInteractive -ExecutionPolicy Bypass`, with UTF-8 output. `exit N` sets the exit code, and an uncaught `throw` gives 1. The file is deleted afterwards.
- Timeouts kill the whole process tree (`taskkill /T` on Windows).
- On development agents the script runs with `/bin/sh -c`.

The run is audited twice. `script.run` is written before anything is sent: who, the agents, the script's first line, its size and its SHA-256. Its row id is the `run_id`. `script.complete` follows with every agent's status and exit code.

## File transfer

**Upload:** `PUT /api/agents/{id}/files?path=<absolute path>&overwrite=false`, with the file as the body. `Content-Length` and `x-content-sha256` (hex) are required:

```bash
curl --cacert dev-certs/ca.crt -H "Authorization: Bearer $SESSION" \
  -H "x-content-sha256: $(sha256sum big.iso | cut -d' ' -f1)" -T big.iso \
  'https://localhost:8443/api/agents/agt-1/files?path=C:%5CTemp%5Cbig.iso'
# {"path":"C:\\Temp\\big.iso","size":…,"sha256":"…"}
```

The agent writes to a temporary file next to the target and checks the size and SHA-256 against the manifest. Only then does it move the file into place, so a failed or interrupted upload never leaves a partial file. It refuses to replace an existing file unless `overwrite=true`, and needs the parent directory to exist.

**Download:** `GET /api/agents/{id}/files?path=<absolute path>`. The agent hashes the file first. The response carries `Content-Length`, `x-content-sha256` and `Content-Disposition`. The server checks every byte against that hash as it passes, and releases the last chunk only if the whole file matches. A body that fails verification is cut short, so a client never gets a complete-looking bad copy.

Neither side holds a file in memory: the data moves in 256 KiB chunks with flow control end to end. On the test VM, a 512 MiB file went each way at about 125–140 MB/s. The server peaked at 27 MiB of RAM and the agent service at 22 MB. Resume after a dropped connection is not implemented; retry the transfer.

| Status | Meaning |
| ------ | ------- |
| 400 | Bad path (relative, a directory), missing hash header |
| 403 | Role not allowed (audited), or the agent was denied access to the path |
| 404 | File or parent directory not found on the agent |
| 409 | File exists (upload without `overwrite`), agent offline or too old |
| 411 | No `Content-Length` |
| 422 | Size or SHA-256 does not match |
| 502 | The agent connection failed mid-transfer |

Each transfer that reaches an agent is audited as `file.upload` or `file.download`: who, agent, path, bytes moved, size and SHA-256, and `status` (`completed` or `failed` with the reason). A client that disconnects mid-download is recorded as failed.

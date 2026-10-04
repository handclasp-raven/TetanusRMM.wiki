Agents do not share a certificate. Each one gets its own at enrollment.

The quick way is the [TUI](Support-TUI): press `n`, choose how long the link stays valid (and, as an admin, the groups the agent joins), and **Create link** (`Ctrl+G`). It gives the MSI link, can save the MSI, and shows the manual install command. For many machines at once, use a [Deployment MSI](Deployment-MSI) instead.

![New agent in the TUI](images/tui/07-new-agent-msi-link.png)

The same steps through the API:

1. **Create a download link** (admin or support engineer). Log in first (see [HTTPS API](HTTPS-API)) and use the session token:

   ```bash
   curl --cacert dev-certs/ca.crt -H "Authorization: Bearer $SESSION" \
     -H 'content-type: application/json' \
     -d '{"platform": "windows-x86_64", "ttl_secs": 86400}' \
     https://localhost:8443/api/enrollment-links
   # {"token":"9f3c…","expires_at":"…",
   #  "download_url":"https://localhost:8443/api/download/windows-x86_64?token=9f3c…",
   #  "msi_url":"https://localhost:8443/api/download/windows-x86_64/msi?token=9f3c…",
   #  "server":"localhost:4433","server_name":"localhost"}
   ```

   Each link mints a random, single-use token that expires after `ttl_secs` (default 24 h, max 7 days). Only its SHA-256 is stored. An admin can add `"group_ids": [..]` so the agent joins those [groups](Access-Control) when it enrolls. The link downloads the latest published build for that platform (see [Signed Updates](Signed-Updates)). It keeps working until the token is used to enroll.

   `"server"` (`host:port`) and `"server_name"` say where an agent installed from the link's MSI connects, and which name the server certificate must match. The server defaults to this server's public host (from `RMM_PUBLIC_URL`) on port 4433. The name defaults to that host, unless the server is given as an IP address, in which case it stays the public host. Both are stored with the token. Windows links also get an `msi_url`: see [MSI Installer](MSI-Installer).

2. **Enroll** on the target machine with the token and the server's CA certificate:

   ```bash
   agent enroll --server 203.0.113.10:4433 --server-name localhost \
     --server-ca ca.crt --token 9f3c…
   ```

   The agent generates its key pair locally and sends only a certificate signing request, over QUIC (or the [WebSocket fallback](Connectivity)) without a client certificate. The server checks and consumes the token, assigns an id (`agt-…`), signs a client certificate, and pins its fingerprint to the agent. Reusing the token, or using an expired one, is refused.

   The credential (certificate, key, CA, server address) is stored in the state directory (`--state-dir`, default `%ProgramData%\RMM\agent` on Windows, `./agent-state` elsewhere):

   - **Windows:** encrypted with DPAPI under the agent's account.
   - **Linux/macOS:** a dev-only encrypted file whose key sits next to it. Not a real protection; see the TODO in `crates/agent/src/credstore/devfile.rs`.

3. **Run:** `agent run --state-dir …`. The agent connects with its issued certificate. The server accepts `Hello` only if the certificate is the one pinned to that agent id and the agent is not revoked. Setting `agents.enrollment_state = 'revoked'` locks it out at its next connection.

On Windows, install the agent as a service instead of running it in a console: see [Windows Agent Service](Windows-Agent-Service), or use the [MSI Installer](MSI-Installer).

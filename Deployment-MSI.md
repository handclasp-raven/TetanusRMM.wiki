A **deployment key** is a reusable enrollment key with its own MSI, for pushing the agent to many PCs with Group Policy or Intune. Every PC that installs the MSI enrolls as its own agent, silently, into the groups the key names. (A [download link](Enrolling-an-Agent) is the single-use equivalent: one link, one machine.)

![Deployment keys in the TUI](images/tui/08-deployment-msi-keys.png)

## Making one

In the [TUI](Support-TUI), press `i` (admins and support engineers):

1. Say what the key is for (e.g. the customer or site), and check **Server address** and **TLS name** as for a new agent.
2. Choose how long the key is valid: 30 days, 90 days, 1 year or never. Admins can also tick groups the agents join.
3. Press **Create key** (`Ctrl+G`), then **Save MSI**.

The key is shown **only this once**. Only its hash is stored, so the MSI cannot be fetched again later: make a new key if you lose it.

The table at the top lists the keys with how many agents each has enrolled. `Delete` revokes the highlighted key: its MSI enrolls nothing more, and the agents already enrolled keep working. Anyone holding the MSI can enroll agents until then, so treat it like a password.

## Deploying it

- **By hand or script:** `msiexec /i rmm-agent-deploy.msi /qn /norestart` from an elevated prompt. No dialogs; the agent service is installed, started and enrolled.
- **Group Policy:** put the MSI on a share that *Domain Computers* can read, then *Computer Configuration → Policies → Software Settings → Software installation → New → Package*, **Assigned**. It installs at the next boot.
- **Intune:** *Apps → Windows → Add → Line-of-business app*, upload the MSI, and assign it as **Required** to a device group. It installs in the device context.

## Good to know

- Installing it again on a PC that is already enrolled with this server (a redeployment, or uninstall then install) keeps the PC's existing agent (`service install --keep-credential`) instead of enrolling a second one.
- A PC whose agent was deleted on the server stays locked out: remove `C:\ProgramData\RMM\agent` on it before deploying again.
- Agents update themselves, so don't replace the package with a newer MSI in Intune or Group Policy: Windows Installer refuses a second MSI where the agent is already installed (see [MSI Installer](MSI-Installer#limits)).
- The server's name is looked up when the MSI runs, so the PC needs the network (and DNS) at that point.
- It needs agent 0.1.6 or later published on the server.

## API and auditing

| Method | Path | Auth | Description |
| ------ | ---- | ---- | ----------- |
| GET | `/api/deployment-keys` | admin, support\_engineer | The keys, with `enrolled_count`, `last_enrolled_at`, and `revoked_at` / `revoked_by` |
| POST | `/api/deployment-keys` | admin, support\_engineer | `{name, ttl_secs?, group_ids?, server?, server_name?}` → `{id, name, token, expires_at, msi_url, server, server_name}`. `ttl_secs`: up to a year, absent for no expiry. `group_ids`: admins only. |
| DELETE | `/api/deployment-keys/{id}` | admin, support\_engineer | Revoke the key |

Audited as `deployment_key.create` and `deployment_key.revoke`.

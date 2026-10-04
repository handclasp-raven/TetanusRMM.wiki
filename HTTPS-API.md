Sessions are sent as `Authorization: Bearer <token>`. Errors come back as `{"error": "..."}`.

## Endpoints

| Method | Path | Auth | Description |
| ------ | ---- | ---- | ----------- |
| GET | `/api/health` | none | 200 if the database is reachable, else 503 |
| POST | `/api/auth/login` | none | `{username, password}` → `{challenge_token, expires_in_secs}` |
| POST | `/api/auth/totp` | none | `{challenge_token, code}` → `{session_token, expires_at, user}` |
| POST | `/api/auth/logout` | session | Ends the session |
| POST | `/api/enrollment-links` | admin, support\_engineer | `{ttl_secs?, platform?, group_ids?, server?, server_name?}` → `{token, expires_at, download_url, msi_url, server, server_name}`. `group_ids`: admins only. `msi_url`: Windows only. See [Enrolling an Agent](Enrolling-an-Agent). |
| POST | `/api/agents/{id}/viewer-sessions` | `desktop` on the agent | → `{token, expires_at, agent_id, online}`: single-use viewer token, valid 60 s |
| GET | `/api/download/{platform}?token=` | enrollment token | Latest published agent build. Does not use up the token. |
| GET | `/api/download/windows-x86_64/msi?token=` | enrollment token | [MSI](MSI-Installer) that installs and enrolls the latest build. Does not use up the token. |
| GET / POST | `/api/deployment-keys` | admin, support\_engineer | Reusable enrollment keys, each with an MSI for many machines ([details](Deployment-MSI#api-and-auditing)) |
| DELETE | `/api/deployment-keys/{id}` | admin, support\_engineer | Revoke a key |
| POST | `/api/assist-sessions` | admin, support\_engineer | A [quick assist](Quick-Assist#api-and-auditing) code → `{id, code, expires_at, url}` |
| GET | `/api/assist-sessions/{id}` | the code's maker, admin | → `{id, status, agent_id?, hostname?}` |
| GET | `/assist`, `/assist/download` | none | The quick assist page and its program |
| GET | `/api/updates/{platform}/manifest` | none | `{platform, version, sha256, size}` |
| GET | `/api/updates/{platform}/binary` | none | Agent build (signed, so public) |
| GET | `/api/updates/{platform}/signature` | none | 64-byte detached ed25519 signature |
| GET | `/api/updates/pubkey` | none | Hex ed25519 update public key, for agents without a baked-in one to pin; 404 until an agent build is published |
| GET | `/api/ca` | none | The CA certificate (PEM) that signed the server's and agents' certificates. The TUI offers it for trust at first sign-in and gives it to the viewer. |
| GET | `/api/viewer/{platform}/manifest` | none | `{platform, version, sha256, size}` of the published viewer build |
| GET | `/api/viewer/{platform}/binary` | none | The viewer build the TUI downloads |
| GET | `/api/tui/manifest` | none | `{file, version, sha256, size}` of the published TUI wheel, for the TUI's [self-update](Support-TUI#updating) |
| GET / PUT / DELETE | `/api/branding` | GET: none; else admin | [Company branding](Company-Branding#api-and-auditing): `{name, accent, logo_png}` |
| GET | `/install` | none | The [install page](Support-TUI#setting-staff-up) for staff (`/` redirects to it) |
| GET | `/install/{wheel}` | none | The published TUI wheel, under its file name |
| GET | `/install/viewer/{platform}` | none | The published viewer, as a download |
| GET | `/api/me` | session | Current user |
| GET | `/api/agents` | session | The agents the user can see (engineers: granted ones), with hostname, telemetry, `logged_in_users` / `local_ip` / `remote_ip` / `os` / `dns_servers` / `disks`, `classification` (and `classification_override`), `groups`, the user's `capabilities` on each, and live `online` / `transport` / `viewer_sessions` / `shell_sessions` |
| GET | `/api/agents/{id}` | session; agent visible to the user | One agent, as listed above (the viewer's Status tab) |
| GET | `/api/agents/{id}/telemetry?minutes=&since=` | session; agent visible to the user | [Telemetry history](Telemetry#history): `{step_secs, samples}` |
| PUT | `/api/agents/{id}/classification` | admin | `{classification: "server" \| "desktop" \| "other" \| null}` (`null`: back to the device kind's) → `{classification, classification_override}`; audited as `agent.classify` |
| POST | `/api/agents/{id}/launch` | `desktop` on the agent | `{command}` (as typed at a Run prompt) → `{command, user}`: started on the agent's desktop as the signed-in user; 409 if nobody is signed in. Audited as `command.launch` |
| GET | `/api/audit?limit=` | admin, auditor | Newest audit entries first (default 100, at most 1000) |
| GET | `/api/audit/verify` | admin, auditor | Walks the whole chain: `{"status":"valid","entries":n}` or `{"status":"broken","id":…,"reason":…}` |
| GET | `/api/agents/{id}/policy` | session; agent visible to the user | [Consent policy](Consent-and-Notifications) |
| PUT | `/api/agents/{id}/policy` | admin | `{consent_mode, on_no_user, consent_timeout_secs}` |
| GET | `/api/agents/{id}/shell?cols=&rows=` | `shell` on the agent | WebSocket: interactive PowerShell ([details](Remote-Shell-Scripts-and-File-Transfer#interactive-shell)) |
| POST | `/api/script-runs` | `script` on every target | `{agent_ids?, group_ids?, script, timeout_secs?}` → per-agent results ([details](Remote-Shell-Scripts-and-File-Transfer#script-runner)). Groups are expanded when the run starts. |
| PUT | `/api/agents/{id}/files?path=&overwrite=` | `file_transfer` on the agent | Upload the body; needs `x-content-sha256` ([details](Remote-Shell-Scripts-and-File-Transfer#file-transfer)) |
| GET | `/api/agents/{id}/files?path=` | `file_transfer` on the agent | Download, with `x-content-sha256` |
| GET | `/api/users` | admin | Users and roles |
| POST | `/api/users` | admin | `{username, password, role}` → `{user, totp_secret, otpauth_url}` (201) |
| PUT | `/api/users/{id}/role` | admin | `{role}`; refused (409) if it would leave no admin |
| PUT | `/api/users/{id}/password` | admin | `{password}`; ends the user's sessions (an admin changing their own keeps the one in use) |
| POST | `/api/users/{id}/totp` | admin | New TOTP secret → `{user, totp_secret, otpauth_url}`; ends the user's sessions likewise |
| DELETE | `/api/users/{id}` | admin | Deletes the user, their sessions and grants; not yourself, not the last admin |
| GET | `/api/grants?user_id=` | admin; anyone for their own `user_id` | Access grants |
| POST | `/api/grants` | admin | `{user_id, agent_id \| group_id \| all_agents: true, capabilities?}` (201). Capabilities default to all four. |
| DELETE | `/api/grants/{id}` | admin | Revoke a grant |
| GET | `/api/groups` | session | Groups, with the members the user can see |
| POST | `/api/groups` | admin | `{name, description?, agent_ids?}` (201) |
| GET / PATCH / DELETE | `/api/groups/{id}` | GET: session; else admin | PATCH `{name?, description?}` |
| PUT / POST | `/api/groups/{id}/agents` | admin | `{agent_ids}`: PUT sets the members, POST adds |
| DELETE | `/api/groups/{id}/agents/{agent_id}` | admin | Remove one member |

Capabilities and grants are explained in [Access Control](Access-Control).

## Login

Login is two steps:

1. A correct password returns a 5-minute challenge token.
2. A correct TOTP code swaps the challenge for a session token.

Each TOTP code works only once. After 5 wrong codes the challenge is discarded and the user has to enter their password again.

## Audit log

Every login attempt (successful or not), every logout, user creation, policy change, download-link creation and agent enrollment is written to the hash-chained `audit_log` table. So is every remote shell (`shell.open`, `shell.close`), script run (`script.run`, `script.complete`), file transfer (`file.upload`, `file.download`), refused operation (`permission.denied`), and every RBAC change (`user.role_change`, `user.password_change`, `user.totp_reset`, `user.delete`, `grant.create`, `grant.delete`, `group.create`, `group.update`, `group.delete`, `group.members`). Chain verification is `server::audit::verify`, exposed as `GET /api/audit/verify`. Newer features add their own: deployment keys (`deployment_key.create`, `deployment_key.revoke`), quick assist (`assist.create`, `assist.redeem`, `assist.end`, `assist.lockout`), the lent password (`credential.requested`, `credential.stored`, `credential.declined`, `credential.unavailable`, `credential.typed`, `credential.forgotten`), Bitwarden (`vault.typed`: the item's name and kind, never the value) and company branding (`branding.update`).

![The audit log in the TUI](images/tui/14-audit-log.png)

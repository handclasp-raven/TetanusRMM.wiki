`GET /api/download/windows-x86_64/msi?token=…` (a link's `msi_url`, see [Enrolling an Agent](Enrolling-an-Agent)) returns an MSI built on the fly. It holds the latest published Windows build, the CA certificate agents must trust, and the link's server, TLS name and token as properties. Double-click it (UAC prompts), or deploy it silently:

```powershell
msiexec /i rmm-agent.msi /qn /l*v install.log
```

It installs `rmm-agent.exe` and `ca.crt` to `C:\Program Files\RMM`, then runs `rmm-agent.exe service install …` as LocalSystem, so the service enrolls itself on first start and joins the link's groups. Nothing else is needed on the machine. The token is a hidden property, so it shows as `**********` in logs. Uninstall (Apps & features, or `msiexec /x rmm-agent.msi`) runs `service uninstall`, then removes the files. The credential in `%ProgramData%\RMM\agent` is kept, as with `service uninstall`, so reinstalling reuses the same agent identity.

Like the plain download, the MSI needs a usable token but doesn't use it up; enrolling does. So only the first machine installed from one link enrolls. To install on many machines from one MSI (Group Policy, Intune), make a [Deployment MSI](Deployment-MSI): its key is reusable until it expires or is revoked.

With [company branding](Company-Branding) set, the installer's entry in Windows' Apps list takes the company's name and logo.

## Limits

The server writes the MSI itself (`crates/server/src/msi.rs`, with the `msi` and `cab` crates), so it needs no Windows tooling. Some limits:

- **x64 only**, with a fixed product code. On a machine that already has the agent from an MSI, Windows Installer refuses a second one ("another version of this product is already installed"). Agents update themselves instead.
- **Not Authenticode-signed:** SmartScreen may warn when it's opened from a browser download. The agent binary inside is covered by the update signature.
- **Patched `msi` crate:** `vendor/msi` is `msi` 0.10.0 with one fix. Windows Installer only opens databases whose rows are stored in key order, so see `vendor/msi/RMM-PATCH.md`.

`--server` accepts `host:port` as well as an IP address (for the MSI and by hand). A name is resolved once, at install or enrollment, preferring IPv4.

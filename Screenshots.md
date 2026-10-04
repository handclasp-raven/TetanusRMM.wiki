The three programs people use: the [support TUI](Support-TUI), the [remote desktop viewer](Remote-Desktop), and what the person at a supported PC sees from the [agent](Windows-Agent-Service). The fleet, names and addresses in these pictures are made up ("Harbor IT").

## Support TUI

**The agent table and stats panel.** Groups on the left filter the table; the strip underneath graphs the selected agent's last hour.

![Agent table with the stats panel](images/tui/01-agents-and-stats.png)

**The menu bar** (`m` or `F10`) groups every hotkey into Agent, View, Manage and Session.

![Menu bar open on Manage](images/tui/02-menu-bar.png)

**Search** (`/`) by hostname, IP address or group name.

![Search narrowing the table to one agent](images/tui/03-search.png)

**Columns** (`c`): choose and order what the table shows.

![Column chooser](images/tui/04-columns.png)

**Shell console** (`s`): interactive PowerShell on the agent, with no viewer. See [Remote Shell, Scripts and File Transfer](Remote-Shell-Scripts-and-File-Transfer).

![Remote PowerShell in the shell console](images/tui/05-remote-shell.png)

**Script runner** (`r`): run a script on agents and whole groups, with each agent's output.

![Script runner with per-agent results](images/tui/06-script-runner.png)

**New agent** (`n`): a single-use link and MSI. See [Enrolling an Agent](Enrolling-an-Agent).

![New agent link and MSI](images/tui/07-new-agent-msi-link.png)

**Deployment MSI** (`i`): reusable, revocable keys for Group Policy and Intune. See [Deployment MSI](Deployment-MSI).

![Deployment keys](images/tui/08-deployment-msi-keys.png)

**Quick assist** (`h`): a six-digit code for a PC with no agent. See [Quick Assist](Quick-Assist).

![Quick assist code](images/tui/09-quick-assist.png)

**Groups** (`g`).

![Groups and their members](images/tui/10-groups.png)

**Users and access** (`u`, admins). See [Access Control](Access-Control).

![Users and roles](images/tui/11-users-and-roles.png)

![A support engineer's grants](images/tui/12-access-grants.png)

![Adding a grant](images/tui/13-new-grant.png)

**Audit log** (`a`) with the chain check (`v`).

![Audit log, chain verified](images/tui/14-audit-log.png)

**Viewer buttons** (`v`): the command buttons in the viewer's Tools tab.

![Viewer command buttons](images/tui/15-viewer-command-buttons.png)

**Company branding** (`B`, admins). See [Company Branding](Company-Branding).

![Company branding](images/tui/16-company-branding.png)

**Themes** (`t`) and the **theme editor** (`e`).

![Theme editor](images/tui/17-theme-editor.png)

![Everforest theme](images/tui/18-theme-everforest.png)

![Kanagawa theme](images/tui/18-theme-kanagawa.png)

![GitHub light theme](images/tui/18-theme-github-light.png)

![Green screen theme](images/tui/18-theme-green-screen.png)

## Viewer

**Vault tab:** search Bitwarden and have a username, password or one-time code typed on the remote machine. See [Lent Password and Bitwarden](Lent-Password-and-Bitwarden).

![Vault tab with Bitwarden results](images/viewer/01-vault-bitwarden.png)

**A lent password**, stored on the user's PC, with the vault locked.

![Vault locked, a lent password stored](images/viewer/02-vault-locked-lent-password.png)

**Status tab:** what the agent says about its machine.

![Status tab](images/viewer/03-status.png)

**Tools tab:** command buttons and file transfer.

![Tools tab](images/viewer/04-tools.png)

![Upload prompt](images/viewer/05-file-upload.png)

**Display menu** and the picture with every panel closed.

![Display menu](images/viewer/06-display-menu.png)

![No panel open](images/viewer/07-panel-closed.png)

**The TUI's theme**, carried into the viewer.

![Viewer in the Everforest theme](images/viewer/08-theme-everforest.png)

![Viewer in the GitHub light theme](images/viewer/09-theme-github-light.png)

## Agent: what the user sees

See [Consent and Notifications](Consent-and-Notifications).

**Consent prompt** (`require` mode).

![Consent prompt](images/agent/01-consent.png)

**Lend a password.**

![Lend-a-password prompt](images/agent/02-password.png)

**Session bar**, and the pill it shrinks to after ten seconds.

![Session bar](images/agent/03-bar.png)

![Session pill](images/agent/04-pill.png)

**Tray flyout** and **About**.

![Tray flyout](images/agent/05-tray.png)

![About box](images/agent/06-about.png)

**With company branding** (name, logo and accent colour).

![Branded consent prompt](images/agent/07-consent-branded.png)

![Branded lend-a-password prompt](images/agent/08-password-branded.png)

![Branded session bar](images/agent/09-bar-branded.png)

![Branded tray flyout](images/agent/10-tray-branded.png)

**Light mode:** every surface follows Windows' light or dark setting.

![Consent prompt, light](images/agent/11-consent-light.png)

![Lend-a-password prompt, light](images/agent/12-password-light.png)

![Tray flyout, light](images/agent/13-tray-light.png)

![Branded consent prompt, light](images/agent/14-consent-branded-light.png)

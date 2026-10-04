**TetanusRMM** is a remote monitoring and management tool.

It is made up of a Rust server (QUIC listener for agents and viewers, HTTPS API, Postgres), a Windows agent that runs as a service, a cross-platform remote desktop viewer, a terminal UI for support engineers, and a portable quick assist client for machines with no agent. See [Architecture](Architecture) for how the workspace is laid out, and [Screenshots](Screenshots) for what it all looks like.

![The support TUI](images/tui/01-agents-and-stats.png)

## Getting started

- [Installing the Server](Installing-the-Server) - production install on a Linux host with Docker Compose
- [Enrolling an Agent](Enrolling-an-Agent) - download links, tokens and enrollment
- [MSI Installer](MSI-Installer) - one-file Windows install that enrolls itself
- [Deployment MSI](Deployment-MSI) - one MSI for many PCs, for Group Policy and Intune
- [Windows Agent Service](Windows-Agent-Service) - the service, session helper, system helper and tray
- [Support TUI](Support-TUI) - the support engineers' app, and setting staff up

## Features

- [Remote Desktop](Remote-Desktop) - relayed streaming, the viewer, capture and encoding
  - [End-to-End Encryption](End-to-End-Encryption)
  - [Direct Connections](Direct-Connections) - NAT traversal
  - [Adaptive Bitrate](Adaptive-Bitrate)
  - [Consent and Notifications](Consent-and-Notifications)
  - [Lent Password and Bitwarden](Lent-Password-and-Bitwarden) - credentials typed by the agent
- [Quick Assist](Quick-Assist) - one-time support by six-digit code, nothing installed
- [Remote Shell, Scripts and File Transfer](Remote-Shell-Scripts-and-File-Transfer)
- [Telemetry](Telemetry)
- [Company Branding](Company-Branding) - your name, logo and colour on what users see
- [Screenshots](Screenshots)

## Operations and reference

- [Connectivity](Connectivity) - QUIC and the WebSocket fallback
- [Signed Updates](Signed-Updates) - building, signing and publishing agent builds
- [Configuration](Configuration) - Compose, server and agent settings
- [Access Control](Access-Control) - roles, grants and agent groups
- [HTTPS API](HTTPS-API)
- [Metrics](Metrics) - Prometheus

## Development

- [Architecture](Architecture) - crates and modules
- [Development Setup](Development-Setup) - local quick start, running without Docker
- [Testing](Testing) - checks on Linux and Windows

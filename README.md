<p align="center">
  <img src="docs/logo.png" alt="DBSage logo" width="72">
</p>

<h1 align="center">DBSage</h1>
<p align="center"><b>AI-powered SQL Server monitoring that runs privately on your own computer.</b></p>

<p align="center">
  <a href="../../releases"><b>⬇ Download the latest version for Windows</b></a>
  &nbsp;·&nbsp; <a href="INSTALL.md">Install guide</a>
  &nbsp;·&nbsp; <a href="TROUBLESHOOTING.md">Troubleshooting</a>
  &nbsp;·&nbsp; <a href="RELEASE-NOTES.md">Release notes</a>
</p>

---

> [!WARNING]
> **Preview release.** DBSage is still being tested and may contain errors. Try it on test servers first. Using it on production servers or for commercial purposes is entirely at your own risk; see the [license](LICENSE.txt). Always keep current backups.

DBSage watches all your SQL Server instances around the clock. It shows their health in one place, raises alerts when something goes wrong, and its built-in AI explains what is happening and what to do next, in plain English.

Everything runs on your own machine. There are no agents to install on your servers, and no cloud service is involved.

![DBSage dashboard](docs/screenshots/dashboard.jpg)

## Why DBSage

- **Ask the AI in plain English.** For example: "Why is this server slow?", "Which drives are running out of space?" or "Any failed jobs today?"
- **A daily AI health score** for each server, with the reasons behind it and the most important fix first.
- **Advice with every alert.** Each alert comes with an explanation and a recommended next step.
- **Early warnings.** For example, a drive that will be full in about 12 days, before it becomes an outage.
- **Fixes only with approval.** DBSage never changes a server on its own. You preview, approve and audit every fix.
- **Private by design.** The AI is a built-in, rule-based engine that runs locally. Your server data never leaves your network.

| AI Assistant | AI Health Summary |
|---|---|
| ![AI Assistant](docs/screenshots/ai-assistant.jpg) | ![AI Health Summary](docs/screenshots/health-summary.jpg) |

## Features

| Area | What you get |
|---|---|
| **Performance** | Live CPU, memory, disk I/O and waits; top queries by CPU, reads and duration; query plan history with regression detection; wait statistics |
| **Problems** | Blocking chains, deadlock history with the objects involved, Alert Center with severity, acknowledge and resolve |
| **Reliability** | Backup coverage (full, differential, log), SQL Agent job status, index fragmentation, disk capacity forecasting |
| **AI and control** | AI Assistant, AI Health Summary, recommendations for every alert, a Remediation Center with approvals and an audit trail |
| **Notifications** | Email and Microsoft Teams alerts |
| **Security** | User accounts with roles, administrator approval for new users, encrypted stored credentials, a security audit log |

| Alert Center | Query Performance | Capacity Planning |
|---|---|---|
| ![Alerts](docs/screenshots/alert-center.jpg) | ![Queries](docs/screenshots/query-performance.jpg) | ![Capacity](docs/screenshots/capacity.jpg) |

## Quick start

1. Download **`DBSage-Setup-<version>.exe`** from the [latest release](../../releases).
2. Run it. It installs for your Windows account only, so you don't need administrator rights.
3. Create your administrator account in the setup wizard.
4. DBSage opens in your browser at **http://localhost:5290**.
5. Click **Add server** and enter the SQL Server you want to monitor.

See the [install guide](INSTALL.md) for every step, the permissions DBSage needs, upgrading and uninstalling.

## System requirements

| | |
|---|---|
| **Operating system** | Windows 10 or 11 (64-bit), or Windows Server 2016 or later |
| **Monitored servers** | SQL Server 2016 or later, Azure SQL Database, Amazon RDS for SQL Server |
| **Disk space** | About 500 MB |
| **Browser** | Any modern browser (Edge, Chrome, Firefox) |
| **Other software** | None. The .NET runtime is included. If you choose LocalDB for DBSage's own database and it isn't installed yet, setup installs it for you (free, from Microsoft). |

## Your data stays yours

- DBSage only **reads** monitoring information from your servers. It changes nothing unless you approve a fix.
- It listens on **this computer only** (`localhost`), so nobody else on the network can open it.
- Stored SQL credentials are **encrypted**, and sign-ins and security changes are written to an **audit log**.
- **No telemetry and no cloud.** The AI runs locally and does not call any external AI service.

More detail is in [SECURITY.md](SECURITY.md).

## Verify your download

Each release includes a `SHA256SUMS.txt` file. To check the file you downloaded, run this in PowerShell:

```powershell
Get-FileHash .\DBSage-Setup-1.0.6.exe -Algorithm SHA256
```

The hash should match the value in `SHA256SUMS.txt`.

## Support

- Found a bug or have an idea? Open an [issue](../../issues).
- Security problem? Please follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## License

DBSage is proprietary software, licensed under its [End User License Agreement](LICENSE.txt). It is a preview release, provided "as is" with no support commitment. You may install and use it, including in production at your own risk, but you may not redistribute, resell or modify it. Third-party components keep their own licenses.

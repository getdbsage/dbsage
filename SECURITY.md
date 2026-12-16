# Security and privacy

## How DBSage handles your data

| Topic | How it works |
|---|---|
| **Where it runs** | On your own Windows computer. The web interface listens on `localhost` only, so other computers on the network cannot open it. |
| **Cloud and telemetry** | None. DBSage doesn't send usage data, server data or query text anywhere. |
| **The AI** | A built-in, rule-based analysis engine that runs locally. It does not call any external AI service. |
| **Access to your servers** | Read-only monitoring queries. Changes (remediation) only happen after a person previews and approves them, and each one is recorded. |
| **Stored credentials** | SQL passwords for monitored servers are encrypted with keys kept in your Windows profile (`%LOCALAPPDATA%\DBA Monitor`). |
| **Sign-in** | Strong passwords are required. New user accounts must be approved by an administrator. Users get roles that limit what they can do. |
| **Auditing** | Sign-ins, account changes, approvals and fixes are written to a security audit log. |
| **Agents** | None. Nothing is installed on the monitored servers. |

## Good practice

- Use a dedicated, least-privilege monitoring login (see [INSTALL.md](INSTALL.md#permissions-on-monitored-servers)).
- Grant remediation rights only if you use the Remediation Center.
- Keep Windows and DBSage up to date.
- Remove server names, IP addresses and query text before you share logs or screenshots.

## Reporting a vulnerability

**Please don't report security problems in a public issue.**

Use GitHub's private reporting instead: open the repository's **Security** tab and click **Report a vulnerability**. Include the steps to reproduce the problem and the DBSage version. We aim to reply within a few working days.

# Release notes

## DBSage 1.0.6 (Preview)

The first public release under the new name **DBSage** (previously "DBA Monitor").

> **Preview release.** It is still being tested and may contain errors. Try it on test servers first. Production or commercial use is entirely at your own risk; see the [license](LICENSE.txt).

### Highlights
- **New name and look.** The app, the installer, emails and Teams messages now say DBSage.
- **AI Assistant.** Ask questions about any server in plain English.
- **AI Health Summary.** A health score for each server, with prioritised findings across CPU, memory, blocking, waits, jobs, backups, indexes and logs.
- **Monitoring.** Dashboard, Alert Center, blocking, deadlocks, query performance, query plan history, wait statistics, index health, capacity planning, backups and SQL Agent jobs.
- **Remediation Center.** Preview, approve and audit fixes.
- **Notifications.** Email and Microsoft Teams.
- **License agreement.** Setup now shows the End User License Agreement, which must be accepted before installing.
- **Installer.** A per-user install with no administrator rights needed. It can use LocalDB or an existing SQL Server, and creates your administrator account during setup.

### Upgrading from "DBA Monitor"
Run the new setup file. Your servers, history, settings and accounts are kept, and the old shortcuts are replaced with DBSage shortcuts.

### Download
| File | Description |
|---|---|
| `DBSage-Setup-1.0.6.exe` | Windows installer (64-bit) |
| `SHA256SUMS.txt` | Checksum for verifying the download |

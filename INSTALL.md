# Installing DBSage

> [!WARNING]
> This is a **preview release**. Install it against test servers first. Using it on production servers is entirely at your own risk; see the [license](LICENSE.txt).

## Before you start

- A Windows 10 or 11 (64-bit) computer, or Windows Server 2016 or later, with about 500 MB of free space.
- Network access from that computer to the SQL Servers you want to monitor.
- A SQL login or Windows account on those servers that can read monitoring information (see [Permissions](#permissions-on-monitored-servers)).

## 1. Download

Download `DBSage-Setup-<version>.exe` from the [latest release](../../releases). You can [check the file's SHA-256 hash](README.md#verify-your-download) first.

> Windows SmartScreen may show "Windows protected your PC" for new downloads. Click **More info**, then **Run anyway**.

## 2. Run setup

Setup installs DBSage for **your Windows account only**, so you don't need administrator rights. It walks you through these steps:

| Step | What happens |
|---|---|
| **Welcome** | A short introduction. |
| **License** | Read and accept the [End User License Agreement](LICENSE.txt). |
| **Database** | This step appears only when there is a choice to make. It decides where DBSage keeps its own data (alerts, history, user accounts) in a new database called `DBAMonitor`. DBSage never changes your other databases. |
| **Administrator** | Create your DBSage sign-in: your name, email address and a password. The password needs at least 12 characters, with upper- and lower-case letters, a number and a symbol. |
| **Options** | Choose whether to start DBSage when you sign in to Windows (recommended) and whether to add a desktop shortcut. |
| **Install** | Files are copied, then the database and your administrator account are created. |
| **Finish** | DBSage opens in your browser. |

### Database choices

- **SQL Server Express LocalDB (recommended).** This is free and runs on the same computer. If it isn't installed yet, Windows asks once for administrator permission to install it, and Microsoft's own setup shows its license terms.
- **An existing SQL Server on this computer.** Setup offers this automatically when it finds one.
- **SQL Server on another computer.** To see this option, start setup with `/CHOOSEDB`:

  ```powershell
  .\DBSage-Setup-1.0.6.exe /CHOOSEDB
  ```

  Your Windows account needs permission to create a database on that server.

## 3. First steps

1. Open **http://localhost:5290**, or use the **DBSage** shortcut in the Start menu.
2. Sign in with the email address and password you chose during setup.
3. Go to **Servers → Add server**. Enter the server name and choose Windows or SQL authentication. Use **Azure** for Azure SQL Database.
4. Wait a minute or two for the first data to arrive, then open the **Dashboard**, the **AI Health Summary** or the **AI Assistant**.
5. Optional: set up email or Microsoft Teams alerts under **Notifications**.
6. Optional: invite colleagues. They register on the sign-in page, and an administrator approves them under **Users**.

DBSage listens on this computer only. To share it with your team, install it on a server that your team can reach through a remote session, or ask your IT team about publishing it safely.

## Permissions on monitored servers

DBSage reads monitoring information. For a dedicated monitoring login we recommend:

```sql
-- Run on each monitored server (change the login name and password)
CREATE LOGIN [dbsage_monitor] WITH PASSWORD = '<a strong password>';
GRANT VIEW SERVER STATE    TO [dbsage_monitor];
GRANT VIEW ANY DEFINITION  TO [dbsage_monitor];
GRANT VIEW ANY DATABASE    TO [dbsage_monitor];

-- Backups and SQL Agent jobs are read from msdb
USE msdb;
CREATE USER [dbsage_monitor] FOR LOGIN [dbsage_monitor];
ALTER ROLE db_datareader        ADD MEMBER [dbsage_monitor];
ALTER ROLE SQLAgentReaderRole   ADD MEMBER [dbsage_monitor];
```

Notes:
- Query plan history uses Query Store. The login needs access to each database you want to see there.
- **Remediation** (fixes such as an index rebuild or a statistics update) needs rights to make those changes. Grant them only if you plan to use it. Every fix still needs approval in DBSage.
- Without some of these permissions, the related page shows a clear "permission" message instead of data.

## Upgrading

Download the new setup file and run it. Your database, settings, servers and accounts are kept, and setup skips the database and administrator steps.

Versions released under the earlier name **"DBA Monitor"** upgrade the same way. Their old shortcuts are replaced with DBSage shortcuts.

## Uninstalling

Go to **Settings → Apps → Installed apps → DBSage → Uninstall**. Setup then asks whether to delete all DBSage data:

- **Yes:** removes the `DBAMonitor` database, settings and logs. A new install starts fresh. Deleted data cannot be recovered.
- **No:** keeps everything, so reinstalling carries on where you left off.

## Where things are

| What | Location |
|---|---|
| Program files | `%LOCALAPPDATA%\Programs\DBSage` |
| Settings, encryption keys and logs | `%LOCALAPPDATA%\DBA Monitor` (this folder keeps its original name so upgrades keep working) |
| DBSage's own database | `DBAMonitor`, on the server you chose during setup |
| Web address | http://localhost:5290 |

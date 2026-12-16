# Troubleshooting

## DBSage doesn't open in the browser

1. Start it from the Start menu: **DBSage**. It opens http://localhost:5290.
2. If the page still doesn't load, check whether it is running. Look for `DBAMonitoring.exe` on the **Details** tab of Task Manager.
3. Look at the newest log file in `%LOCALAPPDATA%\DBA Monitor\logs`.
4. Another program may already be using port 5290. Close it, or reinstall DBSage after freeing the port.

## Setup says LocalDB was not installed

Administrator permission wasn't given, or Microsoft's LocalDB setup was cancelled. You can:
- run setup again and accept the Windows permission prompt, or
- run setup again and choose an existing SQL Server instead, or
- ask your IT team to install **Microsoft SQL Server Express LocalDB** (free), then run setup again.

## "Could not sign in to SQL Server" during setup

Your Windows account couldn't connect to the SQL Server you chose for DBSage's own database. Check that:
- the server name is correct (for example `SQLHOST01` or `SQLHOST01\INSTANCE`),
- the server allows Windows authentication and your account has a login there,
- your account is allowed to create a database.

## A server shows "Offline" or no data

- Use **Test connection** on the server's **Edit** page.
- Check the firewall between this computer and the server. SQL Server uses TCP port 1433 by default.
- For Azure SQL Database, add this computer's public IP address to the server's firewall rules.
- Wait a couple of minutes after adding a server. The first data takes a short time to arrive.

## A page says "permission denied"

The login DBSage uses for that server is missing a permission. See [Permissions on monitored servers](INSTALL.md#permissions-on-monitored-servers).

## I forgot the administrator password

DBSage doesn't have a password-reset option yet. If another administrator exists, they can approve a new account for you under **Users**. If you are the only administrator, uninstall and choose **Yes** to delete the data, then install again. Setup will ask for a new administrator account. All DBSage data (servers, history, accounts) is removed when you do this.

## Times look wrong

DBSage stores times in UTC and shows them in **your browser's local time**. Scheduled tasks, such as the nightly index scan, run on **each monitored server's own clock**. Check the time zone of your computer and of the server.

## Reporting a problem

Open an [issue](../../issues) and include:
- the DBSage version (Settings → Apps shows it),
- what you did and what you expected,
- the relevant lines from the newest log in `%LOCALAPPDATA%\DBA Monitor\logs`.

**Remove server names, IP addresses, user names and any query text before you post.**

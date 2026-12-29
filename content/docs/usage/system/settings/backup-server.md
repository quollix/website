---
title: "Backup server"
aliases:
  - /docs/usage/settings/backup-server/
weight: 30
---

{{< ui-location "System" "Settings" "Backup server" >}}

Use a separate server for app backups so you can recover your data if the Quollix server fails.
Quollix uses [restic](https://restic.net/) to encrypt backups before sending them over SSH.

{{% alert title="Keep a copy of your backup settings" color="warning" %}}
Store the settings securely outside your Quollix server.
You need these settings to access the backup server over SSH and decrypt your backups.
{{% /alert %}}

## Set up the backup server

1. **Enter the server address** (hostname or IP address) and SSH port.
2. **Fetch the SSH host keys** and compare them with the keys you obtained from the server administrator through a trusted channel.
   Continue only if they match.
3. **Enter the SSH username and password** and test the connection.
4. **Choose a dedicated backup folder** and set a separate encryption password.
   If several Quollix servers share a backup server, give each server its own folder.
5. **Enable the backup server** and save the settings.
6. **Test a backup** by creating one from [Installed apps]({{< relref "docs/usage/apps/installed-apps" >}}).
   Check that it appears under [Backups]({{< relref "docs/usage/apps/backups.md" >}}).

## Resetting settings and purging backups

- **Resetting** clears the connection settings and passwords stored in Quollix.
  The remote backups remain intact.
- **Purging** permanently deletes the selected folder and **everything in it**, including any unrelated files.
  Check the folder path before confirming.
  Quollix keeps the saved connection settings.

---
title: "Backup server setup"
aliases:
  - /docs/self-hosting/backup-server-setup/
weight: 20
---

This guide implements the [backup strategy]({{< relref "backup-strategy.md" >}}) using a [Hetzner Storage Box](https://www.hetzner.com/storage/storage-box) for encrypted off-site backups and automatic snapshots.
You can also use any SSH server that supports password authentication, remote command execution and SFTP with write access to the backup folder.
Automatic snapshots depend on the provider.

Quollix is not affiliated with or sponsored by Hetzner.

## External storage

1. **Create a Storage Box** in the [Hetzner Console](https://console.hetzner.com/projects) and set a password.
2. **Enable [SSH support](https://docs.hetzner.com/storage/storage-box/access/access-ssh-rsync-borg/)** for access on port `23`.
   If Quollix runs on a Hetzner Cloud server, you can leave **External Reachability** disabled.
   Enable it for connections from outside Hetzner’s network.
3. **Configure the [backup server]({{< relref "docs/usage/system/settings/backup-server.md" >}})** in Quollix using the hostname and username from the console.

| Field        | Value                        |
| ------------ | ---------------------------- |
| Host         | `uXXXXXX.your-storagebox.de` |
| SSH port     | `23`                         |
| SSH user     | `uXXXXXX`                    |
| SSH password | The Storage Box password     |

## Automatic snapshots

Enable [automatic snapshots](https://docs.hetzner.com/storage/storage-box/snapshots/) for the Storage Box in the Hetzner Console.
Choose a schedule that leaves enough time to notice a deletion before the last snapshot containing the backups expires.
Restoring a snapshot rolls back the entire Storage Box and deletes newer snapshots.

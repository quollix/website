---
title: "Manual backup restore"
aliases:
  - /docs/self-hosting/manual-backup-restore/
weight: 30
---

You can use [restic](https://restic.net/) to recover an app’s files on a local computer even when Quollix is unavailable.

## Before you start

Have your saved [backup server settings]({{< relref "docs/usage/system/settings/backup-server.md" >}}) ready. On Debian or Ubuntu, install the required tools.

```bash
sudo apt update
sudo apt install openssh-client sshpass restic
```

## Connect to the backup server

Open Bash in a new private folder and replace the placeholders below with your settings.
Check the SSH host key before entering any passwords.

```bash
ssh -p <ssh-port> <ssh-user>@<host>
```

If SSH asks you to trust the host, compare the fingerprint with that of a saved host key or ask your backup server administrator to confirm it.
Accept it only if it matches, then press Ctrl+C at the password prompt.

Enter both passwords in the same terminal.
Use the backup folder path exactly as configured in Quollix, including any leading slash.

```bash
read -rsp 'SSH password: ' SSHPASS; echo; export SSHPASS
read -rsp 'Backup encryption password: ' RESTIC_PASSWORD; echo; export RESTIC_PASSWORD

export RESTIC_REPOSITORY='sftp::<backup-folder-path>'
export RESTIC_SFTP_COMMAND='sftp.command=sshpass -e ssh -p <ssh-port> -s <ssh-user>@<host> sftp'
```

## Restore a snapshot

List all snapshots or filter them by app name.

```bash
restic -o "$RESTIC_SFTP_COMMAND" snapshots
restic -o "$RESTIC_SFTP_COMMAND" snapshots --tag 'app=<app-name>'
```

Choose the snapshot by date and use its ID to restore the files locally.
Clear the passwords from your shell when you finish.

```bash
restic -o "$RESTIC_SFTP_COMMAND" restore '<snapshot-id>' --target ./restored-backup
unset SSHPASS RESTIC_PASSWORD
```

## Restored files

Keep `./restored-backup/source` private.
You’ll find the following files and folders there.

- **`docker-compose.yml`** with the app definition.
- **`meta.yml`** with app metadata that can include OIDC credentials and app secrets.
- **One folder per Docker volume** with the app’s data, such as `quollix_nextcloud_mariadb` for Nextcloud.

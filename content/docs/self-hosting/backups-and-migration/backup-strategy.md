---
title: "Backup strategy"
aliases:
  - /docs/self-hosting/backup-strategy/
weight: 10
---

An off-site backup lets you recover your apps if your Quollix server fails.
But anyone who compromises Quollix could use its stored credentials to delete the remote backups too.
To protect against this, choose a backup provider that lets you manage snapshots separately.

For a practical example using a Hetzner Storage Box, see [Backup server setup]({{< relref "backup-server-setup.md" >}}).

## Recommended architecture

<img src="/images/backup-architecture.svg" alt="Quollix sends encrypted app backups to a backup server. A separate provider account controls snapshot recovery." width="1000">

The two trust domains in the diagram separate who can manage backups from who can delete snapshots.

- **Quollix trust domain**: Quollix encrypts app backups before sending them to the backup server over SSH.
  Its SSH credentials allow it to create and delete backups.
- **Provider trust domain**: The provider takes automatic snapshots of the backup storage.
  Choose a service where the SSH credentials stored in Quollix cannot delete snapshots.
  Keep the provider account credentials off the Quollix server.

## Recovery and limitations

If someone deletes your backups, use the provider’s control panel to restore a snapshot from before the deletion.
You can then [restore your apps]({{< relref "docs/usage/apps/backups.md" >}}) on a clean Quollix server.
Keep a secure copy of your [backup server settings]({{< relref "docs/usage/system/settings/backup-server.md" >}}) elsewhere so you can access and decrypt the backups.

If only the backup storage fails, you may lose both the backups and their snapshots, but your production data remains on the Quollix server.
If your use case requires additional protection against losing both systems at once, consider keeping an independent copy elsewhere.

## Cloud deployments

If one provider hosts both Quollix and your backup storage, losing access to that account could cut you off from both.
Keep an additional copy outside the provider account, for example on an offline drive.

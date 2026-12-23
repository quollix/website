---
title: "Server migration"
---

Server migration means moving Quollix and app data from one server to another.
This can be useful when switching cloud providers, upgrading hardware, or moving between self-hosted and cloud infrastructure.

## Old server

- Backups need to be enabled in [backup server]({{< relref "docs/usage/settings/backup-server.md" >}}) settings.
- Open [installed apps]({{< relref "docs/usage/installed-apps" >}}) and create a backup of each app.
  - First, back up all apps except Postgres.
    These backups can run in parallel.
  - Once all backups have finished, back up Postgres.

## New server

- Install Quollix using the [production setup]({{< relref "docs/getting-started/production-setup.md" >}}) guide until you can sign in to Quollix on the new server.
  - Use the same Quollix Docker image tag as the old server to avoid compatibility issues.
- Configure the same [backup server]({{< relref "docs/usage/settings/backup-server.md" >}}) settings.
- Open [Backups]({{< relref "docs/usage/backups.md" >}}) and restore all apps.
  - First, restore the Postgres app.
    Restoring it replaces the current session, so you need to sign in again afterwards.
  - Then restore all other apps.
    These restores can run in parallel.
- Update DNS so the domain points to the new server IP address.

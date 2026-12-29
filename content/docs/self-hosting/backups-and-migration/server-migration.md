---
title: "Server migration"
aliases:
  - /docs/self-hosting/server-migration/
weight: 50
---

Use app backups to move Quollix and your apps to a new server while keeping the same base domain.

## Before you start

- **Save your settings** securely outside the old server.
  You need the [backup server settings]({{< relref "docs/usage/system/settings/backup-server.md" >}}) and your Quollix administrator credentials.
- **Check the installed Quollix version** so you can run the same release on the new server.
  The `latest` tag can point to a different release.
- **Plan downtime** outside the daily maintenance window.
  If the old server provides DNS or VPN access, make sure you can reach both servers without those services.

## Back up the old server

1. **Stop all apps except Postgres** in [Installed apps]({{< relref "docs/usage/apps/installed-apps" >}}) so their data stays unchanged during the migration.
   Leave Quollix running.
2. **Back up the stopped apps** in parallel and wait for all backups to finish.
3. **Back up Postgres last.**
   Check that [Backups]({{< relref "docs/usage/apps/backups.md" >}}) lists a fresh backup for every app.
4. **Shut down the old server** so both servers cannot run maintenance on the same backups.

## Restore on the new server

1. **Point the Quollix and app hostnames to the new IP address** in your computer’s hosts file.
   This lets you test the new server before changing DNS for everyone.
2. **Install the same Quollix release** using the [production setup guide]({{< relref "docs/getting-started/production-setup.md" >}}) through the first sign-in.
3. **Configure the backup server** with the settings you saved.
4. **Restore Postgres first** from [Backups]({{< relref "docs/usage/apps/backups.md" >}}).
   This replaces your session, so sign in again with your administrator credentials from the old server.
5. **Restore the remaining apps** in parallel.
   Quollix starts restored apps automatically, so stop any that should stay offline.

## Switch DNS

Verify that you can sign in and access your app data.
Point the base domain and its subdomains to the new server and remove the temporary hosts entries.
Test access from another device before retiring the old server.

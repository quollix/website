---
title: "Maintenance policy"
aliases:
  - /docs/usage/maintenance/
weight: 40
---

{{< ui-location "Apps" "Maintenance" >}}

Choose whether Quollix checks for updates and creates backups for each app during daily maintenance.

- **Automatic Updates via App Store**: Quollix installs available updates for running apps.
  Stopped apps skip updates until you start them again.
  For third-party apps, enable this only if you trust the maintainer to publish future versions without your review.
- **Automatic backups**: Quollix creates a daily backup of the app when the [backup server]({{< relref "docs/usage/system/settings/backup-server.md" >}}) is enabled.

With the backup server enabled, Quollix also creates pre-update backups even if automatic backups are disabled.

Use the [maintenance agent settings]({{< relref "docs/usage/system/settings/maintenance.md" >}}) to choose when maintenance runs and how long Quollix keeps automatic [backups]({{< relref "docs/usage/apps/backups.md" >}}).

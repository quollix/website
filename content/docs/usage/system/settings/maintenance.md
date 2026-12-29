---
title: "Maintenance agent"
aliases:
  - /docs/usage/settings/maintenance/
weight: 40
---

{{< ui-location "System" "Settings" "Maintenance agent" >}}

The maintenance agent runs once a day.
Use the [maintenance policy]({{< relref "docs/usage/apps/maintenance.md" >}}) to choose which apps receive automatic updates and backups.

## Schedule

Choose your time zone and a quiet period when brief app interruptions are acceptable.
The default time zone is `Europe/London`.
Quollix picks a random start time within the selected window.

You can also start maintenance immediately.
This runs updates, backups, and cleanup, including the retention policy.

## Retention policy

Quollix applies these defaults separately to each app on the [backup server]({{< relref "backup-server.md" >}}).

- **Pre-update backups**: Keep the 5 most recent backups.
- **Scheduled backups**: Keep 7 daily, 4 weekly, 12 monthly, and 2 yearly backups.
  Quollix keeps the newest backup in each period, and one backup can count toward several limits.
- **Manual backups**: Keep all until you delete them from [Backups]({{< relref "docs/usage/apps/backups.md" >}}).

Backups are incremental, so unchanged data takes no additional space in subsequent backups.

{{% alert title="Reducing retention limits" color="warning" %}}
The next maintenance run can permanently delete automatic backups that fall outside the new limits.
{{% /alert %}}

## Disk cleanup

Quollix removes unused Docker images during maintenance.
It leaves Docker volumes intact.

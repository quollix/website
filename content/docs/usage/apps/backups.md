---
title: "Backups"
aliases:
  - /docs/usage/backups/
weight: 30
---

{{< ui-location "Apps" "Backups" >}}

The Backups page lets you list, restore, and delete backups for each app.
Deleting a backup is permanent and does not affect the installed app.

Once you enable a [backup server]({{< relref "docs/usage/system/settings/backup-server.md" >}}), you can create manual backups from [Installed apps]({{< relref "docs/usage/apps/installed-apps" >}}).

{{% alert title="Before restoring" color="warning" %}}
Restoring a backup overwrites the app’s current data.
Check the app version and backup date before restoring.
Create a new backup first if you want to keep changes made since the selected backup.
{{% /alert %}}

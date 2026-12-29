---
title: "App version migration"
aliases:
  - /docs/usage/app-store/app-version-migration/
  - /docs/self-hosting/app-version-migration/
---

Some apps need to migrate their data through intermediate versions before they can run the latest version.
This is more likely if the app has missed several updates.

## Prerequisites

Enable the [backup server]({{< relref "docs/usage/system/settings/backup-server.md" >}}) so Quollix creates a pre-update backup before each step.
If a migration fails, you can [restore the app]({{< relref "docs/usage/apps/backups.md" >}}).

## Let Quollix choose the next version

App maintainers can mark required versions as [migration checkpoints]({{< relref "docs/project/app-store/migration-checkpoints.md" >}}).
For official apps, Quollix maintainers mark the required checkpoints, for example before and after a major version upgrade.

Each update installs the next checkpoint or, if none remain, the latest version.

- **Daily maintenance** advances one step per run if the app is running and [automatic updates are enabled]({{< relref "docs/usage/apps/maintenance.md" >}}).
- **Manual updates** let you advance one step at a time from [Installed apps]({{< relref "docs/usage/apps/installed-apps" >}}).
  Check that the app starts and works before triggering the next update.

## Choose each version yourself

If the maintainer hasn't marked all required checkpoints, follow the app's upgrade instructions to identify the versions you need.

1. **Install the next required version** from the [App Store’s versions page]({{< relref "docs/usage/apps/app-store/" >}}#versions-page).
2. **Open the app** and check that it works before continuing.
3. **Repeat** until you reach the target version.

---
title: "App Store"
no_list: true
aliases:
  - /docs/usage/app-store/
weight: 20
---

{{< ui-location "Apps" "Store" >}}

Search by app name or maintainer.
The App Store shows the latest version of each app.

- **Install/update app** installs the latest version or updates an existing installation.
- **Download app** saves the [app definition]({{< relref "docs/project/glossary.md" >}}) to your computer.

After installation, go to [Installed apps]({{< relref "docs/usage/apps/installed-apps" >}}) to open and configure the app.

## Versions page

Select the version number in the **Version** column to install or download a specific version.
The **Migration Checkpoint** column marks intermediate versions required for [app version migration]({{< relref "app-version-migration.md" >}}).

{{< details "Why do some versions have the same number?" >}}
The version number usually matches the app’s main service.
For example, a maintainer can update Nextcloud’s database without changing the Nextcloud version. Compare the timestamps in **Upload Date** to identify the newest app definition.
{{< /details >}}

## Unofficial apps

Only install third-party apps from maintainers you trust.
An app definition can run containers, access app data, use server resources, and expose services.
Enabling [automatic updates]({{< relref "docs/usage/apps/maintenance.md" >}}) also lets the maintainer’s future versions run without your review.

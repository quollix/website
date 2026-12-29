---
title: "Installed apps"
aliases:
  - /docs/usage/installed-apps/
weight: 10
---

{{< ui-location "Apps" "Installed" >}}

Select **Open** to launch a running app in your browser.
The external-link icon next to an app’s name opens its documentation.

## App operations

Administrators can manage each app through its **Operations** menu.

| Operation | Effect                                                                                                                                                                        |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Start     | Starts the app and resumes any enabled automatic updates.                                                                                                                     |
| Stop      | Stops the app and suspends [automatic updates]({{< relref "docs/usage/apps/maintenance.md" >}}) until you start it again.                                                     |
| Update    | Creates a pre-update backup if the backup server is enabled, then installs the [next available version]({{< relref "docs/usage/apps/app-store/app-version-migration.md" >}}). |
| Delete    | **Deletes the app and its data.** Existing backups are preserved.                                                                                                             |
| Backup    | Creates a backup on the configured [backup server]({{< relref "docs/usage/system/settings/backup-server.md" >}}).                                                             |
| Download  | Saves the [app definition]({{< relref "docs/project/glossary.md" >}}) to your computer.                                                                                    |

## First start

After installing an app from the [App Store]({{< relref "docs/usage/apps/app-store/" >}}), select **Start**.
Quollix may need to download container images, and the app may take a few minutes to finish setup even after its status changes to **Running**.

{{% alert title="Before granting access" color="warning" %}}
Check the app guide below for initial setup, security settings, and self-registration options before giving other users access.
{{% /alert %}}

## Access policies

Use the **Access Policy** menu to choose who can reach the app through Quollix.

| Policy               | Who can access the app                                                                                                           |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Admin only (default) | Quollix administrators                                                                                                           |
| Group restricted     | Administrators and signed-in users who belong to at least one [authorized group]({{< relref "docs/usage/identity/groups.md" >}}) |
| Authenticated        | All signed-in Quollix users                                                                                                      |
| Public               | Anyone who can reach the app, without signing in to Quollix                                                                      |

Grant only the access users need.
Use **Public** for public sites or for desktop and mobile clients that cannot sign in through Quollix.
The app may still require users to sign in.

## Downloading and uploading apps

To install an app without the App Store, select **Upload** and choose an app definition file.
If the app already exists, Quollix creates a backup if enabled, then updates the app.

Only upload files from trusted sources.
An app definition can run containers, access app data, and expose services on your server.

Uploaded apps still support automatic backups, but you need to update them manually.
Before enabling App Store updates, check that the store’s definition is compatible with your configuration.

## Troubleshooting

{{< details "Why haven’t my changes taken effect?" >}}
Some apps only read their configuration at startup.
Restart the app after changing settings such as the [base domain]({{< relref "docs/usage/system/settings/base-domain.md" >}}) or [OIDC credentials]({{< relref "docs/usage/apps/app-sso.md" >}}).
If the app still uses the old values, you may need to update them in the app’s own settings.
{{< /details >}}

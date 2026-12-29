---
title: "FAQ"
aliases:
  - /docs/self-hosting/app-migration/
  - /docs/self-hosting/backups-and-migration/app-migration/
weight: 50
---

{{< details "Can I install apps outside the official list?" >}}
You can install third-party apps from the [App Store]({{< relref "docs/usage/apps/app-store/" >}}) or [upload your own app definitions]({{< relref "docs/usage/apps/installed-apps" >}}).
{{< /details >}}

{{< details "Can I migrate an existing app to Quollix?" >}}
Transferring files is usually the simplest option if you only need the data.
Choose a full migration to preserve accounts and settings too.

- **Data transfer:** Install the app through Quollix and import or sync your data.
  For example, you can sync your files to a new Nextcloud instance, but file sync alone won’t preserve shares or calendars.
- **Full migration:** Review the app definition in the [App Store]({{< relref "docs/usage/apps/app-store/" >}}) and choose a compatible version.
  Install and start the app through Quollix to initialize its Docker volumes, then stop it.
  Migrate your data and configuration according to the app’s documentation.
  In Quollix, adjust [app secrets]({{< relref "docs/usage/apps/app-secrets" >}}) and [single sign-on settings]({{< relref "docs/usage/apps/app-sso" >}}) as needed, then start the app again.
{{< /details >}}

{{< details "Why doesn’t Quollix offer an official email server app?" >}}
Reliable email delivery depends on DNS configuration, IP reputation, and other providers’ spam filters.
Keeping mail deliverable requires ongoing work beyond installing and updating an email server.
{{< /details >}}

{{< details "Is Quollix part of the Fediverse?" >}}
No.
[Quollix federation]({{< relref "docs/usage/federation" >}}) lets users sign in to multiple services with one account.
Fediverse apps exchange content across servers using protocols such as ActivityPub.
You can host a Fediverse app on Quollix if an app definition is available.
The app itself handles content exchange.
{{< /details >}}

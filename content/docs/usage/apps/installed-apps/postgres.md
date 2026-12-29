---
title: "Postgres"
aliases:
  - /docs/usage/installed-apps/postgres/
---

Quollix includes a Postgres database to store its system data.
The database must remain running for Quollix to work.

## Resources

| Resource       | Description                                                          |
| -------------- | -------------------------------------------------------------------- |
| Website        | [postgresql.org](https://www.postgresql.org)                         |
| Source code    | [github.com/postgres/postgres](https://github.com/postgres/postgres) |
| License        | [PostgreSQL License](https://www.postgresql.org/about/licence/)      |
| Business model | Open source with paid support from third-party providers.            |

## Available operations

On the [Installed apps]({{< relref "docs/usage/apps/installed-apps" >}}) page, **quollix / postgres** only supports creating and restoring backups.

{{% alert title="Before restoring" color="warning" %}}
Restoring Postgres affects the entire Quollix installation.
Create a current backup of Postgres before restoring an older one.

Restoring Postgres leaves app data unchanged, so [app secrets]({{< relref "../app-secrets.md" >}}) in Quollix may no longer match those used by installed apps.
If this happens, [restore the affected apps]({{< relref "../backups.md" >}}) from backups that match the restored Postgres data.
{{% /alert %}}

---
title: "Vaultwarden"
aliases:
  - /docs/usage/installed-apps/vaultwarden/
---

{{< app-info >}}

Vaultwarden stores and syncs passwords and other credentials for Bitwarden clients.

## Resources

| Resource       | Description                                                                      |
| -------------- | -------------------------------------------------------------------------------- |
| Website        | [vaultwarden.net](https://www.vaultwarden.net)                                   |
| Source code    | [github.com/dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) |
| License        | [AGPL-3.0](https://github.com/dani-garcia/vaultwarden/blob/main/LICENSE.txt)     |
| OIDC client    | Native                                                                           |
| Business model | Community-maintained open source project funded by donations.                    |

## Administrator access

1. In Quollix, open [Secrets page]({{< relref "../app-secrets.md" >}}) and copy `SECRET_ADMIN_TOKEN` for Vaultwarden.
2. Open `https://vaultwarden.<base-domain>/admin`.
3. Enter the administrator token.

## Single sign-on

Quollix automatically configures [single sign-on]({{< relref "../app-sso.md" >}}) for Vaultwarden.
Users must select **Use Single Sign-On** to sign in with their Quollix account.

## Bitwarden clients

To sync your vault with [Bitwarden desktop and mobile apps or browser extensions](https://bitwarden.com/download/), set Vaultwarden's [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}) to **Public**.
This lets clients reach Vaultwarden without encountering the Quollix sign-in page.

## Recovery

{{% alert title="Keep an independent copy of your recovery credentials" color="warning" %}}
If your Quollix server fails, you may lose access to Vaultwarden and the credentials needed to restore your backups.
Store your Quollix administrator credentials and [backup server settings]({{< relref "docs/usage/system/settings/backup-server.md" >}}) securely outside Quollix.
{{% /alert %}}

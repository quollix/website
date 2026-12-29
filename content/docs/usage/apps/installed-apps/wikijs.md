---
title: "Wiki.js"
aliases:
  - /docs/usage/installed-apps/wikijs/
---

{{< app-info >}}

Wiki.js lets you create and maintain a shared wiki for your team.

## Resources

| Resource       | Description                                                    |
| -------------- | -------------------------------------------------------------- |
| Website        | [js.wiki](https://js.wiki)                                     |
| Source code    | [github.com/requarks/wiki](https://github.com/requarks/wiki)   |
| License        | [AGPL-3.0](https://github.com/requarks/wiki/blob/main/LICENSE) |
| OIDC client    | Native                                                         |
| Business model | Open source project supported by sponsors.                     |

## Initial setup

In Quollix, open [Secrets page]({{< relref "../app-secrets.md" >}}) and copy `SECRET_ADMIN_PASSWORD` for Wiki.js.
Sign in to Wiki.js as `admin@example.com` with that password and create a homepage.

Wiki.js uses this password only when creating the administrator account.
Changing the secret in Quollix does not reset an existing password.

## General settings

Open **Administration** and apply these settings in the corresponding sections.

| Section  | Setting                           | Value                  |
| -------- | --------------------------------- | ---------------------- |
| General  | Site Hostname                     | `wikijs.<base-domain>` |
| Security | Trust X-Forwarded-* Proxy Headers | Enabled                |

## Single sign-on

In Wiki.js, open **Administration → Authentication → Add Strategy** and select **OIDC / OpenID Connect**.
Copy the Wiki.js credentials from [SSO page]({{< relref "../app-sso.md" >}}) in Quollix.

| Setting             | Value                              |
| ------------------- | ---------------------------------- |
| Name                | Quollix                            |
| Strategy            | Enabled                            |
| Registration        | Enabled                            |
| Group for new users | `Users`                            |
| Client ID           | Wiki.js client ID from Quollix     |
| Client secret       | Wiki.js client secret from Quollix |
| Issuer              | `https://quollix.<base-domain>`    |

Apply the changes and enable **Quollix** under **Login → Login Providers**.

## Permissions

New users can only read pages by default.
To let them edit pages, open **Administration → Groups → Users → Rules → Select Permissions**.
Enable **Write Pages**, then select **Apply** and **Save**.

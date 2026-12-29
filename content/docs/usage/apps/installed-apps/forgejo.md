---
title: "Forgejo"
aliases:
  - /docs/usage/installed-apps/forgejo/
---

{{< app-info >}}

Forgejo is a self-hosted Git platform for managing repositories, issues and pull requests.

## Resources

| Resource       | Description                                                                    |
| -------------- | ------------------------------------------------------------------------------ |
| Website        | [forgejo.org](https://forgejo.org)                                             |
| Source code    | [codeberg.org/forgejo/forgejo](https://codeberg.org/forgejo/forgejo)           |
| License        | [GPL-3.0-or-later](https://forgejo.org/faq/#is-forgejo-licensed-under-the-gpl) |
| OIDC client    | Native                                                                         |
| Business model | Open source project supported by Codeberg e.V.                                 |

## Installation wizard

Quollix preconfigures the database and restricts registration to external authentication providers.
To use Git over SSH, allow Git clients to reach TCP port `2223` on the Quollix server.

1. **Updates:** Turn off the Forgejo update checker.
   Quollix handles app updates.
2. **Local administrator:** Choose a username and email address distinct from those of your Quollix users, for example `local-admin` and `local-admin@example.invalid`.
3. **Installation:** Select **Install Forgejo** and sign in as the local administrator.

{{% alert title="Reserved username" color="warning" %}}
Forgejo reserves `admin` for internal use.
It cannot be used for the local administrator, and Quollix users named `admin` may encounter a sign-in error.
The default Quollix username `administrator` avoids this conflict.
{{% /alert %}}

## Single sign-on

Copy Forgejo's client ID and client secret from [Single sign-on]({{< relref "../app-sso.md" >}}) in Quollix.
In Forgejo, open **Site Administration → Identity & Access → Authentication Sources** and add an authentication source.

| Setting                           | Value                                                            |
| --------------------------------- | ---------------------------------------------------------------- |
| Authentication type               | OAuth2                                                           |
| Authentication name               | Quollix                                                          |
| OAuth2 provider                   | OpenID Connect                                                   |
| Client ID                         | Forgejo's client ID from Quollix                                 |
| Client secret                     | Forgejo's client secret from Quollix                             |
| OpenID Connect Auto Discovery URL | `https://quollix.<base-domain>/.well-known/openid-configuration` |

Replace `<base-domain>` with your [base domain]({{< relref "docs/usage/system/settings/base-domain.md" >}}).
Save the authentication source, sign out of the local administrator account, and select **Sign in with Quollix** to test the setup.

## Advanced configuration

Some settings are only available in `app.ini` after installation.
To change them, open the Forgejo container in the [Quollix terminal]({{< relref "../terminal.md" >}}).

```bash
apk add nano
nano /data/gitea/conf/app.ini
```

Save your changes and restart Forgejo.

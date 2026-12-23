---
title: Nextcloud
---

{{< app-info >}}

## Resources

| Resource       | Description                                                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Website        | [nextcloud.com](https://nextcloud.com)                                                                                                     |
| Source code    | [github.com/nextcloud/server](https://github.com/nextcloud/server)                                                                         |
| License        | [AGPL-3.0](https://github.com/nextcloud/server/blob/master/COPYING)                                                                        |
| ARM64 support  | Supported                                                                                                                                  |
| OIDC client    | Official plugin                                                                                                                            |
| Business model | Fully open source server with paid enterprise subscriptions for support, long-term maintenance, certified builds, and enterprise delivery. |

{{% redis-host %}}

## Initial setup

On your first visit, enter an admin username and password.
Click 'Install', then skip the remaining setup steps until you reach the home page.
This creates a local admin account.

## Running commands

Run the commands below as Nextcloud's `www-data` user.
Each time you open a new Nextcloud [terminal]({{< relref "../terminal.md" >}}), switch to that user and enter the Nextcloud directory first:

```bash
su -s /bin/sh www-data
cd /var/www/html
```

## Logging

Run this to include application logs in the container output.
These provide valuable context when you enable centralized logging with [Grafana]({{< relref "grafana" >}}):

```bash
php occ config:system:set log_type --value=errorlog
```

## Single sign-on

To connect Nextcloud to Quollix via OIDC, follow the [command setup](#running-commands), then run the commands below.

Install the OIDC user backend app:

```bash
php occ app:install user_oidc
```

Allow Nextcloud to connect to OIDC providers and other services on private/internal networks:

```bash
php occ config:system:set allow_local_remote_servers --type=boolean --value=true
```

Add Quollix as the OIDC provider.
In Quollix, go to `Apps → SSO`, copy Nextcloud's client ID and client secret, and replace the `<placeholders>` below:

```bash
php occ user_oidc:provider Quollix --clientid '<client-id>' --clientsecret '<client-secret>' --discoveryuri 'https://quollix.<base-domain>/.well-known/openid-configuration'
```

Sign out and use the Quollix sign-in option.

## Syncing via Nextcloud client

Nextcloud provides desktop and mobile client applications that sync files automatically.
To use a Nextcloud client, set the Nextcloud app's [access policy]({{< relref "docs/usage/installed-apps#access-policies" >}}) in Quollix to `Public` so the client is not blocked by the custom Quollix authentication mechanism.

## EuroOffice

EuroOffice is an open source alternative to Microsoft Office.
It lets you collaboratively edit documents, spreadsheets and presentations directly in Nextcloud.

### Quollix configuration

Open [Extensions]({{< relref "../app-extensions.md" >}}), select Nextcloud and enable `eurooffice`.
Nextcloud restarts with an additional container running the EuroOffice document server.

Add the following [app domain]({{< relref "../app-domains.md" >}}): `eurooffice.<base-domain>` → `quollix_nextcloud_eurooffice`

### Nextcloud configuration

Install the EuroOffice client app in Nextcloud and add the internal Nextcloud hostname to the trusted domains.

```bash
php occ app:install eurooffice
php occ config:system:set trusted_domains 2 --value=nextcloud
```

In Nextcloud, open **Administration settings → Administration → Nextcloud Office** and enter the following settings:

- Nextcloud Office address: `https://eurooffice.<base-domain>/`
- Secret key: The value of `SECRET_EUROOFFICE_JWT_SECRET` from Nextcloud's [app secrets]({{< relref "../app-secrets.md" >}})
- Expand **Advanced server settings**:
  - Nextcloud Office address for internal requests from the server: `http://eurooffice/`
  - Server address for internal requests from Nextcloud Office: `http://nextcloud/`

Click 'Save' and check that Nextcloud confirms the server settings were successfully updated.

To test the integration, open the Files app and click '+ New'.
You should now be able to create and edit documents, spreadsheets and presentations directly in Nextcloud.

## Updates

Quollix can update the Nextcloud container.
Installed Nextcloud apps are preserved but may not be updated automatically.
If OIDC sign-in or another app stops working after the update, run:

```
php occ app:update --all
```

### Disable update notifications

Nextcloud may show administrator notifications when server updates are available.
To disable these notifications, run:

```bash
php occ config:system:set updatechecker --type boolean --value=false
php occ app:disable updatenotification
```

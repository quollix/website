---
title: Nextcloud
no_list: true
aliases:
  - /docs/usage/installed-apps/nextcloud/
---

{{< app-info >}}

Nextcloud lets you store, sync and share files across devices.

## Resources

| Resource       | Description                                                         |
| -------------- | ------------------------------------------------------------------- |
| Website        | [nextcloud.com](https://nextcloud.com)                              |
| Source code    | [github.com/nextcloud/server](https://github.com/nextcloud/server)  |
| License        | [AGPL-3.0](https://github.com/nextcloud/server/blob/master/COPYING) |
| OIDC client    | Official plugin                                                     |
| Business model | Open source with paid enterprise support and maintenance.           |

{{% redis-host %}}

## Initial setup

On your first visit, enter a username and password for the local Nextcloud administrator account.
Select **Install** and skip the remaining setup steps.
This account is separate from your Quollix account.

## Running commands

Run Nextcloud commands as `www-data`.
Each time you open a Nextcloud [terminal]({{< relref "/docs/usage/apps/terminal.md" >}}), switch to that user and enter the Nextcloud directory:

```bash
su -s /bin/sh www-data
cd /var/www/html
```

## Logging

If you use [Grafana]({{< relref "grafana" >}}), you can include Nextcloud's application logs in the container output:

```bash
php occ config:system:set log_type --value=errorlog
```

## Single sign-on

Install the OIDC user backend and allow Nextcloud to connect to servers on private networks:

```bash
php occ app:install user_oidc
php occ config:system:set allow_local_remote_servers --type=boolean --value=true
```

Copy Nextcloud's client ID and client secret from [SSO page]({{< relref "docs/usage/apps/app-sso.md" >}}) in Quollix.
Replace the placeholders below with those credentials and your base domain to register Quollix as the OIDC provider:

```bash
php occ user_oidc:provider Quollix --clientid '<client-id>' --clientsecret '<client-secret>' --discoveryuri 'https://quollix.<base-domain>/.well-known/openid-configuration'
```

Sign out and use the Quollix sign-in option.

## Desktop and mobile clients

To sync files with Nextcloud clients, set Nextcloud's [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}) to **Public**.
This lets clients connect directly to Nextcloud without encountering the Quollix sign-in page.

## Extensions

- [EuroOffice]({{< relref "/docs/usage/apps/installed-apps/nextcloud/eurooffice" >}}) for collaborative document editing.
- [Elasticsearch]({{< relref "/docs/usage/apps/installed-apps/nextcloud/elasticsearch" >}}) for full-text search.

## Updates

Quollix updates the Nextcloud server container and preserves installed Nextcloud apps.
If OIDC sign-in or another integration stops working after an update, you may need to update the Nextcloud apps separately:

```
php occ app:update --all
```

### Disable update notifications

If Quollix manages your Nextcloud updates, you can disable Nextcloud's own update notifications:

```bash
php occ config:system:set updatechecker --type boolean --value=false
php occ app:disable updatenotification
```

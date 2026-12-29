---
title: "EuroOffice"
aliases:
  - /docs/usage/installed-apps/nextcloud/eurooffice/
---

EuroOffice lets you collaboratively edit documents, spreadsheets and presentations in [Nextcloud]({{< relref "/docs/usage/apps/installed-apps/nextcloud" >}}).

## Quollix configuration

Open [Extensions]({{< relref "/docs/usage/apps/app-extensions.md" >}}), select Nextcloud and enable `eurooffice`.

Add the following [app domain]({{< relref "/docs/usage/networking/app-domains.md" >}}): `eurooffice.<base-domain>` → `quollix_nextcloud_eurooffice`

## Nextcloud configuration

First, [open a Nextcloud terminal as `www-data`]({{< relref "docs/usage/apps/installed-apps/nextcloud#running-commands" >}}).
Install the EuroOffice client and add the internal Nextcloud hostname to the trusted domains:

```bash
php occ app:install eurooffice
php occ config:system:set trusted_domains 2 --value=nextcloud
```

In Nextcloud, open **Administration settings → Administration → Nextcloud Office** and expand **Advanced server settings**.

| Setting                                                        | Value                                                                                                                        |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Nextcloud Office address                                       | `https://eurooffice.<base-domain>/`                                                                                          |
| Secret key                                                     | The value of `SECRET_EUROOFFICE_JWT_SECRET` from Nextcloud's [app secrets]({{< relref "/docs/usage/apps/app-secrets.md" >}}) |
| Nextcloud Office address for internal requests from the server | `http://eurooffice/`                                                                                                         |
| Server address for internal requests from Nextcloud Office     | `http://nextcloud/`                                                                                                          |

Select **Save** and check that Nextcloud confirms the settings.

## Test the integration

In **Files**, select **+ New** and check that you can create and edit a document.

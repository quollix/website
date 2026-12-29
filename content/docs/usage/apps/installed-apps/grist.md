---
title: "Grist"
aliases:
  - /docs/usage/installed-apps/grist/
---

{{< app-info >}}

Grist combines a spreadsheet interface with a relational database so you can link records across tables.

{{% alert title="Grist updates are paused" color="warning" %}}
Quollix keeps Grist at version `1.7.17` to retain OpenID Connect (OIDC) support.
This version does not include subsequent bug fixes or security updates.
For new installations, Grist officially supports OIDC and SAML [only in its commercial edition](https://support.getgrist.com/newsletters/2026-08/#update-on-oidcsaml-support).
{{% /alert %}}

## Resources

| Resource       | Description                                                                 |
| -------------- | --------------------------------------------------------------------------- |
| Website        | [getgrist.com](https://www.getgrist.com)                                    |
| Source code    | [github.com/gristlabs/grist-core](https://github.com/gristlabs/grist-core)  |
| License        | [Apache-2.0](https://github.com/gristlabs/grist-core/blob/main/LICENSE.txt) |
| OIDC client    | Native                                                                      |
| Business model | Open core with paid hosting and proprietary self-hosted features.           |

## Initial setup

1. **Boot key:** Copy `SECRET_BOOT_KEY` from Grist's [app secrets]({{< relref "../app-secrets.md" >}}) in Quollix.
   Open Grist, enter the key and select **Check key**.
2. **Administrator email:** Enter the address Quollix sends to Grist for your administrator account.
   By default, this is `<username>@example.invalid`.
   If [OIDC email exposure]({{< relref "docs/usage/system/email.md#oidc-email-exposure" >}}) is enabled, use the address stored in Quollix.
3. **Server:** Continue to **Quick setup**, test and confirm the server URL, then choose the Community edition.
4. **Sandboxing and authentication:** Apply the default sandboxing settings and keep the authentication settings supplied by Quollix.
5. **Backups:** Select **No external storage**.
6. **Apply and restart:** Review the settings, select **Apply and go live**, then **Back to installation**.

Grist grants administrator permissions based on the email address you entered.
If you cannot access the admin panel after signing in, open `https://grist.<base-domain>/boot` and use the boot key to regain access.

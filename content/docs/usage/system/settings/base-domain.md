---
title: "Base domain"
aliases:
  - /docs/usage/settings/base-domain/
weight: 10
---

{{< ui-location "System" "Settings" "Base domain" >}}

The base domain determines the default addresses of Quollix and its apps.
With `example.com` as the base domain, you reach Quollix at `quollix.example.com` and Nextcloud at `nextcloud.example.com`.

For local testing, use `localhost`.
For production, choose a domain you control and [configure DNS for your deployment]({{< relref "docs/self-hosting/deployment/deployment-options.md" >}}).

## Changing the base domain

{{% alert title="Single sign-on" color="warning" %}}
Changing the base domain changes the OIDC issuer that identifies Quollix to connected apps.
Some apps may reject sign-ins or treat returning users as new accounts.
{{% /alert %}}

- **DNS**: Point the new Quollix and app addresses to your server before switching domains.
- **TLS**: If your current [certificate]({{< relref "certificate.md" >}}) doesn't cover the new addresses, generate or upload a replacement after switching.
- **Single sign-on**: Check the issuer, discovery URL, and redirect URLs in your [OIDC settings]({{< relref "docs/usage/apps/app-sso.md" >}}) for references to the old domain.
- **App settings**: Restart any app that still uses the old domain.
  If the problem persists, update the domain in the app's own settings.

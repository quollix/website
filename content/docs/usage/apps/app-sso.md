---
title: "Single sign-on"
aliases:
  - /docs/usage/app-sso/
weight: 50
---

{{< ui-location "Apps" "SSO" >}}

Single sign-on (SSO) lets users sign in to compatible apps with their Quollix account.
The app’s [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}) determines who can reach it through Quollix.

Quollix generates an OpenID Connect (OIDC) client ID and client secret when you install an app.

- **Automatic setup**: Some apps use these credentials to configure sign-in when they start.
- **Manual setup**: Other apps may require you to copy the client ID and client secret into their OIDC settings.

See the [individual app guides]({{< relref "docs/usage/apps/installed-apps" >}}) for setup instructions.

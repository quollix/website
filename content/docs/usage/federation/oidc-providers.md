---
title: "OIDC providers"
weight: 10
---

{{< ui-location "Federation" "Providers" >}}

An external OIDC provider lets users sign in to Quollix with an account they already have elsewhere.

## Adding a provider

1. Register Quollix as a client with the provider.
   If it requires a redirect URI, use `https://quollix.<base-domain>/api/auth/oidc/callback`.
2. Add the provider in Quollix using a name, the issuer domain and path (for example, `issuer.example.com/realms/<realm-name>` for Keycloak), and the client ID and secret from the provider.

On first sign-in, Quollix creates a local account linked to the external identity.

Quollix uses the standard OpenID Connect protocol and should work with any compliant provider.
The Quollix team primarily tests sign-in [between Quollix servers]({{< relref "docs/usage/federation#setup-example" >}}).

## Removing a provider

Deleting a provider removes it as a sign-in option and preserves local accounts.
If it is a user’s only sign-in method, there are two ways to keep or restore access.

- **Before removal**, users can sign in through the provider and set a local password in their account settings.
- **After removal**, an administrator can [generate a password reset link]({{< relref "docs/usage/identity/users.md#inviting-users-and-password-reset" >}}) for each affected user.

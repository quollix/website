---
title: "Federation"
weight: 30
---

{{< ui-location "Federation" >}}

Federation lets users sign in to multiple services with one account through OpenID Connect (OIDC).

- **Sign in to Quollix with an external account**: Add an [OIDC provider]({{< relref "oidc-providers.md" >}}).
- **Sign in to another service with a Quollix account**: Register the service as an [OIDC client]({{< relref "oidc-clients.md" >}}).

## Setup example

In this example, users with an account on `quollix.my-provider.example.com` can sign in to `quollix.my-client.example.com`.

Both servers need a configured [base domain]({{< relref "docs/usage/system/settings/base-domain.md" >}}) and a trusted [TLS certificate]({{< relref "docs/usage/system/settings/certificate.md" >}}).
The client server must be able to reach the provider, but the provider does not need to connect back to the client.

1. **On the provider server**, register `quollix.my-client.example.com` as an OIDC client.
   Copy the generated client ID and client secret.
2. **On the client server**, add `quollix.my-provider.example.com` as an OIDC provider using those credentials.
   The client server’s sign-in page now lists the provider as a sign-in option.

### Test sign-in

For this example, assume you are an administrator on the provider server and have no account on the client server.

1. On the client server’s sign-in page, choose the new provider.
2. The browser redirects you to the provider server.
   Sign in there with your administrator account.

When you return to the client server, it creates a local account for you and signs you in.
Your new account has the **User** role.
Your administrator privileges apply only on the provider server.

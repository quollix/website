---
title: "OIDC clients"
weight: 20
---

{{< ui-location "Federation" "Clients" >}}

Register an external service as an OIDC client so users can sign in to it with their Quollix account.
For apps installed on this server, use [single sign-on]({{< relref "docs/usage/apps/app-sso.md" >}}).

Give the client a name and specify the service’s domain.
Use the generated client ID and client secret to configure Quollix as the service’s identity provider.
See the [two-server example]({{< relref "docs/usage/federation#setup-example" >}}) for a Quollix client.

- **Regenerating credentials** immediately invalidates the old credentials.
  Update the client service with the new values to restore sign-in.
- **Deleting a client** immediately prevents new sign-ins through Quollix for that service.

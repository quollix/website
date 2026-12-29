---
title: "Email"
aliases:
  - /docs/usage/email/
weight: 10
---

{{< ui-location "System" "Email" >}}

## Sending email

Configure your SMTP server, send a test email, and enable email delivery.

- **Invitations and password resets** can be sent directly from [Users]({{< relref "docs/usage/identity/users.md" >}}).
  If you customize the invitation template, keep the required placeholders.
- **Broadcasts** reach all enabled users with a real email address.
- **[Alerts]({{< relref "alerts.md" >}})** go to enabled administrators with a real email address.

## OIDC email exposure

By default, apps that use single sign-on receive a placeholder address such as `alex@example.invalid`.
If an app needs a real email address, you can enable email exposure independently of SMTP.

This setting shares each user's stored email address with **all connected OIDC apps**.
Apps may store the address or display it to other users.

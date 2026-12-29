---
title: "Users"
aliases:
  - /docs/usage/users/
weight: 10
---

{{< ui-location "Identity" "Users" >}}

Administrators can invite users, edit their accounts, and disable or delete them.

## Inviting users and password reset

- **Invitation**: Generate a link that lets a new user set their password within three days.
- **Password reset**: Generate a link that lets another user set a new password within one day.
  Generating the link immediately invalidates their current password and ends their Quollix sessions.

Both links are single-use.
Use HTTPS with a trusted certificate and share the link through a trusted channel.

An email address is optional when inviting a user.
If you leave it blank, Quollix assigns a placeholder such as `alex@example.invalid`.
To send links directly from Quollix, [configure SMTP]({{< relref "docs/usage/system/email.md" >}}) and provide a working email address.

## Disabling users

Disabling an account ends its active Quollix sessions and prevents new sign-ins.
You can re-enable the account later.

## Changing user roles

- **User**: Can manage their own account and open apps they have access to.
- **Admin**: Can manage the server, apps, and other users.

Administrators can change other users’ roles but cannot change their own.

## Editing users

Changing a username or email address usually preserves [single sign-on]({{< relref "docs/usage/apps/app-sso.md" >}}) because Quollix identifies users by their server domain and a stable internal ID.
If an app still shows old details or links to the wrong account, check its user mapping and profile settings.

See [OIDC email exposure]({{< relref "docs/usage/system/email.md#oidc-email-exposure" >}}) to check which email address apps receive.

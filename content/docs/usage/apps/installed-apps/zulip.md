---
title: "Zulip"
aliases:
  - /docs/usage/installed-apps/zulip/
---

{{< app-info >}}

Zulip organizes team conversations into channels and topics.

## Resources

| Resource       | Description                                                            |
| -------------- | ---------------------------------------------------------------------- |
| Website        | [zulip.com](https://zulip.com)                                         |
| Source code    | [github.com/zulip/zulip](https://github.com/zulip/zulip)               |
| License        | [Apache-2.0](https://github.com/zulip/zulip/blob/main/LICENSE)         |
| OIDC client    | Native                                                                 |
| Business model | Open source with paid hosting, support and push notification services. |

{{% redis-host %}}

## Create an organization

Use a temporary local administrator account to create the organization, then transfer ownership to your Quollix account.

If Zulip shows "No organization found", open the [terminal]({{< relref "../terminal.md" >}}) for the `zulip` container and generate a creation link.

```bash
su zulip -c '/home/zulip/deployments/current/manage.py generate_realm_creation_link'
```

Open the generated link in your browser and create the organization with the following settings.

| Setting                   | Value                                       |
| ------------------------- | ------------------------------------------- |
| Organization name         | A name without spaces                       |
| Organization type         | Choose the type that fits your organization |
| Use `zulip.<base-domain>` | Enabled                                     |
| Email address             | `local-admin@example.invalid`               |

Complete sign-up with the name `local-admin`.

## Configure registration

Quollix configures [single sign-on]({{< relref "../app-sso.md" >}}) automatically.
To let Quollix users join without an invitation, open **Organization settings → Organization permissions → Joining the organization**.

| Setting                                            | Value              |
| -------------------------------------------------- | ------------------ |
| Invitations are required to join this organization | Disabled           |
| Who can send email invitations to new users        | Remove all entries |

Save the changes and sign out of the temporary account.
Select **Log in with Quollix** and complete sign-up with your Quollix administrator account.

## Transfer ownership

In the same container, list the organizations to find your organization's realm ID.

```bash
su zulip -c '/home/zulip/deployments/current/manage.py list_realms'
```

The realm ID is usually `2` on a new installation.
Replace `<realm-id>` with the ID from the list and `<quollix-admin-email>` with the email address you used to sign up through Quollix.

```bash
su zulip -c '/home/zulip/deployments/current/manage.py change_user_role -r <realm-id> <quollix-admin-email> owner'
```

Verify in Zulip that your Quollix account is an **Organization owner** before deactivating the temporary account.

```bash
su zulip -c '/home/zulip/deployments/current/manage.py deactivate_user -f local-admin@example.invalid'
```

## Profile permissions

To keep profiles consistent with Quollix, enable the following settings under **Organization settings → Organization permissions**.

| Setting                                         | Value   |
| ----------------------------------------------- | ------- |
| Require unique names                            | Enabled |
| Prevent users from changing their name          | Enabled |
| Prevent users from changing their email address | Enabled |

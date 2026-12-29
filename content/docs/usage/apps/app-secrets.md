---
title: "Secrets"
aliases:
  - /docs/usage/app-secrets/
weight: 70
---

{{< ui-location "Apps" "Secrets" >}}

Quollix replaces `SECRET_*` placeholders in the [app definition]({{< relref "docs/project/app-store/app-definition-conventions.md#app-secrets" >}}) with generated values such as database passwords and signing keys.
You can view, copy, edit, or regenerate these values.

## Regenerating secrets

Regenerate a secret if its value has been exposed.

{{% alert title="Before changing a secret" color="warning" %}}
Changing a secret can prevent an app from working.
For example, changing a database password in Quollix may also require updating it in the database itself.
{{% /alert %}}

1. [Back up the app]({{< relref "docs/usage/apps/backups.md" >}}).
2. Regenerate the secret or enter a new value.
3. Restart the app to apply the change.
4. Verify that the app still works.

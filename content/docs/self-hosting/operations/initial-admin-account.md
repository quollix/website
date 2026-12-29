---
title: "Initial administrator account"
aliases:
  - /docs/self-hosting/initial-admin-account/
weight: 10
---

In the [default production setup]({{< relref "docs/getting-started/production-setup.md" >}}), Quollix creates the `administrator` account with a generated password.
To choose your own credentials, add these environment variables to the `quollix` service in `docker-compose.yml` before the first startup.
Changing them later won’t rename the account or reset its password.

```yaml
services:
  quollix:
    environment:
      INITIAL_ADMIN_NAME: "<custom-name>"
      INITIAL_ADMIN_PASSWORD: "<custom-password>"
```

---
title: "Create your first app"
weight: 15
---

This example uses HedgeDoc to show how to publish an app with the Quollix Store Client (`qsc`).
Before you start, [activate your app maintainer account and configure the client]({{< relref "join.md" >}}).

## Create the App Store entry

Create an entry for HedgeDoc and check that it appears in your app list.
Each version you upload belongs to this entry.

```bash
./qsc apps create hedgedoc
./qsc apps list
```

## Write the app definition

Save the following [app definition]({{< relref "app-definition-conventions.md" >}}) as `hedgedoc.yml` in the apps folder you configured in `qsc`.
Replace `<app-maintainer-name>` in `container_name` with your name.

**For testing only.** This example stores data in memory, so restarting HedgeDoc erases it.

```yaml
# This file is licensed under the 0BSD License: https://opensource.org/license/0bsd

services:
  hedgedoc:
    image: quay.io/hedgedoc/hedgedoc:1.12.0-alpine
    container_name: <app-maintainer-name>_hedgedoc_hedgedoc
    environment:
      CMD_DB_URL: "sqlite://:memory:"
      CMD_DOMAIN: "hedgedoc.${BASE_DOMAIN}"
      CMD_PROTOCOL_USESSL: "true"
      CMD_URL_ADDPORT: "false"
    labels:
      quollix.port: 3000
```

## Publish the first version

Upload only the HedgeDoc definition.
Enter your private key passphrase when prompted so `qsc` can sign the upload.

```bash
./qsc local upload hedgedoc
```

Check that the App Store lists the new version under your app maintainer name.

```bash
./qsc versions list <app-maintainer-name> hedgedoc
```

To find the published app in Quollix, include unofficial apps in your [App Store search]({{< relref "docs/usage/apps/app-store" >}}) and enter your exact app maintainer name.

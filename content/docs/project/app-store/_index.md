---
title: "App Store"
aliases:
  - /docs/app-store/
---

This section is for people who want to maintain [app definitions]({{< relref "docs/project/terminology.md" >}}) and publish them through the App Store.

The purpose of the App Store is to let an app maintainer integrate and update the services in an app definition, verify installation and migration stability.
Then the app maintainer can make that work available to everyone by publishing this new version.
Administrators of a Quollix server can install those apps and have them updated automatically.

The [App Store repository](https://github.com/quollix/store) contains two main components:

- `server`: This App Store service is hosted at [store.quollix.org](https://store.quollix.org).
- `qsc`: The [Quollix Store Client](https://github.com/quollix/store/releases) is a terminal-based client that enables maintaining app definitions and interacting with the App Store server.

If you want to use `qsc` to publish app definitions, start by [joining the App Store]({{< relref "docs/project/app-store/join" >}}).

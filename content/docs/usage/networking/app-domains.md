---
title: "App domains"
aliases:
  - /docs/usage/app-domains/
weight: 20
---

{{< ui-location "Networking" "App domains" >}}

An app domain routes requests to a specific container of an installed app without changing the address in the browser.
To send visitors to a different address, use a [redirect]({{< relref "redirects.md" >}}).
All containers of an app share its [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}).

For example, you can [host a second website in the same Web container]({{< relref "docs/usage/apps/installed-apps/web.md#hosting-multiple-websites" >}}) or [give Nextcloud’s EuroOffice document server its own domain]({{< relref "docs/usage/apps/installed-apps/nextcloud/eurooffice#quollix-configuration" >}}).

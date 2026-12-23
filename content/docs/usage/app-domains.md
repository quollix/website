---
title: "App domains"
---

{{< ui-location "Networking" "App domains" >}}

An app domain forwards requests from a domain to a specific container of an installed app.
Unlike a [redirect]({{< relref "redirects.md" >}}), the address in the browser remains unchanged.
This allows you to make additional services of an app accessible under their own domains.
The same [access policy]({{< relref "docs/usage/installed-apps#access-policies" >}}) applies to all services of an app.

Typical use cases are described in the [Web app]({{< relref "installed-apps/web.md#app-domains-example" >}}) and [Nextcloud]({{< relref "installed-apps/nextcloud.md#eurooffice" >}}) articles.

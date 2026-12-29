---
title: "Redirects"
aliases:
  - /docs/usage/redirects/
weight: 10
---

{{< ui-location "Networking" "Redirects" >}}

A redirect sends visitors to another domain and changes the address in their browser.
Quollix redirects to the root of the target domain over HTTPS, dropping the original path and query string.
To keep the original domain in the browser, use an [app domain]({{< relref "app-domains.md" >}}).

See how to [redirect visitors from `web.example.org` to `example.org`]({{< relref "docs/usage/apps/installed-apps/web.md#redirecting-a-domain" >}}).

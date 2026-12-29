---
title: "Reverse proxy setup"
aliases:
  - /docs/self-hosting/reverse-proxy/
weight: 50
---

If you already use a reverse proxy to route traffic to several web services, you can use it for Quollix and its apps too.

Route both `<base-domain>` and `*.<base-domain>` to Quollix.
Preserve the original `Host` header so Quollix can route requests to the right app.

## Common HTTPS reverse proxy setup

If your proxy terminates TLS and forwards HTTP to Quollix on port `80`, disable Quollix’s default HTTP-to-HTTPS redirect to prevent a redirect loop.
Restrict access to the HTTP backend to the proxy.

Add this setting to the Quollix service in your [production Compose file]({{< relref "docs/getting-started/production-setup.md" >}}).

```yaml
services:
  quollix:
    environment:
      REDIRECT_HTTP_TO_HTTPS: "false"
```

Leave `APP_FORWARDED_PROTO` at its default of `https`.
Quollix then sends `X-Forwarded-Proto: https` to apps, matching the URL users see in their browsers.

## HTTP app forwarding

{{% alert title="Unencrypted traffic" color="warning" %}}
HTTP exposes traffic between the browser and the proxy.
Some official apps also require HTTPS to work correctly.
{{% /alert %}}

Only if users intentionally access apps over HTTP, set `APP_FORWARDED_PROTO` to `http` alongside `REDIRECT_HTTP_TO_HTTPS: "false"`.

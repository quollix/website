---
title: "Web"
aliases:
  - /docs/usage/installed-apps/web/
---

{{< app-info >}}

The Web app uses [Nginx](https://nginx.org/) to host multiple static websites.

## Resources

| Resource       | Description                                              |
| -------------- | -------------------------------------------------------- |
| Website        | [nginx.org](https://nginx.org/)                          |
| Source code    | [github.com/nginx/nginx](https://github.com/nginx/nginx) |
| License        | [BSD-2-Clause](https://nginx.org/LICENSE)                |
| Business model | Open source with a commercial edition, NGINX Plus.       |

## Deploying a website

Build your static website with a generator such as [Hugo](https://gohugo.io/), which powers the Quollix website.
Other options include [Jekyll](https://jekyllrb.com/) and [Vite](https://vite.dev/).

Nginx uses the requested domain to select a directory under `/srv/sites` in the Web container.
For example, with `example.org` as your [base domain]({{< relref "docs/usage/system/settings/base-domain.md" >}}), Nginx serves `https://web.example.org/` from `/srv/sites/web.example.org/index.html`.

If your website's files are in a directory called `public` on your Quollix server, run these commands from the directory containing `public`:

```bash
docker exec quollix_web_web mkdir -p /srv/sites/web.example.org
docker cp public/. quollix_web_web:/srv/sites/web.example.org/
```

Open `https://web.example.org` to check your website.

## Hosting multiple websites

To host a second website, add an [app domain]({{< relref "docs/usage/networking/app-domains.md" >}}) with `web2.example.org` as the source domain and `quollix_web_web` as the target container.
Deploy the second website to `/srv/sites/web2.example.org/`.

## Redirecting a domain

To serve your website at `example.org`, add it as an [app domain]({{< relref "docs/usage/networking/app-domains.md" >}}) for `quollix_web_web` and deploy your website to `/srv/sites/example.org/`.
Then add a [redirect]({{< relref "docs/usage/networking/redirects.md" >}}) from `web.example.org` to `example.org`.

## Access policy

The Web app's [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}) applies to **all websites hosted by the app**.
Choose **Public** to let visitors access them without signing in to Quollix.

## Access logs

Nginx logs IP addresses and requested paths.
The [Grafana app]({{< relref "grafana" >}}) automatically collects these logs when it starts.
Review your website's privacy notice to make sure it describes the data you collect.

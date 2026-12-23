---
title: "Web"
---

{{< app-info >}}

## Resources

| Resource       | Description                                                         |
| -------------- | ------------------------------------------------------------------- |
| Website        | [nginx.org](https://nginx.org/)                                     |
| Source code    | [github.com/nginx/nginx](https://github.com/nginx/nginx)            |
| License        | [BSD-2-Clause](https://nginx.org/LICENSE)                           |
| ARM64 support  | Supported                                                           |
| OIDC client    | None configured                                                     |
| Business model | Open source web server with a commercial edition called NGINX Plus. |

## Hosting static websites

The Web app uses [Nginx](https://nginx.org/) to host multiple static websites.
You can build your website with a tool such as [Hugo](https://gohugo.io/), [Jekyll](https://jekyllrb.com/) or [Vite](https://vite.dev/).

If you configure the [Grafana app]({{< relref "grafana" >}}) to collect logs, you can use it to analyze requests to your websites.
Nginx access logs include IP addresses and requested paths.
Review your website's privacy notice to make sure it describes the data you collect.

The following examples assume that your [base domain]({{< relref "docs/usage/settings/base-domain.md" >}}) is `example.org`.

## Deploying a website

Nginx uses the domain in each request to select a directory under `/srv/sites` in the Web container.
For example, it serves `https://web.example.org/` from `/srv/sites/web.example.org/index.html`.

If your website's files are in a directory called `public` on your Quollix server, run these commands from the directory containing `public`:

```bash
docker exec quollix_web_web mkdir -p /srv/sites/web.example.org
docker cp public/. quollix_web_web:/srv/sites/web.example.org/
```

Open `https://web.example.org` to check your website.

## App domains example

To host a second website, add an [app domain]({{< relref "../app-domains.md" >}}) with `web2.example.org` as the source domain and `quollix_web_web` as the target container.
Deploy the second website as described above under `/srv/sites/web2.example.org/`.
Visitors who open `https://web2.example.org` will see the page at `/srv/sites/web2.example.org/index.html`.

## Redirects example

Suppose you want visitors to use `example.org` instead of `web.example.org`.
Add `example.org` as an [app domain]({{< relref "../app-domains.md" >}}) for `quollix_web_web` and deploy your website to `/srv/sites/example.org`.
Then, add a [redirect]({{< relref "../redirects.md" >}}) from `web.example.org` to `example.org`.

## Access policy

Set the Web app's [access policy]({{< relref "docs/usage/installed-apps#access-policies" >}}) to `Public` if you want everyone to be able to visit all websites hosted by the app.

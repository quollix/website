---
title: "DockerRegistry"
aliases:
  - /docs/usage/installed-apps/dockerregistry/
---

{{< app-info >}}

DockerRegistry caches Docker Hub images for clients on your LAN.
Sharing a cache reduces repeated downloads and helps avoid Docker Hub pull limits.

## Resources

| Resource       | Description                                                                          |
| -------------- | ------------------------------------------------------------------------------------ |
| Website        | [distribution.github.io/distribution](https://distribution.github.io/distribution/)  |
| Source code    | [github.com/distribution/distribution](https://github.com/distribution/distribution) |
| License        | [Apache-2.0](https://github.com/distribution/distribution/blob/main/LICENSE)         |
| Business model | Open source project hosted by the Cloud Native Computing Foundation.                 |

## Configure the server

{{% alert title="Restrict access to trusted clients" color="warning" %}}
The **Public** [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}) lets anyone who can reach the registry use it without signing in to Quollix.
Restrict network access to trusted clients first.
{{% /alert %}}

On the [Installed apps]({{< relref "docs/usage/apps/installed-apps" >}}) page, set DockerRegistry's access policy to **Public** so Docker clients can use the mirror.

## Configure Docker clients

On each Docker Engine host, add the mirror to `/etc/docker/daemon.json`.
If the file already exists, merge the setting into the existing JSON object and keep any other mirrors.

```json
{
  "registry-mirrors": ["https://dockerregistry.<base-domain>"]
}
```

Replace `<base-domain>` with the [base domain]({{< relref "docs/usage/system/settings/base-domain.md" >}}) configured in Quollix settings.
Docker tries the configured mirror first and falls back to Docker Hub when the mirror cannot serve the image.
Images from registries other than Docker Hub do not use this mirror.
To apply the settings, restart the Docker daemon:

```bash
sudo systemctl restart docker
```

## Security note

The registry is configured as a pull-through cache, so image pushes are unsupported.
Docker verifies that image layers match the manifest served by the registry, but pulls do not verify that Docker Hub published that manifest.
A compromised registry could therefore serve a malicious image that Docker hosts may run.

## Check cached images

After a client pulls an image through DockerRegistry, open its container in the Quollix [terminal]({{< relref "../terminal.md" >}}).
Run this command to check the cached repositories:

```sh
ls /var/lib/registry/docker/registry/v2/repositories/
```

The listed directories are repositories stored in the cache.
For example, Docker Hub's `nginx` image appears under `library/nginx`.

## Backups and cache cleanup

Cached images can be downloaded again, so we recommend disabling automatic backups for DockerRegistry in the [maintenance policy]({{< relref "docs/usage/apps/maintenance.md" >}}).
The registry expires proxy cache entries after seven days by default and periodically removes stale data.

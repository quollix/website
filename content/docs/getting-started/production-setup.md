---
title: "Production setup"
---

You need a domain you own.
Replace `<base-domain>` with your domain, such as `example.com`, throughout this guide.

For a walkthrough, watch [Production setup in 8 minutes]({{< relref "docs/getting-started/videos/speedrun-production-setup.md" >}}).

1. **Install Docker**: We recommend Ubuntu and [Docker Engine installed through `apt`](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository).
2. **Choose a [deployment option]({{< relref "docs/self-hosting/deployment/deployment-options.md" >}})** and configure DNS for your server.
3. <span id="create-compose-file"></span>**Create the Compose file**: Save the following as `docker-compose.yml`.

```yaml
services:
  quollix:
    image: quollix/quollix:latest
    container_name: quollix_quollix_quollix
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /tmp:/tmp
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
```

4. **Start Quollix**: Run this command in the same directory.

```bash
sudo docker compose up -d
```

5. **Open the web interface**: Visit `https://quollix.<base-domain>`.
   Your browser will warn you about the initial self-signed certificate.
   Continue only if you trust the network path to the server.
6. **Find the initial password**: Read the password Quollix generated on first startup from the container logs.

```bash
sudo docker logs quollix_quollix_quollix | grep "initial admin password"
```

7. **Sign in** as `administrator` with the generated password and open [Settings]({{< relref "docs/usage/system/settings" >}}).
8. **Set the [base domain]({{< relref "docs/usage/system/settings/base-domain.md" >}})** to `<base-domain>` and save.
9. **Generate a [certificate]({{< relref "docs/usage/system/settings/certificate.md" >}})**: Start the challenge and follow the instructions.
   Once you see the success message, restart your browser to clear the cached self-signed certificate.

Open `https://quollix.<base-domain>` again to verify that the browser now shows a trusted Let's Encrypt certificate.

## Troubleshooting

{{< details "What if the initial password is missing from the logs?" >}}
If you recreate the container, the database can retain the administrator account even though the new logs no longer contain the initial password.

**Warning: The following commands delete the Quollix database.**
Only reset a fresh installation with no data you need to keep.

```bash
sudo docker compose down
sudo docker volume rm -f quollix_postgres_data
```

Start Quollix again and retrieve the new password from the logs.

```bash
sudo docker compose up -d
```
{{< /details >}}

## Next steps

- **Automatic updates**: Enable [automatic updates for the Quollix server]({{< relref "docs/self-hosting/operations/automatic-updates.md" >}}).
- **Backups**: Configure a [backup server]({{< relref "docs/usage/system/settings/backup-server.md" >}}) so you can restore your apps.
- **Email alerts**: Configure [SMTP]({{< relref "docs/usage/system/email.md" >}}) and set a valid administrator email address to receive [alerts]({{< relref "docs/usage/system/alerts.md" >}}).
- **Monitoring**: Install [Grafana]({{< relref "docs/usage/apps/installed-apps/grafana" >}}) to collect logs and resource metrics.

Continue to [Self-hosting]({{< relref "docs/self-hosting" >}}) for guidance on operating your server.

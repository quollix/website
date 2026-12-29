---
title: "Local setup"
---

This setup is for local testing only.
**Single sign-on to apps won’t work in this setup** because it uses `localhost` and self-signed certificates.

1. **Create the Compose file**: Save the following as `docker-compose.yml`.

```yaml
services:
  quollix:
    image: quollix/quollix:latest
    container_name: quollix_quollix_quollix
    ports:
      - "127.0.0.1:80:80"
      - "127.0.0.1:443:443"
    volumes:
      - /tmp:/tmp
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      INITIAL_ADMIN_NAME: administrator
      INITIAL_ADMIN_PASSWORD: password
    restart: unless-stopped
```

2. **Start Quollix**: Run this command in the same directory.

```bash
sudo docker compose up -d
```

3. **Sign in**: Open [https://quollix.localhost](https://quollix.localhost) and sign in as `administrator` with the password `password`.
   Quollix and its apps use self-signed certificates, so your browser may show a warning for each local domain.
   Accept the warning only for your local test installation.

You can now install and open apps from the [App Store]({{< relref "docs/usage/apps/app-store/" >}}).

## Troubleshooting

{{< details "Why does an app show “Bad Request” when I first open it?" >}}
The first request can fail after you accept the certificate warning.
Open the app again.
{{< /details >}}

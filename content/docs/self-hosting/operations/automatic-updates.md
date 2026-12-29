---
title: "Automatic updates"
aliases:
  - /docs/self-hosting/automatic-updates/
weight: 20
---

Quollix cannot update its own container image.
You can automate updates with a cron job on the host.

Open the root user’s crontab on the server.

```bash
sudo crontab -e
```

The following entry checks for a new Quollix image daily at 03:00 in the server’s time zone.
Replace `/path/to/docker-compose.yml` with the absolute path to your Compose file.

```text
0 3 * * * /usr/bin/bash -c "docker pull quollix/quollix:latest && docker compose -f /path/to/docker-compose.yml up -d"
```

To test the update manually, run the command below with the same file path.

```bash
sudo docker pull quollix/quollix:latest && sudo docker compose -f /path/to/docker-compose.yml up -d
```

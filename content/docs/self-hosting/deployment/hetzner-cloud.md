---
title: "Hetzner Cloud server setup"
aliases:
  - /docs/self-hosting/hetzner-cloud/
weight: 30
---

This example shows how to prepare a Hetzner Cloud server for either of the [cloud deployment options]({{< relref "deployment-options.md" >}}).

1. **Create an Ubuntu server** in the [Hetzner Cloud Console](https://console.hetzner.com/projects) and add your SSH public key.
2. **For a private deployment**, attach the server to a Hetzner Cloud Network and note its private IP address.
3. **Apply a cloud firewall** using the rules for your chosen deployment option.
   Continue with DNS configuration and [Production setup]({{< relref "docs/getting-started/production-setup.md" >}}).

## Backups

Enable [Hetzner backups](https://docs.hetzner.com/cloud/servers/backups-snapshots/overview/) to recover the server disk after a failed system update.
Attached volumes are excluded.

Use [Quollix backups]({{< relref "docs/usage/apps/backups.md" >}}) to restore individual apps.
A [Hetzner Storage Box]({{< relref "docs/self-hosting/backups-and-migration/backup-server-setup.md" >}}) can serve as the backup server.

## Email

Use SMTP port `587` for [email delivery]({{< relref "docs/usage/system/email.md" >}}) if your provider supports it.
[Hetzner blocks outbound connections](https://docs.hetzner.com/cloud/servers/faq/#why-can-i-not-send-any-mails-from-my-server) on ports `25` and `465` by default.

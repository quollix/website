---
title: "Why use Quollix"
aliases:
  - /docs/introduction/features/
weight: 5
---

Quollix automates much of the work involved in self-hosting web applications, from installation and integration to routine maintenance.

## Simplified administration

- **Guided setup**: The [installation guide]({{< relref "docs/getting-started" >}}) walks you through setting up your server.
- **App Store**: Install and update official and third-party apps through the [App Store]({{< relref "docs/usage/apps/app-store/" >}}).
- **Automated maintenance**: Quollix can automatically [update apps, create backups, and remove outdated backups]({{< relref "docs/usage/system/settings/maintenance.md" >}}).
- **Integrated monitoring**: The [Grafana app]({{< relref "docs/usage/apps/installed-apps/grafana" >}}) comes with preconfigured data sources and starts collecting logs and resource metrics automatically.
- **One account across apps**: Built-in [single sign-on]({{< relref "docs/usage/apps/app-sso.md" >}}) lets users access compatible apps with one Quollix account.
  [Federation]({{< relref "docs/usage/federation" >}}) lets users share one identity across Quollix servers.
- **Private networks**: Quollix uses [DNS-01 challenges]({{< relref "docs/usage/system/settings/certificate.md" >}}) to obtain Let's Encrypt certificates without exposing your server to the public internet.

## Ownership and portability

- **Open source**: Quollix is available under the [MIT License](https://github.com/quollix/quollix/blob/main/LICENSE).
- **Server migration**: When you switch hosting providers, you can use the built-in backup and restore tools to [move your apps and their data]({{< relref "docs/self-hosting/backups-and-migration/server-migration.md" >}}) to the new server.
- **Data location**: You choose where your apps run and where they store and process data.
- **Encrypted backups**: Quollix stores end-to-end encrypted app backups on a [backup server you choose]({{< relref "docs/usage/system/settings/backup-server.md" >}}).
- **Hardware support**: Quollix and all [official apps]({{< relref "docs/introduction/apps.md" >}}) run on AMD64 and ARM64 servers, including compatible Raspberry Pi models.
  Hardware requirements depend on the apps you run and their workload.

## Privacy and business model

- **Independent ownership**: Quollix has no outside investors or private equity owners.
- **Personal data**: Quollix processes personal data only when technically necessary and does not sell, share, or monetize it.
- **Telemetry**: Telemetry is anonymous and opt-in.
- **No mandatory cloud account**: You can self-host Quollix without an external account with Quollix.

## Security

- **Access control**: Set [access policies]({{< relref "docs/usage/apps/installed-apps" >}}) for individual apps and manage access by [group]({{< relref "docs/usage/identity/groups.md" >}}).
- **App isolation**: Each app has [isolated networking and storage]({{< relref "docs/self-hosting/threat-model.md#container-isolation" >}}), limiting direct interaction between apps.
- **App verification**: Quollix [verifies the digital signatures]({{< relref "docs/self-hosting/threat-model.md#supply-chain-security" >}}) of official app definitions during installation and updates.
- **Threat model**: Quollix documents its [security assumptions, risks, and mitigations]({{< relref "docs/self-hosting/threat-model.md" >}}).

---
title: "Why use Quollix"
weight: 5
---

## Ownership and portability

- **Open source**: Quollix is fully open source under the permissive [MIT License](https://github.com/quollix/quollix/blob/main/LICENSE), which keeps legal complexity low.
- **Migration support**: [Migrate Quollix from one server to another]({{< relref "docs/self-hosting/server-migration.md" >}}) with little effort.
- **Vendor independence**: The properties above mean users are not locked into a single vendor.

## Installation and administration

- **Setup**: Quollix provides a [guided installation]({{< relref "docs/getting-started/_index.md" >}}) flow with limited prerequisites.
- **Automated maintenance**: Quollix can [update installed apps and create backups]({{< relref "docs/usage/settings/maintenance.md" >}}), and run selected [service migrations]({{< relref "docs/project/app-store/service-migration.md" >}}) automatically. For example, updating Postgres to a new major version no longer requires administrators to run the migration commands by hand.
- **Generated secrets**: Quollix generates [app secrets]({{< relref "docs/usage/app-secrets.md" >}}) automatically, so app installations do not need manual secret generation or injection steps.
- **Official apps**: The Quollix team maintains [app definitions]({{< relref "docs/project/terminology.md" >}}) for selected services. See [official apps]({{< relref "/docs/introduction/apps.md" >}}) for the current list.
- **Unified user management**: Users can access multiple apps with one Quollix account through built-in [OIDC integration]({{< relref "docs/usage/app-sso.md" >}}).
- **Private network support**: Quollix can issue Let's Encrypt certificates for [home lab and private-network deployments]({{< relref "docs/self-hosting/deployment-options.md" >}}) without requiring a public-facing server.
- **Private remote access**: The integrated [AdGuard DNS server]({{< relref "docs/usage/installed-apps/adguard.md" >}}) and [WgEasy VPN server]({{< relref "docs/usage/installed-apps/wgeasy.md" >}}) support setting up a private network with secure remote access.
- **Log centralization and resource monitoring**: Integration with the [Grafana app]({{< relref "docs/usage/installed-apps/grafana" >}}) reduces the setup needed for collecting logs and resource usage metrics, structuring logs, and visualizing them.

## Privacy and business model

- **Independently owned**: Quollix has no investors, venture capital funding, or private equity ownership, reducing pressure to prioritize growth, lock-in, or data monetization.
- **Data minimization**: Quollix avoids collecting personal data wherever possible and only processes personal information where it is technically necessary.
- **No data monetization**: Personal user data is not sold, shared, or monetized.
- **Privacy-respecting telemetry**: Telemetry is strictly opt-in and anonymous.
- **No mandatory cloud account**: Self-hosting Quollix does not require an account with Quollix.

## App definitions and extensibility

- **[App Store]({{< relref "docs/project/app-store/_index.md" >}})**: Install and manage official and third-party apps.
- **Custom apps**: Create your own app definitions when the existing App Store entries do not cover a service.
- **Software distribution**: If you build web software, the App Store can help you offer your product to customers who prefer self-hosting. Quollix provides a lower-friction option with guided setup and automated maintenance.
- **Portable app definitions**: Apps are defined in human-readable YAML files that are released as open source.
- **Single-file app definitions**: Each Quollix app is defined through a single Docker Compose file, keeping setup simple.

## Data location and infrastructure

- **Data location**: Run Quollix on infrastructure you choose, so you decide where app data is stored and processed.
- **Hardware flexibility**: Quollix supports AMD64 and ARM64 servers, including compatible Raspberry Pi systems. Installed apps may have their own architecture requirements.
- **Resource usage**: For a small deployment and lightweight apps, Quollix can run on low-power hardware, such as a Raspberry Pi, and use little energy. Most resource use comes from the installed apps and user activity, so requirements vary by workload.
- **Backup location**: Store end-to-end encrypted app backups on a backup server you choose.

## Security model

- **Threat model**: Quollix documents its security assumptions, risks, and mitigations in the [threat model]({{< relref "/docs/self-hosting/threat-model.md" >}}).
- **Container isolation**: Each app runs with [isolated networking and storage]({{< relref "docs/self-hosting/threat-model.md#container-isolation" >}}), limiting direct interaction between apps.
- **Supply-chain protection**: Official app definitions are [cryptographically signed and verified]({{< relref "docs/self-hosting/threat-model.md#supply-chain-security" >}}) during installation.
- **Access control**: Quollix provides [groups]({{< relref "docs/usage/groups.md" >}}) and [per-app access policies]({{< relref "docs/self-hosting/threat-model.md#access-control" >}}).

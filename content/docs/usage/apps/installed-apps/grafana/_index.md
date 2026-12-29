---
title: "Grafana"
aliases:
  - /docs/usage/installed-apps/grafana/
---

{{< app-info >}}

Grafana lets you monitor resource usage and explore logs from Quollix, your apps and the host.

## Resources

| Resource       | Description                                                           |
| -------------- | --------------------------------------------------------------------- |
| Website        | [grafana.com](https://grafana.com/oss/grafana/)                       |
| Source code    | [github.com/grafana/grafana](https://github.com/grafana/grafana)      |
| License        | [AGPL-3.0-only](https://github.com/grafana/grafana/blob/main/LICENSE) |
| OIDC client    | Native                                                                |
| Business model | Open source with paid Enterprise and Cloud offerings.                 |

## Setup

Quollix starts collecting logs and metrics automatically when Grafana starts.
When you open Grafana, Quollix signs you in automatically via [single sign-on]({{< relref "docs/usage/apps/app-sso.md" >}}).

You can adjust retention periods, log storage and collection intervals in the [logs and metrics settings]({{< relref "docs/usage/system/settings/logs-and-metrics.md" >}}).

## Backups

Daily backups of logs and metrics can quickly fill your backup server.
If you mainly need to preserve Grafana’s configuration, consider disabling daily backups for Grafana in the [maintenance policy]({{< relref "docs/usage/apps/maintenance.md" >}}).

Create a [manual backup]({{< relref "docs/usage/apps/backups.md" >}}) after changing dashboards, alert rules or other settings.
Restoring a backup discards logs and metrics collected since that backup.

## Dashboards

The built-in dashboards show app and host metrics and logs as soon as Grafana starts.
Built-in dashboards are read-only.
To customize one, duplicate it and edit the copy, or create your own dashboard.

See [Metrics and log fields]({{< relref "grafana-details.md" >}}) to explore the underlying data.

## Alerts

You can create custom alerts in Grafana alongside Quollix’s built-in [email alerts]({{< relref "docs/usage/system/alerts.md" >}}).

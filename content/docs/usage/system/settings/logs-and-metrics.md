---
title: Logs and metrics
aliases:
  - /docs/usage/settings/logs-and-metrics/
weight: 50
---

{{< ui-location "System" "Settings" "Logs and metrics" >}}

Quollix starts collecting logs and metrics automatically when the official [Grafana app]({{< relref "docs/usage/apps/installed-apps/grafana" >}}) starts.

## Disk usage

- **Retention periods** control how many days of logs and metrics Grafana keeps.
  Shorten either period to save disk space.
- **Log storage target** sets the desired disk usage for logs in GB.
  Actual usage can exceed the target.

## Collection intervals

Longer intervals reduce collection overhead but can hide brief spikes in resource usage.
You can set separate intervals for the host, containers, and volumes.

**Volume scans** can take longer because Docker checks the sizes of files and directories.
The volume interval is the wait between the end of one scan and the start of the next.

## Applying changes

Restart the Grafana app after changing retention periods, the log storage target, or the host collection interval.
You don’t need to restart Grafana if you only change the container or volume collection interval.

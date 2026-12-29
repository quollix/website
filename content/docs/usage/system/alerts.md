---
title: "Alerts"
aliases:
  - /docs/usage/alerts/
weight: 20
---

{{< ui-location "System" "Alerts" >}}

Quollix checks for problems every five minutes and emails administrators when an alert fires or clears.
Enable [SMTP email]({{< relref "email.md" >}}) to receive notifications.

## Alert types

- **Certificate expiration** warns you when the TLS certificate expires in 14 days or less.
  This check works without Grafana.
- **Host usage** alerts cover average CPU usage, memory usage, and disk usage on each host filesystem.
- **Quollix errors** alert you if Quollix logged an error or fatal event in the last 10 minutes.

Host usage and error alerts require the [Grafana app]({{< relref "docs/usage/apps/installed-apps/grafana" >}}).
Use its dashboards to investigate metrics and logs around the time of an alert.

## Host usage thresholds

CPU, memory, and disk alerts share three settings.

- **Trigger threshold** sets the usage level above which the pending time starts.
- **Pending time** determines how long usage must stay above the trigger threshold before an alert fires.
  A reading at or below the threshold resets the timer.
  Set the pending time to zero to fire on the first check above the threshold.
- **Recovery threshold** sets the level below which an active alert clears.
  A lower recovery threshold prevents repeated notifications when usage fluctuates near the trigger threshold.

## Custom alerts

You can disable the built-in alerts and configure custom alerts in Grafana.
Grafana automatically uses Quollix's SMTP settings, but you may need to restart the app for changes to take effect.

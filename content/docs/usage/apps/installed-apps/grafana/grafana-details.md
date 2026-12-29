---
title: Metrics and log fields
aliases:
  - /docs/usage/installed-apps/grafana/grafana-details/
---

This article describes the metrics and log fields available in the Grafana app.

## Finding metrics

Open **Explore** in Grafana and select **VictoriaMetrics**.

| Metric name         | Data                                                              |
| ------------------- | ----------------------------------------------------------------- |
| `host_*`            | Host CPU, memory, and filesystem metrics.                         |
| `container_*`       | App container CPU, memory, network traffic, and disk I/O metrics. |
| `volume_used_bytes` | Disk space used by app volumes, in bytes.                         |

## Finding logs

Open **Explore** in Grafana and select **VictoriaLogs**.
Host logs have `source_type` set to `journald`.
Journal fields often use uppercase names, such as `SYSLOG_IDENTIFIER` and `_SYSTEMD_UNIT`.
App logs include these fields:

| Field                          | Description                                                       |
| ------------------------------ | ----------------------------------------------------------------- |
| `maintainer`, `app`, `service` | Identify the app and service that produced the entry.             |
| `level`                        | Normalized log level, or `unknown` if it cannot be determined.    |
| `stream`                       | Container output stream: `stdout` or `stderr`.                    |
| `parsed`                       | Whether Quollix successfully parsed and structured the entry.     |
| `log_timestamp`                | Timestamp extracted from the service's log entry, when available. |
| `attributes`                   | Additional structured metadata extracted from the entry.          |

### Log structuring

Quollix extracts structured fields from recognized log formats.
Entries with `parsed=false` remain available as plain text, which is normal for unstructured messages.

See [Log structuring]({{< relref "docs/project/community/contributing/log-structuring.md" >}}) to report parsing issues or contribute a parser.

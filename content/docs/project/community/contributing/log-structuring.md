---
title: "Log structuring"
---

Quollix automatically collects app logs when the Grafana app starts.
Log parsers extract fields such as timestamps and severity levels so you can filter and analyze entries in Grafana.
This article explains how to report parsing problems and contribute log parsers.

## Reporting parsing problems

[Inspect the log fields in Grafana]({{< relref "docs/usage/apps/installed-apps/grafana/grafana-details.md#finding-logs" >}}).
For official apps, report missing or incorrect fields through the [feedback page]({{< relref "docs/contact/feedback.md" >}}) or a [GitHub issue](https://github.com/quollix/quollix/issues).
Report entries with `parsed=false` only if they contain useful fields to extract.

## Contributing parsers

1. **Check existing parsers** in the [logging package](https://github.com/quollix/quollix/tree/main/src/server/logging).
   If a parser already handles the format, map the Compose service name to it.
2. **Add a parser if needed** and register it for the Compose service name.
   A [Grok pattern](https://github.com/elastic/go-grok) may be enough, though some formats require custom logic.
3. **Write unit tests** using representative log lines from the service.

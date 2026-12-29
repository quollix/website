---
title: "Service migration"
weight: 40
---

When [updating an app definition]({{< relref "update-apps.md" >}}), check the supported upgrade path for each service.
Use [migration checkpoints]({{< relref "migration-checkpoints.md" >}}) if a service requires intermediate versions.

## Migrations handled by Quollix

Quollix runs these migrations for both App Store updates and updates uploaded directly to a Quollix server.
To avoid incompatibilities, change only the image version and digest unless the migration requires other changes.
Keep the Compose service name unchanged so Quollix can match the old and new services.

| Image | Trigger | What Quollix does |
| --- | --- | --- |
| `postgres` or `zulip/zulip-postgresql` | Major version change | Exports the old database cluster with `pg_dumpall` and restores it in the new container with `psql`. |
| `rabbitmq` | Image version change | Runs `rabbitmqctl enable_feature_flag all` in the old container before updating. |

For RabbitMQ, set a stable node name such as `RABBITMQ_NODENAME: rabbit@rabbitmq` so it survives container recreation.

## Other services

For MariaDB, you can enable the image's built-in upgrade mechanism in the app definition.

```yaml
environment:
  MARIADB_AUTO_UPGRADE: "1"
```

Redis and Valkey generally require no additional manual steps when you follow their supported upgrade paths.

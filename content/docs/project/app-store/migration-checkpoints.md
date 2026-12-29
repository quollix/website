---
title: "Migration checkpoints"
weight: 30
---

A migration checkpoint marks an app version that Quollix must install before advancing to later versions.
Use checkpoints when an app or one of its services requires an intermediate version to migrate existing data.

## Plan the update path

Suppose an app must reach `2.9` before upgrading to `3.0`, and `3.0` performs a migration required by `3.1`.

1. Before publishing `3.0`, mark `2.9` as a checkpoint.
2. Before publishing `3.1`, mark `3.0` as a checkpoint.

An installation on `2.8` then follows the path `2.9 → 3.0 → 3.1`.
See [app version migration]({{< relref "docs/usage/apps/app-store/app-version-migration.md" >}}) for how administrators apply these updates.

## Manage checkpoints

Use the Quollix Store Client (`qsc`) to mark an uploaded version as a checkpoint or remove the checkpoint.

```bash
# Mark a checkpoint
./qsc versions checkpoint mark <app-name>

# Remove a checkpoint
./qsc versions checkpoint unmark <app-name>
```

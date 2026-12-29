---
title: "Update app definitions"
weight: 20
---

App maintainers can edit image tags and digests manually or use the Quollix Store Client (`qsc`) to update local app definitions before publishing them.

## Update images

Run the following command to update all definitions in your configured apps folder.
To update only one app, append its name, for example `./qsc local update hedgedoc`.

```bash
./qsc local update
```

For each image, `qsc` looks for the highest tag matching the current tag format and writes the new tag and digest to the definition.

{{< details "What if qsc cannot fetch all tags from Docker Hub?" >}}
Docker Hub can limit anonymous requests when an image has many pages of tags.
Create a Docker Hub personal access token, then run `./qsc local docker-hub set <username>`.
Enter the token when prompted and retry the update.
{{< /details >}}

### Pinning image tags

To pin an image tag, place `update.yml` in the parent directory of the configured apps folder.
With the [onboarding example]({{< relref "join.md#configure-the-client" >}}), the layout is:

```plain
~/Documents/quollix-apps/
├── definitions/
│   └── hedgedoc.yml
└── update.yml
```

Add the image name and tag to `update.yml`.

```yaml
force_image:
  postgres: 17.5-alpine3.22
```

This setting applies to every selected app using the `postgres` image.
If the tag already matches, `qsc` skips the search for newer tags.

## Test the update

Review the changes and [validate the definition]({{< relref "docs/project/app-store/app-definition-conventions.md#validation" >}}).

```bash
./qsc local validate hedgedoc
```

On a test server, upload the local definition through [Installed apps]({{< relref "docs/usage/apps/installed-apps" >}}) and check both scenarios.

- **Fresh installation:** Install the app without existing data and verify that it starts and works.
- **Update:** Install the previous version, create test data and apply the new definition.
  Verify that [service migrations]({{< relref "service-migration.md" >}}) succeed and the data remains accessible.

## Publish the update

Never publish a definition that downgrades a service, even if the main app version increases.
Mark any required intermediate versions as [migration checkpoints]({{< relref "migration-checkpoints.md" >}}) before publishing a version that depends on them.

Upload the tested definition to the App Store.

```bash
./qsc local upload hedgedoc
```

### Why can two versions have the same name?

The [main service]({{< relref "docs/project/glossary.md" >}}) image tag determines the version name.
If only a side service such as Postgres changes, the name stays the same.
The App Store orders versions by the creation timestamp that `qsc` assigns automatically on upload.

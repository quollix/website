---
title: "App design recommendations"
weight: 60
---

This article describes how to design software that integrates well with Quollix.
The recommendations are intended for software developers who want to simplify deployment, configuration and operation of their software on Quollix.

## What Quollix handles for you

Quollix provides a standardized operational environment.
App developers should assume that the following concerns are handled externally and do not need to be implemented by the app itself:

- Reverse proxying and TLS certificate management
- Update orchestration and restarts, but database or configuration migrations must still be implemented
- Backups and restores
- Log centralization and rotation, resource monitoring and alerting, see [Grafana app]({{< relref "docs/usage/apps/installed-apps/grafana" >}})
- Selected [service migrations]({{< relref "docs/project/app-store/service-migration.md" >}}) during app updates

### The ideal integration

Ideally, an administrator installs an app, opens it, signs in directly through Quollix via OIDC, and can use the app without any manual setup.
[Vikunja]({{< relref "docs/usage/apps/installed-apps/vikunja.md" >}}) and [HedgeDoc]({{< relref "docs/usage/apps/installed-apps/hedgedoc.md" >}}) are good examples of this model.

### Platform compatibility

- Apps should support both AMD64 and ARM64 architectures by [publishing a multi-platform Docker image](https://docs.docker.com/build/building/multi-platform) for the [main service]({{< relref "docs/project/glossary.md" >}}) and using multi-platform Docker images for [side services]({{< relref "docs/project/glossary.md" >}}).

### Installation and updates

- **Deployment:** The app must start with `docker compose up` without manual steps before or after installation.
- **Restarts:** Containers start and stop frequently, so both operations should be fast.
- **First visit:** Take users directly to the landing page.
  Configure the app through environment variables to avoid setup wizards and web-based configuration on first boot.
  Avoid welcome popups, guided onboarding, tutorial modals, and informational overlays.
- **Migrations:** Apply database schema and configuration changes automatically during updates without prompting the administrator.
- **Updates:** Quollix updates apps through the App Store by changing image tags and restarting services.
  Avoid self-updates inside containers because they can leave the running software out of sync with the declared image version.
- **Update notifications:** Disable automatic update checks and in-app notifications where possible so administrators receive update information through the App Store only.

### Networking and reverse proxy model

- To simplify Quollix network integration, apps should not:
  - Terminate TLS
  - Manage certificates
  - Enforce hard-coded domain checks
  - Require IP allowlists
  - Require WebSockets to work
- If domain or URL awareness is required, it must be configurable via environment variables. Quollix can dynamically inject the base domain on startup to address this issue.
- The main service must serve its web interface at the root path `/`.

### Configuration model

Configuration should be handled by the app itself and should not complicate deployment.
The app definition should stay lean.
If configuration is necessary, use the following preference order:

1. Opinionated defaults built into the app. These should cover the common use cases and remain hidden from app definitions where possible.
2. Environment variables in the app definition.
3. Web-based or CLI-based configuration. Usually used for settings that may change over time.

Direct editing of config files is discouraged.
Internally managed config files are acceptable if they are fully controlled by the app.

#### Environment variables

On startup, apps should automatically apply the [environment variables]({{< relref "docs/project/app-store/app-definition-conventions.md#environment-variables" >}}) supplied by Quollix.
Avoid copying dynamic values into persistent configuration.
For example, when `CLIENT_SECRET` changes, restarting the app with the new value should be sufficient.

### Operations

#### Efficiency and simplicity

- Apps should be efficient in terms of CPU, memory, and disk usage. Apps should be able to run on low-end hardware.
- The app and its services should scale well vertically. For example, if a database is needed, prefer PostgreSQL over SQLite to support larger production workloads.
- Docker images should be small. Minimal base images such as Alpine are preferred.
  - For example, the Quollix Docker image is based on Alpine, and Quollix uses `postgres-alpine` instead of `postgres` for the database service image.
- Prefer compiled languages that produce small, static binaries, such as Go or Rust.
- Keep the number of services in the app definition small to simplify operation and updating.
  - Apps are deployed on a single Quollix server, so a horizontally scalable microservice architecture adds operational overhead without benefit.
  - Ideally, use one monolithic main service with an HTTP server, and optionally a database service if required.
  - Add separate services, such as search engines or LLMs, only when they are necessary.
- Prefer a single, opinionated deployment approach. If multiple equivalent services or databases are possible, standardize on one instead of maintaining multiple app variants.
  - We prefer PostgreSQL over MySQL/MariaDB as app database.

#### Dependency handling

If the main service depends on other services, for example a database, it should:

- Attempt to connect on startup
- Retry for a reasonable amount of time or number of attempts
- Exit with an error if the dependency is unavailable
- Expose an HTTP health endpoint for the main service. It should return HTTP 200 only once the server is running, required migrations are complete, and required integrated services are available and compatible.

If internal services require credentials, apps should use [generated app secrets]({{< relref "docs/project/app-store/app-definition-conventions.md#app-secrets" >}}) instead of hard-coded defaults.
Authentication should still be enforced on public entry points, usually through the exposed web service port.

#### Flexibility

Apps should tolerate frequent restarts and operational changes, including:

- User creation, deletion, or renaming
- Configuration changes

Avoid hard-coded assumptions or irreversible dependencies.

#### Operator tooling

Services may include useful operational tooling for the software they run.
For example, database services commonly include the matching database client, and application services may expose a small CLI for administrative or diagnostic tasks.

### Logging

Apps should log to stdout and stderr without creating or rotating log files.
Use structured JSON logging for Quollix's [log centralization]({{< relref "docs/usage/apps/installed-apps/grafana" >}}).
Emit one JSON object per line.
Each object should include the event time, log level, and log message.
Field names used by existing integrations are listed below, with the preferred name first.

- **Event time:** `timestamp`, `time`, `t`, or `@timestamp`.
  Prefer UTC using RFC3339 with `Z`, for example `2026-10-04T12:34:56.123Z`.
  Fractional seconds are optional and may contain up to nine digits for nanosecond precision (`RFC3339Nano`).
  This should be the time the event occurred.
  Quollix records collection time separately.
- **Level:** `level` or `log.level`.
  Prefer the values `trace`, `debug`, `info`, `warn`, `error`, or `fatal`.
  Uppercase values such as `INFO` and `WARN` are also accepted and normalized to lowercase internally.
- **Message:** `message` or `msg`, containing a readable description of the event.

Keep the message text stable and put dynamic values in separate fields.
Additional fields with meaningful context are encouraged.
For example:

```json
{
  "timestamp": "2026-10-04T12:34:56.123Z",
  "level": "INFO",
  "message": "Request completed",
  "request_id": "abc123",
  "status": 200
}
```

### User management and security

Apps should support integration with an OIDC provider.
This enables integration with Quollix features such as:

- Single sign-on
- User management
- Role- and group-based access control

By relying on an OIDC provider, apps can delegate authentication and core user management to a central system.
However, the app remains fully responsible for enforcing its own authorization logic.

Apps can use the following OIDC claims for identity, authorization, and role and group mapping.

- **Identity:** `sub`, `name`, `preferred_username`, and `email`.
- **ID token metadata:** `iss`, `aud`, `exp`, `iat`, and `nonce`.
- **Role:** The Quollix-specific `role` claim contains `admin` or `user`.
- **Groups:** In both the ID token and the UserInfo response, `groups` is a JSON array of [Quollix group names]({{< relref "docs/usage/identity/groups" >}}), for example `["editors", "reviewers"]`.
  Users without group memberships receive `[]`.

#### OIDC integration

OIDC integration should use the authorization code flow.
The app should retrieve all required metadata from the discovery endpoint.

OIDC integration should be configurable through environment variables provided by Quollix.
Ideally, the app should only require an issuer URL, `CLIENT_ID`, and `CLIENT_SECRET`, without requiring administrators to configure these settings manually.
The app should derive the discovery endpoint from the issuer by using `/.well-known/openid-configuration`, and then read the remaining OIDC endpoints from that metadata document.

For example, the app definition could look like this:

```yaml
services:
  myapp:
    environment:
      OIDC_CLIENT_ID: ${CLIENT_ID}
      OIDC_CLIENT_SECRET: ${CLIENT_SECRET}
      OIDC_ISSUER: https://quollix.${BASE_DOMAIN}
```

#### Identity model

If an app supports OIDC, Quollix should be the primary source of truth for user identities.
Self-registration features of the app should therefore be disabled by default or by environment variables.

Some apps distinguish sign-in and account creation, where the latter sometimes requires extra configuration to be enabled.
Instead, OIDC integration should be configured through environment variables, as described in [OIDC integration](#oidc-integration), and accounts should be created automatically through OIDC sign-in.
The first user who signs in through OIDC can become an administrator, while subsequent users become regular users.
Alternatively, the app can create a local administrator account on first visit, while all other users sign in through OIDC.

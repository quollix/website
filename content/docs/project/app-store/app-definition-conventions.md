---
title: "App definition conventions"
weight: 50
---

This article describes how to package software as a Quollix app.
It covers the conventions for writing a compatible Docker Compose app definition.
The [official app repository](https://github.com/quollix/apps) provides working examples.

## License

App definitions must use the [0BSD License](https://opensource.org/license/0bsd) so users can freely use, modify, and redistribute them.
The referenced container images have their own licenses.
Add this line at the top of each definition.

```plain
# This file is licensed under the 0BSD License: https://opensource.org/license/0bsd
```

## Services and images

- **Main service:** The [main service]({{< relref "docs/project/glossary.md" >}}) must have the same name as the app and declare its web port with the `quollix.port` label.
- **Additional services:** Set `quollix.port` on any other service that should be accessible through [app domains]({{< relref "docs/usage/networking/app-domains.md" >}}).
  For example, the [Nextcloud definition](https://github.com/quollix/apps/blob/main/official/nextcloud.yml) sets this label on both Nextcloud and EuroOffice.
- **Service names:** Name each Compose service after the software it runs.
  For example, use `postgres` instead of `db` or `database`.
- **Containers and volumes:** Use `<app-maintainer>_<app>_<service>` for container names and `<app-maintainer>_<app>_<volume>` for volume names to keep apps isolated.
- **Images:** Each image requires an explicit tag other than `latest`.
  Prefer release versions such as `1.2.3` and include image digests in production definitions.

Quollix selects log parsers by Compose service name.
Reuse established service names from official apps so existing parsers apply automatically.
See [Log structuring]({{< relref "docs/project/community/contributing/log-structuring.md#contributing-parsers" >}}) to add or adapt a parser.

## Environment variables

Quollix replaces placeholders in the app definition during deployment.

| Placeholder        | Value                             |
| ------------------ | --------------------------------- |
| `${BASE_DOMAIN}`   | Base domain of the Quollix server |
| `${IANA_TIMEZONE}` | Server time zone in IANA format   |
| `${CLIENT_ID}`     | App's OIDC client ID              |
| `${CLIENT_SECRET}` | App's OIDC client secret          |
| `${SECRET_*}`      | Generated app secret              |

## App secrets

Quollix automatically generates persistent values for environment placeholders whose name starts with `SECRET_`.
Apps should use purpose-specific names, such as `SECRET_POSTGRES_PASSWORD`, `SECRET_SESSION_SECRET`, or `SECRET_ADMIN_TOKEN`.
These values are stored with the installed app and remain stable across container restarts, app updates, and backups.

## Example app definition

This abbreviated example shows how HedgeDoc and PostgreSQL share a generated password through `SECRET_POSTGRES_PASSWORD`.
The [complete official HedgeDoc definition](https://github.com/quollix/apps/blob/main/official/hedgedoc.yml) also includes logging, sign-in restrictions, and user profile mappings.

```yaml
# This file is licensed under the 0BSD License: https://opensource.org/license/0bsd

services:
  hedgedoc:
    image: quay.io/hedgedoc/hedgedoc:1.12.3-alpine@sha256:535ae0664a88bdf9017ab2bb4a1b35808509d1be64c75f1b843f4242f3d96a8d
    container_name: quollix_hedgedoc_hedgedoc
    depends_on:
      - postgres
    environment:
      CMD_DB_URL: postgres://hedgedoc:${SECRET_POSTGRES_PASSWORD}@postgres:5432/hedgedoc
      CMD_DOMAIN: hedgedoc.${BASE_DOMAIN}
      CMD_PROTOCOL_USESSL: "true"
      CMD_URL_ADDPORT: "false"
      CMD_SESSION_SECRET: "${SECRET_SESSION_SECRET}"

      CMD_OAUTH2_PROVIDERNAME: "Quollix"
      CMD_OAUTH2_CLIENT_ID: "${CLIENT_ID}"
      CMD_OAUTH2_CLIENT_SECRET: "${CLIENT_SECRET}"
      CMD_OAUTH2_SCOPE: "openid email profile"

      CMD_OAUTH2_AUTHORIZATION_URL: "https://quollix.${BASE_DOMAIN}/api/authorize"
      CMD_OAUTH2_TOKEN_URL: "https://quollix.${BASE_DOMAIN}/api/token"
      CMD_OAUTH2_USER_PROFILE_URL: "https://quollix.${BASE_DOMAIN}/api/userinfo"
    volumes:
      - quollix_hedgedoc_uploads:/hedgedoc/public/uploads
    labels:
      quollix.port: 3000

  postgres:
    image: postgres:18.7-alpine@sha256:0115267ab5a509022df9319c77be365cef335adb71556c75f60f5360ee247e71
    container_name: quollix_hedgedoc_postgres
    environment:
      POSTGRES_USER: hedgedoc
      POSTGRES_PASSWORD: "${SECRET_POSTGRES_PASSWORD}"
      POSTGRES_DB: hedgedoc
    volumes:
      - quollix_hedgedoc_postgres:/var/lib/postgresql

volumes:
  quollix_hedgedoc_postgres: null
  quollix_hedgedoc_uploads: null
```

## Validation

Check app definitions locally with the App Store client.

```bash
./qsc local validate
```

By default, `qsc` checks container and volume names against the maintainer name in your stored session, even if it has expired.
To validate without a session or for another maintainer, use `./qsc local validate --maintainer <name>`.

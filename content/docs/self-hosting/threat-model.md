---
title: "Threat model"
---

This article describes how Quollix protects a self-hosted installation, which risks remain, and what administrators are responsible for.

## Network and transport security

- **HTTPS:** Quollix redirects HTTP requests to HTTPS by default and starts with a self-signed certificate.
  Accepting an unverified certificate can expose credentials to interception, especially during the first sign-in.
  Use a [trusted certificate]({{< relref "docs/usage/system/settings/certificate.md" >}}) in production.
- **Network exposure:** Administrators control which services are reachable from the LAN and the internet through host and network firewalls.

## Authentication and access control

- **Stored credentials:** Quollix stores salted bcrypt hashes of local passwords and SHA-256 hashes of session tokens.
  An attacker with a database copy can still guess weak passwords offline.
- **Sessions:** Quollix keeps separate server-side sessions for its own interface and each app.
- **Authorization:** Quollix checks user roles for protected operations.
  An app's [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}) controls who can reach it through Quollix.
  Public apps allow access without a Quollix sign-in.
  Each app is responsible for enforcing its own permissions.
- **Single sign-on:** Quollix supports the OpenID Connect authorization code flow for confidential clients.
  PKCE with `S256` is optional.

## Container isolation

- **Networks and storage:** Each app has a dedicated Docker network and its own named volumes.
  Containers within an app can communicate and share volumes.
- **Privileges:** Quollix restricts Linux capabilities and does not mount the Docker socket into app containers.
- **Shared kernel:** Containers share the host kernel.
  A container escape or kernel vulnerability could expose the host and other apps.

## Application security

- **Cross-site request forgery:** Quollix checks request origins and uses `SameSite` cookies to help prevent forged requests.
- **Internal services:** Keep databases and other internal services on the app's private network.
  A compromised app, leaked configuration, or Docker daemon access can expose [generated credentials]({{< relref "docs/usage/apps/app-secrets.md" >}}) and give attackers access to these services.
- **Log processing:** Quollix parses logs as data, but malicious entries could exploit vulnerabilities in [Grafana]({{< relref "docs/usage/apps/installed-apps/grafana" >}}) or its plugins.

## Supply chain security

- **Official apps:** Quollix uses its official public key to verify signatures on official [app definitions]({{< relref "docs/project/glossary.md" >}}) downloaded from the App Store.
- **Third-party apps:** The Quollix maintainer signs approved app maintainers' public keys.
  Quollix verifies this signature before using the app maintainer's key to verify the definition.
  Approving a maintainer's key does not imply review or endorsement of their apps.
- **Container images:** A signed definition can reference vulnerable or malicious software.
  Most official definitions pin images by digest to prevent tag changes from silently replacing image content.
- **Updates:** Delayed updates can leave vulnerabilities unpatched.
  Compromised signing keys or upstream releases can introduce malicious changes.

Review third-party and custom definitions and their image sources before installation.
Consider who can publish future updates, especially when enabling automatic updates.

## Availability and recovery

- **Resource exhaustion:** Excessive traffic, malfunctioning or malicious apps, and high log volumes can exhaust CPU, memory, disk space, or network capacity.
  Quollix does not enforce per-IP request limits or automatically ban IP addresses.
  Administrators can configure rate limiting on a reverse proxy.
- **Data loss:** Failed updates and hardware failures can cause data loss.
  Quollix encrypts backups before sending them over SSH to a [backup server]({{< relref "docs/usage/system/settings/backup-server.md" >}}).
  Recovery after a server failure requires both the backups and the settings needed to access and decrypt them.
  Store a secure copy of these settings separately.

## Administrator responsibilities

- **Physical security:** Administrators hosting their own hardware control physical access to servers and network equipment.
- **System maintenance:** Administrators maintain the host operating system, kernel, Docker Engine, and [Quollix itself]({{< relref "operations/automatic-updates.md" >}}).
- **Compliance:** Administrators assess which legal and data protection requirements apply to their deployment.

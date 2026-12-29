---
title: "Glossary"
aliases:
  - /docs/project/terminology/
  - /docs/project/abbreviations/
  - /docs/resources/abbreviations/
---

## Terms

| Term                    | Definition                                                                                                                                                                                                           |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Administrator           | A person who manages a Quollix server, its apps and user accounts.                                                                                                                                                   |
| App                     | Software you can install and manage through Quollix, such as Nextcloud or Vaultwarden. An app can consist of several services.                                                                                       |
| App definition          | A Docker Compose YAML file that describes an app's services, volumes and configuration. It follows the [Quollix app definition conventions]({{< relref "docs/project/app-store/app-definition-conventions.md" >}}).  |
| App maintainer          | A person or organization that publishes app definitions in the [App Store]({{< relref "docs/project/app-store" >}}).                                                                                                 |
| Authorization code flow | An OIDC sign-in process where the provider sends an authorization code to the client through the user's browser. The client exchanges the code for tokens directly with the provider.                                |
| Main service            | The service whose name matches the app name. It serves the app's web interface and accepts HTTP requests on the port specified by `quollix.port`.                                                                    |
| OIDC client             | An app or service that relies on an OIDC provider to sign users in. Quollix acts as a client when users sign in to Quollix through an [external provider]({{< relref "docs/usage/federation/oidc-providers.md" >}}). |
| OIDC provider           | A service that authenticates users through OpenID Connect (OIDC). Quollix acts as the provider when users sign in to an app with their Quollix account.                                                              |
| Quollix maintainer      | The person who maintains the Quollix project.                                                                                                                                                                        |
| Quollix server          | A server running Quollix.                                                                                                                                                                                            |
| Quollix user            | A person with an account on a Quollix server.                                                                                                                                                                        |
| Server                  | A physical or virtual machine that runs software and provides services over a network.                                                                                                                               |
| Service                 | An entry under `services` in an app definition that describes how Docker Compose runs one component of the app.                                                                                                      |
| Side service            | Any service other than the main service in the same app definition, such as a database.                                                                                                                              |

## Abbreviations

| Abbreviation | Meaning                               |
| ------------ | ------------------------------------- |
| AGPL         | GNU Affero General Public License     |
| AI           | Artificial Intelligence               |
| CI           | Continuous Integration                |
| CLA          | Contributor License Agreement         |
| CLI          | Command-Line Interface                |
| DDNS         | Dynamic Domain Name System            |
| DNS          | Domain Name System                    |
| GUI          | Graphical User Interface              |
| HTTP         | Hypertext Transfer Protocol           |
| HTTPS        | Hypertext Transfer Protocol Secure    |
| LAN          | Local Area Network                    |
| LLM          | Large Language Model                  |
| MITM         | Man-in-the-middle                     |
| OIDC         | OpenID Connect                        |
| OS           | Operating System                      |
| PR           | Pull Request                          |
| SSO          | Single Sign-On                        |
| UI           | User Interface                        |

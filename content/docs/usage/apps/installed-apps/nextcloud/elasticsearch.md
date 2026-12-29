---
title: "Elasticsearch"
aliases:
  - /docs/usage/installed-apps/nextcloud/elasticsearch/
---

Use Elasticsearch for full-text search of file contents in [Nextcloud]({{< relref "../nextcloud" >}}).

## Docker host configuration

On the Linux Docker host, set `vm.max_map_count` as [recommended by Elastic](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-docker-prod).

```bash
echo 'vm.max_map_count = 1048576' | sudo tee /etc/sysctl.d/99-elasticsearch.conf
sudo sysctl -p /etc/sysctl.d/99-elasticsearch.conf
```

## Quollix configuration

Open [Extensions]({{< relref "/docs/usage/apps/app-extensions.md" >}}), select Nextcloud and enable `elasticsearch`.

## Nextcloud configuration

First, [open a Nextcloud terminal as `www-data`]({{< relref "docs/usage/apps/installed-apps/nextcloud#running-commands" >}}).
Install the full-text search apps:

```bash
php occ app:install fulltextsearch
php occ app:install fulltextsearch_elasticsearch
php occ app:install files_fulltextsearch
```

Open **Administration settings → Full text search** and enter the following settings:

| Setting                | Value                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| Search platform        | Elasticsearch                                                                                    |
| Address of the Servlet | `http://elastic:<replace-by-SECRET_ELASTICSEARCH_PASSWORD>@quollix_nextcloud_elasticsearch:9200` |
| Index                  | `nextcloud`                                                                                      |
| Group folders          | Enabled                                                                                          |
| Maximum file size      | Consider increasing this limit if you expect larger uploads.                                     |

You get the password from Nextcloud's [app secrets]({{< relref "/docs/usage/apps/app-secrets.md" >}}).

## Indexing

Test the connection and build the initial index:

```bash
php occ fulltextsearch:test
php occ fulltextsearch:index
```

After the initial indexing, Nextcloud automatically updates the index in the background every few minutes.

## Test the integration

In the Nextcloud search bar, search for a word that appears in an indexed file’s contents but is absent from its filename.
The file should appear in the results.

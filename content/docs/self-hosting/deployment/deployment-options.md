---
title: "Deployment options"
aliases:
  - /docs/self-hosting/dns-and-networking/
  - /docs/self-hosting/deployment-options/
weight: 10
---

| Deployment | Access | Main benefit |
| --- | --- | --- |
| [Public cloud](#1-public-cloud-server) | Internet | Users can connect without a VPN |
| [Private cloud](#2-private-cloud-server) | VPN after setup | Private access without maintaining hardware |
| [Private LAN](#3-private-lan) | Local network, optional VPN | You control the hardware and where your data lives |

{{% alert title="Internet exposure" color="warning" %}}
Prefer private access when possible.
Avoid forwarding HTTP and HTTPS from the internet to a Quollix server on your LAN.
If an attacker compromises the server, other devices on your network may also be at risk.
{{% /alert %}}

If Docker isn’t installed yet, follow the first step of [Production setup]({{< relref "docs/getting-started/production-setup.md" >}}) once you have a server.

## Public cloud server {#1-public-cloud-server}

1. **Rent a server**, for example on [Hetzner Cloud]({{< relref "hetzner-cloud.md" >}}).
2. **Configure the provider firewall** to allow public access on TCP ports `80` and `443`.
   Restrict SSH on TCP port `22` to trusted addresses where possible.
3. **Configure public DNS** for your base domain and its subdomains.
   Add corresponding `AAAA` records if you use IPv6.

   ```text
   <base-domain>   A <public-server-ip>
   *.<base-domain> A <public-server-ip>
   ```

4. **Continue Production setup** from [Create the Compose file]({{< relref "docs/getting-started/production-setup.md" >}}#create-compose-file).

## Private cloud server {#2-private-cloud-server}

Use the public IP address for initial setup and the VPN endpoint.
VPN clients use the private IP address to reach Quollix and its apps after you close public HTTP and HTTPS access.

1. **Rent a server** with public and private IP addresses, for example on [Hetzner Cloud]({{< relref "hetzner-cloud.md" >}}).
2. **Configure the provider firewall** to allow WireGuard on UDP port `51820`.
   Restrict SSH on TCP port `22` to trusted addresses and temporarily allow TCP ports `80` and `443` from your setup computer’s public IP address.
3. **Configure public DNS** using the [public cloud records](#1-public-cloud-server).
   Continue Production setup from [Create the Compose file]({{< relref "docs/getting-started/production-setup.md" >}}#create-compose-file).
4. **Configure [AdGuard]({{< relref "docs/usage/apps/installed-apps/adguard" >}})** to resolve `<base-domain>` and `*.<base-domain>` to the server’s private IP address.
5. **Configure [wg-easy]({{< relref "docs/usage/apps/installed-apps/wgeasy" >}})** to use the public address for the VPN endpoint and the private address for DNS.
6. **Test VPN access** to Quollix and its apps.
   Remove the temporary firewall rules for ports `80` and `443`.
   Verify that access still works over the VPN and fails without it.

## Private LAN {#3-private-lan}

1. **Assign a stable LAN address** to your server, for example with a DHCP reservation on your router.
2. **On your administration computer**, add temporary entries for Quollix and any apps you plan to use to `/etc/hosts` on Linux or `C:\Windows\System32\drivers\etc\hosts` on Windows.

   ```text
   <server-lan-ip> quollix.<base-domain>
   <server-lan-ip> adguard.<base-domain>
   <server-lan-ip> wgeasy.<base-domain>
   ```

3. **Continue Production setup** from [Create the Compose file]({{< relref "docs/getting-started/production-setup.md" >}}#create-compose-file).
4. **Configure local DNS** on your router or in [AdGuard]({{< relref "docs/usage/apps/installed-apps/adguard" >}}) so the base domain and its subdomains resolve to the server’s LAN address.
   If you use AdGuard, configure your router to give LAN clients AdGuard as their DNS server.
   Remove the temporary hosts entries and check that Quollix still opens.
5. **For remote access**, configure a VPN on your router or use [wg-easy]({{< relref "docs/usage/apps/installed-apps/wgeasy" >}}).
   If you use wg-easy, forward UDP port `51820` to the server’s LAN address and allow it through any firewalls.

---
title: "wg-easy"
aliases:
  - /docs/usage/installed-apps/wgeasy/
---

{{< app-info >}}

wg-easy provides a web interface for managing a WireGuard VPN server.
It enables remote access to Quollix and its apps without exposing them directly to the internet.

## Resources

| Resource       | Description                                                            |
| -------------- | ---------------------------------------------------------------------- |
| Website        | [wg-easy.github.io/wg-easy](https://wg-easy.github.io/wg-easy/latest/) |
| Source code    | [github.com/wg-easy/wg-easy](https://github.com/wg-easy/wg-easy)       |
| License        | [AGPL-3.0](https://github.com/wg-easy/wg-easy/blob/master/LICENSE)     |
| Business model | Open source project supported by donations.                            |

## Prerequisites

VPN clients must be able to reach your Quollix server on **UDP port 51820**.
See [Deployment options]({{< relref "docs/self-hosting/deployment/deployment-options" >}}) for firewall and port forwarding instructions.

## Initial setup

Keep the [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}) set to **Admin only** to restrict access to the wg-easy management interface.

Open wg-easy and create an administrator account.
For a new installation, select **No** when asked whether you have an existing setup.

| Setting | Value                                                                           |
| ------- | ------------------------------------------------------------------------------- |
| Host    | Public IP address or hostname of the VPN endpoint, such as `wgeasy.example.com` |
| Port    | `51820`                                                                         |

If Quollix runs behind a router, use the router's public IP address.
If the address changes regularly, use a hostname with dynamic DNS instead.

## Configure DNS

In wg-easy, open **Administrator → Admin Panel → Config → DNS**.
Replace the existing entries with your DNS server's private IP address and save the changes.
If [AdGuard Home]({{< relref "adguard.md" >}}) runs on Quollix, use the Quollix server's private IP address.

## Create VPN clients

Create a separate client for each device.

1. In wg-easy, open **Clients** and create a client.
2. Open **Edit → View Configuration** and check that `DNS` matches your DNS server's private IP address.
3. Install [WireGuard](https://www.wireguard.com/install/) on the device.
4. Import the client configuration file into WireGuard or scan the QR code on a mobile device.
5. Connect from another network, such as a mobile network, and verify that you can reach Quollix, its apps and the internet.

## Split tunneling

By default, all traffic goes through the VPN (`AllowedIPs = 0.0.0.0/0, ::/0`).
For split tunneling, adjust `AllowedIPs` to select which destinations use the VPN.
See WireGuard's [routing configuration documentation](https://git.zx2c4.com/wireguard-tools/about/src/man/wg-quick.8#configuration).

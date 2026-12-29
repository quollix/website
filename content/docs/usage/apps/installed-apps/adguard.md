---
title: "AdGuard"
aliases:
  - /docs/usage/installed-apps/adguard/
---

{{< app-info >}}

AdGuard Home blocks DNS requests to advertising and tracking domains.
It can also resolve Quollix and app domains to the server's private IP address in a [LAN deployment]({{< relref "docs/self-hosting/deployment/deployment-options.md" >}}).

## Resources

| Resource       | Description                                                                      |
| -------------- | -------------------------------------------------------------------------------- |
| Website        | [adguard.com/adguard-home](https://adguard.com/adguard-home/overview.html)       |
| Source code    | [github.com/AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome) |
| License        | [GPL-3.0](https://github.com/AdguardTeam/AdGuardHome/blob/master/LICENSE.txt)    |
| Business model | Open source. AdGuard sells separate ad-blocking products.                        |

## Network prerequisites

{{% alert title="Restrict DNS access before installation" color="warning" %}}
Allow only trusted LAN or VPN clients to reach port 53 over TCP and UDP.
Do not forward this port from the internet.
Attackers can abuse public DNS resolvers for reflection and amplification attacks.
{{% /alert %}}

AdGuard Home needs port 53 on the Quollix host.
Check whether another service is using it before installation.

```bash
sudo ss -lntup 'sport = :53'
```

Ubuntu commonly runs `systemd-resolved` on this port.
If it appears in the output, follow AdGuard Home's instructions for resolving the [`bind: address already in use` error](https://adguard-dns.io/kb/adguard-home/faq/#bindinuse).

## Initial setup

Keep the default **Admin only** [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}).
It protects the web interface but does not restrict DNS traffic on port 53.

1. Open AdGuard from the [Installed apps]({{< relref "docs/usage/apps/installed-apps" >}}) page.
2. In the setup wizard, change the web interface port from `80` to `3000` so Quollix can reach it.
3. Set a separate administrator username and password for AdGuard Home and finish the wizard.

If the wizard redirects to an unreachable address ending in `:3000` or keeps loading, reopen AdGuard from the Installed apps page.

## Configure the LAN

If you have a LAN setup, configure the router to always assign the same private IP address to the Quollix server before other devices start using it for DNS.
Next, configure the router's DHCP settings to advertise that address as the local DNS server.
This automatically applies the setting to clients when they renew their DHCP leases.

If the router cannot advertise a custom DNS server, configure the Quollix server's private IP address as the DNS server on each device instead.
AdGuard Home provides [device-specific instructions](https://adguard-dns.io/kb/adguard-home/getting-started/#configure-devices).

## Create local DNS records

DNS rewrites allow devices on your LAN to reach Quollix and its apps using the server's private IP address.

In the AdGuard Home web interface:

- Open **Filters → DNS rewrites**.
- Use **Add DNS rewrite** to create two records for your [base domain]({{< relref "docs/usage/system/settings/base-domain.md" >}}) and its subdomains:
  - `*.<base-domain>` → `<quollix-server-private-ip>`
  - `<base-domain>` → `<quollix-server-private-ip>`

## Limitations

DNS filtering cannot block ads served from the same domain as the content, including some [video ads and sponsored content](https://adguard-dns.io/kb/adguard-home/faq/).

---
title: "Full disk encryption"
aliases:
  - /docs/self-hosting/server-preparations/
  - /docs/self-hosting/deployment/server-preparations/
weight: 40
---

This guide covers Quollix servers running on your own hardware in a [private LAN]({{< relref "deployment-options.md" >}}#3-private-lan).
Choose encrypted LVM during Ubuntu Server installation to protect your data if someone steals the powered-off server.
After each reboot, Ubuntu waits for the disk passphrase before starting Quollix.

{{% alert title="DNS and VPN during startup" color="warning" %}}
Until you unlock the disk, AdGuard and wg-easy on this server are offline.
If AdGuard is your only DNS server, devices on your LAN may lose name resolution.
If wg-easy is your only way into the LAN, you cannot unlock the server from outside the network.
{{% /alert %}}

If your router supports local DNS records and VPN access, consider running both services there so they remain available during reboots.

## Set up remote unlocking

Connect the server to your LAN with an Ethernet cable.
Dropbear lets you connect over SSH from another computer on the LAN while the disk is still encrypted.
Use the server’s early boot IP address so you can connect without DNS.

1. **Install Dropbear** on the encrypted server.

   ```bash
   sudo apt install -y dropbear-initramfs
   ```

2. **Authorize your SSH key** by adding your administration computer’s public key to `/etc/dropbear/initramfs/authorized_keys` on the server.
   Rebuild the early boot environment and record the Dropbear host key fingerprints.

   ```bash
   sudo update-initramfs -u
   for key in /etc/dropbear/initramfs/dropbear_*_host_key; do
     sudo dropbearkey -y -f "$key" | grep Fingerprint
   done
   ```

3. **Test with physical access available** in case the network or SSH configuration needs adjustment.
   Check your router’s DHCP leases for the server’s early boot IP address, which may differ from its usual address.

## Reboot workflow

1. **Connect from your administration computer** while the server waits for the passphrase.
   Replace `<boot-ip>` with the server’s early boot address.
   The host key alias keeps Dropbear’s identity separate from the regular SSH server’s identity.

   ```bash
   ssh -t -o HostKeyAlias=quollix-unlock root@<boot-ip> cryptroot-unlock
   ```

2. **Verify the host key** against the recorded fingerprints before accepting it.
   Enter the disk passphrase when prompted.
3. **Reconnect normally** once Ubuntu finishes booting and check that Quollix is available.

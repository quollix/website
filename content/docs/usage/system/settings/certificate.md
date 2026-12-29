---
title: "Certificate"
aliases:
  - /docs/usage/settings/certificate/
weight: 20
---

{{< ui-location "System" "Settings" "Certificate" >}}

Quollix uses a self-signed TLS certificate by default.
You can keep it for local testing.
For production, generate a Let's Encrypt certificate or upload your own.

## Generate a certificate

Quollix uses a [DNS-01 challenge](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge) to prove you control the domain without exposing your server to the public internet.
The certificate covers the [base domain]({{< relref "base-domain.md" >}}) and its direct subdomains, including apps you install later.

1. **Start the challenge** after setting your base domain in Quollix.
2. **Add the TXT records** at your public DNS provider.
   Create a separate record for each value Quollix displays, all under the same name (for example, `_acme-challenge.example.com`).
3. **Verify the certificate** once Quollix reports success.
   Restart your browser and reopen Quollix to check that the browser trusts the new certificate.

**Renewal is manual.**
Repeat these steps before the certificate expires.
You can enable [email alerts]({{< relref "../alerts.md" >}}) for a reminder 14 days before expiration.

Avoid repeated requests while troubleshooting, as [Let's Encrypt rate limits](https://letsencrypt.org/docs/rate-limits/) may temporarily block issuance.

## Upload a certificate

Upload a PEM file containing the private key and certificate chain.
For a base domain of `example.com`, the certificate should cover both `example.com` and `*.example.com`.
The wildcard alone doesn't cover the base domain.

Uploading replaces the current certificate.
Download the existing certificate first if you need a way to restore it.

## Download certificate

{{% alert title="Private key included" color="warning" %}}
Store the downloaded file securely.
Anyone with the file can impersonate your server for the domains the certificate covers.
{{% /alert %}}

## Default certificate

Resetting removes the current certificate and private key and restores a self-signed certificate.
Browsers and apps may stop trusting the server until you install a trusted certificate again.

## ACME account private key

To use one Let's Encrypt account across multiple Quollix servers, download the ACME account private key from one server and upload it to the others before requesting certificates.
Keep this key secure because it grants control of the account.

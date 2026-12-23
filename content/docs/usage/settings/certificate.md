---
title: "Certificate"
---

{{< ui-location "System" "Settings" "Certificate" >}}

## Generate a certificate

For most installations, the easiest way to get a certificate is to generate one directly in Quollix with Let's Encrypt.
Quollix uses a DNS-01 challenge to verify that you control the domain.

- Pros: no public IP address needed, can be used in a private LAN, also it covers the domains of new apps you install
- Cons: expires after 90 days and must be renewed by hand

{{< alert title="Certificate Issuance Limits" color="warning" >}}
Let's Encrypt limits how many certificates can be issued within a given period.
Avoid generating new certificates unnecessarily, especially while testing or troubleshooting.
If you reach a limit, certificate generation may be unavailable until the limit resets.
See the <a href="https://letsencrypt.org/docs/rate-limits/">Let's Encrypt rate limits documentation</a> for current details.
{{< /alert >}}

You must set the [base domain]({{< relref "base-domain" >}}) to a domain that you own for the setup to work, for example `sample.com`.
Start the challenge and add each value shown by Quollix as a separate TXT record under the same name (`_acme-challenge.sample.com`).
Quollix will handle the rest for you.

In the background, Quollix creates a `certificate.pem` file that contains the key and certificate for `sample.com` and `*.sample.com`.
The latter represents domains such as `forgejo.sample.com`, `vaultwarden.sample.com`, and `quollix.sample.com`.
This certificate is valid for 90 days, so this process must be repeated manually from time to time.

After that, you need to restart the browser so it loads the new certificate.

## Download certificate

{{< alert title="Private key handling" color="warning" >}}
If you download the certificate file, note that it contains the private key.
Anyone with the file could impersonate your Quollix server for the domains covered by the certificate.
Never share it through untrusted channels or with untrusted people.
{{< /alert >}}

## Default certificate

By default, Quollix is available on port 443 via HTTPS using a universal self-signed wildcard certificate.
This default certificate works for all domains or IP addresses through which you access Quollix and any host configured in the Settings.
This option may be sufficient for test deployments or private LAN networks.

Resetting the certificate removes the configured certificate and private key and replaces them with a self-signed certificate.
This is useful for local testing or recovery, but browsers and clients may stop trusting the server until you install a valid certificate again.
For most real-world use cases, a valid, properly signed certificate is recommended.

## ACME account private key

Quollix uses an ACME account private key to identify the Let's Encrypt account that requests certificates.

If you plan to operate multiple Quollix instances for the same domain, download the ACME account private key from one instance and upload it to the other instances before generating Let's Encrypt certificates.
This gives all instances one uniform ACME account key, keeps certificate requests tied to one Let's Encrypt account, and avoids creating unnecessary separate ACME accounts for the same setup.

## Upload a certificate

If you already manage your own certificate, you can upload it to Quollix.
Skip this section if you generated your certificate in Quollix.

The uploaded file must contain the private key and certificate chain.
The certificate should cover both the [base domain]({{< relref "base-domain.md" >}}) and its subdomains, for example `sample.com` and `*.sample.com`.
A wildcard alone does not cover `sample.com`.

Uploading a certificate replaces the currently configured certificate.
Before replacing a production certificate, download the existing certificate file and store it somewhere safe so that you can restore it if the new certificate does not work.

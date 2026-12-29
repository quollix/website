---
title: "Join the App Store"
weight: 10
---

You need an app maintainer account to publish app definitions.
The Quollix maintainer reviews requests manually to prevent spam, impersonation and name squatting.

## Choose an app maintainer name

Choose a name with 3 to 20 lowercase letters (`a-z`) or digits (`0-9`).
Search for it in the [App Store]({{< relref "docs/usage/apps/app-store" >}}) with unofficial apps included.
If another app maintainer already uses that name, choose a different one.

## Request an account

Generate a dedicated Ed25519 key pair for signing app versions.
Replace `<app-maintainer-name>` with your chosen name and set a passphrase when prompted.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/quollix_app_store -C "quollix-app-store:<app-maintainer-name>"
cat ~/.ssh/quollix_app_store.pub
```

Copy only the public key from the `.pub` file into the email draft, complete the remaining fields and send the request.
Quollix uses the public key to [verify signed app versions]({{< relref "docs/self-hosting/threat-model.md#supply-chain-security" >}}).

<button type="button" class="feedback-draft-button" onclick="window.openAppStoreAccountMailDraft()">Open draft</button>

## Activate your account

Once your request is approved, you receive an onboarding token by email.
Download the [Quollix Store Client](https://github.com/quollix/store/releases) (`qsc`) and run these commands from the directory containing the binary.
Replace `<token>` and `<app-maintainer-name>` with your own values.

Set your account password and sign in.

```bash
./qsc onboarding setup-password <token>
./qsc account sign-in <app-maintainer-name>
```

## Configure the client

Point `qsc` to your signing key and create a local folder for your app definitions.

```bash
./qsc onboarding set-private-key ~/.ssh/quollix_app_store
mkdir -p ~/Documents/quollix-apps/definitions
./qsc onboarding set-apps-directory ~/Documents/quollix-apps/definitions
```

Check your account and local configuration.

```bash
./qsc account details
./qsc session show
```

You can now [create your first app]({{< relref "create-your-first-app.md" >}}).

<script>
  const openAppStoreAccountMailDraft = () => {
    const emailAddress = 'contact@quollix.org'
    const subject = 'App Store: App maintainer account request'
    const body = `Hi Quollix team,

I want to request an app maintainer account for the App Store.

App maintainer name: <replace-me>

Email address: <replace-me>

Ed25519 public key: <replace-me>

Why do you want to publish through the App Store?
<replace-me>

Project or organization link, if relevant:
<replace-me>

How can we verify that you are connected to this project or organization, if relevant?
For example: project website, repository profile, official email address, or other public reference.
<replace-me>

I agree to the Public Services Terms.

Public Services Terms:
https://quollix.org/docs/legal/terms/

Privacy Policy:
https://quollix.org/docs/legal/privacy/

I understand that Quollix may send me non-marketing service emails related to my App Store maintainer account.
`

    window.location.href = `mailto:${emailAddress}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
  }

  window.openAppStoreAccountMailDraft = openAppStoreAccountMailDraft
</script>

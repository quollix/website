---
title: "Paperless"
aliases:
  - /docs/usage/apps/installed-apps/paperless/ollama/
  - /docs/usage/installed-apps/paperless/ollama/
  - /docs/usage/installed-apps/paperless/
---

{{< app-info >}}

Paperless organizes your documents and makes scanned files searchable using optical character recognition (OCR).

## Resources

| Resource       | Description                                                                              |
| -------------- | ---------------------------------------------------------------------------------------- |
| Website        | [docs.paperless-ngx.com](https://docs.paperless-ngx.com)                                 |
| Source code    | [github.com/paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) |
| License        | [GPL-3.0](https://github.com/paperless-ngx/paperless-ngx/blob/main/LICENSE)              |
| OIDC client    | Native                                                                                   |
| Business model | Community-maintained open source project.                                                |

## Initial setup

Create a local administrator account when you first open Paperless.

## Single sign-on

Quollix configures [single sign-on]({{< relref "docs/usage/apps/app-sso.md" >}}) automatically.
When users sign in, Paperless synchronizes their Quollix group memberships with existing Paperless groups of the same name.

Before users sign in, set up matching groups in both systems.

1. **Quollix**: Create a [group]({{< relref "docs/usage/identity/groups.md" >}}) such as `users` and add the users who need access.
2. **Paperless**: Open **Users & Groups**, create a group with the same name and assign permissions.

### Sample permissions

This example shows a set of [permissions](https://docs.paperless-ngx.com/permissions/#global-permissions) for trusted users who manage their own documents.
Leave unlisted permissions unchecked and adjust as needed.

| Permission                                 | Access            |
| ------------------------------------------ | ----------------- |
| Document, Tag, Correspondent, DocumentType | All               |
| SavedView, Note, CustomField               | All               |
| StoragePath, PaperlessTask, History        | View              |
| UISettings                                 | Add, Change, View |

{{% alert title="Error loading settings" color="warning" %}}
Users who can sign in but receive a 403 error when loading settings may lack the [UISettings: View permission](https://docs.paperless-ngx.com/permissions/#global-permissions).
{{% /alert %}}

Sign out and sign back in through Quollix to test the setup.

## OCR settings

Open **Settings → Administration → Configuration → OCR Settings** and set **Language** to your document language, for example `eng` (English) or `eng+deu` (English and German).
Using multiple languages takes more CPU time.

| Mode    | When to use it                                                                               |
| ------- | -------------------------------------------------------------------------------------------- |
| `auto`  | For a mix of scans and digital PDFs. Paperless skips OCR if it finds enough embedded text.   |
| `redo`  | To replace a poor OCR text layer produced by your scanner.                                   |
| `force` | If `redo` fails. Converting pages to images can increase file size and make text less sharp. |

For most documents, you can leave the remaining [OCR settings](https://docs.paperless-ngx.com/configuration/#PAPERLESS_OCR_LANGUAGE) at their defaults.

## Document workflow example

One way to integrate Paperless into your daily routine is to combine it with Nextcloud.

1. Scan documents using a mobile scanning app.
2. Sync the scanned documents to [Nextcloud]({{< relref "docs/usage/apps/installed-apps/nextcloud" >}}).
3. Upload them to Paperless from your computer.
4. Let Paperless automatically classify documents using [matching rules or machine learning](https://docs.paperless-ngx.com/usage/#suggestions-and-automatic-matching), for example by assigning tags to invoices.
   Built-in machine learning works without an external language model.

**Tip:** Use Paperless for documents you want to archive, such as invoices, receipts and contracts.
Keep everything else in Nextcloud.

## AI settings

To use an external language model, open **Settings → Administration → Configuration → AI Settings** and configure an [OpenAI-compatible endpoint](https://docs.paperless-ngx.com/configuration/#PAPERLESS_AI_LLM_BACKEND).
Paperless sends document data to the configured provider.

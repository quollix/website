---
title: "Website"
---

These guidelines cover writing and editing the Quollix website.

## Contribution scope

- **Text:** Correct inaccuracies, fill gaps and simplify unclear passages.
- **Structure and layout:** Discuss changes with the Quollix maintainer first.
  Avoid custom HTML, CSS and JavaScript.
- **Media:** Suggest changes to the Quollix maintainer, who handles all media updates.

## Writing guidelines

- **Scope:** Make the purpose of each article clear.
  Add a brief introduction when the title, surrounding context and opening content do not already provide sufficient orientation.
- **Duplication:** Explain each topic in one place. Link to the relevant article instead of repeating explanations elsewhere.
- **Tone:** Use concise, factual language.
  Avoid marketing claims and describe relevant limitations, tradeoffs and project status clearly.
- **Headings:** Use sentence case, for example "Editing users".
- **Capitalization:** Use lowercase for generic features such as the backup server.
  Preserve the capitalization of names such as Quollix, App Store, Quollix Store Client, OIDC and Docker Compose.
- **Lists:** Start each item with a short **bold summary** when it helps readers scan the list.
- **Markdown:** Put each sentence on its own source line to make changes easier to review.
- **URLs:** When a page moves, update internal links and keep the old path in the page's Hugo `aliases`.

## Terminology

The following guidelines define the preferred wording for Quollix documentation.
When a term needs clarification, link to the [glossary]({{< relref "docs/project/glossary.md" >}}).

- **People**: Use "administrator" instead of "admin" or "hoster".
  Add "Quollix" only when needed for clarity.
  Distinguish between an "app maintainer" and the "Quollix maintainer".
- **Servers**: Use "server" or "Quollix server" instead of "node" or "instance".
- **Apps**: Use "app" for an application and "app definition" for its Docker Compose YAML file.
  Use "service" for a Compose entry and "container" for a running or stopped instance.
- **OIDC**: Use "OIDC client" and "OIDC provider" when describing sign-in roles.
- **Sign-in**: Use "sign in" as a verb and "sign-in" as a noun or adjective.
  Avoid "login" and "log in".
- **Updates**: Use "update" unless referring to third-party software that uses "upgrade".
- **Navigation**: Separate menu items with a right arrow (`Apps → SSO`).

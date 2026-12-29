---
title: "WordPress"
aliases:
  - /docs/usage/installed-apps/wordpress/
---

{{< app-info >}}

WordPress lets you create and publish websites and blogs.

## Resources

| Resource       | Description                                                                              |
| -------------- | ---------------------------------------------------------------------------------------- |
| Website        | [wordpress.org](https://wordpress.org)                                                   |
| Source code    | [github.com/WordPress/wordpress-develop](https://github.com/WordPress/wordpress-develop) |
| License        | [GPL-2.0-or-later](https://wordpress.org/about/license/)                                 |
| OIDC client    | Community plugin                                                                         |
| Business model | Open source with paid hosting, plugins and themes available.                             |

## Initial setup

Create an administrator account when you first open WordPress.
You can return to the dashboard at `https://wordpress.<base-domain>/wp-admin`.

## Public access

To let visitors view the site without signing in to Quollix, set the WordPress [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}) to **Public**.

## Single sign-on

The official WordPress app uses local WordPress accounts for administrators and editors.
Quollix does not configure single sign-on for WordPress.

## PHP version and updates

Updating the WordPress app can also change the PHP version.
Some plugins or themes may require updates or migrations to work with the new version.

To check the installed version, open **Tools → Site Health → Info → Server → PHP version** in the WordPress dashboard.

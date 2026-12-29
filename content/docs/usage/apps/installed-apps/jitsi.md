---
title: "Jitsi"
aliases:
  - /docs/usage/installed-apps/jitsi/
---

{{< app-info >}}

Jitsi lets you host video meetings directly in the browser.

## Resources

| Resource       | Description                                                           |
| -------------- | --------------------------------------------------------------------- |
| Website        | [jitsi.org](https://jitsi.org/jitsi-meet/)                            |
| Source code    | [github.com/jitsi/jitsi-meet](https://github.com/jitsi/jitsi-meet)    |
| License        | [Apache-2.0](https://github.com/jitsi/jitsi-meet/blob/master/LICENSE) |
| Business model | Open source with commercial hosting available.                        |

{{% alert title="Network prerequisite" color="warning" %}}
Meeting participants must be able to reach your server on **UDP port 10000**.
If the port is blocked, audio and video may fail even when participants can join a meeting.
{{% /alert %}}

## Access control

Jitsi does not require authentication by default.
Anyone who can access Jitsi can create and join meetings.

Use the [access policy]({{< relref "docs/usage/apps/installed-apps#access-policies" >}}) to restrict access.
With **Public** access, anyone who can reach Jitsi can participate without signing in.

## Troubleshooting

### Disconnected when joining a meeting on a LAN

In Chromium-based browsers, selecting **Join meeting** may show the following error:

> You have been disconnected. You may want to check your network connection.

Open the site permissions next to the address bar and allow **Local network** access.

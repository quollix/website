---
title: "Troubleshooting"
---

{{< details "How do I reset a forgotten Quollix password?" >}}
Ask an administrator for a [password reset link]({{< relref "docs/usage/identity/users.md#inviting-users-and-password-reset" >}}).

If you're the only administrator, you can reset your password in the Quollix database.
This preserves your account and leaves existing sessions active.

**1. Generate a password hash**

On a trusted Ubuntu machine, install `htpasswd` and enter your new password twice when prompted.

```bash
sudo apt install apache2-utils
htpasswd -nBC 10 '' | cut -d: -f2
```

Copy the entire hash, including the leading `$`.
Keep the hash private.

**2. Open PostgreSQL**

Run this command on the Docker host.

```bash
sudo docker exec -it quollix_postgres_postgres psql -n -U postgres -d application
```

**3. Reset your password**

At the `psql` prompt, replace `<hash>` with the complete hash and `<username>` with your Quollix admin username.
Keep the single quotes around both values.

```sql
UPDATE users SET hashed_password = '<hash>' WHERE username = '<username>';
```

Check that PostgreSQL reports `UPDATE 1`.
Exit with `\q` and sign in with your new password.
{{< /details >}}

{{< details "What should I do if an app stops working after an update?" >}}
1. **Record the affected version** and save relevant logs before restoring the app.
2. **Restore the last working version** from a [pre-update backup]({{< relref "docs/usage/apps/backups.md" >}}) if available.
   Restoring overwrites the app's current data, including changes made since the backup.
3. **Check the [maintenance policy]({{< relref "docs/usage/apps/maintenance.md" >}}) after restoring.**
   The backup includes the automatic update setting, so Quollix could install the same update again during daily maintenance.
   Keep automatic updates off until the issue is resolved.
4. **Report the issue** through [Feedback]({{< relref "docs/contact/feedback.md" >}}) for official apps or contact the third-party maintainer.
   Include the app name, the last working version, the affected version, and relevant logs.
{{< /details >}}

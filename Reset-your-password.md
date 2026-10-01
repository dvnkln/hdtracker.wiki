Forgot your password – or your username? Run this on the server hdtracker is running on:

```bash
docker exec hdtracker node reset-password.js
```

It sets a new temporary password, logs out all devices and shows you what to log in with:

```text
Password reset – all devices of this account were logged out.

  Username:           yourname
  Temporary password: FhFWyIVsrat1zKh8

Log in and choose your own password under Settings → Account.
```

The app does not need a restart. After logging in, change the password under **Settings → Account**.

## Good to know

- `hdtracker` in the command is the container name (`container_name` in your `docker-compose.yml`).
- The command needs access to the server, so nobody can reset your password from the web.
- No shell on the server, only a web interface like Portainer? Open the container's console there and run `node reset-password.js`.
- Available from version 0.3.0.

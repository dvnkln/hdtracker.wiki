## HTTPS

HTTPS is recommended in general – also when you only use hdtracker at home. Without it, your password and login travel unencrypted through your network (see [[Privacy and security]]), and browsers do not install hdtracker as an app.

hdtracker itself speaks plain HTTP and expects a **reverse proxy** in front of it for HTTPS – for example [Nginx Proxy Manager](https://nginxproxymanager.com), [Caddy](https://caddyserver.com) or [Traefik](https://traefik.io).

1. Point the proxy at the container (`http://<server>:3000`).
2. Put the HTTPS address into `ORIGIN` in your `.env`, e.g. `ORIGIN=https://tracker.example.com`.
3. Restart: `docker compose up -d`.

### Several addresses

If you open hdtracker under more than one address (for example at home via IP and on the road via your domain), list all of them, comma-separated. The first one is the main address:

```env
ORIGIN=https://tracker.example.com,http://192.168.1.50:3000
```

If the address in the browser is not in this list, logging in and every form fail with a 403 error.

## Installing as an app

hdtracker can be added to your home screen and then opens full screen with its own icon.

- **Android (Chrome, Edge):** menu → _Install app_ / _Add to Home screen_
- **iPhone, iPad (Safari):** _Share_ → _Add to Home Screen_
- **Computer (Chrome, Edge):** install icon in the address bar

Browsers only install web apps from **HTTPS** addresses. On plain `http://` Safari still adds hdtracker to the home screen; Chrome only creates a bookmark.

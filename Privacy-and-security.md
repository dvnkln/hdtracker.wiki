What hdtracker sends where, what stays on your server, and how your data is stored.

## In short

- Your library, your progress and your account live in one database file on **your** server. hdtracker has no cloud, no accounts at a third party, no statistics and no tracking.
- To show titles, posters and release dates, hdtracker asks public databases (TMDB, IGDB, AniList, Wikidata). They learn **which titles** are looked up – never who you are in hdtracker, what status you gave a title or what you have watched.
- Your browser only ever talks to your own hdtracker. Posters and other images are fetched by the server and passed on.
- Nothing else is contacted: no update check, no fonts or scripts from other servers.
- The one exception you can switch on yourself: [notifications](#notifications).
  - To your own devices they travel through the push service of your browser's maker, which cannot read them.
  - If you add Pushover, ntfy or a webhook as a target, that service receives them in readable form.

## Who the server talks to

These are all outgoing connections of the hdtracker server. Each one uses HTTPS.

| Address | Used for | What is sent |
| --- | --- | --- |
| `api.themoviedb.org` | Movies and series: search, details, episodes, release dates, where to watch. Anime: episode titles and where to watch (see below) | Search text or the ID of a title, your content language, your TMDB token |
| `id.twitch.tv` | Signing in to IGDB (IGDB belongs to Twitch) | Your IGDB client ID and secret |
| `api.igdb.com` | Games: search, details, release dates | Search text or the ID of a title, your IGDB client ID and a sign-in token |
| `graphql.anilist.co` | Anime: search, details, episodes, release dates | Search text or the ID of a title (no key, no account) |
| `www.wikidata.org`, `query.wikidata.org` | Direct links to a title on Netflix, Disney+, Prime Video and Apple TV (detail page of movies, series and anime). Asked at most once a month per title, and only for titles with streaming offers | The Wikidata ID of the title (in the background: the IDs of up to 100 titles in one request) |
| `github.com`, `release-assets.githubusercontent.com` | The list that says which TMDB season belongs to an anime ([anibridge-mappings](https://github.com/anibridge/anibridge-mappings), a community project, MIT licence). The whole list is downloaded at most once a week | Nothing about you or your library – it is a plain file download, the same for everyone |
| `image.tmdb.org`, `images.igdb.com`, `s4.anilist.co` | Posters, episode images, backdrops and logos of streaming services | Which image is requested – nothing else, no key |

When this happens:

- **When you search** – your search text goes to the database of that area.
- **When you open the page of a title that is not in your library** – the ID of that title. Pages of titles in your library come from your own server.
- **After an import** – the IDs of the imported titles, to load posters, descriptions and dates.
- **Every night** (task _Refresh metadata_, Settings → Maintenance) – the IDs of the titles in your library, to keep their details, release dates and images up to date, so their pages open without waiting.
  - Not every title is asked for every night: watched movies and anime and completed games once a week, dropped titles once a month, everything else nightly.
  - Hidden areas are skipped.
  - You can change the schedule or switch the task off.
- **Right after you add or import a title** – the same for that title.

hdtracker asks sparingly: one request per title and service, one after the other with a short pause, and it waits when a service asks to slow down.

The API keys in your `.env` file are your own. They are only sent to the service they belong to.

## Notifications

Off by default. If you switch them on (Settings → Notifications), hdtracker tells you when something from your library is released. Where the messages go is up to you – see [[Notifications]]. If you do not switch them on, none of the services below is ever contacted.

Who can read the content of a message depends on the target:

| Target | Who can read the content |
| --- | --- |
| [Your own devices](#your-own-devices) | Only your server and your device |
| [Pushover](#pushover) | Pushover |
| [ntfy](#ntfy), public service ntfy.sh | ntfy.sh, and anyone who knows the name of your topic. According to ntfy, messages are also published to Google's notification service |
| [ntfy](#ntfy), a server of your own | That server |
| [Webhook](#webhook) | Whoever runs the address you entered |

> **How to read the sections below.** _What hdtracker sends_ is what the app does – you can check it in the source code. _What the service states_ are the service's own words, read on 6 October 2026. hdtracker cannot check them; the linked pages have the current wording.

### Your own devices

Push messages straight from the app, without any extra app or account.

**How it works**

1. Your browser registers with the push service of its maker and gives hdtracker an address there.
2. To notify you, your server sends the message to that address.
3. The push service passes it on to your device.

| Browser | Push service |
| --- | --- |
| Chrome and most Android browsers | Google, `fcm.googleapis.com` |
| Firefox | Mozilla, `updates.push.services.mozilla.com` |
| Safari, installed apps on iPhone and iPad | Apple, `web.push.apple.com` |
| Edge on Windows | Microsoft, `*.notify.windows.com` |

hdtracker only accepts addresses at these services.

**What the push service cannot see**

- The content. It is encrypted with keys that only your browser has. The standard for this ([RFC 8291](https://www.rfc-editor.org/rfc/rfc8291.html)) is built so that the push service can pass a message on but can neither read nor change it.

**What the push service does learn**

- That your server sent a message to that device, when, and how large it was.
- The public key of your installation – the same for all your devices.
- A contact address. For every installation this is the project page `https://github.com/dvnkln/hdtracker`, not the address of your server.

**The picture**

- The large picture of a notification (the poster of the title, or several posters side by side) is loaded by your device from **your** hdtracker, not from the push service.
- A notification appears without the app being open. Such a picture therefore has an address with a signature, which opens exactly this one picture without a login.
- Addresses of combined pictures stop working after a week.

**Stored in hdtracker**

- Your devices, with their address and keys, in the database.
- Removing a device in the settings, or switching notifications off in the browser, ends it. A device the push service no longer knows is removed automatically.

### Pushover

Address: `api.pushover.net`

**What hdtracker sends**

- Title, text and the link to your hdtracker
- The picture, if _Attach the picture_ is on
- Your application token and your user key
- The names of your devices, if you limited the target to some of them

Nothing of it is encrypted beyond the HTTPS connection. **Pushover can read all of it.**

**What Pushover states**

- Messages are stored on its servers in plain text until your devices have fetched them.
- What is not fetched is deleted after 21 days, pictures after 3 days.
- For its iPhone and Android apps, Pushover encrypts a message with a key of the device before sending it through Apple's and Google's notification servers.

Sources: [Are messages/notifications encrypted?](https://support.pushover.net/i46-are-messages-notifications-encrypted) · [Notification storage and delivery](https://support.pushover.net/i39-notification-storage-and-delivery)

**Not used by hdtracker**

- Pushover offers [end-to-end encryption](https://pushover.net/api#e2ee) with a key of your own. According to Pushover it covers title, text and link and hides them from Pushover's servers as well. hdtracker does not support it.

**Stored in hdtracker**

- Token and user key, in the database. They are never shown again in the app.

### ntfy

Address: `ntfy.sh`, or the server you entered

**What hdtracker sends**

- Title, text and the link to your hdtracker, to the topic you entered
- The picture, if _Attach the picture_ is on
- Your access token, if you entered one

Nothing of it is encrypted beyond the connection – and the connection only if the server address starts with `https://`. **The server can read all of it.**

The icon is not sent. The ntfy app loads it from the address in the message: your hdtracker, or the icon address you entered.

**What ntfy states about the public service ntfy.sh**

- Messages are kept on its servers for 12 hours, attachments for 3 hours.
- All messages are also published to Google's Firebase Cloud Messaging, which delivers notifications to the Android app from the Play Store and to the iPhone app. In ntfy's words: “Message metadata and content may be transmitted through Google's FCM infrastructure”.
- “Everyone can read and write to any topic.” Whoever knows or guesses the name of your topic can read your messages and send you some.

Sources: [Privacy policy](https://docs.ntfy.sh/privacy/) · [Is Firebase used?](https://docs.ntfy.sh/faq/#is-firebase-used) · [Access control](https://docs.ntfy.sh/config/#access-control)

**From our own test on ntfy.sh**

- The uploaded picture could be downloaded without logging in by anyone who has its address. The address is part of the message.

**With an ntfy server of your own**

What is kept, who may use a topic and whether anything is passed on is then your configuration. According to the ntfy documentation:

- Firebase is not used, unless you build your own Android app.
- Topics are open to everyone who can reach the server, unless you set up access control.
- If you set `upstream-base-url` for instant notifications on iPhones, your server sends ntfy.sh, for every message, the ID of the message and a checksum of the topic address – not the content.

Sources: [Firebase](https://docs.ntfy.sh/config/#firebase-fcm) · [Access control](https://docs.ntfy.sh/config/#access-control) · [iOS instant notifications](https://docs.ntfy.sh/config/#ios-instant-notifications)

**Stored in hdtracker**

- The access token, in the database. It is never shown again in the app.

### Webhook

Address: the one you entered

**What hdtracker sends**

- Exactly the content you wrote, with the placeholders filled in
- The header, if you set one

It goes to that address and nowhere else. Whether it is encrypted on the way depends on the address (`https://` or `http://`).

**What happens to it there**

- What the receiving service does with the message, and whether it passes it on, is up to that service.
- Apprise, for example, forwards the message to every service you configured there. Each of them then receives it.

**Stored in hdtracker**

- The header, in the database. It is never shown again in the app.

## What your browser loads

Nothing from other servers. Pages, scripts, styles, fonts, icons **and all images** come from your own hdtracker.

Posters and other images are fetched by the server from the image servers listed above the first time they are needed, stored in `/data/images` and passed on to your browser. The image servers therefore only see your server, never the devices you use hdtracker on.

How long a copy is kept follows the rules of the data sources (TMDB allows six months at most):

- A copy is loaded again after about five months, and never used beyond that limit.
- Posters of the titles in your library are kept ready by the nightly refresh. A new poster is picked up the same night.
- Other images (search results, similar titles, episode images) are deleted when nobody needed them for 30 days, and simply loaded again the next time.
- The task _Clean up images_ (Settings → Maintenance) does this. It cannot be switched off.

hdtracker also tells the browser to refuse anything from elsewhere – images, scripts, fonts, connections – so this cannot change by accident (up to version 0.5.0 this covered images only). Other websites cannot embed hdtracker in a frame either.

Links to other websites (TMDB, JustWatch, a streaming service, GitHub) are only opened when you click them, and without telling the other site where you came from.

## What never leaves your server

- Your username and password
- The status of a title (planned, watching, completed, …) and when you changed it
- Which episodes you have watched
- Your settings
- Any kind of usage statistics, error reports or "phone home" – hdtracker has none

## What the services can see

To be clear about the limits: the databases see your server's IP address and what it asks for.

- They see your **search texts** and the **titles you open** (including which images are loaded for them).
- Because of the nightly refresh, they could work out **which titles are in your library** – but not your status, your progress or your account.
- TMDB and IGDB can link these requests to the API key you registered with them. AniList and Wikidata are used without a key.
- **Anime and TMDB:** AniList has no episode titles and no streaming offers per region, so hdtracker asks TMDB for the show an anime belongs to. TMDB therefore also sees which anime you look at or have in your library.
  - If you do not want that, switch off _Episode titles for anime_ under Settings → Server. hdtracker then neither downloads the list from GitHub nor asks TMDB about anime.

If that matters to you, you can switch off the nightly refresh; release dates on the dashboard are then only updated when you run the task yourself.

## How your data is stored

**On your server**

| What | Where and how |
| --- | --- |
| **Database** | One SQLite file, `/data/hdtracker.db`, inside the Docker volume. It is **not encrypted** – anyone with access to the server or the volume can read your library. The same goes for [backups](Backups-and-restore) in `/data/backups` and for backup files you download. |
| **Password** | Only as a salted hash (scrypt), never in plain text. If you forget it, it cannot be read out, only [reset](Reset-your-password). |
| **Images** | Copies of posters and other images in `/data/images`. They contain nothing personal and can be deleted at any time. |
| **Secrets** | `SECRET` and your API keys are in the `.env` file on your server. Keep that file private. |

**In your browser**

| What | Details |
| --- | --- |
| **Login cookie** | A random token, valid for 30 days and renewed while you use the app. Scripts cannot read it. |
| **Theme cookie** | The name of the theme last used on this device, so the login page can show it. |
| **Last search area** | Which area you searched in last. |
| **App files** | When installed as an app: a copy of the app's own files (not your data), to start faster. |

**Protection of your login**

- **Stolen database:** the database only keeps a fingerprint of the login token, so a stolen database or backup does not let anyone log in as you.
- **Other devices:** _Log out other devices_ (Settings → Account) ends all other logins.
- **Wrong passwords:** after 5 wrong passwords, logins from that address are blocked for a minute, after the next 5 for five minutes, then for 15 minutes each time.
- **Behind a reverse proxy:** confirm the proxy under Settings → Server so hdtracker can tell visitors apart – see [[HTTPS and installing as an app]]. A key created for that is stored in the database and only shown to the admin.
- **Forms** are only accepted from the address(es) you set as `ORIGIN`, so another website cannot change your library behind your back.

**The log**

Every wrong password and every block is written to the container log with the address it came from – never the password or the user name that was typed:

```text
Login failed: wrong password from 203.0.113.7
Login blocked: 203.0.113.7 for 5 min after 5 wrong passwords
```

Tools like fail2ban can read these lines; `docker logs hdtracker` shows them.

## Use HTTPS

**Also inside your home network.** Over plain `http://`, your password and login cookie travel unencrypted, and anyone on the same network (other devices, guests, a compromised gadget) could read them.

hdtracker itself speaks plain HTTP, so put a reverse proxy in front of it. Common self-hosted ones:

- [Nginx Proxy Manager](https://nginxproxymanager.com) – set up in the browser, good for beginners
- [Caddy](https://caddyserver.com) – a short config file, certificates are handled automatically
- [Traefik](https://traefik.io) – configured through Docker labels

How to connect hdtracker to a proxy: [HTTPS and installing as an app](HTTPS-and-installing-as-an-app).

## Firewall / allow list

If you restrict outgoing connections, these are the addresses the hdtracker **server** needs, all on port 443. Your **browser** only needs to reach your hdtracker.

| Address | Needed for | From version |
| --- | --- | --- |
| `api.themoviedb.org` | Movies and series; episode titles of anime | |
| `id.twitch.tv`, `api.igdb.com` | Games | |
| `graphql.anilist.co` | Anime | |
| `image.tmdb.org`, `images.igdb.com`, `s4.anilist.co` | Posters and other images | 0.4.0 (before that the browser loaded them itself) |
| `www.wikidata.org` | Direct links to streaming services | |
| `query.wikidata.org` | The same for many titles at once. Without it, the links are looked up one by one at `www.wikidata.org` | 0.6.0 |
| `github.com`, `release-assets.githubusercontent.com` | Episode titles of anime. Without them everything else keeps working | 0.6.0 |
| `fcm.googleapis.com`, `updates.push.services.mozilla.com`, `web.push.apple.com`, `*.notify.windows.com` | Notifications to your own devices – only if switched on | 0.7.0 |
| `api.pushover.net` | Only if you add a Pushover target | 0.7.0 |
| `ntfy.sh`, or your own ntfy server | Only if you add an ntfy target | 0.7.0 |
| The addresses of your webhooks | Only if you add a webhook target | 0.7.0 |

What happens when something is blocked:

- Your library, statuses and watched episodes keep working.
- Search, detail pages and the refresh of release dates stop working for the blocked service.
- Blocked image servers only mean missing posters.

## Check it yourself

hdtracker is open source.

- Requests to the databases: [`src/lib/server/providers`](https://github.com/dvnkln/hdtracker/tree/main/src/lib/server/providers)
- Images: [`src/lib/server/images.ts`](https://github.com/dvnkln/hdtracker/blob/main/src/lib/server/images.ts)
- Notifications: [`src/lib/server/push.ts`](https://github.com/dvnkln/hdtracker/blob/main/src/lib/server/push.ts) and [`src/lib/server/channels`](https://github.com/dvnkln/hdtracker/tree/main/src/lib/server/channels)
- In your browser, the network tab of the developer tools shows what is loaded from where.

What hdtracker sends where, what stays on your server, and how your data is stored.

## In short

- Your library, your progress and your account live in one database file on **your** server. hdtracker has no cloud, no accounts at a third party, no statistics and no tracking.
- To show titles, posters and release dates, hdtracker asks public databases (TMDB, IGDB, AniList, Wikidata). They learn **which titles** are looked up – never who you are in hdtracker, what status you gave a title or what you have watched.
- Your browser only ever talks to your own hdtracker. Posters and other images are fetched by the server and passed on.
- Nothing else is contacted: no update check, no fonts or scripts from other servers. The one exception you can switch on yourself: [push notifications](#push-notifications), which travel through the push service of your browser's maker.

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
- **Every night** (task _Refresh metadata_, Settings → Maintenance) – the IDs of the titles in your library, to keep their details, release dates and images up to date and ready, so their pages open without waiting. Not every title is asked for every night: watched movies and anime and completed games once a week, dropped titles once a month, everything else nightly. Hidden areas are skipped; you can change the schedule or switch the task off.
- **Right after you add or import a title** – the same for that title.

hdtracker asks sparingly: one request per title and service, one after the other with a short pause, and it waits when a service asks to slow down.

The API keys in your `.env` file are your own. They are only sent to the service they belong to.

## Push notifications

Off by default. If you switch them on (Settings → Notifications), hdtracker tells your devices when something from your library is released – without any extra app. This is how it works, and who sees what:

- Your browser registers with the push service of its maker and gives hdtracker an address there: Google for Chrome and most Android browsers (`fcm.googleapis.com`), Mozilla for Firefox (`updates.push.services.mozilla.com`), Apple for Safari and installed apps on iPhone and iPad (`web.push.apple.com`), Microsoft for Edge on Windows (`*.notify.windows.com`). hdtracker only accepts addresses at these services.
- To notify you, your server sends the message to that address. The message is **encrypted for your device**: the push service passes it on but cannot read it. What it does see: that your server sent something to that device, when, and how large it was.
- The large picture of a notification (the poster of the title, or several posters side by side) is loaded by your device from **your** hdtracker, not from the push service. Because a notification appears without the app being open, such a picture has an address with a signature that opens exactly this one picture without a login; addresses of combined pictures stop working after a week.
- Your devices are stored in the database with their address and keys. Removing a device there, or switching notifications off in the browser, ends it; a device the push service no longer knows is removed automatically.

If you do not switch notifications on, none of these services is ever contacted.

Besides your own devices, notifications can go to two further kinds of targets you set up yourself ([[Notifications]]):

- **Pushover** (`api.pushover.net`): unlike the push messages above, these are **not** hidden from the service – Pushover receives title, text, the link to your hdtracker and the picture in readable form, together with your Pushover application token and user key. Both keys are stored in the database and never shown again in the app.
- **ntfy** (`ntfy.sh` or the server you entered): receives title, text, the link to your hdtracker and the picture in readable form. On ntfy.sh a topic is open to anyone who knows its name, and the picture is kept there for 3 hours. The icon is not sent: the ntfy app on your phone loads it from the address in the message (your hdtracker, or the address you entered). An optional access token is stored in the database and never shown again.
- **Webhook:** hdtracker sends the content you wrote to the address you entered – nowhere else. What that service learns is up to what you put into the content. An optional header (for a key) is stored in the database and never shown again.

Messages contain an address that points back to your hdtracker (to open the title) and, for pictures, a signed address as described above. Without any such target, neither service is contacted.

## What your browser loads

Nothing from other servers. Pages, scripts, styles, fonts, icons **and all images** come from your own hdtracker.

Posters and other images are fetched by the server from the image servers listed above the first time they are needed, stored in `/data/images` and passed on to your browser. The image servers therefore only see your server, never the devices you use hdtracker on.

How long a copy is kept follows the rules of the data sources (TMDB allows six months at most): a copy is loaded again after about five months, and never used beyond that limit. Posters of the titles in your library are kept ready by the nightly refresh; a new poster is picked up the same night. Other images (search results, similar titles, episode images) are deleted when nobody needed them for 30 days and simply loaded again the next time. The task _Clean up images_ (Settings → Maintenance) does this; it cannot be switched off.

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
- **Anime and TMDB:** AniList has no episode titles and no streaming offers per region, so hdtracker asks TMDB for the show an anime belongs to. TMDB therefore also sees which anime you look at or have in your library. If you do not want that, switch off _Episode titles for anime_ under Settings → Server: hdtracker then neither downloads the list from GitHub nor asks TMDB about anime.

If that matters to you, you can switch off the nightly refresh; release dates on the dashboard are then only updated when you run the task yourself.

## How your data is stored

- **Images:** copies of posters and other images in `/data/images`. They contain nothing personal and can be deleted at any time.
- **Database:** one SQLite file, `/data/hdtracker.db`, inside the Docker volume. It is not encrypted – anyone with access to the server or the volume can read your library. The same goes for [backups](Backups-and-restore) in `/data/backups` and for backup files you download.
- **Password:** stored only as a salted hash (scrypt), never in plain text. If you forget it, it cannot be read out, only [reset](Reset-your-password).
- **Staying logged in:** a cookie with a random token, valid for 30 days and renewed while you use the app. The cookie cannot be read by scripts. The database only keeps a fingerprint of the token, so a stolen database or backup does not let anyone log in as you. _Log out other devices_ (Settings → Account) ends all other logins.
- **Login protection:** after 5 wrong passwords, logins from that address are blocked for a minute, after the next 5 for five minutes, then for 15 minutes each time. Behind a reverse proxy, confirm the proxy under Settings → Server so hdtracker can tell visitors apart – see [[HTTPS and installing as an app]]. A key created for that is stored in the database and only shown to the admin.
- **Log:** every wrong password and every block is written to the container log with the address it came from (`Login failed: wrong password from 203.0.113.7`, `Login blocked: 203.0.113.7 for 5 min after 5 wrong passwords`) – never the password or the user name that was typed. Tools like fail2ban can read these lines; `docker logs hdtracker` shows them.
- **Forms** are only accepted from the address(es) you set as `ORIGIN`, so another website cannot change your library behind your back.
- **In your browser:** besides the login cookie, hdtracker keeps a second cookie with the name of the theme last used on this device (so the login page can show it), and remembers which area you searched in last. When installed as an app, it keeps a copy of the app's own files (not your data) to start faster.
- **Secrets:** `SECRET` and your API keys are in the `.env` file on your server. Keep that file private.

**Use HTTPS – also inside your home network.** Over plain `http://`, your password and login cookie travel unencrypted, and anyone on the same network (other devices, guests, a compromised gadget) could read them. hdtracker itself speaks plain HTTP, so put a reverse proxy in front of it. Common self-hosted ones:

- [Nginx Proxy Manager](https://nginxproxymanager.com) – set up in the browser, good for beginners
- [Caddy](https://caddyserver.com) – a short config file, certificates are handled automatically
- [Traefik](https://traefik.io) – configured through Docker labels

How to connect hdtracker to a proxy: [HTTPS and installing as an app](HTTPS-and-installing-as-an-app).

## Firewall / allow list

If you restrict outgoing connections, these are the addresses hdtracker needs (all on port 443). This applies from version 0.4.0; up to 0.3.0 the browser loaded images from the three image servers itself:

| From | To |
| --- | --- |
| Server | `api.themoviedb.org`, `id.twitch.tv`, `api.igdb.com`, `graphql.anilist.co`, `www.wikidata.org`, `image.tmdb.org`, `images.igdb.com`, `s4.anilist.co`; with push notifications switched on (from version 0.7.0) the push services of your browsers: `fcm.googleapis.com`, `updates.push.services.mozilla.com`, `web.push.apple.com`, `*.notify.windows.com`; `api.pushover.net` if you add a Pushover target, `ntfy.sh` (or your own server) if you add an ntfy target, and the addresses of your own webhooks; from version 0.6.0 also `query.wikidata.org` (without it, direct links are looked up one by one at `www.wikidata.org`) and `github.com` and `release-assets.githubusercontent.com` (only for episode titles of anime – without them everything else keeps working) |
| Your browser | only your hdtracker |

Without them, your library, statuses and watched episodes keep working. Search, detail pages and the refresh of release dates stop working for the blocked service; blocked image servers only mean missing posters.

## Check it yourself

hdtracker is open source. All requests to other servers are made in [`src/lib/server/providers`](https://github.com/dvnkln/hdtracker/tree/main/src/lib/server/providers); the images are fetched in [`src/lib/server/images.ts`](https://github.com/dvnkln/hdtracker/blob/main/src/lib/server/images.ts). In your browser, the network tab of the developer tools shows what is loaded from where.

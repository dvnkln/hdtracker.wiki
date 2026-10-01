What hdtracker sends where, what stays on your server, and how your data is stored.

## In short

- Your library, your progress and your account live in one database file on **your** server. hdtracker has no cloud, no accounts at a third party, no statistics and no tracking.
- To show titles, posters and release dates, hdtracker asks public databases (TMDB, IGDB, AniList, Wikidata). They learn **which titles** are looked up – never who you are in hdtracker, what status you gave a title or what you have watched.
- Your browser loads poster images directly from the image servers of these databases.
- Nothing else is contacted: no update check, no fonts or scripts from other servers.

## Who the server talks to

These are all outgoing connections of the hdtracker server. Each one uses HTTPS.

| Address | Used for | What is sent |
| --- | --- | --- |
| `api.themoviedb.org` | Movies and series: search, details, episodes, release dates, where to watch | Search text or the ID of a title, your content language, your TMDB token |
| `id.twitch.tv` | Signing in to IGDB (IGDB belongs to Twitch) | Your IGDB client ID and secret |
| `api.igdb.com` | Games: search, details, release dates | Search text or the ID of a title, your IGDB client ID and a sign-in token |
| `graphql.anilist.co` | Anime: search, details, episodes, release dates | Search text or the ID of a title (no key, no account) |
| `www.wikidata.org` | Direct links to a title on Netflix, Disney+, Prime Video and Apple TV (detail page of movies and series) | The Wikidata ID of the title |

When this happens:

- **When you search** – your search text goes to the database of that area.
- **When you open a detail or episode page, or add a title** – the ID of that title.
- **After an import** – the IDs of the imported titles, to load posters, descriptions and dates.
- **Every night** (task _Refresh metadata_, Settings → Maintenance) – the IDs of the titles in your library, to keep release dates up to date. Dropped titles and hidden areas are skipped; you can change the schedule or switch the task off.

The API keys in your `.env` file are your own. They are only sent to the service they belong to.

## What your browser loads

Posters, episode images and logos of streaming services are loaded by your browser directly from:

- `image.tmdb.org` (movies, series, streaming logos)
- `images.igdb.com` (games)
- `s4.anilist.co` (anime)

These servers see your IP address and which image is requested, like any website you visit. hdtracker tells the browser not to say which page the request came from (no referrer), so the address of your hdtracker stays private.

Right after an [import from Yamtrack](Import-from-Yamtrack), posters are loaded for a short while from the image address in the export file, until hdtracker has fetched its own data.

Links to other websites (TMDB, JustWatch, a streaming service, GitHub) are only opened when you click them, and also without a referrer.

Everything else – scripts, styles, fonts, icons – comes from your own server.

## What never leaves your server

- Your username and password
- The status of a title (planned, watching, completed, …) and when you changed it
- Which episodes you have watched
- Your settings
- Any kind of usage statistics, error reports or "phone home" – hdtracker has none

## What the services can see

To be clear about the limits: the databases see your server's IP address and what it asks for.

- They see your **search texts** and the **titles you open**.
- Because of the nightly refresh, they could work out **which titles are in your library** – but not your status, your progress or your account.
- TMDB and IGDB can link these requests to the API key you registered with them. AniList and Wikidata are used without a key.

If that matters to you, you can switch off the nightly refresh; release dates on the dashboard are then only updated when you run the task yourself.

## How your data is stored

- **Database:** one SQLite file, `/data/hdtracker.db`, inside the Docker volume. It is not encrypted – anyone with access to the server or the volume can read your library. The same goes for [backups](Backups-and-restore) in `/data/backups` and for backup files you download.
- **Password:** stored only as a salted hash (scrypt), never in plain text. If you forget it, it cannot be read out, only [reset](Reset-your-password).
- **Staying logged in:** a cookie with a random token, valid for 30 days and renewed while you use the app. The cookie cannot be read by scripts. The database only keeps a fingerprint of the token, so a stolen database or backup does not let anyone log in as you. _Log out other devices_ (Settings → Account) ends all other logins.
- **Login protection:** after 5 wrong passwords, logins from that address are blocked for a minute.
- **Forms** are only accepted from the address(es) you set as `ORIGIN`, so another website cannot change your library behind your back.
- **In your browser:** besides the login cookie, hdtracker only remembers which area you searched in last. When installed as an app, it keeps a copy of the app's own files (not your data) to start faster.
- **Secrets:** `SECRET` and your API keys are in the `.env` file on your server. Keep that file private.

**Use HTTPS – also inside your home network.** Over plain `http://`, your password and login cookie travel unencrypted, and anyone on the same network (other devices, guests, a compromised gadget) could read them. hdtracker itself speaks plain HTTP, so put a reverse proxy in front of it. Common self-hosted ones:

- [Nginx Proxy Manager](https://nginxproxymanager.com) – set up in the browser, good for beginners
- [Caddy](https://caddyserver.com) – a short config file, certificates are handled automatically
- [Traefik](https://traefik.io) – configured through Docker labels

How to connect hdtracker to a proxy: [HTTPS and installing as an app](HTTPS-and-installing-as-an-app).

## Firewall / allow list

If you restrict outgoing connections, these are the addresses hdtracker needs (all on port 443):

| From | To |
| --- | --- |
| Server | `api.themoviedb.org`, `id.twitch.tv`, `api.igdb.com`, `graphql.anilist.co`, `www.wikidata.org` |
| Your browser | `image.tmdb.org`, `images.igdb.com`, `s4.anilist.co` |

Without them, your library, statuses and watched episodes keep working. Search, detail pages and the refresh of release dates stop working for the blocked service; blocked image servers only mean missing posters.

## Check it yourself

hdtracker is open source. All requests to other servers are made in [`src/lib/server/providers`](https://github.com/dvnkln/hdtracker/tree/main/src/lib/server/providers); in your browser, the network tab of the developer tools shows what is loaded from where.

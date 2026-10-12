Several people can use one hdtracker, each with an account of their own. An admin creates the accounts – nobody can register themselves.

Available from version 0.8.0.

## What everybody has for themselves

| Own, per account | Shared by the whole installation |
| --- | --- |
| Library, statuses and watched episodes | Titles, posters and release dates as such (stored once) |
| Dashboard | Content language and region |
| Interface language and theme | Episode titles for anime (on or off) |
| Shown areas, anime titles, spoiler protection, auto-status | Connection (reverse proxy) |
| Notifications and their targets | Maintenance tasks and backups |
| Import, export, emptying the library | |

Nobody sees the library of somebody else – not even an admin.

## Roles

| | User | Admin |
| --- | --- | --- |
| Own library and personal settings | ✓ | ✓ |
| Settings → Server and Maintenance | – | ✓ |
| Settings → Users: create, lock, delete accounts | – | ✓ |
| Webhook and ntfy as notification targets | only if allowed, see [below](#webhook-and-ntfy) | ✓ |

- The account created on the first start is an admin. So is the account you already had before updating to 0.8.0.
- There can be several admins.
- One admin who can log in always remains: the last one cannot be made a normal user, locked or deleted.

## Adding a user

1. Open **Settings → Users** and press **Add a user**.
2. Enter a username (3–32 characters: letters, digits, `_ . -`). Switch on _Admin_ if the account should manage the installation too.
3. Press **Create**. hdtracker shows a **temporary password** – only this once.
4. Hand username and password over in person.
5. On the first login the new user has to choose a password of their own (at least 10 characters). Nothing else can be opened before that.

A new account starts with an empty library and in your interface language; both are theirs to change.

## Managing accounts

The list under **Settings → Users** shows for every account: name, role, the **number** of tracked titles and the last login. Tap an account to open it.

| Action | What happens |
| --- | --- |
| **Admin** (switch) | Gives or takes the admin rights. Saved at once. |
| **Locked** (switch) | Logging in is no longer possible and the account is logged out everywhere. Library and settings are kept; switching it off again brings everything back. |
| **Reset password** | A new temporary password, shown once. The account is logged out everywhere and has to choose a new password after logging in. |
| **Delete account** | Removes the account with its library, settings and notification targets. Asks for the username as confirmation and cannot be undone. |

You cannot lock or delete your own account.

> **No admin can log in any more?** The [[password reset|Reset your password]] on the server works for every account, admins included.

## Profile

Under **Settings → Account** everybody chooses how they appear:

- **Display name** – shown instead of the username. Left empty, the username is shown. A name can only be used by one person.
- **Profile picture** – upload a photo, or keep the first letter of your name on a colour (_New colour_ picks another one).

The username itself stays the name you log in with. Besides you, only admins see it.

An uploaded photo is cut to a small square and saved anew. Nothing else of the original file is kept – no location, no camera data.

Your picture at the top right opens the menu with the settings and logging out.

## Webhook and ntfy

These two notification targets make the **server** call an address somebody typed in – also one inside your home network. That is why they are reserved for admins at first.

- To allow them for everybody: **Settings → Users → Rights → Webhook and ntfy for everyone**.
- Switched off again later, targets that were already set up stay in the list but are no longer used.
- Notifications to one's own devices and through Pushover are open to everybody either way.

## Good to know

- [[Backups|Backups and restore]] contain the accounts and libraries of everybody. Restoring one brings all of them back to that state.
- [[Export]] and [[import|Import from Yamtrack]] only ever concern your own library.
- A title two people track is stored once, but each has their own status and watched episodes.

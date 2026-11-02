Several people can use one hdtracker, each with an account of their own. An admin creates the accounts – nobody can register themselves.

Available from version 0.8.0; [tracking together](#tracking-together) from 0.9.0.

## What everybody has for themselves

| Own, per account | Shared by the whole installation |
| --- | --- |
| Library, statuses and watched episodes | Titles, posters and release dates as such (stored once) |
| Dashboard | Content language and region |
| Interface language and theme | Episode titles for anime (on or off) |
| Shown areas, anime titles, spoiler protection, auto-status | Connection (reverse proxy) |
| Notifications and their targets | Maintenance tasks and backups |
| Import, export, emptying the library | |

In the app, nobody sees the library of somebody else – admins included. The one exception is a title you decide to [track together](#tracking-together) with somebody.

> **Admins can read everything through a backup.** A backup admins download under Settings → Maintenance contains the whole database: every library, and the notification targets of everybody (Pushover keys, webhook headers). Only make people admin you would trust with that. See [Privacy and security → Several accounts](Privacy-and-security#several-accounts).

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
| **Locked** (switch) | Logging in is no longer possible, the account is logged out everywhere and gets no notifications. Library and settings are kept; switching it off again brings everything back. |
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

## Tracking together

Two or more people can keep **one** state of a title: its status and the watched episodes. Whoever ticks off an episode does so for all of them. Available from version 0.9.0.

The symbol for it only appears once there is a second account that can log in.

**Inviting**

1. Open a title of your library – its page, or the window that changes its status.
2. Tap the symbol next to the bell (a person with a plus).
3. Choose whom to invite. The invitation stays open until it is answered; _Withdraw_ takes it back.

To invite somebody to several titles at once, select them in the library first:

| Device | Start selecting | Then |
| --- | --- | --- |
| Phone | Hold a poster | Tap further posters |
| Computer | Right click or Ctrl+click a poster | Click further posters; Shift+click takes a range, Ctrl+A everything you see |

A bar at the bottom says how many titles are selected and offers **Invite …**.

**Answering**

- An invitation waits in the **inbox** (the bell in the header) and on the page of the title. It shows who invites you and their status, and links to the trailer where one is known.
- **Accept:** you take over the state of the person who invited you. The title is added to your library if it was not there.
- **Decline:** nothing changes for you. The other person is told.

> **Accepting replaces your own state.** If you already track the title, your status and watched episodes are replaced by those of the other person. The invitation warns you about that.

**What is shared and what is not**

| Shared by all who track along | Stays your own |
| --- | --- |
| Status | The bell of the title (muted or not) |
| Watched episodes | When you added the title |
| | Everything about your other titles |

- Small profile pictures in the corner of the poster, on the dashboard and on the page of the title show who tracks along.
- Too loud? Under **Settings → General → Titles tracked together** you can have a small symbol on posters and in lists instead. The page of a title keeps the pictures.
- Everybody who tracks along can invite further people.
- **Anime series:** in the window of a series in your library (tap its stacked poster), the symbol for tracking together invites to **all its seasons** at once. Movies and OVAs are invited to one by one, from their own status window.
- Sharing only some seasons with somebody? The window of the series says so – inviting adds the rest. The profile pictures on the poster show only who shares all its seasons.
- An invitation to the seasons of a series is **one card** in the inbox – _Accept_ and _Decline_ answer all of them, and the person who invited gets one message.
- A [new season](Notifications#new-seasons) of an anime you track together comes along for all of you, shared like the season before.
- The other seasons that come along when you add an anime season are yours alone – invite the others to them if you want to share those too.

**Stopping**

| What you do | What happens |
| --- | --- |
| **Stop tracking together** (window behind the symbol) | You go on alone and keep status and watched episodes as a copy of your own |
| Remove the title from your library, or empty the library | You leave without a copy |
| Your account is deleted | The others keep the title and its state |

- The others are told when somebody leaves.
- Nobody can remove somebody else – everybody only leaves themselves.
- Open invitations of whoever leaves expire.

What you can be told about and where: [Notifications → Tracking together](Notifications#tracking-together).

## Webhook and ntfy

These two notification targets make the **server** call an address somebody typed in – also one inside your home network. That is why they are reserved for admins at first.

- To allow them for everybody: **Settings → Users → Rights → Webhook and ntfy for everyone**.
- Switched off again later, targets that were already set up stay in the list but are no longer used.
- Notifications to one's own devices and through Pushover are open to everybody either way.

## Good to know

- [[Backups|Backups and restore]] contain the accounts and libraries of everybody. Restoring one brings all of them back to that state.
- [[Export]] and [[import|Import from Yamtrack]] only ever concern your own library.
- A title two people track is stored once, but each has their own status and watched episodes – unless they [track it together](#tracking-together).
- An export contains the titles you track together as well.

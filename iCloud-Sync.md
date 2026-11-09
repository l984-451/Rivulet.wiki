# iCloud Sync

iCloud Sync keeps your settings, server sign-ins and Live TV sources the same on your Apple TV, iPhone, iPad and Mac. It is off by default and you turn it on per device.

I built it so a new Apple TV can pick up the sign-ins you already entered on your phone. Nobody should have to type a Plex password with the Siri Remote twice.

## Turning it on

You need to be signed in to iCloud on the device. iCloud Drive does not need to be on.

| Device | Where |
|---|---|
| Apple TV | Settings, then the iCloud Sync row near the bottom of the main list. Select it to switch between On and Off. |
| iPhone and iPad | Account sheet, then the iCloud Sync toggle. |
| Mac | Settings, then General, then iCloud Sync. |

The switch belongs to that device. Turning it on for your Apple TV does nothing to your phone until you turn it on there too, and the switch itself never syncs.

The row tells you where things stand:

- **On**: an iCloud account is signed in and sync is running.
- **Off**: this device is not syncing.
- **Sign in to iCloud on this device**: you turned it on but the device has no iCloud account. Sign in to iCloud in the system Settings and it picks up from there.
- **iCloud has a different Plex account**: see "Two Plex accounts" below.

Restricted Plex Home profiles do not get the row. Sync carries server sign-ins and sources, which belong to the owner.

## What syncs

**Settings.** Only an explicit list of settings travels, so a new setting never syncs by accident. The list covers:

- Home and library options: the Home hero, library hero and recommendation rows, and the Discover, Watchlist and Favorites tabs.
- Playback options: autoplay, resume prompts, skip buttons and auto-skip, skip lengths, the rating source and the player's clock times.
- Content filter settings: whether it is on, the strength and your custom words.
- Live TV options: layout, keep playing in the guide, combining sources, favorite channels and hidden servers.
- Per profile and per server: Home row order and visibility, pinned collections and playlists, hero sources, library order, sort and view mode, hidden libraries and subtitle and audio language choices.
- Plex servers you turned off.

**Sign-ins and sources.** Your Plex sign-in, Jellyfin and Emby sign-ins and your Live TV sources (Dispatcharr, Plex, Xtream Codes, M3U and XMLTV) ride in one record in your private iCloud (CloudKit) database. The contents of that record are encrypted. That includes the access tokens, and for Live TV sources the addresses, usernames, passwords or API keys and playlist URLs. A new device checks each one against the server before it uses it.

## What never syncs

- **Watch progress and watched state.** Those come from your servers.
- Anything not on the list above. Top Shelf style, for example, stays on the device.
- Recent channels, what you have watched on Live TV, and sports event slots. I treat those as habits of one device.
- The source URL for a content filter list, because those can carry access.
- Favorite channel ids that contain an address or a login. The ones that do stay on the device they were made on.
- Downloads (iPhone and iPad only) and cached artwork.

## Signing out and removing sources

When a sign-in or source is shared through iCloud, signing out asks you a question first:

- **This Device Only**: this device signs out. The other devices keep their sign-in. The account stays out of this device until you sign in here again. The token is not revoked, because the other devices still use it.
- **All Devices**: every device signs out. Where the server allows it, the token is revoked.

A sign-in that was ever uploaded to or taken from iCloud is only revoked by All Devices.

Removing a Live TV source asks the same thing. A server's own Live TV (Plex, Jellyfin, Emby) goes away with that server's sign-in.

If the account is not shared, you get the ordinary sign-out confirmation with no extra choice.

## Turning it off

Switch it off on the device. It stops reading from and writing to iCloud. What is already on the device stays. The record in iCloud stays too, so your other devices keep working.

## Setting up a new Apple TV

With sync on and a Plex, Jellyfin, Emby or Live TV source already in iCloud, a fresh Apple TV shows "Checking iCloud..." for a few seconds before the setup cards. Sources that arrive from iCloud finish setup, so the Apple TV opens on Home. Sync has to be on for that Apple TV, so turn it on first in Settings if you see the setup cards instead.

## Edge cases

**Two Plex accounts.** If iCloud already holds a different person's Plex account, the row says "iCloud has a different Plex account" and Rivulet leaves both alone.

**Changing your Apple Account.** The device takes the new account's settings. Its own preferences and sign-ins stay out of the new account until you change them on this device.

**Older versions.** If the iCloud record is from a version that an older Rivulet cannot read, the older app leaves the record exactly as it is.

**Plex, Jellyfin and Emby parity.** All three sign-in types and all Live TV source types sync on every app.

See also [Connecting Plex](Connecting-Plex), [Live TV Sources](Live-TV-Sources), [Profiles](Profiles) and [Privacy](Privacy).

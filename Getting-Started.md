Install Rivulet, connect a server or a Live TV source, and press Start Watching. On a fresh Apple TV that takes a few minutes, most of it typing a server address if you use Jellyfin or Emby.

Rivulet plays media you already have. It includes no movies, shows or channels, so you need a Plex, Jellyfin or Emby server, a Live TV source, or both.

## What you need

- An Apple TV running tvOS 26 or later. This is the app I build for first.
- A Plex, Jellyfin or Emby server you can sign in to, or a Live TV source. Live TV alone is fine, you do not need a media server for it. See [Live TV Sources](Live-TV-Sources).
- Server versions: Jellyfin 10.10 or newer, Emby 4.8.11 or newer. Plex has no version floor that Rivulet checks.
- The iPhone and iPad app needs iOS or iPadOS 26 or later. The Mac app needs macOS 26 or later. See [iPhone and iPad](iPhone-and-iPad) and [Mac](Mac).

## Installing

- **App Store:** [Rivulet on the App Store](https://apps.apple.com/us/app/rivulet-for-plex/id6756892857)
- **TestFlight beta:** [Join the beta](https://testflight.apple.com/join/TcCsF5As). Beta builds get new work a little earlier and a little rougher.

Rivulet is free and open source under the PolyForm Noncommercial license. If you want to build it yourself, see [Building from Source](Building-from-Source).

## First launch

A new install opens on a "Welcome to Rivulet" screen that says "Connect your media and Live TV to get started." It has four cards:

| Card | What it does |
|---|---|
| Plex | Shows a QR code, and a code to enter at plex.tv/link. See [Connecting Plex](Connecting-Plex). |
| Jellyfin | Opens the Jellyfin sign-in form. See [Connecting Jellyfin](Connecting-Jellyfin). |
| Emby | Opens the Emby sign-in form. See [Connecting Emby](Connecting-Emby). |
| Live TV | Opens the Add Source list. See [Live TV Sources](Live-TV-Sources). |

Each card reads "Sign In" ("Add a Source" on Live TV) until you finish it. After that it shows a check mark and the name of what you connected. You can connect more than one. Live TV takes several sources, and the Plex card shows how many servers you picked.

The **Start Watching** button appears once at least one thing is connected. Press it and Rivulet opens.

If iCloud Sync is turned on for this Apple TV, you may see "Checking iCloud…" for a few seconds before the cards. That is Rivulet looking for sign-ins from your other devices so you do not type a password twice. If sign-ins arrive, the welcome screen is skipped and you go straight to Home. See [iCloud Sync](iCloud-Sync).

You can come back to all of this later in Settings, under Servers and Live TV. If you already have a server or source connected when you update, you skip the welcome screen. The welcome screen only shows until you press Start Watching. If you sign out of everything, it comes back.

## Opening on Live TV

If you connect only a Live TV source and no media server, Rivulet hides Search, Home, Discover and Watchlist and opens on Live TV. Add a Plex, Jellyfin or Emby server later and the usual sidebar returns. See [Watching Live TV](Watching-Live-TV).

## The Siri Remote in one paragraph

Select picks. Menu goes back, and from a top-level screen it opens the sidebar. Left at the edge of the screen opens the sidebar too. Holding Select on a tile opens a menu with actions like Mark Watched. The other pages in this wiki assume you know that much, and say so when they need more.

## Where to go next

- [Home and Navigation](Home-and-Navigation): the sidebar, Home rows and the hero.
- [Profiles](Profiles): Plex Home users and the profile picker.
- [The Player](The-Player): controls while a video plays.
- [Settings Reference](Settings-Reference): every setting and what it does.
- [FAQ](FAQ) and [Troubleshooting](Troubleshooting) if something does not connect.
- [Reporting Bugs](Reporting-Bugs) when it is a bug.

# Mac

Rivulet for Mac is a native macOS app that plays from Plex, Jellyfin and Emby and runs Live TV. It needs macOS 26. It is the newest of the three apps (version 1.0.0, build 1) and I treat it as a beta.

## Getting it

Mac builds go out through TestFlight. Join from the [TestFlight link](https://testflight.apple.com/join/TcCsF5As). There is no Mac App Store listing to point you at.

If you only want something quick on a Mac, the iPhone and iPad app also runs there as a Designed for iPad app. See [iPhone and iPad](iPhone-and-iPad). The native app is the one with a sidebar, a menu bar and keyboard shortcuts.

## What it has

- Plex, Jellyfin and Emby in one window, with several servers at once. Continue Watching merges the same title across servers into one card. Everything else stays on its own server.
- Home with a hero, libraries, search, playlists and favorites, with right-click menus on titles. Music and photo libraries are not listed.
- Live TV with What's On, a Guide and Recordings, from Plex, Dispatcharr, Tvheadend, Threadfin, Xtream Codes or any M3U playlist.
- Audio and subtitle language choices, skip markers for intros and credits, Up Next, and a streaming quality choice.
- Plex profile and server switching.
- iCloud Sync with your Apple TV, iPhone and iPad. See [iCloud Sync](iCloud-Sync).
- Picture in Picture, AirPlay, and the system Now Playing controls.

Sign-in for each server type is on [Connecting Plex](Connecting-Plex), [Connecting Jellyfin](Connecting-Jellyfin) and [Connecting Emby](Connecting-Emby).

## The window

There is one window with a sidebar on the left. The rows are:

- Home
- Search
- Live TV
- Favorites, when you turn it on in Settings and a server supports it
- Your libraries, grouped by server
- Playlists

Each sidebar row keeps its own history, so switching rows and coming back leaves you where you were. Back and Forward in the Go menu walk through the pages you opened on the current row. When you quit and reopen, the window comes back to the row you were on.

Click a title to open its page. Right-click for the menu: Play or Resume, Watch from Beginning, Shuffle (on a show), Details, Mark as Watched or Mark as Unwatched, Remove from Continue Watching, Add to Watchlist (Plex only), Add to Favorites, Add to Playlist (with New Playlist), Go to Show, Go to Season, Refresh Metadata, and Delete where your account is allowed to delete. What shows depends on the title and the server.

## Keyboard and menus

Settings opens with the usual Command-Comma, and the app menu has **Account…** and **Switch Profile…** when your Plex Home has more than one profile.

**Go menu**

| Command | Shortcut |
|---|---|
| Back | Command-[ |
| Forward | Command-] |
| Home | Command-1 |
| Search | Command-F |
| Live TV | Command-2 |
| Favorites (when shown) | Command-3 |
| First six libraries | Command-4 to Command-9 |
| Refresh | Command-R |

Refresh reloads the page you are on, or everything when the page has nothing of its own to reload. There is also a Refresh button in the toolbar.

**Playback menu**

| Command | Shortcut |
|---|---|
| Play or Pause | Space |
| Skip Back and Skip Forward | Left and Right arrows |
| Next Episode | Command-Right arrow |
| Skip Intro or Credits | S |
| Channel Up and Channel Down (live TV) | Command-Up and Command-Down |
| Volume Up and Volume Down | Up and Down arrows |
| Mute | M |
| Toggle Subtitles | C |
| Full Screen | F |
| Picture in Picture | Control-Command-P |
| Close Player | Escape |

The same menu has Speed (0.5x to 2x), Audio, Subtitles, Quality (when you play from a server, not a local file), Chapters when the title has them, and a Fill Window switch. Double-clicking the picture toggles full screen.

Help has **What's New**, which shows the release notes.

## Settings

Open Settings from the Rivulet menu. It has six tabs.

| Tab | What is on it |
|---|---|
| Account | Your Plex profile, Switch Profile, which Plex servers are on, Jellyfin and Emby sign-in, and Sign Out of Plex. |
| Home | Hero sources (Trending, Continue Watching, Recently Added, Watchlist and, where offered, Favorite Movies and Favorite TV Shows), hero playlists, Reset Hero, and Arrange Rows, where you choose and order the Home rows. |
| Library | Playlists, Favorites, and Sidebar Libraries, where you hide libraries from the sidebar and Go menu (they stay on the server). Show All and Hide All are there too. |
| Playback | Audio & Subtitles, Streaming Quality, Skip Buttons, Skip Markers, At the Credits, Autoplay, Trailers Before Movies, Upscale SD and 720p, Community Markers. |
| Live TV | Sources, Favorites channels, Default Layout (What's On or Guide), and Suggestions. Hidden from a restricted Plex profile. |
| General | App Icon, iCloud Sync, Clear Cache and Reload, and About with the version, Changelog and Licenses. |

Settings that match the iPhone and Apple TV (the skip lengths, markers, quality and so on) behave the same and sync through iCloud Sync when you turn it on. The Playback tab on the Mac has two things the iPhone page doesn't: **Autoplay**, with a Countdown and a Limit, and **Trailers Before Movies**, which plays trailers and pre-roll videos from your Plex server's Cinema Trailers settings before a movie that starts from the beginning.

Streaming quality works like it does everywhere else: Home and Away each get a choice, and Away covers a personal hotspot and connections outside your home network. See [Streaming Quality](Streaming-Quality).

**Clear Cache and Reload** removes cached artwork and scrub thumbnails, then reloads your libraries and Home rows from your servers. Use it when artwork looks stale.

## Live TV

Add a source in Settings, Live TV, then Add Source. You pick from Dispatcharr, Tvheadend and Threadfin (servers on your network), or Xtream Codes and Playlist URL (from a provider). Your Plex server's DVR shows up on its own when it has one. Details for each are on [Live TV Sources](Live-TV-Sources) and [Watching Live TV](Watching-Live-TV).

To add a channel to your favorites, right-click it in Live TV. Edit your favorite channels from Settings, Live TV, Favorites.

## What the Mac app leaves out

| Missing | Why or where it is |
|---|---|
| Downloads | iPhone and iPad only. |
| Photos | Apple TV only. |
| Styled ASS and SSA subtitles | The Mac has no libass layer, so those tracks show as plain captions. Other subtitle formats work. |
| Music | The Mac app has no music player. Music is on Apple TV. See [Music](Music). |
| Insights, Multiview, the live scoreboard, Content Filtering, Top Shelf | Apple TV features. |
| Discover | Not a page on the Mac. |

## Compared with iPhone and iPad

The Mac app shares its code with the iPhone app, so server behavior, watch state, profiles and Live TV match. The Mac gets a menu bar, shortcuts, right-click menus and a Settings window in place of an Account sheet. It has no Downloads and no touch gestures, and it adds Autoplay settings and Trailers Before Movies.

## If something is wrong

Use **Clear Cache and Reload** first when browsing looks stale. For anything else, see [Troubleshooting](Troubleshooting) and [Reporting Bugs](Reporting-Bugs). Since the Mac app is a beta, a bug report is the most useful thing you can send me.

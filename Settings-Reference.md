# Settings Reference

Every setting in Rivulet, page by page, in the order the app shows them. The Apple TV section is the full list. iPhone, iPad and Mac come last with shorter sections, since they share most of the same settings.

On Apple TV, open Settings from the bottom of the sidebar. A panel on the left describes whichever row has focus, so you can also move down the list and read.

Rows marked **owner only** are hidden when you are using a restricted Plex profile (a managed user or a kid profile). See [Profiles](Profiles).

## Apple TV

### Settings root

| Row | What it does |
|---|---|
| Appearance | Sidebar, Home, library and detail page looks. See below. |
| Playback | Audio, subtitles, resume, quality, skipping, autoplay. See below. |
| Live TV | Live TV sources and behavior. See below. |
| Servers | Plex, Jellyfin and Emby sign-in. **Owner only.** |
| Cache & Storage | Clear cached artwork and metadata. |
| iCloud Sync | On or Off. Select to flip it. **Owner only.** See [iCloud Sync](iCloud-Sync). |
| About | Version, changelog, licenses, diagnostics. |

There is no Music page. Music has no settings yet. See [Music](Music) for what the Music library does.

### Appearance

| Row | Options | Default | What it does |
|---|---|---|---|
| Sidebar | Opens a page | | Choose what shows in the sidebar and in what order. See [Sidebar page](#sidebar-page). |
| Profile Picker on Launch | On / Off | Off | Shows the profile picker every time Rivulet opens, and when you come back to it after more than 30 seconds on the Apple TV Home Screen, in another app or on the screensaver. Content waits behind it until you pick. **Owner only.** See [Profiles](Profiles). |
| Top Shelf | Posters / Full Screen | Posters | What Rivulet puts on the top row of the Apple TV Home Screen. Posters is a row of posters. Full Screen fills it with artwork from what you are watching. See [Top Shelf and Siri](Top-Shelf-and-Siri). |
| Skip Preview | On / Off | Off | On: selecting a movie or show opens its full details right away. Off: you get the preview card first, where you can browse along the row. |

**Home**

| Row | Options | Default | What it does |
|---|---|---|---|
| Rows | Opens a page | | Choose which Home rows show and in what order. See [Rows page](#rows-page). |
| Hero | Opens a page | Trending | What the big banner at the top of Home shows. See [Hero page](#hero-page). |
| Personalized Recommendations | On / Off | Off | Uses TMDB metadata and your watch history to suggest unwatched titles. |

**Library**

| Row | Options | Default | What it does |
|---|---|---|---|
| Hero | On / Off | On | A featured banner with highlighted picks at the top of each library. |
| Discovery Rows | On / Off | On | Adds rows like Top Rated, Rediscover and Similar Items to help you find something. |
| Recent Rows | On / Off | On | Recently Added and Recently Released rows in each library. |

**Details**

| Row | Options | Default | What it does |
|---|---|---|---|
| Rating | Rotten Tomatoes, RT Audience, IMDb, Metacritic, Letterboxd, TMDB | Rotten Tomatoes | The one score shown at the top of a movie or show's detail page. If a title has no score from your pick, Rivulet shows Rotten Tomatoes instead. |

**Live TV**

| Row | Options | Default | What it does |
|---|---|---|---|
| Default Layout | What's On / Guide | What's On | The view Live TV opens to. What's On is rows of what is on now, with multiview, like the Apple TV app. Guide is the grid. This row also appears on the Live TV page. |

**Extras**

| Row | Options | Default | What it does |
|---|---|---|---|
| Easter Eggs | On / Off | On | Seasonal surprises. Turn them off if you would rather not see bats on Halloween. |

There is no App Icon row on Apple TV. App Store Connect rejects the alternate tvOS icons, so I pulled it. The iPhone, iPad and Mac apps have one.

#### Sidebar page

Lists everything the sidebar can show: your libraries, Discover, Watchlist, Favorites, a Playlists row for each server, and Live TV. Home follows this order, and a library you turn off here also loses its Home rows.

- **Select** a row to show or hide it.
- **Hold Select**, then move up or down, to reorder. Press Select again to drop it.
- Live TV has no toggle. It leaves the sidebar when you remove its sources. Hold Select on it to move it.
- With more than one server, each row names its server in brackets.

| Row | What it does |
|---|---|
| Reset | Puts every row back in the original order, shows the ones you hid, and sets Discover and Watchlist on and Favorites off. Asks first. |
| Add All / Remove All | Shows or hides every library in one go. Only appears when you have libraries. |
| Pinned Collections | Collections you pinned to a library page from their tile menu (Pin to Library). Hold Select to reorder, Select to unpin. Only appears when you have pins. See [Collections and Playlists](Collections-and-Playlists). |

Discover and Watchlist are Plex features and only show with a Plex account. See [Search, Discover and Watchlist](Search-Discover-and-Watchlist).

#### Rows page

Every row Home can draw, in Home's order. Rows that are on come first, then a "Hidden from Home" group.

- **Select** a row to show or hide it. It moves across the line at once.
- **Hold Select** to move a row up or down. Hidden rows cannot be moved.
- Continue Watching is one row for all your servers. Its toggle covers every server.
- Favorite Movies, Favorite TV Shows and your playlists show here too, and are off until you turn them on. Favorites only appear when a server offers them.
- **Reset** brings back every server row in the original order and turns favorites and playlists off. Pinned collections stay.
- Pinned Collections appear at the bottom: the collections you pinned to Home from their tile menu (Pin to Home). Hold Select to reorder, Select to unpin.

With nothing connected, the page says "Connect a server to manage Home rows". See [Home and Navigation](Home-and-Navigation).

#### Hero page

One toggle per source: Trending, Continue Watching, Recently Added, Watchlist, Favorite Movies, Favorite TV Shows. Favorites only show when a server has them. Turn on more than one and the hero mixes them. Turn all off and the hero goes away.

A Playlists group lists your video playlists, each with its own toggle, when you have any. **Reset**, the first row, returns the hero to Trending only with no playlists. The hero is set per Plex profile.

### Playback

**Audio & Subtitles**

| Row | Options | Default | What it does |
|---|---|---|---|
| Audio Language | Plex Account, Original, then a list of languages | Plex Account | The audio track to play when a title has several. Plex Account follows the language set on your Plex account. Original keeps the file's main track. Picking a track in the player changes this too. |
| Subtitles | Off / Foreign Audio / Always | Foreign Audio | Foreign Audio shows subtitles when the audio is not in your language and only forced subtitles otherwise. Always shows them on every title. A fourth value, Forced Only, appears only while it is the current choice, and you set it from the player. |
| Subtitle Language | A list of languages | Your device language | Dimmed while Subtitles is Off. |
| SDH Subtitles | On / Off | Off | Prefers subtitles for the deaf and hard of hearing, which also describe sounds and name speakers. Dimmed while Subtitles is Off. |
| Generated Subtitles (English) | On / Off | Off | English only. With Subtitles on Always, a title with no subtitles in your language gets them written from its dialogue. The first time you turn it on it downloads a 230 MB speech model, and the row shows the progress. |

If your Apple TV has Closed Captions + SDH turned on in the system Accessibility settings, Rivulet follows it and shows full SDH subtitles. See [Subtitles](Subtitles) and [Audio](Audio).

**Resume**

| Row | Options | Default | What it does |
|---|---|---|---|
| Instant Resume | On / Off | On | Selecting a Continue Watching tile resumes at once. Off opens the preview instead. |
| Resume or Restart Prompt | On / Off | Off | Asks "Resume" or "Start from Beginning" before playing something in progress. Dimmed while Instant Resume is off, since the preview already covers it. |

**Streaming Quality**

| Row | Options | Default | What it does |
|---|---|---|---|
| Home | Original, Auto, 20 Mbps 1080p, 12 Mbps 1080p, 8 Mbps 1080p, 4 Mbps 720p, 2 Mbps 720p, 1.5 Mbps 480p, 720 kbps | Original | Quality when the server is on your home network. Original plays the file untouched, with HDR, Dolby Vision and Atmos. |
| Away | Same list | Auto | Quality on cellular, a hotspot, Low Data Mode, or a remote connection. Auto measures your connection and converts only when the file will not fit. |

A fixed rate converts anything above it and drops HDR and Atmos. The quality ladder is Plex's. See [Streaming Quality](Streaming-Quality).

**Remote**

| Row | Options | Default | What it does |
|---|---|---|---|
| Skip Forward | 5, 10, 15, 30, 60 seconds | 30 seconds | How far one press of Right skips ahead. |
| Skip Back | Same | Follows Skip Forward | How far one press of Left skips back. |

**Skip Buttons**

| Row | Options | Default | What it does |
|---|---|---|---|
| Intro | Manual / Automatic / Off | Manual | Manual shows a Skip Intro button. Automatic skips after a short countdown. Off never shows it. |
| Ads | Manual / Automatic / Off | Manual | Same, for ad breaks. |
| Recap | Manual / Automatic / Off | Manual | Same, for recaps. Recap markers mostly come from the community database below. |
| Community Marker Database | On / Off | Off | Fills in missing intro, recap and credits markers from introdb.app. It sends only the show ID and episode number. Your server's own markers always come first. |

**Autoplay**

| Row | Options | Default | What it does |
|---|---|---|---|
| Countdown | Off, 5, 10, 20 seconds | 5 seconds | How long Up Next waits before playing the next episode. Off turns autoplay off. |
| Limit | Off, 1, 3, 5, 10, 15, 20 More Episodes | Off | How many more episodes play on their own after the one you picked, then the next one waits for you. Off means no limit. |
| At the Credits | Up Next / Skip Button / Nothing | Up Next | Up Next opens the next-episode card when the credits start. Skip Button shows only a Skip Credits button and opens Up Next at the very end. Nothing shows nothing until the end. Countdown still decides whether the next episode autoplays. |
| Trailers Before Movies | Off, 1 to 5 | Off | Plex only. Plays trailers and your server's pre-roll video before a movie you start from the beginning. Your server's Cinema Trailers settings choose what plays. Press Skip to move on. |

**Home Theater**

| Row | Options | Default | What it does |
|---|---|---|---|
| Upscale SD and 720p | On / Off | Off | Sharpens SD and 720p video with Apple's machine learning upscaler before your TV scales it. Uses more power, and stops on its own if the Apple TV cannot keep up. HDR, Dolby Vision and Live TV play as before. See [Video and HDR](Video-and-HDR). |

**Filtering**

| Row | What it does |
|---|---|
| Content Filtering | Opens the filter page. Shows On or Off. **Owner only.** See [Content Filtering](Content-Filtering) for how it works. |

#### Content Filtering page

Mutes language and skips scenes during playback without touching the file. Everything under the first row dims until the filter is on. Turning it on downloads the speech model that times each muted word.

| Row | Options | Default | What it does |
|---|---|---|---|
| Content Filter | On / Off | Off | The master switch. A button in the player pauses it for the current title. |

**Audio**

| Row | Options | Default | What it does |
|---|---|---|---|
| Profanity | Off, Mild and up, Moderate and up, Strong only | Moderate and up | Mutes profane words at or above that strength. Also applies to profanity from imported filter lists. |
| Blasphemy | On / Off | On | Mutes religious names used as exclamations, like "oh my god". The word god on its own is never muted. |
| Slurs | On / Off | On | Mutes slurs in the dialogue. |
| Crude & Sexual Language | On / Off | On | Mutes crude and sexual language. |
| Custom Words | Opens a page | None | Your own words to mute. Select Add Word and type a word or short phrase. Capitals and punctuation do not matter. A word matches only on its own, never inside another. Select a listed word to remove it. |

**Visual**

These skip scenes, and they need a filter list (see Filter List URL). Subtitles alone cannot tell the filter that a scene is violent.

| Row | Default |
|---|---|
| Violence & Gore | On |
| Sex & Nudity | On |
| Frightening & Intense | On |
| Drugs, Alcohol & Smoking | On |

**Filter List URL** (optional, empty by default): a folder or address with per-title MCF or EDL files. A folder is searched by video file name, then IMDb id, then Plex rating key. A URL can use {file}, {imdb}, {tmdb}, {tvdb} or {id}. From moviecontentfilter.com, download the EDL export with your copy's start and end times. Their MCF download is not in real time and Rivulet rejects it.

Language is read from English subtitles. A title with no English or unlabeled subtitle track cannot be language filtered, and the player says so.

### Live TV

| Row | Options | Default | What it does |
|---|---|---|---|
| Live TV Sources | Opens a page | | Your sources. **Owner only.** See [Live TV Sources](Live-TV-Sources). |
| Favorites | Opens a page | | Order your favorite channels. See [Favorites page](#favorites-page). |
| Default Layout | What's On / Guide | What's On | Same row as on the Appearance page. |
| Combine Sources | On / Off | On | On: all sources show together under one Live TV sidebar entry. Off: each source gets its own. |
| Keep Playing in Guide | On / Off | On | When you go back from a live channel, it keeps playing with sound in the corner of the Guide or What's On. Select it to return to full screen. |
| Suggestions | On / Off | On | A For You row in What's On, suggesting what is on now based on what you watch. It learns on this Apple TV only. Turning it off asks whether to erase what it learned (Erase) or keep it for later (Keep). |
| Confirm Exit Multiview | On / Off | On | Asks before closing multiview, so you do not end several streams by accident. |

See [Watching Live TV](Watching-Live-TV) for the guide, What's On and multiview.

#### Live TV Sources page

Lists every source, with its channel count (for example "42 ch"), "Offline", or "Off" if you hid a server's channels. Select a source for its detail page. Add Live TV Source starts the add flow.

**Add Live TV Source** offers these, named after what you run:

| Group | Row | What you enter |
|---|---|---|
| Your Server | Dispatcharr | Server address (starts at the usual one), optional Dispatcharr user and password (needed only to schedule recordings), optional Channel Profile, optional Name. |
| Your Server | Tvheadend | Server address, optional user and password (needed if your server asks for a login, and to record), optional Name. |
| Your Server | Threadfin | Server address, optional Name. |
| Provider | Xtream Codes | Server address (a single link with your login in it also works), username, password, optional Name. |
| Provider | Playlist URL | M3U link, optional Guide URL (XMLTV), optional Name. |

Selecting a field opens the keyboard right away, and Menu goes back. **Add Source** checks the connection first and tells you if it fails. Rivulet provides no channels of its own. Passwords and playlist links are kept in the Keychain.

A signed-in Plex, Jellyfin or Emby server with Live TV appears in the list on its own, with no add step.

**Source detail page**

| Row | What it does |
|---|---|
| Show in Live TV | Plex, Jellyfin and Emby servers only. Off hides that server's channels from Live TV, for when the same channels come from another source. Its libraries stay. |
| Status | Connected or Disconnected. |
| Channels | The channel count. |
| Channel Profile | Dispatcharr only, and only when one is set. |
| Last Synced | When the channel list last loaded. |
| Refresh Channels | Reloads the channel list and guide from this source. |
| Remove Source | Removes the source and its channels. Not offered for a server's own Live TV, which leaves when you sign out of that server. If the source is shared through iCloud you pick "This Device Only" or "All Devices". |

#### Favorites page

Your favorite channels from every source in one list. Hold Select to move one, Select again to drop it. Select a channel to remove it (it asks first). To add a channel, hold Select on it in What's On or the guide. Favorites you set in Plex come after these, in Plex's order. With none, the page says "No Favorites Yet".

### Servers

**Owner only.** Three rows: Plex, Jellyfin Server and Emby Server. Jellyfin and Emby show your server's name once signed in. Setup walkthroughs: [Connecting Plex](Connecting-Plex), [Connecting Jellyfin](Connecting-Jellyfin), [Connecting Emby](Connecting-Emby).

#### Plex

Signed out, the only row is Connect to Plex, which starts the sign-in with a code. Signed in, the page lists every Plex server on your account, then Sign Out.

Sign Out asks first and signs you out of every Plex server on the account. If your sign-in is shared through iCloud, it asks "This Device Only" or "All Devices".

Select a server for its page:

| Row | What it does |
|---|---|
| Use This Server | On or Off. Off removes the server from Rivulet: its libraries, Home rows, Continue Watching and Live TV. You stay signed in. You cannot turn off the last server in use. |
| Show in Live TV | Only for a server with a DVR. Hides or shows its channels. |
| Status | Online or Offline. |
| Owner | You, or the name of whoever shared it. |
| Version | The Plex Media Server version. |
| Platform | What the server runs on. |
| Connection | Local, Remote or Relay, and Secure when it uses HTTPS. |
| Channels | The channel count, for a server with a DVR. Servers with no DVR show "Live TV: No DVR". |
| On Plex Since | When the server was added to your account. |
| Refresh | Asks Plex for the server's latest status. |

If servers fail to load, the row reads "Couldn't Load Servers". Select it to try again.

#### Jellyfin Server

Signed out, a form with Server Address (include the port, for example http://192.168.1.100:8096), Username and Password, then Sign In and Quick Connect. Quick Connect shows a code to approve from a device already signed in to Jellyfin, and Quick Connect has to be on in the server's dashboard. Rivulet keeps the access token and never stores the password.

Signed in: Server, Show in Live TV (only when the server has Live TV), User, Refresh (reloads libraries and Home rows now) and Sign Out.

#### Emby Server

Signed out, a form with Server Address, Username and Password (leave it empty if your user has none), then Sign In. There is no Quick Connect on Emby. Signed in: Server, Show in Live TV (only when the server has Live TV), User, Refresh and Sign Out.

### Cache & Storage

| Row | What it does |
|---|---|
| Force Refresh Libraries | Clears the metadata cache and reloads library content from your Plex server. Images are kept. Asks first. |
| Clear All Cache | Removes all cached images and metadata, then reloads. Everything downloads again as you browse. Asks first. |

### iCloud Sync

Off by default. Select the row to turn it on. The value reads On, Off, "Sign in to iCloud on this device", or "iCloud has a different Plex account" when iCloud holds a different Plex account than this device. It keeps your settings, servers and Live TV sources the same on every Apple TV, iPhone, iPad and Mac signed in to your Apple Account. Sign-ins are stored encrypted in iCloud. Watch progress comes from your servers and is outside iCloud Sync. Details in [iCloud Sync](iCloud-Sync).

### About

| Row | What it does |
|---|---|
| Version | The app version and build number. |
| Changelog | Release notes for every version. |
| Licenses & Legal | Rivulet's license and the open source software it uses. Up and Down scroll. |
| Input Diagnostics | On / Off, default Off. Shows every remote press on screen, how long it was held and which remote sent it. Useful when reporting a remote problem. |
| Run Input Test | Asks you to press a few buttons and records what your remote sent. Nothing about what you watch is included. |
| Send Diagnostics | Sends a snapshot of Rivulet's setup and recent logs, then shows a code to quote in your report. No titles, servers, addresses or passwords. If sending fails, the report is saved and goes out with your next attempt. See [Reporting Bugs](Reporting-Bugs) and [Privacy](Privacy). |

## iPhone and iPad

Open the Account sheet from the app's top bar. Most of what the Apple TV has applies here too. See [iPhone and iPad](iPhone-and-iPad) for the app itself.

| Section | Rows |
|---|---|
| Plex | Your profile, Switch Profile (with more than one profile), Servers (turn each Plex server on or off). Signed out: Sign In to Plex. |
| Servers (owner only) | Jellyfin Server and Emby Server, each opens its sign-in. |
| Home | Hero toggles (Trending, Continue Watching, Recently Added, Watchlist, Favorite Movies, Favorite TV Shows), Hero Playlists, Reset Hero, and Rows (show, hide, drag to reorder, Reset). |
| Library | Playlists (on by default), Favorites (off by default, only with a server that offers them). |
| Playback | Audio Language, Subtitles, Subtitle Language, SDH Subtitles, Streaming Quality (Home, Away), Skip Back (default 10 seconds, unlike Apple TV, where Skip Back follows Skip Forward), Skip Forward (default 30 seconds), Intros, Recaps, Commercials (Manual, Automatic or Off), At the Credits, Upscale SD and 720p, Community Markers. |
| Downloads | Download Quality (Original or a smaller size), Download over Cellular (off by default), Storage Used, Delete All Downloads. |
| App Icon | Pick the app icon. |
| Live TV (owner only) | Sources (add, detail, Refresh Channels, Remove Source), Favorites, Default Layout, Suggestions. |
| iCloud Sync (owner only) | On or Off. |
| About | Version, Changelog, Licenses. |

Downloads are iOS only. Only Plex converts a download to a smaller size. Jellyfin and Emby always download the original file.

These Apple TV settings have no iPhone or iPad counterpart: Profile Picker on Launch, Top Shelf, Skip Preview, Personalized Recommendations, the library hero and row toggles, Rating, Easter Eggs, Autoplay Countdown and Limit, Trailers Before Movies, Resume settings, Generated Subtitles, Content Filtering, Combine Sources, Keep Playing in Guide, Confirm Exit Multiview, and the cache buttons.

## Mac

Open Settings with Cmd-comma. It has tabs. See [Mac](Mac) for the app.

| Tab | Rows |
|---|---|
| Account | Plex profile and server (Switch Profile, Servers), Sign Out of Plex, and a Sign In row for Jellyfin and Emby. |
| Home | Hero toggles and Hero Playlists, Reset Hero, Arrange Rows (show, hide, reorder, Reset). |
| Library | Playlists, Favorites, and Sidebar Libraries (show or hide each library, Show All, Hide All). |
| Playback | Audio Language, Subtitles, Subtitle Language, SDH Subtitles, Streaming Quality (Home, Away), Skip Back, Skip Forward, Intros, Recaps, Commercials, At the Credits, Countdown, Limit, Trailers Before Movies, Upscale SD and 720p, Community Markers. |
| Live TV (owner only) | Sources, Favorites, Default Layout, Suggestions. |
| General | App Icon, iCloud Sync (owner only), Clear Cache and Reload, Version, Changelog, Licenses. |

Mac has no Downloads and no Photos. Skip Back and Skip Forward default to 10 and 30 seconds on Mac too.

## Where things differ

- **Photos** are Apple TV only. **Downloads** are iPhone and iPad only. **Watchlist** is Plex only.
- Quick Connect is Jellyfin only.
- Trailers Before Movies works on Plex only.
- Content Filtering and Generated Subtitles are on Apple TV only.

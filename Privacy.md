# Privacy

This page lists what Rivulet sends off your device and where it goes, taken from the app's code. Your media servers and IPTV sources get your traffic directly. A small set of services I run and a few third parties get the rest.

There are no ads and no advertising or analytics SDKs in the app. Rivulet's privacy manifest declares no tracking and no tracking domains. Sentry, the crash and diagnostics service, is the one place the app collects data. It is described below.

## Your own servers

Plex, Jellyfin, Emby and Live TV traffic goes from your device to the server or source you set up. I am not in the middle for any of it: browsing, artwork, playback, watch progress and Live TV streams and guides.

Plex also uses Plex's own services, as any Plex app does:

- plex.tv for sign-in, your Plex Home profiles and your list of servers.
- discover.provider.plex.tv and metadata.provider.plex.tv for the Watchlist, Discover matching and metadata.
- epg.provider.plex.tv for your favorite Live TV channels in a Plex account.

Before Rivulet sends your token to a Plex server, it asks the server for its identity and checks that it matches the one on your account.

## Services I run

These live at tmdb.gurleystudios.com and insights.gurleystudios.com. Every request is signed with App Attest, an Apple feature that proves the request comes from a genuine copy of the app on a real device. It uses a key generated on your device and holds no personal information or Apple Account details.

| What | Sent | When |
|---|---|---|
| TMDB lookups (Discover, cast, person pages, details, credits, recommendations) | TMDB ids for titles, and an external id (IMDb or TVDB) to find the TMDB id. TMDB artwork loads from TMDB's image servers. | When you open those screens. The proxy forwards to TMDB so the app carries no TMDB key. |
| Insights trivia and cast (Apple TV) | The title's TMDB id, plus season and episode for TV | Every time a title starts in the player, whether or not you open the Insights panel. For a title with no trivia yet, the app asks again every couple of minutes while you watch. There is no setting to turn it off. See [Insights](Insights). |
| Insights generation request | Type, TMDB id, season and episode, title and year. For an episode the title is the show's. | Only when the title has no trivia yet. Once per title per viewing session. |
| Ratings on detail pages (Apple TV) | Type and TMDB id | When you open a movie or show |
| Live scores | The league (NFL, NBA and so on) | When Live TV shows scores |
| Send Diagnostics | The report described below | Only when you select it |

The app builds your taste profile for Personalized Recommendations on the device from your watch history. Only TMDB ids for individual titles go out.

## Third parties

- **IntroDB** (api.introdb.app): only if you turn on Community Marker Database in Settings under Playback. Rivulet sends the show's IMDb id, season and episode number to fill in missing intro, recap and credits markers. Off by default. It applies to Plex titles.
- **TMDB image servers** (image.tmdb.org): artwork for Discover, cast and similar screens.
- **Apple**: iCloud (see below), App Attest and the speech model download.

## Crash and error reporting (Sentry)

Release builds of all three apps report crashes, app hangs and some handled errors to Sentry, along with basic session tracking. Test builds run from Xcode do not. There is no switch for it in Settings.

What goes out:

- Crash reports and stack traces, with the app version, build, platform and device model.
- App hang reports. At most two non-fatal hangs per launch are sent. A watchdog kill always goes.
- Handled errors, such as a playback failure. A playback error carries what is needed to find the cause: the title's name, type and id, the playback route, container, codecs, resolution, HDR type, bitrate, frame rate, whether the server is reached through a relay, the streaming quality in effect and what the startup attempt did.
- A small sample of performance traces. 5 percent of ordinary ones, and every Live TV channel join so I can measure tuning time. Live TV traces send a category for the source and stream type and never the stream address.
- A log line once a day (Apple TV only) listing the values of your preference settings on the Appearance, Playback, Content Filtering and Live TV pages, plus whether the Discover and Watchlist tabs are on. It has no server, library, channel, profile or source names, so I can see which settings people use.
- A transcript when you run Input Test from Settings, About (Apple TV only), so remote problems can be diagnosed.

Before anything leaves the device, a scrubber replaces secrets. It covers Plex tokens, API keys, passwords, access and refresh tokens, cookies and authorization headers, the user and password in Xtream Codes paths, and a login inside a URL. The scrubber runs on error messages, request details, breadcrumbs, extra data, tags, structured logs and performance spans. Key names stay so a report shows which parameters a request had, but never the values. Log lines that name a stream address use a version with the query removed.

Sentry's privacy manifest entry for the app lists device id, crash data, performance data and other diagnostic data. They are used for diagnosing crashes and errors, they are linked to a per-install id from Sentry, and they are not used for tracking.

The app does not send Sentry trace headers to your Plex, Jellyfin, Emby or IPTV servers.

## Send Diagnostics

On Apple TV, Settings, then About, then **Send Diagnostics** uploads a report to my server and gives you a short code to put in a GitHub issue. Nothing is sent unless you select it. A report that fails to send is kept on the device and retried with your next attempt.

The report holds counts, kinds and flags: the app version and build, locale, languages and time zone, device model, OS, memory, free disk, thermal state, network type, screen size and refresh rate, HDR and audio output capabilities, and your Plex server's version and connection kind (local, remote or relay) without its address. It includes your settings snapshot with anything that looks like a credential, address or name left out, the app's log for this launch and the last one, and recent playback sessions as codec, resolution, HDR and bitrate class. It has no titles, server names, addresses or passwords.

## Speech model

On Apple TV, generated subtitles and word-level muting use a speech model that runs on your device. It downloads once from the App Store as an Apple-hosted asset pack. The audio is processed on the device and is not uploaded.

## iCloud

If you turn on [iCloud Sync](iCloud-Sync), settings and an encrypted record of your sign-ins and Live TV sources go to your own iCloud account. They stay in your private iCloud and I cannot read them. It is off by default.

## Top Shelf and Siri

The Top Shelf row is built on your device and shown by tvOS. Siri searches your selected Plex server directly. See [Top Shelf and Siri](Top-Shelf-and-Siri).

## Questions

If something here is unclear or does not match what you see, open an issue. See [Reporting Bugs](Reporting-Bugs).

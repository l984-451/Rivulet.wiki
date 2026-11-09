# iPhone and iPad

Rivulet for iPhone and iPad plays from Plex, Jellyfin and Emby, runs Live TV, and is the only Rivulet app that downloads titles for offline viewing. It needs iOS or iPadOS 26.

Apple TV comes first for me and this app follows it, so most features exist on both. This page covers what is here, where it works differently, and what is left out. Signing in to a server is covered on [Connecting Plex](Connecting-Plex), [Connecting Jellyfin](Connecting-Jellyfin) and [Connecting Emby](Connecting-Emby).

<img src="https://raw.githubusercontent.com/l984-451/Rivulet/main/Screenshots/iOS/01-home.jpg" alt="Rivulet on iPhone, Home" width="240"> <img src="https://raw.githubusercontent.com/l984-451/Rivulet/main/Screenshots/iOS/03-show.jpg" alt="Rivulet on iPhone, a show" width="240">

## Getting it

Install it from the [App Store](https://apps.apple.com/us/app/rivulet-for-plex/id6756892857), or join the beta on [TestFlight](https://testflight.apple.com/join/TcCsF5As).

## Tabs and sidebar

On iPhone there is a tab bar with four tabs:

- **Home**: Continue Watching, your rows and the hero.
- **Library**: Downloads at the top (and Favorites, if you turned it on in Settings), then your movie and TV libraries, grouped by server, with a Playlists row for each server that has video playlists. Music and photo libraries are not listed.
- **Live TV**: What's On or the Guide, plus a Recordings button when a source can record.
- **Search**: the search tab sits at the end of the bar.

On iPad the tab bar becomes a sidebar. Each of your libraries, your Playlists and Downloads get their own row under Library, so you don't have to open the Library tab first. If you narrow the window with Split View or Stage Manager, the sidebar rows fold back into the Library tab and the page you had open stays open. A big iPhone in landscape shows the Library list beside the library, but it keeps the tab bar.

With more than one server signed in, each server's libraries are listed on their own and labelled by server. Continue Watching is the one place where servers merge: the same title on two servers shows up as one card.

The tab bar shrinks as you scroll down. Scroll back up to bring it back.

## The Account sheet

Every tab has your profile picture at the top. Tap it to open **Account**. Everything outside browsing lives here:

- Your Plex profile, with **Switch Profile** when your Plex Home has more than one. See [Profiles](Profiles).
- **Servers**: which of your Plex servers are on. Tap a server to turn it on or off. Below it, a Jellyfin Server row and an Emby Server row for signing in to those.
- **Settings**: Home, Library, Playback, Downloads, App Icon and Live TV.
- **iCloud Sync**: see [iCloud Sync](iCloud-Sync).
- **About**: version, Changelog and Licenses.
- **Sign Out** of Plex. If your sign-in is shared through iCloud, it asks whether to sign out of this device only or all devices.

A restricted Plex profile doesn't see the server, Live TV, iCloud or sign-out options. Those go to the account owner.

## Settings

| Page | What is on it |
|---|---|
| Home | Which sources the hero shows (Trending, Continue Watching, Recently Added, Watchlist, Favorite Movies, Favorite TV Shows), which playlists the hero can show, Reset Hero, and Rows, where you choose which Home rows appear and drag them into order with Edit. |
| Library | Playlists (on by default; lists each server's video playlists under Library) and Favorites (off by default; lists favorite movies and shows from every server under Library). Favorites only appears when a server supports it. |
| Playback | Audio & Subtitles, Streaming Quality, Skip Buttons, Skip Markers, At the Credits, Upscale SD and 720p, Community Markers. Details below. |
| Downloads | Download Quality, Download over Cellular, Storage Used and Delete All Downloads. |
| App Icon | Default, Simple Colour, Simple White or Pixel. |
| Live TV | Your sources, the default layout and suggestions. See [Live TV Sources](Live-TV-Sources). |

### Playback settings

- **Audio & Subtitles**: Audio Language, Subtitles, Subtitle Language and SDH Subtitles. These are saved for each Plex profile. See [Subtitles](Subtitles) and [Audio](Audio).
- **Streaming Quality**: one picker for Home and one for Away. Home starts on Original and Away starts on Auto. Away covers cellular, a personal hotspot, Low Data Mode and any connection outside your home network. Auto converts only when the file won't fit your connection. See [Streaming Quality](Streaming-Quality).
- **Skip Buttons**: how far Skip Back (10 seconds by default) and Skip Forward (30 by default) jump. Choices are 5, 10, 15, 30 and 60 seconds. A double tap on the picture uses the same numbers.
- **Skip Markers**: Intros, Recaps and Commercials, each set to Manual (a skip button shows), Automatic (it skips on its own) or Off.
- **At the Credits**: what happens when credits start. Up Next opens the next episode card right away. Skip Button shows only Skip Credits and opens Up Next at the end. Nothing waits for the end.
- **Upscale SD and 720p**: sharpens video smaller than your screen with Apple's machine learning upscaler. It uses more power and turns itself off if the device can't keep up.
- **Community Markers**: fills in intro and credits markers Plex is missing, from introdb.app. Only the show's IMDb ID and the episode number are sent.

## Playing something

Tap a title to open its page, then Play. A page can also have a Download button, a Watchlist button on Plex, and extras for the season you pick on a show.

The player is dark and modelled on the iOS system player.

- Tap the picture to show or hide the controls.
- Double tap the left or right side to skip back or forward.
- Pinch to fill the screen or fit it.
- Swipe down to close the player. If Picture in Picture is possible and something is playing, the swipe starts Picture in Picture instead.
- Along the top: Close, Picture in Picture, AirPlay and Mute.
- Along the bottom: the scrubber (with preview pictures while you drag), then menus for Playback Speed, Quality, and Audio and Subtitles.
- The Audio and Subtitles menu has Audio, Subtitles (with Search for Subtitles when your server can search), an Audio Delay section with Earlier and Later, and a Subtitle Height section with Lower and Higher.
- Skip Intro, Skip Credits and Next Episode show up as a button at the bottom right when they apply.
- On a live channel there is a LIVE label and a Go Live button instead of a normal scrubber.

With a hardware keyboard on an iPad, Space plays and pauses, Left and Right arrows skip (not on a live channel), and Escape closes the player. A pointer brings the controls up when you move it and hides itself over the picture when the controls are down.

### Picture in Picture

Picture in Picture works where the system allows it, and the button only appears when it does. Tapping the Picture in Picture button, swiping down while playing, or leaving the app while video plays moves the video into a floating window. Tapping the restore button in that window brings the full player back, and closing the window ends playback.

### Lock screen and Control Center

Playback shows on the Lock Screen, in Control Center and on AirPlay screens, with play, pause, skip and (for non-live video) seeking. Live channels have no seeking there.

### Leaving the app

Video keeps going in Picture in Picture when you leave the app. A session you paused and left alone for a while gets torn down, and Rivulet rebuilds it at the same spot when you come back.

## Downloads

Downloads are only on the iPhone and iPad. They save a movie or an episode to the device so you can watch it with no connection to your server.

### Downloading

1. Open a movie or an episode and tap the round download button next to Play.
2. For a whole season, open the show, pick the season, and choose **Download Season** from the season menu.
3. Open the **Library** tab (on iPad, the Downloads row in the sidebar) and then **Downloads** to see progress.

The button on the title page then shows a progress ring. Tap it for a menu with **Cancel Download**. If a download fails, the menu has **Retry Download**. When it finishes the button turns into a filled arrow with **Play** and **Remove Download**. The same Download, Remove Download and Download Season items are in the long-press menu on a title.

Downloads work with Plex, Jellyfin and Emby, with these conditions:

- **Plex**: the server converts the file first when you pick a smaller size, and the row says Preparing on Server while it does. Original saves the file as it is on the server.
- **Jellyfin and Emby**: you always get the original file. Your account on the server must be allowed to download (administrators are, and other users need downloading turned on). The download button stays dimmed when it isn't.
- A title from a Plex server you have since turned off or signed out of can't be downloaded again, because its ID only means something on that server.

### Download settings

Account, Settings, Downloads:

- **Download Quality**: Original, or a smaller converted size (8, 4, 2, 1.5 Mbps or 720 kbps steps, as the picker lists them). Only Plex converts. If you pick a size at or above the file's own bitrate, you get the Original.
- **Download over Cellular**: off by default. With it off, downloads wait for Wi-Fi when you are on cellular, a personal hotspot or Low Data Mode, and the row says Waiting for Wi-Fi.
- **Storage Used**: what the downloads take on this device, posters and subtitles included.
- **Delete All Downloads**: removes every download on the device, for every profile.

### The Downloads list

Movies are listed together, then each show season by season. Tap a finished download to play it. Tap a failed one to retry, and tap a paused one to resume. Swipe a row for Pause, Resume and Delete (or Cancel while it is still running).

Row states you will see: Waiting for Wi-Fi, Waiting for Server, Preparing on Server, Downloading (with size so far), Paused, Failed with a reason, and Downloaded with the size.

The list works with no server at all, including when you are signed out or the server is unreachable. If Home or a library fails to load, the error screen offers **Go to Downloads** when you have some.

Downloads are kept per Plex profile. A restricted profile only sees its own. Downloaded files are excluded from iCloud and device backups.

While downloads run, the system shows a Live Activity with their progress, and the app keeps working in the background to finish them.

### Offline progress

Where you stop in a downloaded title is kept on the device. When there is no connection, those positions and watched marks are saved and sent to your server the next time it can be reached. When you play a download again, the resume point is whichever is newer, the server's or the one saved offline.

## Live TV

The Live TV tab shows What's On or the Guide, and a Layout switch at the top changes between them. With no source added you get an Add Source screen. If any of your sources can record, a Recordings button appears at the top.

In the Guide, **Now** jumps back to the current time, and the filter button picks All Channels, Favorites or a channel group. Tapping a programme opens its sheet with Watch, Record (when the channel's source can record) and Add to Favorites. Touch and hold a channel or programme for the same actions in a menu. Adding sources is in Account, Settings, Live TV. See [Live TV Sources](Live-TV-Sources) and [Watching Live TV](Watching-Live-TV).

## Running on a Mac

The iPhone and iPad app also runs on Apple silicon Macs as a Designed for iPad app. It is the same app as on the iPad, installed from the same page, and Rivulet shows up as "Mac" in Plex's list of devices. For a real Mac app with a window, a menu bar and keyboard shortcuts, see [Mac](Mac).

## Compared with Apple TV

Not in the iPhone and iPad app:

- Music, Photos and Insights. There is no music player on iPhone or iPad, and photo libraries are Apple TV only.
- Multiview, the Live TV scoreboard, Top Shelf and Siri integration, and Content Filtering.
- The Discover tab. A Plex Watchlist can feed the Home hero, but Discover as a page isn't there.
- Collections as their own list in a library. Library grids show titles, and collections turn up in search.

Only on iPhone and iPad: Downloads, Picture in Picture and the lock screen controls.

Between servers: the Watchlist is Plex only, Plex converts downloads to smaller sizes while Jellyfin and Emby send the original file, and everything else works the same on all three.

I build every feature for both apps where the platform allows it, so a gap that isn't listed above is a bug. See [Reporting Bugs](Reporting-Bugs).

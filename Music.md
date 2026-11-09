# Music

Rivulet plays music from the music libraries on your Plex, Jellyfin and Emby servers, on Apple TV. I modeled the layout on Apple's Music app for tvOS. There are no Music screens in the iPhone, iPad or Mac apps yet.

<img src="https://raw.githubusercontent.com/l984-451/Rivulet/main/Screenshots/tvOS/08-music-library.jpg" alt="Music library" width="49%">
<img src="https://raw.githubusercontent.com/l984-451/Rivulet/main/Screenshots/tvOS/09-now-playing.jpg" alt="Now Playing" width="49%">

## Requirements

- Apple TV with the Rivulet tvOS app.
- A music library on a signed-in server. See [Connecting Plex](Connecting-Plex), [Connecting Jellyfin](Connecting-Jellyfin) and [Connecting Emby](Connecting-Emby) if you have not signed in yet.
- Nothing else to turn on. Every music library on a signed-in server shows up in the sidebar by default, and the Home screen gets a "Recently Added in" row for each one.

If a music library is missing from the sidebar, open Settings, then Sidebar, and check that its toggle is on. You can also reorder libraries from that page.

## Servers

| | Plex | Jellyfin | Emby |
|---|---|---|---|
| Browse and play | Yes | Yes | Yes |
| Playlists (view, create, add to) | Yes | Yes | Yes |
| Favorites | Yes | Yes | Yes |
| Synced lyrics | Yes, from an LRC lyric file | Yes, when the lyrics have timestamps | Only when the track has a timed lyric file next to it |

With more than one server signed in, each server's music library is its own sidebar entry. Music is never merged across servers. Music plays from the Plex server you have selected, so music libraries on your account's other Plex servers do not show up.

## The library

Open a music library from the sidebar. The left column lists categories and the right side shows what you picked. The right side follows focus as you move down the list, so there is no need to press Select.

| Category | What it shows |
|---|---|
| Recently Added | Albums, newest first. No sort or filter buttons here. |
| Playlists | Your playlists, with a count. Smart playlists are included. |
| Artists | Artists as round tiles. |
| Albums | Album covers with the artist underneath. |
| Songs | Every track in a list. Select plays from that song onward. |

Below the categories is a Genres list with one row per genre on the server. A genre page lists that genre's albums.

Press Menu from the right side to jump back to the category list.

### Play, Shuffle, Filter and Sort

Artists, Albums, Songs and genre pages have a row of buttons above the grid.

- **Play** starts everything in the current view, in order.
- **Shuffle** starts everything in a random order.
- **Filter** (Artists, Albums, Songs) switches between All and Favorites.
- **Sort** changes the order:
  - Albums and genres: Title, Artist, Year, Recently Added.
  - Songs: Title, Artist, Album, Recently Added.
  - Artists: Name, Recently Added.
  - Playlists: Title, Recently Added. Playlists only get the Sort button.

Sort and Filter choices are kept while the app is open and reset on the next launch. A queue built from Songs, or from one request for a very large library, holds up to 2,000 tracks, so Play there starts the first 2,000 in that order.

## Albums, artists and playlists

**Album page.** Artwork on the left, the track list on the right. The header shows the title, artist, genre and year, with Play, Shuffle and a More (three dots) button. Multi-disc albums get "Disc N" headings. The total song count and length sit under the list. Select on a track plays the album from that track.

**Artist page.** Play, Shuffle and More, then the artist's albums. If your server has a biography, an About card appears at the bottom. Select on it to read the full text.

**Playlist page.** The same layout as an album, with the playlist's tracks in order. Smart playlists are labeled "Smart Playlist". A playlist longer than 2,000 tracks plays a 2,000 track window of itself.

### The long-press menu

Hold Select on any album, artist, playlist or song for a menu. The More button on an album, artist or playlist page shows the same options.

- Play and Shuffle (albums, artists and playlists)
- Go to Artist (albums and songs) and Go to Album (songs)
- Add to Playlist (albums and songs), with New Playlist at the top of the list. Only playlists on the same server as the music are offered, and smart playlists are left out because servers do not accept new tracks in them.
- Play Next and Play After (Play After names the track it will follow)
- Favorite and Undo Favorite (songs only)

If nothing is playing, Play Next and Play After start the music.

## Now Playing

Starting a track from Play, Shuffle or a song row opens Now Playing. Artwork is on the left over a wash of its own colors, the timeline is near the bottom, and a row of round buttons sits above it.

You can get back to it from the app's main sidebar, where a Now Playing pill with the track and artist sits next to your profile while music plays, or from the Now Playing row at the top of the Music sidebar. Music keeps playing when you leave, so you can browse the rest of Rivulet while it plays. If you come back to the app while music is playing, Now Playing opens itself.

### Controls

- **Timeline:** Select pauses or resumes. Click Left or Right to go to the previous or next track. Hold Left or Right to rewind or fast forward, and press Menu to cancel and go back to where you started. On a touch remote, swipe Left or Right to skip.
- **Previous:** if you are more than 4 seconds into a song, it restarts the song first. Press again to go to the previous track.
- **Play/Pause** on the remote works from anywhere on the screen.
- **Favorite** (star): marks the track. On Plex a favorite is a rating above three stars. On Jellyfin and Emby it is the favorite flag.
- **More** (three dots): Add to Playlist, Go to Album and Go to Artist.
- **Info:** the track's title, artist, album, year and audio format (codec, sample rate, bit rate), with the Go to rows.
- **Shuffle and Repeat** are on the queue view (below). Repeat cycles through off, all and one. A track that ends on its own repeats under Repeat One, and Next still moves on.

The controls hide after 5 seconds on the timeline or 8 seconds on a button. Press any direction to bring them back. Menu hides the controls first, and a second Menu press closes the page.

### Lyrics

If the track has synced lyrics, the Lyrics toggle at the bottom right is active and the artwork slides left to make room. The line being sung is highlighted and the column follows along. Rivulet remembers whether you left lyrics on, and opens the next track the same way.

Only lyrics with timestamps are shown. A track with plain, untimed lyrics shows nothing, and the Lyrics toggle is dimmed. Plex times whole lines, so the highlight moves one line at a time.

With the controls hidden you can browse the lyrics:

- Up and Down step one line at a time. Hold to keep going.
- On a touch remote, drag up or down on the touch surface.
- A timestamp appears on the line you stopped on. Select there to jump the song to that line.
- Menu steps back from a browsed line. After about 10 seconds of no input the column goes back to the line being sung.

### Queue

The Queue toggle (next to Lyrics) shows the tracks you already played on the left, the current track in the middle and what is coming on the right. Select on a card jumps to it. Shuffle and Repeat appear here.

Turning Shuffle off puts the remaining tracks back in their original order. Play Next and Play After from any long-press menu add to this queue.

## HomePod, AirPods and the system Now Playing

Music uses the system Now Playing, so Control Center on your iPhone, a HomePod set as the Apple TV's output, AirPods and the Siri Remote all work. Play, Pause, Next, Previous, seek, Shuffle and Repeat are wired up. The system view shows the title, artist, album and artwork.

On tvOS, picking the Rivulet entry in the system Now Playing does not tell the app to open Now Playing. If you leave and come back to Rivulet while a song plays, Now Playing opens on its own.

## What stops the music

Starting a movie, a show or a Live TV channel pauses the music. The song does not resume by itself. Switching profiles stops the music and clears the queue, because the queue belongs to the profile that built it.

Plays are reported back to your server, so a finished track counts as played.

## Formats

Codecs that Apple's own player cannot decode (TrueHD, DTS and Opus, for example) go through Rivulet's playback engine, so those files still play. On Jellyfin, files Apple's player cannot play directly come from the server as an AAC transcode.

## Known limits

- Music is Apple TV only. The iPhone, iPad and Mac apps have no music browser or player yet.
- There are no Music settings. Crossfade, loudness normalization and quality badges are not available.
- Audiobook (book) libraries do not show up in Rivulet. A Music Videos library on Jellyfin or Emby opens as a video library, not in the music player.
- On Plex, a lyric stream your server lists but cannot deliver shows no lyrics.

Something broken? See [Troubleshooting](Troubleshooting) and [Reporting Bugs](Reporting-Bugs). For other audio topics see [Audio](Audio), and for playlists of videos see [Collections and Playlists](Collections-and-Playlists).

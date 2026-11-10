# The Player

This page covers the video player on Apple TV: the controls, scrubbing, skip buttons, Up Next, resuming, versions, and the Settings that change them. The iPhone, iPad and Mac players are at the end. Live TV has its own page, [Watching Live TV](Watching-Live-TV).

I modeled the controls on the system player in Apple's own apps, so most of it will feel familiar. I measured the layout against that player and matched how it moves.

## Using the remote

With the controls hidden:

| Press | What it does |
|---|---|
| Select | Brings up the controls with the scrub bar focused. Press Select again to pause or play. |
| Play/Pause | Pauses or plays, whatever has focus. |
| Left or Right (tap) | Skips back or forward. The default is 30 seconds forward, see [Skip lengths](#skip-lengths). |
| Left or Right (hold) | Fast forward or rewind. See [Scrubbing](#scrubbing). |
| Up | Opens the controls on the first button in the top row. |
| Down | Opens the Info pane. |
| Menu | Leaves the player. |

Menu closes things one layer at a time. If a menu or pane is open it closes that. Next it hides the controls, and after that it leaves the player. While a skip countdown is running, Menu cancels the countdown first.

Every kind of remote works: the Siri Remote touch surface, the iPhone Remote, the click ring, IR and HDMI-CEC remotes, and keyboards. On a clickpad Siri Remote you can also turn your finger around the ring while the scrub bar has focus to scrub.

## The controls

Press Select (or Up) and the controls come up over the bottom of the picture. From top to bottom:

**Title.** The show or movie name, with the season and episode above it for TV.

**Button row.** Round buttons, left to right:

| Button | What it does |
|---|---|
| Subtitles | Opens the subtitle menu. Hold it to turn subtitles on or off. A "Subtitles on" or "Subtitles off" note shows at the bottom right. It looks dim when the title has no subtitle tracks. See [Subtitles](Subtitles). |
| Audio | Audio track, Audio Adjustments and the audio Delay control. See [Audio](Audio). |
| Speed | 0.5x, 1x, 1.25x, 1.5x or 2x. The current speed is checked. A new viewing starts at 1x. If you move on to the next episode through Up Next, the speed you picked stays. |
| Content Filter | Only shows while Content Filtering is on in Settings, and not on a restricted Plex profile. The menu has Filtering On and Pause for This Title, which pauses filtering for this title only. See [Content Filtering](Content-Filtering). |
| Quality | Pick a streaming quality for this viewing. Auto tells you what it is playing right now. See [Streaming Quality](Streaming-Quality). |

**Scrub bar.** Elapsed time on the left, time remaining on the right.

**Tabs under the bar.** Info, Chapters, Up Next, Insights and Details. Moving across them while a pane is open switches the pane. Some only appear when they have something to show:

- Chapters appears when the title has chapters.
- Up Next appears for TV episodes. When you started from a playlist it is called Playlist instead.
- Insights appears when there is cast or trivia for the title (not on Live TV). See [Insights](Insights).

Panes close by themselves after 8 seconds if you stop moving across the tabs. They stay open while focus is inside the pane.

### Info

A card with the poster, title, summary, genre and runtime, and badges for content rating, resolution (4K, HD or SD), Dolby Vision or HDR, and CC when there are subtitles. Select on the summary to read all of it. **From Beginning** restarts the title.

### Chapters

A row of cards, one per chapter, with a picture. The one you are in says "Watching". Select a card to jump to that chapter. If your server has no picture for a chapter, Rivulet uses a preview frame, or decodes one from the video.

### Up Next

The episodes of the current season as a row of cards. The labels read Watching, Up Next, Watched, or the episode number. At the end of a season the next season's first episode is added. Select one to play it. Playlists get the same row with the playlist's entries, labeled Watching, Movie or the season and episode.

### Details

Technical information about what is playing, in sections:

- **VIDEO**: mode (Direct Play, Direct Stream or Transcode), format, color, codec, resolution, dimensions, frame rate, bitrate. For Dolby Vision it also shows the profile and what it is playing as, for example "Profile 8.1 (converted)" or "HDR10 Base Layer". With upscaling on, it shows that too.
- **AUDIO**: mode, and Enhance Dialogue if you have it on in tvOS.
- **FILE**: file name, container, size, duration, plus the audio and subtitle tracks the file carries.
- Live numbers that update as you watch: decode and stream details, buffer and network (buffer length, throughput, A/V sync, dropped frames), and an ENGINE section with internal counters. The live numbers only exist on the main player route. When the player falls back to a server transcode, you get the file information only.

Open this pane when something stutters. The numbers here are what I ask for in a [bug report](Reporting-Bugs).

## Scrubbing

Put focus on the scrub bar (press Select with the controls hidden) and use the touch surface or the arrows.

- **Tap Left or Right:** skip back or forward by your skip length.
- **Hold Left or Right:** fast forward or rewind starts at 8x. Each extra click in the same direction steps up through 24x, 48x and 96x, then keeps doubling to a top speed of 1536x. A click the other way steps back down and then reverses.
- **Select:** commits to wherever you are.
- **Down:** cancels and goes back to where you started.
- **Up:** snaps to the next chapter in the direction you are travelling.
- **Menu:** also cancels.

While you scrub, the bar shows a preview picture. Plex servers supply them from their video preview thumbnails and Jellyfin servers from trickplay. Emby has no source for them, and neither does a Plex or Jellyfin title that has none generated. In those cases Rivulet decodes frames from the video itself, which is slower to appear.

On a keyboard, holding Shift while pressing an arrow skips 30 seconds.

## Skip lengths

Settings > Playback > Remote has two rows:

| Setting | Options | Default |
|---|---|---|
| Skip Forward | 5, 10, 15, 30 or 60 seconds | 30 seconds |
| Skip Back | 5, 10, 15, 30 or 60 seconds | Follows Skip Forward until you set it |

These are what a single tap of Right or Left does. After you skip back, subtitles turn on briefly so you can catch what was said. That follows the Apple TV setting Show on Skip Back, which is on by default, and covers skips back of up to 30 seconds in total. Playing past the point you skipped back from, skipping forward past it, scrubbing or skipping an intro turns them off again. To stop it, turn off Show on Skip Back: on tvOS 27 it is in Settings > Accessibility > Subtitles and Captioning > Automatic Subtitles, and on tvOS 26 in Settings > Video and Audio > Automatic Subtitles.

## Skip Intro, Skip Credits and the other skip buttons

When your server knows where an intro, recap, ad break or the credits are, a pill appears at the bottom right: **Skip Intro**, **Skip Recap**, **Skip Ad** or **Skip Credits**. For intros, recaps and ads it shows up about five seconds before the marker starts. Skip Credits shows from the start of the credits. With the controls hidden, the pill holds focus, so one press of Select skips. Press Menu to hide the pill until the next marker. The controls still offer it.

Where the markers come from:

- **Plex** supplies intro and credits markers it has detected.
- **Jellyfin** supplies what its media segments carry: intro, outro (used as credits), recap and commercial. Older servers and servers without a segment source have none.
- **Emby** supplies markers it has stored in the item's chapters.
- **Community Marker Database** fills gaps. It is off by default. Turn it on and Rivulet looks up missing intro, recap and credits markers from introdb.app, sending only the show ID and episode number. Your server's markers always come first.

Settings > Playback > Skip Buttons:

| Row | Options | What it controls |
|---|---|---|
| Intro | Off, Manual, Automatic | Manual shows the button. Automatic skips after a short countdown. Off never shows it. |
| Ads | Off, Manual, Automatic | The same, for ad breaks. |
| Recap | Off, Manual, Automatic | The same, for recaps. Recap markers mostly come from the community database. |
| Community Marker Database | On or Off | Described above. |

Automatic is a five second countdown. The pill shows the seconds left while it runs, and Menu cancels it and leaves the button up so you can still press it yourself.

Credits work a little differently. They are set by **At the Credits** below.

## Up Next and autoplay

When an episode ends, Rivulet shows an Up Next card for the next episode with **Play Now** and **Dismiss**. If the countdown is on, it counts down and plays the next episode on its own. With the countdown off the button reads **Play Next** and nothing plays until you press it. Press Menu and the card folds into an Up Next pill so you can still watch the credits. At the end of the last episode the card reads "End of Series".

Settings > Playback has an Autoplay group and a few related rows:

| Setting | Options | What it controls |
|---|---|---|
| Countdown | Off, 5, 10 or 20 seconds | How long Up Next waits before playing the next episode. Off turns autoplay off. The default is 5 seconds. |
| Limit | Off, 1 More Episode, 3, 5, 10, 15 or 20 More Episodes | How many more episodes play on their own after the one you picked. After that, the next one waits for you. Off means no limit. |
| At the Credits | Up Next, Skip Button, Nothing | What shows when the credits start. |

At the Credits in detail:

- **Up Next** opens the next episode card as the credits start, with its countdown.
- **Skip Button** shows only Skip Credits during the credits and opens Up Next at the end of the file.
- **Nothing** shows no button or card until the end of the file.

When a title has no credits marker, Up Next opens one countdown length before the end, so autoplay starts as the file finishes. That only happens once you have watched at least 85 percent of it, and only on files longer than a minute.

Countdown decides whether anything autoplays, whichever At the Credits choice you pick.

## Trailers Before Movies

Settings > Playback > Trailers Before Movies can play trailers and your server's pre-roll video before a movie. Options are Off and 1 through 5. It is Off by default.

- It is for Plex only. Your server's Cinema Trailers settings choose what plays. Rivulet only asks for the number you pick.
- It only runs when you start a movie from the beginning. Resuming a movie, playing from a playlist and playing an episode skip it.
- The skip pill reads **Skip Trailer** while one is playing.

## Resuming

A title counts as in progress once you are more than 2 percent through it. An accidental start of a few seconds does not count. Past 90 percent it counts as finished, the same line Plex uses, so it drops out of Continue Watching and shows as watched instead of offering to resume. Between those two, the Play button says **Resume** and playback picks up where you stopped.

A rewatch has a resume point too. If you are partway through a movie you have seen before, Rivulet offers to resume it. Jellyfin and Emby items use the same 2 and 90 percent lines when the server gives a runtime.

Two settings in Settings > Playback > Resume change how that feels:

| Setting | Default | What it does |
|---|---|---|
| Instant Resume | On | Selecting a Continue Watching tile resumes at once. Off opens the preview page first, like any other row. Turning it off also turns off the prompt below. |
| Resume or Restart Prompt | Off | Starting something in progress from Home, a library or Search first asks "Resume Playback?" with **Resume from** the time, or **Start from Beginning**. |

You can always restart from inside the player with **From Beginning** on the Info card.

## Versions of a title

If your server has more than one file for a title (a 4K and a 1080p, say), Rivulet picks one for you: highest resolution first, then dynamic range (Dolby Vision, then HDR10, then HLG, then SDR), then bitrate. Your streaming quality setting can cap that. When you play the next episode through Up Next, it keeps the resolution tier of the one you were watching.

To pick a file yourself, open the title's detail page and press the Versions button (a round button with a stack icon, next to Info or Watchlist). Long-pressing a tile on Home also offers **Play Version**. The list shows each version's name, resolution, range, codec, audio and file size under **Play Version**. The pick plays once. Rivulet does not remember it for next time.

Plex, Jellyfin and Emby all work this way.

## Pausing

Pause and the controls stay up. After about 10 seconds paused, the controls fade out and the screen shows the title's artwork and logo. After 2 minutes paused, it dims further, a guard against burn-in on OLED TVs. Any button press brings the controls back.

## Leaving the app and coming back

Press Home or switch apps and the player stops its pipeline. When you return it reloads at the same position. If you were playing, it reloads on return. If you were paused, it waits until you press play. Either way expect a short pause while it reconnects.

## Audio output and HomePod

Rivulet sends audio through tvOS, so it goes wherever the Apple TV's audio output is set. If you set a HomePod as the default output, that is where it plays. Formats, receivers and the audio settings are covered in [Audio](Audio).

## iPhone and iPad

The iPhone and iPad player is a separate player with touch controls. See [iPhone and iPad](iPhone-and-iPad) for the rest of that app.

- **Tap** the picture to show or hide the controls. They hide on their own after 3 seconds while playing.
- **Double tap** the left or right half to skip back or forward. Repeated taps add up, and a small badge shows the total.
- **Pinch** to fill the screen or fit it.
- **Swipe down** to leave. If the video is playing and Picture in Picture is possible, it goes to PiP instead of closing.
- **Top bar:** Close, Picture in Picture, an AirPlay button, and Mute.
- **Bottom bar:** the scrub bar, a speed menu (0.5x, 0.75x, 1x, 1.25x, 1.5x, 2x), a Quality menu, and one menu for Audio and Subtitles. That menu has the audio and subtitle tracks, an Audio Delay control, Search for Subtitles, and a Subtitle Height control.
- **Keyboard** (iPad, or a Mac running the iPad app): Space plays and pauses, Left and Right skip, Escape closes.

**Picture in Picture.** Starting PiP closes the full screen player and keeps the video in a floating window. The restore button brings the full screen player back, and closing the window ends playback. Playback also starts PiP on its own when you leave the app while playing inline, where the system allows it.

**Now Playing.** Control Center and the Lock Screen show the title with play, pause, skip and a seek bar (not for live channels). The skip buttons use your Skip Back and Skip Forward lengths. On iPhone and iPad those default to 10 seconds back and 30 forward. The screen stays awake while the video plays. You can also change audio and subtitle tracks from Control Center.

iOS settings live in Account > Playback. They cover streaming quality, Skip Back and Skip Forward, the skip markers (Intros, Recaps and Commercials, each Off, Manual or Automatic), At the Credits, Upscale SD and 720p, and Community Markers. Four things from the Apple TV list are not there: Countdown, Limit, Instant Resume and the Resume or Restart Prompt. Up Next on iPhone and iPad always counts down 5 seconds once the episode ends and has no limit. Near the end (at the credits, or the last 30 seconds) a Next Episode button shows at the bottom right. When the countdown runs it reads "Next Episode in 5" with a cancel button beside it. Note that the At the Credits help text there mentions Countdown, which only exists on Apple TV and Mac.

The iPhone and iPad player has no Info card, Chapters row, Details pane or Insights. Those are Apple TV only.

## Mac

The Mac player has a scrub bar, Skip Back and Skip Forward buttons, a volume control, speed and Quality menus, Chapters, Playlist (when there is one), Picture in Picture and an audio and subtitle menu with Audio Delay, Search for Subtitles and Subtitle Height. It has no Info, Details or Insights panes. Its Playback settings match the Apple TV ones for skip lengths, markers, At the Credits, Countdown, Limit and Trailers Before Movies. See [Mac](Mac).

## Related

- [Subtitles](Subtitles) and [Audio](Audio)
- [Streaming Quality](Streaming-Quality)
- [Video and HDR](Video-and-HDR)
- [Insights](Insights)
- [Content Filtering](Content-Filtering)
- [Settings Reference](Settings-Reference)
- [Troubleshooting](Troubleshooting)

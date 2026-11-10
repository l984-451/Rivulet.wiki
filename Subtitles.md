Rivulet plays text, styled (ASS/SSA) and image subtitles, external subtitle files, and live TV captions. Below: what plays, the settings that pick a track for you, the player controls, and generated subtitles for titles that have none.

For the player's other controls, see [The Player](The-Player). For audio settings, see [Audio](Audio).

## What plays

| Kind | Examples | Notes |
|------|----------|-------|
| Text | SRT, WebVTT, plain embedded text | Drawn in your Apple TV caption style. |
| Styled | ASS and SSA | Drawn with the author's styling, including signs and karaoke, with the fonts the file carries (Apple TV). |
| Image | PGS, DVB, VobSub | Shown as the picture the disc or broadcast made. |
| External files | Sidecar files your server lists next to the video | Show up in the track list like embedded ones. Plex also loads external image files such as .sup. Jellyfin and Emby offer external text files only. |
| Live TV | CEA-608 closed captions, teletext, DVB subtitles | Teletext starts on the page used in your region. |

Rivulet only shows subtitles your server lists. If you add a subtitle file next to a video, rescan the library.

### ASS and SSA on Apple TV

An ASS track is drawn the way its author set it up: fonts, colors, positions, moving signs. That happens when none of the Video Override options in your Apple TV caption settings are pinned. If you pin one (for example, you force your own text color), Rivulet falls back to plain captions in your system style. It keeps the position a line asked for and drops drawn shapes. I tried partly overriding styles, and it breaks signs and tracked text, so I went with all or nothing.

Styled ASS rendering is Apple TV only. On iPhone, iPad and Mac an ASS track plays as plain text, without the styling, signs or fonts.

### Transcoded playback

When your server transcodes the video, text subtitles on a Plex server are still drawn by Rivulet, so styling is kept. Image subtitles (PGS, VobSub) are burned into the picture by the server on that route. On Jellyfin, transcodes use the server's own subtitles.

## Settings

On Apple TV, go to Settings, Playback, Audio & Subtitles. These are saved for each Plex profile. iPhone, iPad and Mac have the same three choices in their own Playback settings.

| Setting | What it does |
|---------|--------------|
| Subtitles | Off, Foreign Audio or Always. With nothing saved, it starts as Foreign Audio in your device's language. |
| Subtitle Language | The language Rivulet looks for. Dimmed while Subtitles is Off. |
| SDH Subtitles | Prefers tracks for the deaf and hard of hearing, which also describe sounds and name who is speaking. Dimmed while Subtitles is Off. |
| Generated Subtitles (English) | Writes English subtitles from the dialogue when a title has none. See below. |

**Foreign Audio** shows subtitles when the audio is in another language, and forced subtitles otherwise. It suits most people. **Always** shows them on every title, and if a title's only track is a forced one, Always shows that.

**Forced Only** appears in the list only while it is already your saved mode. You cannot pick it from the list, and choosing a forced track in the player does not switch you to it.

Rivulet also follows what you pick in the player. Choose a different track and the next title and the next episode use it. With Foreign Audio, turning subtitles off applies to that title only, and the next title goes back to Foreign Audio.

If Closed Captions + SDH is on in your Apple TV's Accessibility settings (Subtitles and Captioning), Rivulet shows full subtitles on every title, SDH tracks first, in your saved language.

### Caption style

Rivulet uses the caption settings on your Apple TV (Settings, Accessibility, Subtitles and Captioning): style, font, size, colors, background, window and text edge. Size and placement match Apple's own player.

The player's Subtitles menu has a Style row that switches between the caption styles on your Apple TV. It changes the style for the whole system, same as in Settings. The row is missing if your Apple TV has only one style. Rivulet has no caption style settings of its own.

If you turn on Show When Muted in the Apple TV's Automatic Subtitles settings, Rivulet shows subtitles while the TV is muted and puts things back when you unmute (when the video plays directly). Your saved subtitle setting stays as it was, and a track you pick yourself while muted wins.

Show on Skip Back, in the same section, turns subtitles on for a moment after you skip back up to 30 seconds, and off again once playback passes where you were. It is on by default. Turn it off there if you don't want it; Rivulet has no switch of its own for it.

Where to find those switches depends on your tvOS version. Apple moved them in tvOS 27:

| tvOS | Automatic Subtitles (Show When Muted, Show on Skip Back) |
|------|-----------------------------------------------------------|
| 27 | Settings > Accessibility > Subtitles and Captioning |
| 26 | Settings > Video and Audio |

## In the player

Open the Subtitles button on the player controls.

- **On and Off.** On turns on the track Rivulet would pick for your language, or the one that was showing.
- **Style.** The system caption styles, described above.
- **Track list.** Every track the title has. Pick one to turn it on.
- **Hold Select on the Subtitles button** to turn subtitles off, and hold it again to turn them back on. A short note confirms it.
- **Search for Subtitles.** Asks your server to look up subtitles online and download one. See below.
- **Delay.** Moves subtitles earlier or later in steps of 0.1 seconds, up to 15 seconds either way. Delay is remembered for that movie, episode or channel.
- **Height.** Moves subtitles up or down in steps of 20 points: 15 steps down, into the black bars of a wide film, and 40 steps up, near the top of the screen. Height is a single setting that applies to every title.

Subtitles lift clear of the player controls while they are showing and drop back when they hide.

On Live TV the Subtitles menu has Delay and Height too. When the channel carries teletext subtitles it adds a Teletext Page row (Auto, 801, 888, 777, 150, 199), for broadcasters that do not flag their caption page. Live TV has no Search for Subtitles and no generated subtitles.

### Search for Subtitles

This row is only there when your server allows it, and only while a title plays from your library (not Live TV).

- **Plex:** any profile that is not restricted.
- **Jellyfin:** an administrator, or a user with subtitle management, and a subtitle provider plugin installed on the server.
- **Emby:** an administrator, or a user allowed to download subtitles, and a subtitle provider listed on the server.

iPhone, iPad and Mac have the same row, under the player's Audio and Subtitles menu.

1. Open the Subtitles menu while the title plays.
2. Select Search for Subtitles. Results are for your Subtitle Language.
3. Pick one. Rivulet shows "Downloading Subtitles…", then reloads at the same spot with the new track on.

If it fails you see "Couldn't Download Subtitles". If the server was slow to list the file, you see "Subtitles Didn't Arrive". Check that your server can download subtitles on its own first.

## Generated subtitles

Rivulet can write English subtitles from a title's dialogue, on your Apple TV, with no server and no outside service. Accuracy is middling. In my testing against real subtitle files, roughly 30 to 50 percent of the words came out different (some of that is the real file paraphrasing the dialogue). That is good enough to follow a plot and poor for names, jargon and fast talk. Use a real track when one exists.

- English only for now.
- Apple TV only, and only when the video plays directly (not a server transcode). Not on Live TV.
- The first time, Rivulet downloads a speech model (about 230 MB) from the App Store. The Subtitles menu row and the Settings row show the progress. If the download fails, the row says so and selecting it tries again.

Two ways to use it:

1. **From the menu.** Open the Subtitles menu and pick the English row that says Generated. Holding Select on the Subtitles button never starts the model download.
2. **Automatically.** Turn on Generated Subtitles (English) in Settings. It acts only when Subtitles is set to Always: a title with no subtitles in your language and English (or unlabeled) audio gets them written for you. If you turned subtitles off on that title, they stay off.

If you pick generated subtitles, they carry on to the next episode until one has a real English track, and then Rivulet switches to that. No preference is saved.

The same speech model is what the [Content Filter](Content-Filtering) uses to time muted words.

## Known limits

- The player only lists tracks your server reports, plus the generated English one on Apple TV.
- Styled ASS rendering, generated subtitles and the Delay stepper for on-demand titles are Apple TV only. iPhone, iPad and Mac have Height and Search for Subtitles but no Delay.
- For anything that looks wrong, see [Troubleshooting](Troubleshooting) and [Reporting Bugs](Reporting-Bugs).

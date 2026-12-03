# Video and HDR

Rivulet plays almost any video file your server has. H.264 and HEVC use the Apple TV's hardware decoder, everything else falls back to software, and HDR10, HDR10+, HLG and Dolby Vision all work. For the best picture, set up your Apple TV and TV using [Apple TV settings that matter](#apple-tv-settings-that-matter).

Playback runs on [AetherEngine](https://github.com/superuser404notfound/AetherEngine), an open source player built on FFmpeg. I give it the file your server offers and it handles the rest.

## Containers and codecs

| | Supported |
|---|---|
| Containers | MKV, MP4, WebM, MPEG-TS, AVI, WMV, OGG, FLV, and more |
| Hardware decode | H.264, HEVC (including 10-bit) |
| Software decode | AV1, VP9, MPEG-2, VC-1, MPEG-4 Part 2, and almost anything else FFmpeg can decode |
| Interlaced video | Deinterlaced on the GPU (mostly useful for Live TV) |

Software decode runs on the CPU. A very high bitrate 4K file in one of those codecs is where an Apple TV is most likely to struggle, especially an older model. If a file stutters, see [Troubleshooting](Troubleshooting).

On Plex, if a file has no direct play path, or the player fails to start it, Rivulet asks your server to transcode instead. That is covered in [Streaming Quality](Streaming-Quality).

## HDR formats

| Format | What happens |
|---|---|
| HDR10 | Plays as HDR10. |
| HDR10+ | Plays as HDR10+. Your TV has to support HDR10+ to use the dynamic metadata. |
| HLG | Plays as HLG. |
| Dolby Vision profile 5 | Plays as Dolby Vision on a Dolby Vision TV. |
| Dolby Vision profile 8.1 and 8.4 | Plays as Dolby Vision on a Dolby Vision TV. Profile 8.1 files carry an HDR10 base layer, 8.4 carries an HLG base layer. |
| Dolby Vision profile 7 | Converted on the fly to profile 8.1 on a Dolby Vision TV. See below. |
| Dolby Vision profile 8.2 | Plays its SDR base layer. |

### Dolby Vision profile 7 and FEL

Profile 7 is the dual layer format used on 4K Blu-ray rips. Apple TV only handles single layer Dolby Vision, so Rivulet converts profile 7 to profile 8.1 while it plays. It does this live, so your files need no preparation.

Profile 7 comes in two kinds, MEL (minimal enhancement layer) and FEL (full enhancement layer). A FEL file carries extra picture information in its second layer. Rivulet folds most of that second layer into the main picture's tone curves, which Apple's decoder then applies. You keep most of the benefit. Fine detail and film grain from the enhancement layer are lost.

On a Dolby Vision TV this happens automatically. To change it, go to Settings > Playback > Dolby Vision: FEL Curves is the default described above, Standard converts to profile 8.1 without the second layer, and HDR10 plays every Dolby Vision title as HDR10. A change applies from the next title. The player's Details tab shows what is happening on a "Playing As" line: "Profile 8.1 (converted)", "Dolby Vision", "HDR10 Base Layer" or "SDR". "TV not confirmed" is added when the Apple TV sent Dolby Vision to a Dolby Vision TV but could not confirm the TV switched modes.

### What happens without a Dolby Vision TV

When your TV does not do Dolby Vision, profile 7 and profile 8.1 files play their HDR10 base layer. Profile 5 is built for Dolby Vision TVs, and I have not measured what it looks like on one without.

Profile 8.2 files always play their SDR base layer.

### Panels that dislike Dolby Vision

If you would rather have HDR10, pick HDR10 in Settings > Playback > Dolby Vision. You can also set the Apple TV's output to HDR10 in its own Format setting (below).

## Apple TV settings that matter

These are Apple's settings. Rivulet tells the Apple TV what the video needs, and tvOS uses these to decide whether to switch the TV.

1. Open the Apple TV's **Settings**, then **Video and Audio**.
2. Under **Match Content**, turn on **Match Dynamic Range**. Without it, the Apple TV keeps one output mode and never switches the TV into HDR or Dolby Vision.
3. Turn on **Match Frame Rate** if you want 24 fps movies shown at 24 fps instead of converted to 60. Your TV will show a brief black screen while it switches, which is the TV re-syncing.
4. Under **Format**, pick the highest resolution your TV and HDMI cable handle (4K HDR if you can).

Real Dolby Vision needs two things: a Dolby Vision TV, and either Match Dynamic Range on or the Apple TV's output locked to Dolby Vision or HDR. If a Dolby Vision title only gives you HDR10, check those first.

Your TV should not drop to SDR between one Dolby Vision title and the next. If yours does, tell me, with the model of the TV (see [Reporting Bugs](Reporting-Bugs)).

## Upscaling SD and 720p

**Settings > Playback > Upscale SD and 720p** (Home Theater section, off by default). It sharpens SD and 720p video with Apple's machine learning upscaler before your TV scales it. It uses more power, and it stops by itself if the Apple TV can't keep up. HDR, Dolby Vision and Live TV play as they did before. iPhone, iPad and Mac have the same toggle in their Playback settings.

## Checking what is playing

On Apple TV, while a title plays, open the **Details** tab under the progress bar. It lists the video format, the Dolby Vision mode, a Mode line (Direct Play, Direct Stream or Transcode) for video, audio and subtitles, and your file's audio tracks. For video on the default player, Mode reads Direct Play. It also shows live stats: bitrate, frame rate, dropped frames, buffer and network throughput. More in [The Player](The-Player).

## Platform notes

- On Apple TV, set up HDR and Dolby Vision as described above.
- For iPhone and iPad, see [iPhone and iPad](iPhone-and-iPad).
- For the Mac app, see [Mac](Mac).
- Jellyfin and Emby items use the same player and the same HDR handling as Plex.

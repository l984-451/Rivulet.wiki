# Audio

Apple TV cannot bitstream audio, so every format goes through tvOS. AAC, Dolby Digital and Dolby Digital Plus go to tvOS as they are, and Atmos in Dolby Digital Plus reaches an Atmos receiver as Dolby MAT. Rivulet decodes TrueHD, DTS and the rest first, and they reach tvOS as multichannel audio, up to 7.1 for TrueHD and DTS-HD MA.

## What reaches your receiver

| Source audio | What Rivulet does | What your receiver sees |
|---|---|---|
| AAC, AC3, E-AC3, FLAC, ALAC | Handed to tvOS as it is | Whatever tvOS outputs for that format, the same as in Apple's own apps (Dolby Digital or multichannel PCM, depending on your Apple TV audio settings) |
| Atmos in E-AC3 | Passed through | Dolby Atmos, as Dolby MAT, on an Atmos receiver |
| TrueHD, DTS-HD MA | Decoded by Rivulet | Lossless multichannel PCM, up to 7.1 |
| DTS (core), Opus, Vorbis, PCM | Decoded by Rivulet | Multichannel audio |

Three details worth knowing.

- **Atmos from TrueHD plays as 7.1.** Rivulet decodes the TrueHD stream and sends 7.1 PCM, without the height channels. I had a Height Speakers setting for this for a while and removed it because of licensing uncertainty. Atmos in E-AC3, the kind streaming services and many rips use, still reaches your receiver as Atmos.
- **Your receiver will show PCM** for TrueHD and DTS-HD MA instead of the original format. The audio stays lossless.
- **Atmos needs an Atmos receiver or soundbar** wired to the Apple TV over HDMI, with Atmos available in the Apple TV's audio settings.

## Apple TV audio settings

Open the Apple TV's **Settings**, then **Video and Audio**, and look at the audio format options. These decide whether you get Dolby Digital or multichannel PCM for sources that are not Atmos. If you hear stereo on a surround title, check this first.

## HomePod and AirPods

HomePod is the reason I built a lot of this. Plex's own app never worked well for me when a HomePod was the Apple TV's audio output, so I tuned Rivulet for it, live channels included, where audio and video stay in sync on HomePod. Pick the HomePod as the Apple TV's output the usual way, from Control Center or the Apple TV's Settings.

AirPods and other Bluetooth headphones use the same system output. If sound lags the picture on a Bluetooth or AirPlay speaker, use the Delay control below.

## In the player

Open the audio menu from the player's bottom row. What you see, top to bottom:

1. **Audio Adjustments**, when your current output supports them: **Enhance Dialogue** (with Off, Enhance, Enhance More and Isolate levels where tvOS offers them, otherwise a switch) and **Reduce Loud Sounds**. These are Apple's system settings, the same ones the Apple TV app changes. They apply system wide, so turning one on here leaves it on in other apps.
2. **Audio Track**: every track in the file.
3. **Delay**: move the sound earlier or later in 10 ms steps, up to 2 seconds either way, to fix lip sync. It suits Bluetooth and AirPlay speakers that run behind. One setting covers everything you play, with no per-title value.

Each track row shows the language on top, and underneath, the format and channels, such as "TrueHD 7.1 Atmos" or "AC3 2.0". Commentary and audio description tracks are labelled as such.

The player's Details tab lists the audio tracks in the file and a Mode line for audio. Mode reads Direct Play for tracks passed to tvOS as they are, and Direct Stream for the ones Rivulet decodes first (TrueHD, DTS and the like).

## Audio language

**Settings > Playback > Audio Language** picks which track plays when a title has several.

| Choice | What it does |
|---|---|
| Plex Account | Follows the audio language set on your Plex account. This is the default. |
| Original | Plays the file's main track, at the best quality in its language. Good for anime and foreign films. |
| A specific language | Plays that language when the title has it. |

Commentary and audio description tracks are never picked automatically. Within a language, Rivulet takes the track with the most channels and the best codec. If the title has no track in your language, it tries English, then the file's default track.

If you pick a track in the player, that choice becomes your Audio Language setting for the next title too. On Plex it is saved per profile (see [Profiles](Profiles)).

If your Apple TV has Audio Descriptions turned on in its accessibility settings, Rivulet plays the audio description version of the track when a title has one.

## Platform notes

- The audio output details above describe Apple TV. On iPhone, iPad and Mac, the system decides how audio goes out to speakers, AirPlay and headphones. The player's audio menu has an **Audio Delay** control on both. Audio Language is in Account > Playback on iPhone and iPad and in the Playback tab of Settings on Mac. See [iPhone and iPad](iPhone-and-iPad) and [Mac](Mac).
- Audio behaves the same for Plex, Jellyfin and Emby titles.
- Live TV plays through the same player. See [Watching Live TV](Watching-Live-TV).
- Music has its own player. See [Music](Music).

Short answers to the questions people ask most, pulled from the GitHub issues and discussions. If something is broken, go to [Troubleshooting](Troubleshooting). If you want to report it, go to [Reporting-Bugs](Reporting-Bugs).

## The app

### Is Rivulet free?

Yes. It is open source under the [PolyForm Noncommercial 1.0.0](https://github.com/l984-451/Rivulet/blob/main/LICENSE) license. You can clone it, run it, modify it, share it and contribute back for personal, educational, research, hobby or any other noncommercial use.

You can't sell it, charge for access to it, or bundle it (or anything derived from it) into a paid app, product or service. Anything built from this code inherits that restriction.

### Is it affiliated with Plex, Jellyfin or Emby?

No. Rivulet is an independent project that Plex, the Jellyfin project and Emby neither make nor endorse. It includes no movies, shows, music or channels, so you bring your own server and media, or Live TV sources you are allowed to use.

### Which devices and OS versions work?

| Device | Minimum |
|---|---|
| Apple TV | tvOS 26 |
| iPhone and iPad | iOS 26 |
| Mac | macOS 26 |

Apple TV is the app I build for first. The iPhone, iPad and Mac apps follow it and share the same code underneath. See [iPhone-and-iPad](iPhone-and-iPad) and [Mac](Mac).

Install links are on [Getting-Started](Getting-Started). The Apple TV app is on the App Store, and there is a TestFlight beta. TestFlight sometimes sits on an older build for a day or two after a new version number: Apple reviews each version bump (1.1.1 to 1.2.0, for example) before testers get it. That is normal ([#540](https://github.com/l984-451/Rivulet/issues/540)).

### Do I need a media server?

No. If all you add is a Live TV source, Rivulet opens straight to Live TV and hides Search, Home, Discover and Watchlist. See [Live-TV-Sources](Live-TV-Sources).

### Do I need Plex Pass?

Rivulet doesn't check for one. Whatever Plex itself requires for a feature (Live TV and DVR on your server, for example) is Plex's rule and applies to your account whichever app you use. On iPhone and iPad, the Downloads screen tells you when Plex needs Plex Pass or a Remote Watch Pass to download away from home.

### What do Jellyfin and Emby need?

- Jellyfin 10.10 or newer. I test against 12.1. Sign in with a username and password, or with Quick Connect.
- Emby 4.8.11 or newer. I test against 4.10.2. Sign in with a username and password. There is no Quick Connect for Emby.

Emby Live TV only appears when your server has channels, because a free Emby server answers every Live TV request with an empty list. See [Connecting-Jellyfin](Connecting-Jellyfin) and [Connecting-Emby](Connecting-Emby).

### Can I use more than one server?

Yes. Plex, Jellyfin and Emby can all be signed in at once, and every Plex server on your account can be turned on or off under Settings > Servers > Plex. Each server's libraries stay separate and are labelled by server. The one exception is Continue Watching: with more than one server, it is a single row, and a title on two servers shows up as one card (matched on ids, never on the title).

### What is different between Apple TV, iPhone/iPad and Mac?

I want every feature on every app and every server type. The standing exceptions:

- Photo libraries are Apple TV only.
- Downloads are iPhone and iPad only.
- The watchlist is Plex only. Jellyfin and Emby have no watchlist.
- The Mac app has no libass layer, so ASS/SSA subtitles don't get the full styled rendering the Apple TV and iOS apps give them.

A gap that isn't on this list is a bug. Tell me.

### What languages does it speak?

English, German and Greek. Translation PRs are welcome ([#457](https://github.com/l984-451/Rivulet/issues/457)).

## Playback and formats

### My receiver shows PCM for a TrueHD or DTS-HD track

That is expected. Apple TV can't bitstream audio, so everything goes through tvOS. AAC, AC3, E-AC3, FLAC and ALAC are handed to tvOS as they are, and tvOS outputs them the way it does in Apple's own apps. TrueHD, DTS, DTS-HD MA, Opus, Vorbis and PCM are decoded by Rivulet first and reach tvOS as lossless multichannel audio. TrueHD and DTS-HD MA stay lossless at up to 7.1, but your receiver will show PCM. See [Audio](Audio).

### Does Atmos work?

Atmos carried in E-AC3 (the streaming kind) reaches an Atmos receiver or soundbar as Dolby MAT. Which format goes out also depends on the audio settings on your Apple TV.

TrueHD Atmos and DTS:X soundtracks play as lossless 7.1 without height channels. I had a Height Speakers setting that rendered those into a 5.1.2 or 5.1.4 layout. I removed it in build 122 because of licensing uncertainty, and it hasn't come back ([#493](https://github.com/l984-451/Rivulet/issues/493)). You can build it into your own copy: see [Full Dolby Vision FEL and height audio](Building-from-Source#full-dolby-vision-fel-and-height-audio).

### Why did Dolby Vision FEL disappear and come back?

I removed Profile 7 FEL in build 122 for the same licensing reason. It came back in 1.2.0 (124), using a different method in AetherEngine 7.61.0 ([#446](https://github.com/l984-451/Rivulet/issues/446), [#577](https://github.com/l984-451/Rivulet/issues/577)). It keeps most of the enhancement layer's picture, but fine detail and grain from that layer are lost, so it is not identical to the old method. On a Dolby Vision TV, Settings > Playback > Dolby Vision lets you switch to plain profile 8.1 (Standard) or HDR10. The old method, with both layers composed, can be built into your own copy: see [Full Dolby Vision FEL and height audio](Building-from-Source#full-dolby-vision-fel-and-height-audio).

### How does Dolby Vision work in Rivulet?

The video is passed through untouched, with its metadata, and labelled as Dolby Vision. The Apple TV's own Dolby Vision decoder applies the per-frame metadata. It is full Dolby Vision metadata, which an HDR10 picture with a Dolby Vision label would lack ([discussion 344](https://github.com/l984-451/Rivulet/discussions/344)).

| Source | Dolby Vision TV | Other TV |
|---|---|---|
| Profile 8.1, 8.4 | Dolby Vision | Plays its base layer |
| Profile 7 | Converted to 8.1, FEL layer mostly kept | HDR10 base layer |
| Profile 8.2 | Plays its SDR base | Plays its SDR base |

Profile 5 also plays as Dolby Vision. HDR10, HDR10+ and HLG play as they are. For Dolby Vision to engage, the TV has to be in a Dolby Vision mode, which in practice means turning on Match Dynamic Range on the Apple TV (or locking its output to HDR/Dolby Vision). The player's Details tab tells you what is being sent. Troubleshooting has the details: [no Dolby Vision](Troubleshooting#no-dolby-vision-or-the-picture-looks-sdr).

### Can I turn Dolby Vision off or prefer HDR10+?

On a Dolby Vision TV, pick HDR10 in Settings > Playback > Dolby Vision. It plays every Dolby Vision title as HDR10. The setting doesn't show on a TV without Dolby Vision, and there is no option to prefer HDR10+ yet ([#538](https://github.com/l984-451/Rivulet/issues/538), open).

### Which video codecs play?

H.264 and HEVC (including 10-bit) decode in hardware. AV1, VP9, MPEG-2, VC-1, MPEG-4 Part 2 and nearly everything else FFmpeg can decode play in software. Interlaced broadcasts are deinterlaced on the GPU. Containers include MKV, MP4, WebM, MPEG-TS, AVI, WMV, OGG and FLV. See [Video-and-HDR](Video-and-HDR).

### Does it direct play or transcode?

It direct plays by default. Under Settings > Playback > Streaming Quality there are two settings. Home (default Original) is the quality when your server is on your home network, and Original plays the file untouched. Away (default Auto) applies on cellular, a hotspot, Low Data Mode or a remote connection, and converts only when the file won't fit your connection. You can also pick a quality for one title from the player's Quality button.

If Rivulet can't start a direct play, it falls back once to a server transcode at the current position. See [Streaming-Quality](Streaming-Quality).

### Can I change the playback speed?

On Apple TV, yes, for movies and shows: the player has a Speed button with 0.5x, 1x, 1.25x, 1.5x and 2x. It isn't there for Live TV. On iPhone and iPad, tap the speed button (1x by default) at the left of the bottom row of the player controls. It offers 0.5x, 0.75x, 1x, 1.25x, 1.5x and 2x.

### Can I style the subtitles?

Font size, color and edge style come from your Apple TV's own caption style (Settings > Accessibility > Subtitles and Captioning). I don't plan to build separate subtitle styling inside Rivulet ([#461](https://github.com/l984-451/Rivulet/issues/461)). Two things are in the player itself, in the Subtitles menu: Delay (remembered per movie or episode) and Height (one setting for every title, with a wide range) ([#517](https://github.com/l984-451/Rivulet/issues/517)).

ASS/SSA subtitles are drawn with their own fonts, colors and positions, the way the author set them. If you stop video from overriding your caption style's text color, font or font size (the Video Override options, in my understanding of Apple's menus), Rivulet falls back to plain captions in your system style, keeping positions but dropping drawings. See [Subtitles](Subtitles).

### Does it work with HomePod?

Yes. Setting a HomePod as the Apple TV's audio output is one of the reasons I built this. See [Audio](Audio).

## What Rivulet will and won't do

### How do you decide what goes in?

Rivulet is opinionated. I put simplicity first and want it to stay calm and feel like an Apple app. Suggestions are always welcome, and please don't be offended if I say no. The line in the [README](https://github.com/l984-451/Rivulet#readme) is that a camel is a horse designed by a committee, and I don't want Rivulet to be a camel.

Before I add anything I ask whether it fits that, whether tvOS or the playback engine already does it for free, and whether it is something I have to maintain forever.

### What have you said no to?

| Request | Answer |
|---|---|
| SMB, NFS, WebDAV or Google Drive playback | Not planned. A big scope change ([#421](https://github.com/l984-451/Rivulet/issues/421), [#456](https://github.com/l984-451/Rivulet/issues/456)). |
| Invidious | Closed as not planned ([#559](https://github.com/l984-451/Rivulet/issues/559)). |
| A Discord server | No. Use GitHub Discussions, so the answers stay public ([#131](https://github.com/l984-451/Rivulet/issues/131)). |
| A custom remote-control API | No. Rivulet publishes more through Apple's Now Playing system, and controllers that speak Apple's remote protocol can use it ([#458](https://github.com/l984-451/Rivulet/issues/458)). |
| Remote button remapping, predictive tuning, a VLC player | Not planned ([#415](https://github.com/l984-451/Rivulet/issues/415)). |
| A separate subtitle style system | No. Rivulet follows the Apple TV's caption settings ([#461](https://github.com/l984-451/Rivulet/issues/461)). |

Up Next without a credits marker is covered by Settings > Playback > Autoplay > At the Credits ([#565](https://github.com/l984-451/Rivulet/issues/565)). On Apple TV, Back folds the Up Next card into a small pill instead of leaving the player.

Trakt, SIMKL and Seerr integrations ([#286](https://github.com/l984-451/Rivulet/issues/286), [#405](https://github.com/l984-451/Rivulet/issues/405)) are open and undecided. A thumbs-up on the issue helps.

### Will the newest AetherEngine release be in Rivulet?

Rivulet plays through [AetherEngine](https://github.com/superuser404notfound/AetherEngine), which I use as released upstream and don't modify. When a new release comes out I usually have it in a Rivulet build within about a week, so give it that long before asking.

### Where do I ask a question or suggest something?

Questions and ideas go in [GitHub Discussions](https://github.com/l984-451/Rivulet/discussions). Bugs go in [Issues](https://github.com/l984-451/Rivulet/issues), after a search for an existing one. See [Reporting-Bugs](Reporting-Bugs).

## Privacy and diagnostics

### What does Send Diagnostics send?

A snapshot of Rivulet's setup and recent logs, and it gives you a code to quote in your report. No titles, servers, addresses or passwords. It is on Apple TV under Settings > About > Send Diagnostics. See [Privacy](Privacy).

## Building it yourself

### Why does the Simulator behave differently from a real Apple TV?

The tvOS Simulator doesn't reproduce the focus engine faithfully, and the Simulator's image analysis is unreliable (Continue Watching title placement, for example, looks different there). Anything about remote input or focus should be checked on a real Apple TV. See [Building-from-Source](Building-from-Source).

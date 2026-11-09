# Streaming Quality

Rivulet plays your file untouched by default (direct play), with all its HDR, Dolby Vision and Atmos. When your connection can't keep up, or you ask for a lower quality, your server transcodes the video and Rivulet plays that.

## Where the settings are

**Settings > Playback > Streaming Quality** has two rows, **Home** and **Away**. Each has the same list of choices. On iPhone and iPad, look in Account > Playback. On Mac, use the Playback tab of Settings.

| Choice | What it does |
|---|---|
| Original | Plays the file as it is. Nothing is converted. |
| Auto | Converts only when your connection needs it. |
| 20 Mbps 1080p | Converts anything above this rate. |
| 12 Mbps 1080p | |
| 8 Mbps 1080p | |
| 4 Mbps 720p | |
| 2 Mbps 720p | |
| 1.5 Mbps 480p | |
| 720 kbps | |

Defaults: **Home is Original** and **Away is Auto**.

A fixed rate plays the file as it is when the file is at or under that rate, and converts it when it is above. Only Original keeps the file's HDR, Dolby Vision and Atmos. A converted stream is whatever your server produces.

## What counts as Home and Away

Rivulet treats you as **Home** when the server has a local network address and the device is on a normal connection. You are **Away** when any of these is true:

- The server is reached over the internet instead of your local network.
- The device is on cellular.
- The device is on a personal hotspot.
- Low Data Mode is on.

An Apple TV on your Wi-Fi talking to a server in the next room uses Home. Your iPhone on LTE uses Away with the same server.

## How Auto decides

Auto measures how fast your connection is to the server before the title starts. It plays the original when the file's bitrate fits in about 75 percent of what it measured, which leaves room for bursts. If it doesn't fit, Auto picks the highest step in the list that does. If the measurement fails, Auto plays the original when the file is 4 Mbps or less, and a 4 Mbps 720p stream otherwise.

If a title has more than one version on your server, Rivulet tries to find a version that already fits before it asks for a transcode. That way a smaller copy of the title still direct plays.

## Changing quality while you watch

On Apple TV the player has a **Quality** button in the row of buttons above the progress bar. It lists every choice with a checkmark on the current one. With Auto selected, a line under it says what is playing now, such as "Playing 4 Mbps 720p" or "Playing Original". Picking a choice here applies to this viewing only and does not change your Home or Away setting. iPhone and iPad have a Quality picker in the player, and the Mac has Quality in its playback menu.

With Auto, a title that stalls twice within a minute, or once for 10 seconds, steps down one rung on the ladder. Seeking and loading don't count as stalls, and it never steps back up during the same viewing.

## When the server transcodes anyway

Rivulet direct plays whenever it has a direct play URL and the quality setting allows it. A transcode happens in these cases (the last two are Plex):

- Your Home or Away setting asks for a rate below the file's.
- Auto decides your connection is too slow.
- Your server offers no direct play path for the file.
- Playback fails to start, and Rivulet falls back to a server transcode once, at your current position.
- The server is reachable only through Plex Relay. Relay has limited bandwidth, so Rivulet caps playback at 1.5 Mbps 480p, whatever your setting says.

On Apple TV, the player's Details tab has a Mode line for video, audio and subtitles: Direct Play, Direct Stream or Transcode. On Rivulet's own player, video reads Direct Play, and audio reads Direct Stream when Rivulet decodes the track itself (TrueHD, DTS and the like). A Mode of Transcode comes from the server-transcode route.

## Plex, Jellyfin and Emby

The Home and Away rules, Auto, the ladder and the Quality button work the same on all three. The transcoding itself is done by your server, so what it does depends on which one you run.

- **Plex** transcodes with the Plex Media Server. Text subtitles on a transcode are drawn by Rivulet, and image subtitles (PGS, VobSub) are burned in by the server.
- **Jellyfin and Emby** get a bitrate cap from Rivulet and the server decides how to meet it. Their transcodes use server-side subtitles.
- The relay cap and the fallback to a transcode when playback fails are Plex only.

## Slow connections

1. Leave Home on Original and set **Away** to Auto. That is the default, and for most people it needs no further setup.
2. If Auto picks quality you don't like, set Away to a fixed rate that suits your connection.
3. If you see buffering at home, check whether Rivulet counts you as Home. A server reached through a remote address counts as Away. Connect to it by its local address and it counts as Home.
4. A 4K remux can run past 80 Mbps. Wi-Fi often can't carry that, and wired Ethernet on the Apple TV usually fixes it. If you are stuck on Wi-Fi, pick a 1080p rate for Home.
5. Check that your server can transcode. If you are on a converted stream and the picture stutters, the server may be the bottleneck.

## Downloads

Downloads are iOS only. Their quality is a separate setting, **Download Quality**, under Account > Downloads. It offers Original, 8 Mbps 1080p, 4 Mbps 720p, 2 Mbps 720p, 1.5 Mbps 480p and 720 kbps. Only Plex converts a download. Jellyfin and Emby always download the original file.

## Related

- [Video and HDR](Video-and-HDR)
- [Audio](Audio)
- [The Player](The-Player)
- [Troubleshooting](Troubleshooting)

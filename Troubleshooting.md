Each entry is a symptom followed by what to try, in order. Two things fix a lot, so do them first. Update to the newest build (several old problems below were fixed in builds from months ago), and restart the app.

If nothing here helps, jump to [Sending diagnostics and reporting a bug](#sending-diagnostics-and-reporting-a-bug).

## Servers and sign-in

### Plex sign-in finishes but no server connects

You enter the code at plex.tv/link (or scan the QR code), the website says the account is linked, and Rivulet shows "Connection Failed" or an endless spinner.

1. On the Connection Failed screen, choose Try Again.
2. If it still fails, choose Unlink Account. Rivulet signs out and shows a fresh code. Link again.
3. Update to the newest build. This was fixed more than once: a local-network rule that blocked 10.x addresses ([#3](https://github.com/l984-451/Rivulet/issues/3)), a sign-in that reported connected without being so ([#4](https://github.com/l984-451/Rivulet/issues/4)), and a leftover half-signed-in state after reinstalling ([#77](https://github.com/l984-451/Rivulet/issues/77)).

See [Connecting-Plex](Connecting-Plex).

### I can't find my Plex server, or one is missing

Go to Settings > Servers > Plex. Every server on your account is listed. Select one to see its Status (Online or Offline), Owner, Version and Connection. The Connection row says Local, Remote or Relay, and adds Secure when it is HTTPS. Use Refresh on that page to ask plex.tv again, and make sure Use This Server is On.

A server that shows Offline there is offline to Plex as well. Fix it in Plex first (the server has to be running and signed in to the same account or shared with it).

### Videos won't play on a server reached by IP address or a custom domain

Libraries and artwork load, but every video gives "Couldn't Load Video" or a certificate error ([#46](https://github.com/l984-451/Rivulet/issues/46), [#314](https://github.com/l984-451/Rivulet/issues/314), [#337](https://github.com/l984-451/Rivulet/issues/337)).

Rivulet applies one trust rule to the Plex API and to playback. A server is trusted when its certificate passes normal system trust. For a raw IP address, Rivulet also accepts the plex.tv-issued certificate that plex.tv lists for your own server at that address. It never accepts one for a DNS name, and never for a server that was only shared with you.

- Update first. Playback was changed to follow the same certificate rule as browsing your libraries ([#337](https://github.com/l984-451/Rivulet/issues/337)).
- If you reach the server through your own domain or a reverse proxy, the certificate has to be a valid one. A self-signed certificate on a domain fails.
- Plain `http://` addresses are allowed.

### Rivulet thinks my local Plex server is remote

This shows up as the Away streaming quality applying at home, or the Connection row reading Remote. It was reported with Plex in Docker on a different subnet than the Apple TV ([#510](https://github.com/l984-451/Rivulet/issues/510), still open). Build 124 changed how 172.x addresses (the usual Docker range) are probed, so update first. Also check that your subnet is listed in Plex's own network settings as a LAN network. If it is and Rivulet still calls the server remote, add to the issue.

### Jellyfin or Emby sign-in fails

Rivulet shows the reason. These are the messages and what they mean:

| Message | What to do |
|---|---|
| "That address isn't a Jellyfin server" (or Emby) | Check the port. An Emby server signs in under Settings > Servers > Emby Server and a Jellyfin server under Jellyfin Server. |
| "This server runs Jellyfin X. Rivulet needs 10.10 or newer." | Update the server. Emby needs 4.8.11. |
| "This server's HTTPS certificate isn't trusted. Try its http:// address." | Use the http:// address on your network, or give the server a certificate your Apple TV trusts. |
| "didn't accept that username and password" | Check them. Emby has no Quick Connect, so it takes a username and password. |
| "Couldn't reach that server. Check the address and port." | Include the port, for example `http://192.168.1.60:8096`. |

See [Connecting-Jellyfin](Connecting-Jellyfin) and [Connecting-Emby](Connecting-Emby).

### Live TV or Watchlist is missing for a managed Plex Home user

IPTV Live TV is hidden from a managed Plex Home profile that Plex limits by content rating, because IPTV channels carry no ratings. A managed profile with no limits keeps Live TV (this was fixed in build 124, [#502](https://github.com/l984-451/Rivulet/issues/502)). Switching back to the profile that owns the account brings it back either way.

The Watchlist came up empty on secondary Home profiles because every profile used the owner's token ([#562](https://github.com/l984-451/Rivulet/issues/562)). Each profile now uses its own, a change made after build 124, so it arrives in the next release. See [Profiles](Profiles).

## Playback

### A video fails to start, or it plays as a transcode when I expect direct play

Rivulet direct plays whenever your server offers a direct-play URL. If that fails to start, Rivulet retries once as a server transcode at the position where it stopped. You will also get a transcode if:

- Streaming Quality for the connection you are on is set to something other than Original. Check Settings > Playback > Streaming Quality (Home and Away), and the Quality button in the player. Away applies on cellular, a hotspot, Low Data Mode or a remote connection.
- The server has no direct-play URL for the file.

The player's Info card has a Details tab, and the top of each section says Direct Play, Direct Stream or Transcode for video, audio and subtitles. Look there before anything else. See [Streaming-Quality](Streaming-Quality) and [The-Player](The-Player).

### Playback freezes

Reported on Apple TV 4K 3rd generation and the 2017 model ([#572](https://github.com/l984-451/Rivulet/issues/572), open). If it happens, update to build 124 or newer, and the next time it freezes send diagnostics before closing the app. Post the code in the issue. Older diagnostics don't carry enough to track it down.

### The Skip Intro or Skip Credits button doesn't appear

1. Open Settings > Playback > Skip Buttons. Intro, Ads and Recap each read Off, Manual or Automatic. Off never shows a button, Manual shows it, Automatic skips after a short countdown.
2. Recap markers come only from the community database. Switch on Community Marker Database to fill in missing intro, recap and credits markers from introdb.app (it sends only the show ID and episode number). Your server's own markers come first.
3. At the credits, Settings > Playback > Autoplay > At the Credits decides what shows: Up Next, Skip Button or Nothing.

A report on build 124 says the buttons stopped appearing even with markers present and Manual selected ([#583](https://github.com/l984-451/Rivulet/issues/583), open).

### The Up Next card or autoplay doesn't continue

On Apple TV, Back folds the Up Next card into a small pill instead of leaving the player. Autoplay is controlled by Settings > Playback > Autoplay: Countdown (how long to wait before the next episode plays on its own, and Off disables autoplay), Limit (how many more episodes play after the one you picked) and At the Credits. After the Limit, the next episode waits for you.

### Pausing shows a poster instead of the paused frame

Press Back and the poster goes away ([discussion 499](https://github.com/l984-451/Rivulet/discussions/499)).

## Picture

### No Dolby Vision, or the picture looks SDR

Check these in order.

1. Your TV has to support Dolby Vision, and it has to be in a mode that accepts it. On the Apple TV, turn on Match Dynamic Range (Settings > Video and Audio > Match Content), or lock the output to HDR or Dolby Vision.
2. Open the player's Info card and read the Details tab. The Dolby Vision row shows the file's profile, and the Playing As row below it reads one of: Dolby Vision, Profile 8.1 (converted), HDR10 Base Layer or SDR, with the first two optionally followed by "TV not confirmed".
3. "TV not confirmed" means the signal is Dolby Vision and your TV hasn't said back that it switched, which happens when the TV is already in HDR. The picture is still Dolby Vision ([discussion 438](https://github.com/l984-451/Rivulet/discussions/438)).
4. HDR10 Base Layer means the TV or Apple TV isn't in Dolby Vision mode. A Profile 7 title plays its HDR10 base on a TV without Dolby Vision. Profile 8.2 plays its SDR base.
5. A Dolby Vision MP4 or M4V that you made with HandBrake can carry metadata that isn't valid. If the MKV plays as Dolby Vision and the re-encoded MP4 doesn't, try an MKV. Re-encoding to MKV avoided it for the person who reported it ([discussion 438](https://github.com/l984-451/Rivulet/discussions/438)).

See [Video-and-HDR](Video-and-HDR).

### FEL looks different from before

The old dual-layer method went away in build 122 and 1.2.0 (124) brought FEL back with a method that keeps most of the enhancement layer. Fine detail and grain from that layer are lost. The Details tab shows a Profile 7 title as Profile 8.1 (converted) in the Playing As row ([discussion 558](https://github.com/l984-451/Rivulet/discussions/558)). To change it, see [Dolby Vision profile 7 and FEL](Video-and-HDR#dolby-vision-profile-7-and-fel).

### Some HDR10+ or Dolby Vision files look wrong on a Samsung TV

There isn't an option to prefer HDR10+ over Dolby Vision yet ([#538](https://github.com/l984-451/Rivulet/issues/538), open).

## Audio

### No Atmos

1. Atmos in E-AC3 reaches your receiver as Dolby MAT. Check the Apple TV's audio format setting and that your receiver or soundbar is the output. (HomePod and AirPlay outputs are their own rules.)
2. TrueHD Atmos and DTS:X soundtracks play as lossless 7.1 PCM without height channels, and the receiver shows PCM. That is expected since build 122 ([#493](https://github.com/l984-451/Rivulet/issues/493)). If the title has an E-AC3 Atmos track as well, pick that one in the Audio menu.
3. Open Details in the Info card to see what the player is doing with the audio.

See [Audio](Audio).

### A TrueHD or PCM file plays in stereo or not at all

Reports are open for TrueHD Atmos in `.m4a` files playing in stereo ([#471](https://github.com/l984-451/Rivulet/issues/471)) and PCM audio that doesn't play ([#464](https://github.com/l984-451/Rivulet/issues/464)). Build 124 added a fallback to the server when the player drops audio. Music files with TrueHD or DTS ([#544](https://github.com/l984-451/Rivulet/issues/544)) are handled in a change after 124. If your file is a Matroska or MP4 with TrueHD, try the Audio menu to pick another track.

### Audio and video are out of sync

Open the player's Audio menu and use Delay to move sound earlier or later. For subtitles that are out of sync, the Subtitles menu has its own Delay, remembered for that movie or episode.

### The audio language isn't what I set

Subtitle and audio language settings are saved for each Plex profile. Check Settings > Playback > Audio Language and Subtitle Language while signed in as the right profile ([#382](https://github.com/l984-451/Rivulet/issues/382)).

## Subtitles

### Subtitles don't show

1. Check Settings > Playback > Subtitles. The modes are Off, Foreign Audio and Always. Forced Only appears in the list only after you pick a forced track in the player. Always shows a track in your Subtitle Language, and falls back to a forced track in that language when there is no regular one.
2. Open the player's Subtitles menu and pick a track. Hold the Subtitles button to turn subtitles on or off.
3. Turn on SDH Subtitles if you want the deaf and hard-of-hearing versions.
4. If the title has no subtitles in your language, the Subtitles menu has Search for Subtitles (when your server supports it). With Settings > Playback > Generated Subtitles (English) on and Subtitles set to Always, Rivulet writes English subtitles from the dialogue on your Apple TV. The first time it downloads a 230 MB model.

See [Subtitles](Subtitles).

### Subtitles are the wrong size, color or position

Size, color and edge style come from the Apple TV's Subtitles and Captioning settings. For position, use Height in the player's Subtitles menu. It is one setting for every title and goes all the way to the top of the screen.

### ASS subtitles look plain

ASS/SSA subtitles are drawn with their own styling while your Apple TV caption style lets video override text color, font and font size, which is the default. If you changed any of those so your own caption style wins, Rivulet falls back to plain captions in your system style, keeping positions and dropping drawings. Allow all three again to get the original look.

### Subtitles turn on when I skip back

That is the Apple TV setting Show on Skip Back, which Rivulet follows like Apple's own player. Turn it off on tvOS 27 in Settings > Accessibility > Subtitles and Captioning > Automatic Subtitles, or on tvOS 26 in Settings > Video and Audio > Automatic Subtitles ([#606](https://github.com/l984-451/Rivulet/issues/606)).

Before 1.3.0 (125), those subtitles could stay on after a scrub, a skip forward or an intro skip, and you had to turn them off by hand ([#595](https://github.com/l984-451/Rivulet/issues/595)). Now they turn off on their own.

### Some subtitle problems are known

Hebrew and other right-to-left subtitles ([#468](https://github.com/l984-451/Rivulet/issues/468), [#513](https://github.com/l984-451/Rivulet/issues/513)) and the Uniform edge style making letters thin ([#422](https://github.com/l984-451/Rivulet/issues/422)) are open. If yours matches, add to the issue.

## Live TV

### Adding a source fails

Rivulet checks the source before it saves it, and says why it refused.

| Message | What to do |
|---|---|
| "Enter your server's address first." / "That address doesn't look right." | Include `http://` and the port, for example `http://192.168.1.50:9191`. |
| "Couldn't reach that server. Check the address and port." | The server isn't answering from the Apple TV's network. |
| "That server refused Rivulet." | The server answered and turned Rivulet away. Check its access settings. |
| "Connected, but found no channels." | The source loaded but has no channels. Check the playlist or server. |
| "Connected, but that channel profile has no channels. Check the name." | The Dispatcharr Channel Profile is spelled differently from the server's. Leave it empty for all channels. |
| "Dispatcharr didn't accept that username and password." | Check them. Username and password are only needed to record, so you can leave both empty to watch. |
| "That server has no Dispatcharr sign-in. Clear the username and password." | Clear both fields. |
| "Too many sign-in attempts. Wait a minute and try again." | Wait. |
| "That playlist URL doesn't look right." | Check the M3U link. |
| "Enter both your username and password, or neither." | Fill in both or neither (Dispatcharr and Tvheadend). |

See [Live-TV-Sources](Live-TV-Sources).

### Xtream Codes errors

| Message | What it means |
|---|---|
| "The server didn't accept that username and password." | Login is wrong. |
| "This account has expired." | Renew with your provider. |
| "Your provider has blocked this account." | The provider banned it. Rivulet reads the guide from one bulk XMLTV download and never asks for channel guides one by one, because that pattern gets people banned. Contact your provider. |
| "This account is turned off." | Contact your provider. |
| "That address isn't an Xtream Codes server. Check the address and port." | Include the port. You can paste a full `get.php` link that includes the login, and Rivulet splits it out. |
| "Signed in, but this account has no live channels." | Xtream support covers live channels only. VOD and series are never loaded. |

Provider URLs and passwords are kept in the Keychain.

### The channel list or guide is empty

1. Open Settings > Live TV > Live TV Sources, pick the source, and read Status, Channels and Last Synced. Choose Refresh Channels.
2. For a Plex server's Live TV, Settings > Servers > Plex > your server shows Live TV (or "No DVR" if the server has none), with a Show in Live TV toggle. Turn it on. The guide comes from the server, so also check it in Plex.
3. For an M3U source, a guide URL is optional. Without one, Rivulet uses the guide the playlist names. If channels have no guide, add the XMLTV link under Guide URL.
4. For Tvheadend, Plex Live TV and Dispatcharr, guide data missing in Rivulet was fixed several times ([#338](https://github.com/l984-451/Rivulet/issues/338)). Update first.

### Guide tabs and channel order

An M3U playlist gets one Guide tab for every distinct `group-title`. A channel has one `group-title`, so it shows in one tab. For a channel to appear in more than one place, favorite it: Favorites has its own tab, listed first, in the order you set under Settings > Live TV > Favorites. Settings > Live TV > Combine Sources shows every source together or one source per sidebar entry ([discussion 376](https://github.com/l984-451/Rivulet/discussions/376)). Channel category order from IPTV isn't respected yet ([#568](https://github.com/l984-451/Rivulet/issues/568), open).

### A Plex channel is a black screen

Reported with Plex Live TV on an Apple TV 4K 2nd generation, where the Plex dashboard showed the channel tuning with no transcode ([#563](https://github.com/l984-451/Rivulet/issues/563), open). Check the tuner in Plex first. DVB tuners go through a Plex transcode. If a channel works in Plex's own app and not here, add it to the issue with your diagnostics code.

### Live TV is behind the broadcast

Live channels run behind real time. One user measured about 15 seconds on Tvheadend ([#564](https://github.com/l984-451/Rivulet/issues/564)). There isn't a low-latency mode today. Phone alerts for sports can arrive first.

### Live TV stops when the Apple TV sleeps

On purpose. Rivulet ends the live stream when the app goes to the background or the Apple TV turns off, so it doesn't hold your tuner ([#390](https://github.com/l984-451/Rivulet/issues/390)).

### Changing channels

During live playback use the remote's channel up and channel down buttons (CH+ and CH-). Up and Down open the player controls.

## Home and libraries

### Continue Watching or Recently Added is out of date

1. Open Settings > Cache & Storage and choose Force Refresh Libraries. It clears the metadata cache and reloads library content from your server. Images are kept.
2. If something is still off, choose Clear All Cache. It removes cached images and metadata and downloads them again, so the first load afterwards is slower.

Marking an item watched or unwatched repaints Home, Libraries and Detail on its own. Recently Added checks the server about every 30 seconds for new items ([#315](https://github.com/l984-451/Rivulet/issues/315)). The Mac app has Clear Cache and Reload under Settings > General. The iPhone and iPad app has no cache button.

### A library or row is missing from Home or the sidebar

Open Settings > Appearance. Sidebar lists every library with a toggle, and Rows lists Home rows. Both have a Reset. Photo libraries appear in the sidebar but never on Home. A collection you promote to Home in Plex's Manage Recommendations shows on Rivulet's Home when its library is on, and for a shared user the collection has to be promoted to Friends' Home as well ([#405](https://github.com/l984-451/Rivulet/issues/405)).

### Opening a title skips the preview card

That is the Skip Preview setting under Settings > Appearance. Turn it off to see the preview again.

### The remote does something odd

Settings > About has Input Diagnostics (shows every remote press on screen) and Run Input Test (asks you to press a few buttons and records what your remote sent, nothing about what you watch). Use Run Input Test when you report a remote problem.

## Sending diagnostics and reporting a bug

On Apple TV, go to Settings > About > Send Diagnostics. Rivulet sends a snapshot of its setup and recent logs, with no titles, servers, addresses or passwords, and shows a code like `FA96-CB42`. Put the code in your issue. If the send fails, the report is saved and goes out with your next attempt. Send it right after the problem, before you close the app.

Then open an issue at [github.com/l984-451/Rivulet/issues](https://github.com/l984-451/Rivulet/issues) after searching for an existing one. The bug form asks for:

- Platform (tvOS, iOS/iPadOS or both)
- Steps to replicate
- App version and build (Settings > About > Version, for example 1.2.0 124)
- Device (the Apple TV model is in Settings > General > About on the Apple TV)
- tvOS or iOS version
- Media server and version

Questions and ideas go to [Discussions](https://github.com/l984-451/Rivulet/discussions). Please don't file a bug for a brand-new AetherEngine release: give it a week.

See [Reporting-Bugs](Reporting-Bugs) for the full checklist. The iPhone, iPad and Mac apps have no Send Diagnostics button, so include the app version, the device and what you did.

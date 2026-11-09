# Live TV Sources

Rivulet plays live channels from Plex DVR, Jellyfin, Emby, Dispatcharr, Tvheadend, Threadfin, Xtream Codes logins and any M3U playlist. This page covers how to add each one, what every field means, and how to refresh or remove a source. Watching and recording are covered in [Watching Live TV](Watching-Live-TV).

Rivulet has no channels of its own. You bring a source you already have access to.

## How sources get in

There are two kinds, and they behave differently.

**Server sources come with your sign-in.** If your Plex server has a DVR, or your Jellyfin or Emby server has live channels, the channels show up in Live TV by themselves once you are signed in to that server ([Connecting Plex](Connecting-Plex), [Connecting Jellyfin](Connecting-Jellyfin), [Connecting Emby](Connecting-Emby)). You do not add them in Add Source, and you cannot remove them from Live TV. They leave when you sign out of the server. You can hide them (see "Hiding a server's Live TV" below).

**Everything else you add yourself.** Dispatcharr, Tvheadend, Threadfin, Xtream Codes and Playlist URL all go through Add Source. Rivulet checks the source before it saves it. If the check fails, nothing is added and you get a message saying why, and what you typed stays in the form so you can fix it.

## Where to find it

| Device | Path |
|---|---|
| Apple TV | Settings, then Live TV, then Live TV Sources. Add Live TV Source is at the bottom of the list. |
| iPhone and iPad | Account, then Live TV. Tap Add Source… |
| Mac | Settings, then the Live TV tab. Click Add Source… |

On every device, Live TV sources are the owner's to manage. On a restricted profile you will not see the Live TV Sources row (Apple TV), the Live TV settings (iPhone, iPad, Mac), or Add Source. See [Profiles](Profiles).

On a new Apple TV install, the setup screen has a Live TV card that opens the same Add Source list.

## Add Source: the list

The picker lists each one by name. If you run Tvheadend, pick Tvheadend.

**Your Server**
- Dispatcharr
- Tvheadend
- Threadfin

**Provider**
- Xtream Codes
- Playlist URL

Pick one, fill in the form, and choose Add Source. The button reads Checking… while Rivulet talks to the server. When it works you return to your source list with the new source in it, and the channels and the first hours of guide are loaded.

Every form has a Name field. It is how the source shows up in Live TV. Leave it empty and Rivulet uses the default listed for each source below.

On Apple TV, selecting a text row opens the keyboard right away, and Menu takes you back.

Typing addresses on a TV keyboard is miserable, so I made Rivulet clean up what you enter. It adds `http://` if you left it off, fixes doubled or misspelled schemes like `htpp://`, and drops a trailing slash. Always include the port.

## Dispatcharr

Use this when you run a Dispatcharr server. You get the channels, the guide, and recording if you sign in.

| Field | What it is |
|---|---|
| Server Address | Your Dispatcharr address with its port. The form starts on `http://<host>:9191`, and 9191 is Dispatcharr's default. Required. |
| Username | Your Dispatcharr username. Optional. Only needed to record. |
| Password | Your Dispatcharr password. Optional. Only needed to record. |
| Channel Profile | The name of a Dispatcharr channel profile, to load only its channels. Empty means every channel. |
| Name | Defaults to "Live TV". |

Steps:

1. Open Add Source and choose Dispatcharr.
2. Check the Server Address. If your server is on another machine or port, change it.
3. If you want to record, enter your username and password. To only watch, leave both empty.
4. If you use channel profiles, type the profile's name exactly as Dispatcharr spells it.
5. Choose Add Source.

Things worth knowing:

- **You do not need an API key.** Enter your username and password once. Rivulet trades them for your Dispatcharr API key, keeps the key, and throws the password away. Enter both fields or neither.
- **Watching needs no sign-in.** Dispatcharr's playlist and guide are open, so a source added with no login plays fine. It cannot record.
- **A profile name that does not exist gives you an empty list.** Rivulet then says "Connected, but that channel profile has no channels. Check the name." Dispatcharr scopes the playlist by that name, so a typo shows up as no channels.
- **You can paste a full playlist link.** If you paste something like `http://host:9191/output/m3u/Kids`, Rivulet keeps `Kids` as the channel profile.
- **Switching between a channel's streams** (the Stream button in the Apple TV player and multiview) only works with an admin Dispatcharr user. A regular user's key gets refused by the server, and the button stays hidden. Watching and recording work with a regular user.

## Plex Live TV

Rivulet reads your Plex server's DVR, so HDHomeRun and DVB tuners both work, along with a Dispatcharr or other tuner you have set up in Plex. You set the tuners up in Plex first. Rivulet does not configure tuners.

1. Sign in to Plex in Rivulet ([Connecting Plex](Connecting-Plex)).
2. Make sure the server has a DVR set up in Plex.
3. Open Live TV. The channels are there.

There is nothing to add. Rivulet asks every Plex server on your account whether it has a DVR, and each one that does becomes a source named after the server. With more than one server you get one source per server.

Notes:

- DVB tuners need a transcode from Plex to play, and Rivulet asks for one. HDHomeRun streams directly. You do not choose between them.
- Recording goes through Plex's DVR. You get the options Plex offers for that airing: record it, record the series, and record new episodes only when the rule supports it.
- If your Plex server has a DVR and no channels show up, see [Troubleshooting](Troubleshooting).

## Jellyfin and Emby Live TV

These work like Plex. Sign in to the server and its Live TV appears when the server has channels for your user. The source is named "Your Server Name Live TV".

- **Jellyfin** can record an airing, a series, or new episodes. That needs a user who is an administrator or has the Live TV management right on the server. Without that right the channels play and the record options are absent.
- **Emby** shows channels and a guide. Rivulet does not record through Emby. Emby only serves Live TV channels with Emby Premiere on the server, and I have not been able to test this against a licensed server, so Emby Live TV is untested.

## Hiding a server's Live TV

If the same channels come from two places (say a Plex DVR fed by Dispatcharr, and Dispatcharr added directly), you will see them twice. Hide one.

**Apple TV:** Settings, Servers, pick the server, and turn off Show in Live TV. You can also open the source from Live TV Sources and use the same toggle there. A hidden server stays in the Live TV Sources list marked Off, so you can turn it back on.

**Mac:** Settings, Live TV tab, click Details… on the source, and use Show in Live TV.

**iPhone and iPad:** there is no Show in Live TV switch yet.

## Tvheadend

Use this for a Tvheadend server. You get channels, the guide, and recording if you sign in.

| Field | What it is |
|---|---|
| Server Address | Your Tvheadend address with its port. The form starts on `http://<host>:9981`, Tvheadend's default. Required. |
| Username | A Tvheadend user. Needed only if your server asks for a login, and to record. |
| Password | That user's password. |
| Name | Defaults to "Tvheadend". |

- Leave username and password empty to watch with no login. Enter both or neither.
- If you paste an address with the login in it (`http://user:pass@host:9981`), Rivulet moves the login into the fields and keeps it out of the saved address.
- With a login, Rivulet also checks it can get a playable stream for the first channel before it saves the source. If that fails you get an error instead of a source that would show channels and then not play.
- Recording needs a Tvheadend user with DVR rights. A user without them can watch but gets no record options.
- A wrong password comes back from Tvheadend as a refusal, and Rivulet reports it that way.

Tvheadend support is new. If something misbehaves, tell me ([Reporting Bugs](Reporting-Bugs)).

## Threadfin

Use this for a Threadfin server. You get its playlist and guide. No recording.

| Field | What it is |
|---|---|
| Server Address | Your Threadfin address with its port. The form starts on `http://<host>:34400`, Threadfin's default. Required. |
| Name | Defaults to "Threadfin". |

Threadfin keeps its playlist and guide at fixed paths under its address, and Rivulet adds them for you. If you paste a full playlist or guide link, Rivulet cuts it back to the server address. Threadfin has no login, so anything like `user:pass@` in the address is dropped. A path before those (a reverse proxy) is kept.

## Xtream Codes

Use this when an IPTV provider gave you a server, a username and a password. Rivulet loads live channels and the guide. It does not load movies or series from the provider.

| Field | What it is |
|---|---|
| Server Address | Your provider's address with its port, like `http://provider.example:8080`. Required. |
| Username | The username your provider gave you. Required. |
| Password | The password your provider gave you. Required. |
| Name | Defaults to the server's host name. |

Steps:

1. Open Add Source and choose Xtream Codes.
2. Enter the server address from your provider.
3. Enter the username and password.
4. Choose Add Source.

You can also paste a link that has your login in it, such as the `get.php` link many providers hand out. Rivulet splits the server, username and password into the right fields.

What can go wrong, in the app's words:

| Message | What it means |
|---|---|
| The server didn't accept that username and password. | Wrong login. Check for a typo, and that this is the login for this server. |
| This account has expired. Contact your provider to renew it. | Your subscription ran out. |
| Your provider has blocked this account. | The provider banned the account. Rivulet cannot fix that. |
| This account is turned off. Contact your provider. | The provider disabled it. |
| That address isn't an Xtream Codes server. Check the address and port. | Wrong address or port, or the provider gave you a plain M3U link. Use Playlist URL for those. |
| Signed in, but this account has no live channels. | The login works and the account has no live channels. |

## Playlist URL

Use this for any M3U playlist, with or without an XMLTV guide.

| Field | What it is |
|---|---|
| Playlist URL | The M3U link from your provider, for example `http://provider.example/playlist.m3u`. It usually ends in `.m3u` or `.m3u8`. Required. |
| Guide URL | An XMLTV guide link. Optional. |
| Name | Defaults to "IPTV". |

If you leave the guide empty, Rivulet uses the guide the playlist names for itself, if it names one (`x-tvg-url`, `url-tvg` or `tvg-url` on the first line). If it names none, you get channels without a guide. Gzipped guides (`.xml.gz`) are read.

Rivulet downloads and parses the playlist when you add it, so a link that passes is one that loads. A link that answers with a login error shows "That server refused Rivulet." A playlist with no channels in it shows "Connected, but found no channels."

Playlist URLs often have your login inside them. Rivulet stores the playlist and guide links in the Keychain for that reason (see below).

## Which sources can record

| Source | Records |
|---|---|
| Plex DVR | Yes |
| Dispatcharr | Yes, when you signed in with a username and password |
| Tvheadend | Yes, when you signed in with a user that has DVR rights |
| Jellyfin | Yes, for an administrator or a user with the Live TV management right |
| Emby, Threadfin, Xtream Codes, Playlist URL | No |

## Managing a source

Open a source from your source list to see its details.

| Row | What it shows or does |
|---|---|
| Status | Connected, or Disconnected on Apple TV (Offline on iPhone, iPad and Mac). |
| Channels | How many channels the source has. |
| Channel Profile | Shown only on a Dispatcharr source that has one set. |
| Last Synced | When it last loaded. Apple TV only. |
| Refresh Channels | Reloads the channel list and guide from this source. |
| Remove Source | Removes the source and all its channels from Live TV. Asks first. Not offered for Plex, Jellyfin and Emby Live TV. |

In the source list, each row shows the channel count ("112 ch" on Apple TV, "112 channels" elsewhere), Offline when the source cannot be reached, or Off for a hidden server. On Apple TV, the source list is the Live TV Sources page.

Opening Live TV reloads the channels and guide when they are more than half an hour old. Use Refresh Channels when you changed something on the server and want it now.

**There is no edit.** To change an address, login or profile, remove the source and add it again.

**Server sources have no Remove Source.** Plex, Jellyfin and Emby Live TV leave with the server's sign-in. Hide them instead.

## Live TV with no media server

You do not need Plex, Jellyfin or Emby. Add only a Live TV source and the Apple TV app opens on Live TV. With no media server, Search, Home, Discover and Watchlist are hidden from the sidebar. Sign in to a server later and they come back.

## Where your logins live

Dispatcharr API keys, Xtream Codes and Tvheadend passwords, and M3U playlist and guide links all go in the Keychain on your device. If the Keychain ever refuses a write, Rivulet keeps the value in its saved source list rather than lose it.

With iCloud Sync on, your Live TV sources and their credentials sync across your Apple TV, iPhone, iPad and Mac, and the credentials are encrypted in iCloud. See [iCloud Sync](iCloud-Sync). When you remove a source that is synced, Rivulet asks whether to remove it from this device only or from every device.

## Restricted Plex profiles

A Plex profile with content limits does not see IPTV sources, because playlists carry no ratings. Dispatcharr, Tvheadend, Threadfin, Xtream Codes and Playlist URL sources are hidden for that profile and come back on a profile without limits. See [Profiles](Profiles).

## What differs by device

| | Apple TV | iPhone and iPad | Mac |
|---|---|---|---|
| Add every source type | Yes | Yes | Yes |
| Show in Live TV for Plex, Jellyfin and Emby | Yes | No | Yes |
| Last Synced row | Yes | No | No |
| Switch a Dispatcharr channel's stream | Yes | No | No |
| Settings location | Settings, Live TV | Account, Live TV | Settings, Live TV |

## Known limits

- Xtream Codes is live channels only. No movies, no series.
- IPTV category order is not respected yet (open issue on GitHub).
- Emby Live TV is untested against a licensed server and does not record.
- Threadfin, Xtream Codes and Playlist URL sources cannot record.

Something not working? Start at [Troubleshooting](Troubleshooting).

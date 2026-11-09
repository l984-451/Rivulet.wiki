Sign in to Emby with your server's address, your username and your password. Rivulet needs Emby Server 4.8.11 or newer. There is no Quick Connect for Emby.

## What you need

- The server's address with its port, for example `http://192.168.1.100:8096`. You can paste it from your browser, and Rivulet cuts off the `/web/...` part. It adds `http://` if you leave the scheme off.
- An Emby user. The password can be empty if that user has none.
- Emby Server 4.8.11 or newer. I test on 4.10.2.
- A typed `/emby` on the end is fine. Rivulet leaves it as you wrote it, and the server accepts both.

You can be signed in to one Emby server at a time, beside Plex and Jellyfin.

## Signing in on Apple TV

From the welcome screen choose the Emby card. Later, go to Settings > Servers > Emby Server.

1. Select **Server Address** and type or paste it.
2. Select **Username** and enter it.
3. Select **Password** and enter it, or leave it empty if the user has none. Rivulet uses the password once and keeps the access token Emby returns.
4. Select **Sign In**.

Before it signs in, Rivulet checks the address. If the address answers as a Jellyfin server, it stops and tells you to use Jellyfin Server instead.

## When you are signed in

| Row | What it does |
|---|---|
| Server | The server's name. |
| Show in Live TV | Appears when the server returns Live TV channels. Off hides them from Live TV, for when the same channels come from another source. Its libraries stay. |
| User | Who you are signed in as. |
| Refresh | Reloads this server's libraries and Home rows now. |
| Sign Out | Signs out and removes the saved credentials. |

Emby's libraries and Home rows show next to your other servers, labelled with the server name once you have more than one. Continue Watching merges the same title across servers into one card. See [Connecting Plex](Connecting-Plex) for the details.

Live TV from Emby only shows up when the server has channels. A free Emby server answers Live TV requests with an empty list, so Rivulet shows nothing there until you have channels.

## Signing out

Settings > Servers > Emby Server > **Sign Out**. If the sign-in is shared through iCloud, Rivulet asks **This Device Only** or **All Devices**. See [iCloud Sync](iCloud-Sync).

## iPhone, iPad and Mac

- **iPhone and iPad:** Account > Servers > Emby Server, with Address, Username and Password fields and a **Sign In** button. Once signed in, the page shows the server, the user and **Sign Out**.
- **Mac:** Settings > Account, then the Emby Server row (it reads Sign In… until you connect), which opens the same form in a sheet.

## What does not exist yet

- **One user per server.** To switch Emby users, sign out and sign back in.
- **Watchlist and Discover** are Plex features. They do not show up with only Emby signed in.

## Errors

| Message | What to check |
|---|---|
| "That address isn't an Emby server." | The port. A Jellyfin server signs in under Jellyfin Server. |
| "Rivulet needs Emby Server 4.8.11 or newer." | Update the server. |
| "This server's HTTPS certificate isn't trusted. Try its http:// address." | Use the http:// address on your local network, or give the server a trusted certificate. |
| "Emby didn't accept that username and password." | Check them. |
| A message about a locked-out or disabled account | The server sent it. Fix it in the Emby dashboard. |
| "Couldn't reach that server." | The address, the port, and whether the server is on. |

More help is in [Troubleshooting](Troubleshooting). For other things you can add, see [Live TV Sources](Live-TV-Sources).

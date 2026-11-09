Sign in to Jellyfin with your server's address, your username and your password, or use Quick Connect and skip the password. Rivulet needs Jellyfin 10.10 or newer.

## What you need

- The server's address with its port, for example `http://192.168.1.100:8096`. You can paste the address from your browser, and Rivulet cuts off the `/web/...` part. It also tidies common typos like `htpp://` or a doubled `http://`, and adds `http://` if you leave the scheme off.
- A Jellyfin user. The password can be empty if that user has none.
- A server running Jellyfin 10.10 or newer. I test on 12.1.

You can be signed in to one Jellyfin server at a time. Jellyfin sits beside Plex and Emby in the same sidebar, so you can use all three.

## Signing in on Apple TV

From the welcome screen choose the Jellyfin card. Later, go to Settings > Servers > Jellyfin Server.

1. Select **Server Address** and type or paste it. The keyboard opens right away.
2. Select **Username** and enter it.
3. Select **Password** and enter it. Leave it empty if the user has none. Rivulet uses the password once. It keeps the access token Jellyfin gives back and never stores the password.
4. Select **Sign In**.

Each field is a row. Nothing opens until you select one, so you can fill them in any order.

### Quick Connect

Quick Connect signs you in from a device that is already signed in to Jellyfin, so you type no password on the Apple TV.

1. Fill in **Server Address** only.
2. Select **Quick Connect**. Rivulet shows a code.
3. On a device already signed in to Jellyfin, open Settings, choose Quick Connect and enter the code.
4. The Apple TV signs in when you approve it. Choose **Cancel** on the code screen to stop waiting.

Quick Connect has to be turned on in the server's dashboard, under General. If it is off, Rivulet says so. If the code expires, it tells you to try again.

## When you are signed in

The Jellyfin Server page shows:

| Row | What it does |
|---|---|
| Server | The server's name. |
| Show in Live TV | Appears when the server has Live TV. Off hides its channels from Live TV, for when the same channels come from another source. Its libraries stay. |
| User | Who you are signed in as. |
| Refresh | Reloads this server's libraries and Home rows now. |
| Sign Out | Signs out and removes the saved credentials. |

Home rows and libraries from Jellyfin appear next to your other servers. With more than one server signed in, tiles name their server, and Continue Watching merges the same title across servers into one card. See [Connecting Plex](Connecting-Plex) for how that works.

## Signing out

Settings > Servers > Jellyfin Server > **Sign Out**. If your Jellyfin sign-in is shared through iCloud, Rivulet asks **This Device Only** or **All Devices**. See [iCloud Sync](iCloud-Sync).

## iPhone, iPad and Mac

- **iPhone and iPad:** Account > Servers > Jellyfin Server. The form has Address, Username and Password fields, a **Sign In** button and a **Quick Connect** button. Once signed in, the page shows the server, the user and **Sign Out**.
- **Mac:** Settings > Account, then the Jellyfin Server row (it reads Sign In… until you connect). It opens the same form in a sheet, with Quick Connect.

## What does not exist yet

- **One user per server.** Rivulet does not switch between several Jellyfin users the way it switches Plex Home profiles. To change users, sign out and sign in as the other one. A request for this is open on GitHub.
- **Watchlist and Discover.** The Watchlist is a Plex feature. With only Jellyfin signed in, Rivulet does not show Discover or Watchlist in the sidebar.

## Errors

| Message | What to check |
|---|---|
| "That address isn't a Jellyfin server." | The port. If it is an Emby server, use Emby Server instead. |
| "This server runs Jellyfin X. Rivulet needs 10.10 or newer." | Update the server. |
| "This server's HTTPS certificate isn't trusted. Try its http:// address." | Use the http:// address on your local network, or put a trusted certificate on the server. |
| "Jellyfin didn't accept that username and password." | Check them. |
| "Couldn't reach that server." | The address, the port, and whether the server is on. |

More help is in [Troubleshooting](Troubleshooting). Live TV from Jellyfin is covered in [Live TV Sources](Live-TV-Sources).

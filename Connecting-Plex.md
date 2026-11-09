You sign in to Plex by linking this device to your Plex account, either by scanning a QR code or typing a code at plex.tv/link. Rivulet never asks for your Plex password. It then finds every server on your account, and you pick which ones to use.

## Signing in on Apple TV

From the welcome screen, choose the Plex card. Later on, go to Settings > Servers > Plex and choose **Connect to Plex**.

1. Rivulet asks plex.tv for a code. You see a QR code on the left, and on the right "plex.tv/link" with a short code under it. There is also a **Cancel** button, and Menu cancels too.
2. On your phone or computer, either scan the QR code (it opens plex.tv/link with the code filled in) or go to plex.tv/link and type the code.
3. Sign in to Plex if it asks, and approve the device.
4. The Apple TV screen says "Waiting for you to sign in…" until you finish. When it works, it moves on by itself.

The code is good for about five minutes. If it expires, you get "PIN expired. Please try again." with **Try Again**.

If your account has exactly one server, Rivulet connects to it and shows "Connected" with the server name and your username. Then the screen closes on its own. If you already chose a server on another device with iCloud Sync, Rivulet may skip the list and connect to that one.

If you have more than one server, you get **Select Your Servers**.

## Picking servers

Select Your Servers is a checklist. Every server starts checked, except any you turned off before. A server shared with you shows its owner after the name. Select a row to check or uncheck it, then choose **Continue**.

The first checked server in the list is the main one, and Rivulet connects to it first. The rest load alongside it. Servers you uncheck are turned off. You can change the set any time in Settings > Servers > Plex.

## Using several servers

Rivulet shows every checked server at once. A few things to know:

- **Each server stays separate.** Libraries and Home rows are grouped by server, and the sidebar groups libraries under the server's name. Rivulet does not merge a movie that exists on two servers into one card. The one exception is Continue Watching.
- **Tiles name their server** once you have more than one server signed in. You will see the name as a small label on posters and the hero.
- **Continue Watching is one row.** If the same movie or episode is on two servers, you get one card. It shows the copy you watched most recently. Mark Watched and Remove on that card apply to every copy. Matching uses ids, so two different films with the same name stay two cards.
- **Jellyfin and Emby join in.** Plex, Jellyfin and Emby servers all sit in the same sidebar and the same Continue Watching row.

Two servers with the same name also show their type, like "Basement (Plex)" and "Basement (Jellyfin)", so you can tell them apart.

## Managing servers later

Settings > Servers > Plex lists every server on your account. The page loads the list each time you open it. If Plex does not answer, the row says "Couldn't Load Servers" or "No Servers Found". Select it to try again.

Select a server to open its page:

| Row | What it tells you or does |
|---|---|
| Use This Server | On or Off. Off removes the server from Rivulet: its libraries, Home rows, Continue Watching and Live TV. Your account stays signed in. |
| Show in Live TV | Appears when the server has a DVR. Off hides its channels from Live TV, for when the same channels come from another source. Its libraries stay. |
| Status | Online or Offline. |
| Owner | You, or the name of whoever shared it. |
| Version | The server's version. |
| Platform | What the server runs on. |
| Connection | Local, Remote or Relay, and "Secure" when it uses HTTPS. |
| Channels | The number of Live TV channels, when the server has a DVR. |
| Live TV | Reads "No DVR" when the server has none. |
| On Plex Since | When the server was added to your account. |
| Refresh | Ask Plex for the server's latest status. |

You cannot turn off the last server in use. Rivulet says "Only Server in Use" and tells you to turn another one on first or sign out. If you turn off the main server, another one that is on takes its place. If none of the others is reachable, the server stays on and Rivulet says "Couldn't Turn Off".

## How Rivulet reaches your server

Rivulet asks Plex for every address your server advertises and tries them together. It prefers a local connection, then a remote one, and uses Plex Relay only as a last resort. The server page shows which one won under Connection.

- **Relay is slow by design.** Plex limits relay bandwidth, so playback through it runs at a lower quality, 480p. If you see Relay under Connection while you are at home, the server is probably not reporting its local address to Plex. Check the server's network settings in Plex.
- **Raw IP addresses over HTTPS work.** If your server requires secure connections and you reach it by IP address, Rivulet accepts the certificate Plex issued for your own server at that address. That exception covers IP addresses only, and only for servers on your own account.
- **Away from home** needs no setup in the app. Remote access has to be working on the server for Plex to hand out a remote address.

Rivulet checks that a connection answers as the right server before it sends your token to it.

## Signing out

Settings > Servers > Plex > **Sign Out**. Rivulet asks first, so a stray Select does not sign you out. Signing out removes every Plex server on the account until you sign in again.

If iCloud Sync is on and your Plex sign-in is shared, the question changes to two choices:

- **This Device Only** signs out here and leaves your other devices alone.
- **All Devices** signs out everywhere.

See [iCloud Sync](iCloud-Sync) for how shared sign-ins work.

## iPhone, iPad and Mac

The Plex sign-in uses the same code and link. The screens differ.

- **iPhone and iPad:** open the Account sheet and choose **Sign In to Plex**. You see the code, a button to open plex.tv/link, and a button to copy the code. If you have several servers, you choose one to start with. Add more under Account > Servers, where a check mark means the server is in use. If your Plex Home has several users, you pick one after signing in. **Sign Out** is at the bottom of the Account sheet.
- **Mac:** open Settings and go to the Account tab. The sign-in sheet has **Open plex.tv/link** and **Copy Code**. The Servers row opens a list with the same checkmarks. There is a Refresh button at the bottom. **Sign Out of Plex…** is at the bottom of the Account tab.

## If it does not connect

- "Connection Failed" with **Try Again** and **Unlink Account** on Apple TV: Try Again re-runs server selection without repeating the code. Unlink Account signs out and starts a new code.
- "No Plex servers found on your account": the account you linked has no server. Check that you signed in to the right Plex account at plex.tv/link.
- "Could not connect to server. Check your network.": check the Apple TV's network, and check that the server is on.

More fixes live in [Troubleshooting](Troubleshooting). To use Plex Home users and PINs, see [Profiles](Profiles).

# Top Shelf and Siri

The Top Shelf is the row of content on the Apple TV Home Screen when Rivulet is highlighted in the top row of apps. Siri can start playback with a shortcut. Both are Apple TV only.

## Top Shelf

Rivulet fills its Top Shelf with Continue Watching from every server you have signed in to (Plex, Jellyfin and Emby), most recently watched first. The same title on two servers is one entry. If you have nothing in Continue Watching, it shows Recently Added instead.

It follows what Home shows, so if you hide a row in Settings under Home, Rows, that row stays off the Top Shelf too. If your Plex profile locks on launch and its PIN has not been remembered, the Top Shelf is empty until you open the app and enter it.

### Choosing the style

Settings, then Appearance, then **Top Shelf** (near the Profile Picker on Launch row). Select the row to switch between:

- **Posters** (default): a row of posters. Continue Watching comes first with progress bars, then Recently Added (unwatched titles only, without progress bars). Up to 10 of each, and a title already in Continue Watching is not repeated in Recently Added. With no Continue Watching, the row is Recently Added alone.
- **Full Screen**: a carousel of the first five items with wide artwork, and the title's logo on top of it when one is available. It shows Continue Watching, or Recently Added when there is no Continue Watching. Episodes show the show name above the episode title.

### What the buttons do

| Button | Result |
|---|---|
| Select on a tile | Opens that title's detail page in Rivulet |
| Play button (where Apple shows one) | Resumes the title |

Both work for titles from any of your servers, whether the app is closed or already running.

### Changes take a moment

The Top Shelf updates when Continue Watching or Recently Added changes inside the app, so it can lag until Rivulet has refreshed Home. If it stays wrong, see [Troubleshooting](Troubleshooting).

## Siri

Rivulet registers one shortcut phrase on Apple TV:

- "Play something on Rivulet"
- "Watch something on Rivulet"

Siri then asks "What would you like to play?". Say a title and Rivulet opens and plays it. Siri's suggestions are up to five items from your Plex On Deck.

There is also a Search Media action in the Shortcuts app. It returns up to ten matches for a query without opening Rivulet. If you are signed out, it answers "Please sign in to Rivulet first".

### Limits

- Siri works against your selected Plex server only. Jellyfin and Emby titles are not searched by Siri. Top Shelf does include them.
- You have to be signed in to Plex.
- Siri asks the server directly, so it does not work while the server is unreachable. The reply is "Couldn't reach your Plex server".

Detail pages opened from Top Shelf are the ones you get inside the app. See [Home and Navigation](Home-and-Navigation) and [Search, Discover and Watchlist](Search-Discover-and-Watchlist).

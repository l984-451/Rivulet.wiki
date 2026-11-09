How Rivulet is laid out on Apple TV: the sidebar, Home, library pages, title pages, the long-press menus and what the Siri Remote does where. If you want to change what shows up on Home or in the sidebar, the settings are in [Customizing the sidebar](#customizing-the-sidebar) and [Customizing Home](#customizing-home).

<img src="https://raw.githubusercontent.com/l984-451/Rivulet/main/Screenshots/tvOS/01-home.jpg" alt="Home" width="100%">

## The sidebar

Press Left from the left edge of any page, or press Menu, and the sidebar opens. From top to bottom:

- **Your profile.** Shows your first name and avatar. It only takes focus if your Plex account has more than one profile. See [Profiles](Profiles).
- **Search** and **Home.** See [Search, Discover and Watchlist](Search-Discover-and-Watchlist).
- **Discover** and **Watchlist.** Plex only. If you only use Jellyfin or Emby, these rows are not there.
- **Favorites.** Off by default. Turn it on in Settings, Appearance, Sidebar. It gathers the favorite movies and shows from every server that keeps favorites.
- **Your libraries.** One row per library, from every server you are signed in to, in the order you chose.
- **Playlists.** One row for each server that has video playlists. See [Collections and Playlists](Collections-and-Playlists).
- **Live TV.** Only when you have a Live TV source. See [Watching Live TV](Watching-Live-TV).
- **Settings.** Always last.

With more than one server, each server's libraries sit under that server's name. If you mix the order across servers, each row says which server it belongs to instead. A library you hide does not appear, and Home drops its rows too.

If you only connect a Live TV source and no media server, Rivulet hides Search, Home, Discover and Watchlist and opens on Live TV.

### Long-pressing a sidebar row

Hold Select on a row in the open sidebar. The menu has:

| Entry | On which rows |
|---|---|
| Move | Any row you can arrange. Up and Down step it, Select drops it, Menu puts it back. |
| Shuffle | Movie and show libraries. Plays the whole library shuffled, unfiltered. |
| Hide from Sidebar | Libraries and Playlists rows. |

On the Live TV row the menu is the two Live TV layouts (What's On or Guide) and Move.

### Customizing the sidebar

Settings, Appearance, Sidebar. The page lists every row, hidden ones included.

- **Select** a row to show or hide it.
- **Hold Select** on a row to pick it up, then press Up or Down to move it. Select drops it. Menu puts it back where it was.
- **Reset** puts every row back in the original order and shows the ones you hid.
- **Add All** and **Remove All** show or hide every library at once.
- Discover, Watchlist and Favorites are rows here like any other, so they can be hidden or moved.
- Live TV has no switch. It leaves the sidebar when you remove its sources. You can still move it.

Hiding a library also removes its rows from Home, and the order you set here is the order Home draws its rows in. A collection you pinned to a library page is listed at the bottom, under Pinned Collections.

This arrangement is kept per Plex Home profile. See [Profiles](Profiles).

## Home

Home is a hero banner at the top and rows underneath.

### The hero

The hero shows one title at a time with its artwork and logo, and rotates by itself every 8 seconds while you sit at the top of Home. It has four buttons:

| Button | What it does |
|---|---|
| Play | Plays the title. |
| Plus or bookmark | Adds it to your Plex Watchlist, or removes it. Only shown where the title's server has a watchlist, which means Plex. |
| Info | Opens the title's details. |
| Next | Goes to the next title. It only shows when there is more than one. |

Press Right on Next to move to the next title, and Left on Play to go back. Focus stays on the button you were on. Left on Play at the first title opens the sidebar.

By default the hero shows what is trending among the titles in your libraries, up to nine of them. If too few trending titles match your libraries, it shows a featured or recommended row from your server instead. To change that, go to Settings, Appearance, Home, Hero. Each source is a switch, and if you turn on more than one they get mixed:

- Trending
- Continue Watching
- Recently Added
- Watchlist (Plex only)
- Favorite Movies
- Favorite TV Shows (only on a server that keeps favorites)

Below those, a Playlists group lets you add any playlist to the hero. Turn everything off and the hero goes away. **Reset** goes back to Trending only with no playlists. The Hero row on the Appearance page reads Off, the name of the one source, or Mixed.

### Rows

Under the hero you get, in this order by default (the order is yours to change under [Customizing Home](#customizing-home)):

1. **Continue Watching.** One row, from every server you are signed in to.
2. **Each library's rows**, in your sidebar order: Recently Added and whatever else your server puts on Home for that library.
3. **Watchlist**, when you are on Plex and have something on it.
4. **Personalized Recommendations**, if you turned it on.

Rows come from your server. On Plex, Home follows the libraries you pinned to Home on the server and the rows you promoted there, and row titles come from the server in your language. With several servers, each row says which server it comes from.

Select a tile to open it. See [Opening a title](#opening-a-title).

### Customizing Home

Everything is under Settings, Appearance.

**Home, Rows.** Every row Home can draw, with a switch on each. Rows that are on are listed first, in Home's order. Hold Select on one to move it. Rows that are off sit under **Hidden from Home**, and switching one off moves it down there. The page also holds:

- Favorite Movies and Favorite TV Shows rows. Off by default, and offered only when a server keeps favorites (Plex, Jellyfin and Emby all do).
- Each video playlist as a row you can switch on.
- Pinned Collections, at the bottom. Select one to unpin it, or hold Select to move it.
- **Reset.** Brings every row back in its original order. Favorites and playlists are turned off. Pinned collections stay.

**Home, Personalized Recommendations.** Off by default. Adds a row of unwatched titles picked from your Plex watch history and TMDB metadata.

**Skip Preview.** Off by default. See [Opening a title](#opening-a-title).

Home settings are stored per Plex Home profile, so each person keeps their own Home.

### Continue Watching

Select a Continue Watching tile and it resumes at once. That is the **Instant Resume** setting (Settings, Playback, Resume, on by default). Turn it off and a Continue Watching tile opens the preview card like every other row. There is also a **Resume or Restart Prompt** (off by default) that asks "Resume Playback?" with a choice to resume or start from the beginning. It only does anything while Instant Resume is on, so it is dimmed otherwise.

Hold Select on a tile for its menu. The Continue Watching version has:

- **Watch from Beginning**
- **More Info**
- **Go to Episode** and **Go to Show**, for an episode. Go to Episode opens the season page with that episode selected. Go to Show opens the show's page.
- **Mark as Watched**
- **Remove from Continue Watching**
- **Refresh Metadata**

The rest of the [long-press menu](#long-press-menus) applies too (Play Version, Add to Playlist, favorites, Watchlist, Delete), each where it would show anywhere else.

Removing a tile takes it off the row at once. On Plex it leaves your watch progress alone. On Emby it hides the entry from Continue Watching. On Jellyfin a movie can be removed (its resume point is cleared) and an episode cannot, because clearing an episode's position only moves it to Next Up.

With more than one server signed in, Continue Watching is one row. The same title on two servers is one card, matched by ids only, and the card shows the copy you watched last. Mark as Watched and Remove reach every copy.

## Opening a title

Select a tile and a preview card opens over the page. It has the title's logo, a short description, the buttons, and a peek of the details underneath. Swipe left or right to move through the other titles in the row you came from. Move down to see the full details. Menu closes it.

If you would rather skip the card, turn on **Skip Preview** (Settings, Appearance, Skip Preview). Select then opens the full details straight away. A season always opens its own page.

You arrive at the same pages whichever way you came: a tile, More Info, Go to Show, the hero's Info button, or a link from Top Shelf or Siri. See [Top Shelf and Siri](Top-Shelf-and-Siri).

<img src="https://raw.githubusercontent.com/l984-451/Rivulet/main/Screenshots/tvOS/02-detail.jpg" alt="Movie detail" width="100%">

## Title pages

### Movies and shows

The buttons under the title:

| Button | What it does |
|---|---|
| Play | The label tells you what it will start: **Play**, **Resume**, **Play Again** for a watched title, **Play First Episode**, or **Play S2, E4** and **Resume S2, E4** on a show or season. A show plays your next unwatched episode, or your resume point. |
| Shuffle | Shows only. Plays every episode in random order. |
| Checkmark | Marks the title watched or unwatched. On a show it asks first, with "Mark All Watched" and "Mark All Unwatched", and says how many episodes you have watched. |
| Plus or bookmark | Plex Watchlist. Only on Plex. |
| Heart | Adds the title to your Favorites, or takes it off. Movies and shows, on any server that keeps favorites. |
| Info | Opens a panel with the full description, ratings, critic reviews, parental advisory, language and accessibility details. |
| Go to Show | On an episode page. Opens the show. |

A movie or episode with more than one file also gets a button to pick which version to play.

Below the buttons, scrolling down gives you: **Episodes** (a single row of episode cards with season dividers, and season pills above it for jumping between seasons), **Trailers**, **Extras**, the **Collection** the title belongs to, **Related**, **Cast & Crew**, **About** and an information block (Released, Run Time, Rated, Genres, Studio, Audio, Subtitles, Accessibility). Select a cast member to open their page: a biography with Movies, Shows and Known For rows.

The rating shown on a title's page is one source of your choosing. Settings, Appearance, Details, Rating offers Rotten Tomatoes, RT Audience, IMDb, Metacritic, Letterboxd and TMDB. If a title has no score from the one you chose, Rotten Tomatoes is shown instead.

### Seasons

A season page puts the season's poster on the right and its episodes in a list on the left. Play starts the episode you are on, and a Watched button marks the season.

Season 0 is called Specials. On Plex, Jellyfin and Emby it comes after the last season in the season pills and in the episode row, not before Season 1.

### Theme videos

On a Jellyfin or Emby server, a title that has a theme video in its library plays it, muted and looping, behind the hero and the title's page on Apple TV and iPhone/iPad. Shows and seasons use the show's theme video. If a title has none, or the clip fails to play, you see the artwork. There is no setting for it.

### Episodes

An episode page is the same layout as a movie page, with the show's cast and About block below, and a Go to Show button.

### Episodes in a list

On a show or season page, hold Select on an episode for the same menu as a tile, minus Go to Episode and Go to Show (you are already there). If your account is allowed to delete, the menu ends with **Delete**. It asks first, then the episode slides out of the list and focus moves to the next one.

A title's own page never offers Delete for itself. Delete it from a tile menu or from the episode list.

## Library pages

Select a library in the sidebar. A library page is Home's layout fed by one library: a hero, a few rows, then the whole library as a grid of posters.

The rows above the grid are whatever your server offers for that library, such as Continue Watching, Recently Added, genre rows, Rediscover and Similar Items. A **Collections** row sits after the recent rows. Three switches under Settings, Appearance, Library control this, all on by default:

| Setting | What it does |
|---|---|
| Hero | The featured banner at the top of each library. |
| Discovery Rows | Rows like Top Rated, Rediscover and Similar Items. |
| Recent Rows | Recently Added and Recently Released. |

### The grid header

Above the grid you get the library name, the item count, and up to three buttons:

- **Shuffle.** Plays the library shuffled.
- **Sort.** Title A-Z and Z-A, Release Date, Date Added, Rating and a few more, depending on the library type. Rivulet remembers your choice for each library.
- **View.** Titles, Collections or Folders, where the library has them. On movie and show libraries this menu also holds the filters: **Genre**, **Decade** and **Unwatched Only**. While a filter is on, the button shows it, for example "Action · 1990s · Unwatched".

### The A to Z strip

When the grid is sorted by title, with no filter on and the Titles view showing, an alphabet strip appears on the right edge while you are in the grid. Press Right from the grid to reach it, and move over a letter to jump the grid there. Select, Left or Menu takes you back to the grid.

Hold Up or Down to scroll fast through a long library.

## Long-press menus

Hold Select on a tile for a little over half a second. This menu is built by Rivulet, so it looks the same on every server. If the menu is taller than the screen it scrolls.

| Entry | When it shows |
|---|---|
| Watch from Beginning | Always. |
| Shuffle | Shows. |
| Play Version | Movies and episodes that have two or more files. |
| More Info | Always. |
| Go to Episode, Go to Show | Episodes, outside their own show page. |
| Add to Playlist | Movies, shows, seasons and episodes on a server with playlists. See [Collections and Playlists](Collections-and-Playlists). |
| Mark as Watched | Anything unwatched or part-way through. |
| Mark as Unwatched | Anything watched. |
| Remove from Continue Watching | Only on a Continue Watching tile. |
| Add to Watchlist, Add Show to Watchlist, Remove from Watchlist | Plex only. An episode or season adds its show. |
| Add to Favorites, Remove from Favorites | Movies and shows. |
| Refresh Metadata | Where your account is allowed to ask the server for it. |
| Delete | Where your account is allowed to delete. Confirmation first. Shown in red, last. |

Collections, playlists, Watchlist, Discover and Music tiles have their own menus, described on their own pages: [Collections and Playlists](Collections-and-Playlists), [Search, Discover and Watchlist](Search-Discover-and-Watchlist) and [Music](Music).

### Delete

Delete removes the item and its files from the server, and the confirmation says so. It only shows when the server allows your account to do it:

- **Plex:** you are the server owner and "Allow media deletion" is on in the server's settings.
- **Jellyfin:** your user is an administrator or has content deletion enabled.
- **Emby:** your user is an administrator or has deletion enabled for some or all folders. Deleting an Emby movie removes its whole folder, and the confirmation says so.

## Marking watched and unwatched

Use the checkmark button on a title page, or Mark as Watched and Mark as Unwatched in the long-press menu. Finishing a title in the player marks it watched too. Rivulet sends the change to your server and then repaints Home, Continue Watching and any page you have open.

A title with a resume point counts as in progress even if it was watched before. You will see a progress bar on its tile, and the Play button says Resume.

## Siri Remote

| You do | What happens |
|---|---|
| Swipe or press a direction | Moves focus. |
| Select | Opens or plays the focused item. |
| Hold Select | Opens the long-press menu. |
| Left from the left edge of a page | Opens the sidebar. |
| Right in the open sidebar | Closes it. |
| Menu, below the top row of a page | Jumps back to the top row. |
| Menu, on the top row | Opens the sidebar. |
| Menu, in the open sidebar | Goes to Home. If you are already on Home, Menu leaves the app. |
| Menu, in a card, panel or menu | Closes that one thing. |
| Menu, on the A to Z strip | Back to the grid. |
| Hold Up or Down in a library | Fast scroll. |

Touch remotes work too, including the iPhone Remote. Rivulet handles swipes, d-pad clicks, IR and HDMI-CEC remotes and keyboards.

The Siri button is handled by tvOS and never reaches the app, so it cannot open Rivulet's own search. In a search field, hold it and speak the title to dictate.

## iPhone, iPad and Mac

These apps have the same Home, library, title and menu structure in a layout that suits each device.

- **Tabs.** iPhone has Home, Library, Live TV and Search tabs. On iPad the sidebar lists each library and each server's Playlists directly. The Mac sidebar lists Home, Search, Live TV, Favorites, your libraries and Playlists. Neither has a Discover or Watchlist tab. Both still have the Watchlist as a hero source and a Watchlist button on title pages, on Plex.
- **Customizing Home.** The hero sources and the Rows list are under Account, Settings, Home on iPhone and iPad. On Mac they are in the Settings window, on the Home tab, with Arrange Rows for the list. Rows are reordered by dragging (Edit on iPhone and iPad). The hero offers the same sources and playlists as Apple TV, and Reset is there too.
- **Library settings.** Account, Settings, Library has two switches: Playlists, and Favorites where a server keeps them. They decide whether those two lists show under Library.
- **Apple TV only.** The sidebar editor, Skip Preview, Instant Resume, Personalized Recommendations, the rating choice and the Library page switches (Hero, Discovery Rows, Recent Rows) are Apple TV settings. The iPhone, iPad and Mac library pages do follow the Library Hero switch, which carries over if you use [iCloud Sync](iCloud-Sync).
- **Menus.** Touch and hold a tile on iPhone and iPad, or right-click on Mac. The entries cover the same ground as the Apple TV menu, plus Downloads on iPhone and iPad. Mac has no Downloads, and Photos are Apple TV only.

See [iPhone and iPad](iPhone-and-iPad) and [Mac](Mac).

## Known limits

- Rivulet draws a separate Recently Added row for each library. It does not merge them the way Plex's own "merge recently added" setting does.
- On 1.2.0, the Plex Watchlist can come up empty on a Plex Home profile other than the main one. The fix is on main and arrives with the next Apple TV build. See [Search, Discover and Watchlist](Search-Discover-and-Watchlist).
- Collection pins (Pin to Home, Pin to Library) are Plex only.
- The Siri button cannot open Search, see above.

Full settings list: [Settings Reference](Settings-Reference). Something wrong on this page? See [Reporting Bugs](Reporting-Bugs).

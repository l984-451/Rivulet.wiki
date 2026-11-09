Search finds things on your servers. Discover shows what is popular and coming up on TMDB, and tells you which of it you already own. Watchlist is your Plex watchlist. Discover and Watchlist are Plex only.

## Search

Select **Search** in the sidebar. A keyboard sits at the top and results appear below it as you type. Rivulet waits for two characters before it searches, and starts a moment after you stop typing.

Search needs a media server. With only a Live TV source connected there is no Search row.

### What it searches

Every server you are signed in to, at once. Results from each server are mixed within a row, each server in its own order of relevance. If one server is down, the others still answer. You only see an error when none of them do.

Libraries you hid in Settings, Appearance, Sidebar are left out of the results.

Results come in rows. A row only shows when it has something in it:

| Row | What is in it |
|---|---|
| Movies & TV | Matching movies and shows. |
| *Name* · Collection, *Name* · Genre | Collections and genres whose name matches, one row each. |
| People | Actors and directors who match. |
| Episodes & Seasons | Matching episodes and seasons, drawn as the same episode cards you see on a show page. |
| Music | Artists, albums and tracks. Plex only. |

Search runs on the server, so it uses whatever your server uses for matching. On Plex that means actors and directors show up as people, and episodes of a show that matches by name come back too.

### Opening a result

Select a result to open it, the same way as from Home: a preview card, or the full details if you turned on Skip Preview. See [Home and Navigation](Home-and-Navigation).

- **A person** opens their page, with a biography and Movies, Shows and Known For rows.
- **A music artist or album** opens in the music library. **A track** starts playing. See [Music](Music).
- **A collection** opens the collection's own page. See [Collections and Playlists](Collections-and-Playlists).

### Recently Searched

With nothing typed, the page shows a Recently Searched row. It holds the titles you opened from search, newest first, up to 10, drawn with their posters. The words you typed are not saved. Select one to open it again. Hold Select on one and choose **Remove from Recently Searched** to drop it.

### When it does not work

| You see | It means |
|---|---|
| Searching | The server has not answered yet. Older results stay on screen until new ones arrive. |
| No Results, "Try a different title or check your spelling." | Nothing matched. |
| Search Not Available, "This request wasn't completed. Wait a moment and try again." | Every server failed. Try Again retries. |

### Dictation

The Siri button on the remote is handled by tvOS. It cannot open Rivulet's search from elsewhere in the app. In the search field, hold the Siri button and say the title, and tvOS types it for you.

## Discover

Discover is a page of curated TMDB lists with a hero on top. Select **Discover** in the sidebar. It needs a Plex account. If you only use Jellyfin or Emby, Discover is not in the sidebar.

<img src="https://raw.githubusercontent.com/l984-451/Rivulet/main/Screenshots/AppStore/02-rows.png" alt="Rows on Home" width="100%">

The hero mixes popular movies and popular TV, up to nine titles. Below it you get these rows, in this order:

1. Popular Movies
2. Now Playing
3. Upcoming
4. Top Rated Movies
5. Popular TV
6. Airing Today
7. On The Air
8. Top Rated TV
9. **For You**, when it has enough to go on

For You is built from your watch history. Rivulet looks at what you have watched in up to three of your video libraries, and builds the row once you have watched at least five titles. Until then it is not shown.

### Titles you own

Discover checks every title against your Plex library by its TMDB id. When a title is in your library:

- The hero button says **Play** and starts it.
- Select opens your copy with its normal Play button and watched state.
- The long-press menu starts with **Details**.

When it is not in your library, the card shows the TMDB description and the artwork, with a **Watchlist** button and Info, and no Play.

Matching takes a moment after you launch the app, while Rivulet builds its index of your libraries. A title can show as not owned for a short while and then switch.

### The menu

Hold Select on a Discover tile:

- **Details**, only when you own the title.
- **Add to Watchlist** or **Remove from Watchlist**.

### Discover and Personalized Recommendations

These are two separate things. Discover is its own page. **Personalized Recommendations** is a row on Home, off by default, under Settings, Appearance, Home, built from your Plex watch history. Both use TMDB.

## Watchlist

Your Plex watchlist is the list you build at plex.tv and in the Plex apps. Rivulet reads and writes the same list, so what you add here shows up there and the other way round. It belongs to your Plex account and works across every Plex server on it.

### Where it shows up

- **Watchlist** in the sidebar. A grid of everything on it.
- A **Watchlist** row on Home, when the list has something in it. It is not capped, so a long list is all there.
- The Home hero, if you add Watchlist as a hero source. See [Home and Navigation](Home-and-Navigation).

### Adding and removing

Any of these works on a movie or show:

- The plus button on the Home hero.
- The plus or bookmark button on the title's page.
- **Add to Watchlist** in the long-press menu. On an episode or a season the menu says **Add Show to Watchlist**, because Plex only watchlists movies and shows.
- **Add to Watchlist** on a Discover tile.

A bookmark that is filled means the title is on the list. Press it again to take it off. If Plex refuses the change, the button goes back to how it was.

### Opening something from the Watchlist

Select a poster. If you own the title on one of your servers, the card has Play and your watch state, and Rivulet finds your copy even when it sits on one of your account's other Plex servers. If you do not own it, you get the description and artwork from TMDB with a Watchlist button and no Play.

Hold Select on a poster for **More Info** and **Remove from Watchlist**.

### Jellyfin and Emby

Neither has a watchlist. On a Jellyfin or Emby title the Watchlist button and menu entries are not there.

### Known limit

On 1.2.0, a Plex Home profile other than the main one can see an empty Watchlist, and adding to it does nothing visible. Each profile now uses its own plex.tv token on main, so the fix arrives with the next Apple TV build.

## Favorites

Favorites are a separate list from the Watchlist, on Plex, Jellyfin and Emby. They are for titles you own.

- The heart button on a movie or show page, or **Add to Favorites** in the long-press menu, sets it. The same entry says **Remove from Favorites** once it is set.
- On Plex, a favorite is a star rating. Rivulet sets five stars, and takes the rating off when you remove the favorite. Anything you rated above three stars also counts.
- On Jellyfin and Emby it is the server's own Favorite flag.

Where the favorites show up:

- **Favorites** in the sidebar, off by default. Turn it on in Settings, Appearance, Sidebar. It lists favorite movies and shows from every server in two rows, Movies and Shows, each sorted by title.
- **Favorite Movies** and **Favorite TV Shows** rows on Home, off by default, under Settings, Appearance, Home, Rows.
- The Home hero, as a source.

## iPhone, iPad and Mac

Search is the Search tab on iPhone and iPad and a Search item in the Mac sidebar. The field says "Movies, Shows, People, and More", with All, Movies and TV Shows scopes under it. Results are grouped as Movies, TV Shows, Episodes and People, with collection and genre rows. A Recent Searches list keeps what you looked for.

There is no Discover tab and no Watchlist tab on iPhone, iPad or Mac. The Watchlist still works through the hero source and the Watchlist button on a Plex title's page, and Favorites is a switch under Account, Settings, Library on iPhone and iPad. See [iPhone and iPad](iPhone-and-iPad) and [Mac](Mac).

## Related pages

- [Home and Navigation](Home-and-Navigation) for the sidebar, the hero and the tile menus.
- [Collections and Playlists](Collections-and-Playlists).
- [Privacy](Privacy) for what Discover sends to TMDB.

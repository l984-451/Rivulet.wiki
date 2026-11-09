Collections group titles that belong together, like a film series. Playlists are lists you build and order yourself. Both live on your server and Rivulet reads and edits them there. Below: finding collections, pinning them to Home, and making and changing playlists on Apple TV.

## Collections

### Where they appear

- **Collections row.** A library page has a Collections row after its Recently Added rows, when the library has any.
- **View menu.** In the grid header, View, then Collections, swaps the grid for the library's collections. Titles takes you back. Rivulet remembers the choice per library.
- **Search.** A collection whose name matches shows up as a row called *Name* · Collection.
- **On a title.** A movie or show that belongs to a collection has a row on its page named after the collection, showing the other members.

Select a collection to open its page. It is a plain grid of the members, with no hero and no extra rows. Hold Select on a member for the usual tile menu.

Collections work on Plex, Jellyfin and Emby. On Plex, a library's Titles grid follows that library's Collections setting on the server (show, hide items in collections, or hide collections) while it is sorted by title.

### Pinning a collection (Plex)

A pinned collection becomes its own row. You can pin it to Home, to its library page, or both.

1. Open the library and switch View to Collections (or find the collection in the Collections row).
2. Hold Select on the collection.
3. Pick **Pin to Home** or **Pin to Library**. The same entries read **Unpin from Home** and **Unpin from Library** once pinned.

The row appears right away. On Home it goes with the rest of the rows, and on the library page it goes straight after the Collections row.

The menu has some conditions:

- **Pin to Home** only shows when the library is pinned to Home on your Plex server, because otherwise Home has no place to draw it.
- Neither entry shows for a collection that Plex already promotes as a row in that spot. It is there already.
- A collection tile has no Play or Watched entries. Select opens it instead.

Pinning is for Plex. A collection on Jellyfin or Emby opens and browses fine, and its tile has no pin entries.

#### Managing pins

Every pin is listed under a **Pinned Collections** heading in Settings, Appearance:

- Home pins: Settings, Appearance, Home, Rows, at the bottom.
- Library pins: Settings, Appearance, Sidebar, at the bottom.

Select one to unpin it. Rivulet asks first and tells you where the row is going away from. Hold Select to move it. Reset on the Home rows page leaves pins alone. A pin whose library you took off Home still shows here, so you can remove it.

Pins are kept per Plex Home profile.

## Playlists

Plex, Jellyfin and Emby all have video playlists, and Rivulet shows and edits all three. Music playlists are on the Music page. See [Music](Music).

<img src="https://raw.githubusercontent.com/l984-451/Rivulet/main/Screenshots/AppStore/03-detail.png" alt="A title page" width="100%">

### The Playlists row

Each server with at least one video playlist gets a **Playlists** row in the sidebar. A server with none does not show one, so your first playlist comes from Add to Playlist below. The row then appears.

Select it to see that server's playlists as a grid. Select a playlist to open it.

Hide the row from the sidebar with long-press, Hide from Sidebar, or from Settings, Appearance, Sidebar. Move it the same way as any other row. See [Home and Navigation](Home-and-Navigation).

### Making a playlist and adding to it

1. Hold Select on a movie, show, season or episode.
2. Choose **Add to Playlist**.
3. Pick a playlist from the list, or **New Playlist** at the top.

New Playlist asks for a name. The title you started from is the first entry. The list shows your playlists sorted by title. A server that cannot hold playlists does not offer the entry. On Plex, smart playlists are left out of the list because they fill themselves.

If the server refuses, a popup says "Couldn't update the playlist." and gives the reason.

Add to Playlist is also in the long-press menu on episodes in a show or season page.

### Playing a playlist

A playlist page has a **Play** and a **Shuffle** button above its titles.

- **Play** starts from the top. If you are part-way through the list, it first asks, with **Continue with "Title"** and **Play from Beginning**.
- **Shuffle** plays the whole list in random order.
- Select a title to open it like anywhere else. Hold Select on it and choose **Play from Here** to start the list at that title. Play from Here skips that question. If Resume or Restart Prompt is on in Settings, Playback, the title's own resume prompt still applies.

The player moves on to the next entry when one finishes.

### Editing a playlist

On the Playlists page, hold Select on a playlist:

| Entry | What it does |
|---|---|
| Play, Shuffle | Starts it. |
| Rename | Asks for a new name. Not on smart playlists. |
| Delete | Asks first: "This removes the playlist from your server. The titles stay in your library." |

Inside a playlist, hold Select on an entry:

| Entry | What it does |
|---|---|
| Play from Here | Starts the list at this entry. |
| Move | Picks the entry up. Press the arrows to move it, Select to drop it, Menu to put it back. |
| Remove from Playlist | Takes it out. The tile goes at once, and comes back with a message if the server refuses. |

A **smart playlist** on Plex has only Play from Here, Play, Shuffle and Delete. You cannot add to it, remove from it, move its entries or rename it, because the server decides what is in it. Jellyfin and Emby playlists are always regular ones.

A playlist can hold the same title twice. Rivulet treats each entry as its own, so Move and Remove act on the entry you chose.

### Playlists on Home

A playlist can be a Home row, part of the Home hero, or both. Neither is on by default.

- **Row:** Settings, Appearance, Home, Rows. Every playlist has a switch. Once it is on, hold Select to move it among the other rows.
- **Hero:** Settings, Appearance, Home, Hero. Playlists are in their own group below the sources.

A Home row shows the first 50 titles. The playlist's own page has the rest. With more than one server, a playlist's name carries its server in parentheses. Deleting a playlist removes it from Home and the hero as well.

Which playlists are on Home is kept per Plex Home profile.

## iPhone, iPad and Mac

Playlists are in the same places: Add to Playlist and New Playlist from a title's menu, and a Playlists page for each server. On iPad the sidebar lists each server's Playlists directly. On iPhone, Playlists live inside the Library tab. A switch in Account, Settings, Library hides them (on Mac, the Library tab of the Settings window).

On iPhone and iPad a playlist page has Play and Shuffle, Edit to drag entries into a new order or swipe to remove them, and a More menu with Rename and Delete Playlist. Smart playlists stay read-only there too.

Collections show up on a library page. Pinning a collection to Home or a library page is an Apple TV feature. See [iPhone and iPad](iPhone-and-iPad) and [Mac](Mac).

## Known limits

- Pinning collections is Plex only.
- Pinned collections and playlist rows are per Plex Home profile.
- Smart playlists are read-only, apart from Delete.

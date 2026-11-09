# Photos

Rivulet shows the photo libraries on your Plex, Jellyfin and Emby servers on Apple TV, with folders, a full-screen viewer and a slideshow. Photos are Apple TV only. The iPhone, iPad and Mac apps do not have a photo browser.

## Which libraries count

A photo library shows up in the sidebar like any other library. Rivulet goes by what the server calls the library.

| Server | What Rivulet treats as a photo library |
|---|---|
| Plex | A library of type Photos. |
| Jellyfin | A Photos library. A Home Videos and Photos library also counts when it holds at least one photo and no videos. |
| Emby | A Home Videos and Photos library that holds at least one photo. |

On Jellyfin, a Home Videos and Photos library that mixes photos and videos opens as a video library, with the video page and Home row. A library with only videos does the same. Rivulet checks with one count request each time it loads the library list, so it follows the library as you add files.

Photo libraries do not appear on Home, in Search, in Continue Watching or on Top Shelf. They live in the sidebar. If one is missing, open Settings, then Sidebar, and make sure its toggle is on.

## Browsing

The library opens to a grid, six tiles across, under the library's name. Folders (albums) come first, each with a title and an "N items" count where the server gives one, followed by photos and video clips. A folder's page shows the same layout for what is inside it, under the folder's name. Press Menu inside a folder to go up one level.

- **Photos** show no caption in the grid.
- **Video clips** have a play badge in the corner.
- **Order:** folders are alphabetical. On Plex, photos and clips are newest first by the date taken, falling back to the file's date. On Jellyfin and Emby they are newest first by the file's creation date.
- **Top level:** the library root lists every photo and clip in the library, including those inside folders. Folders are listed above them for jumping in.

Large libraries load in pages as you scroll. A page that fails to load leaves what you have on screen, and scrolling to the end asks again. If the whole library fails, the screen says "This library could not be loaded." An empty one says "No photos here."

Selecting the library in the sidebar again takes you back to the top of the grid.

## The viewer

Select on a photo opens it full screen. Rivulet shows the grid thumbnail right away and swaps in a sharper version when it arrives. It asks the server for an image that fits a 4K screen and never downloads the original file, so a large photo downloads at screen size. On Plex and Jellyfin the server applies the photo's rotation. I have not checked that on Emby.

The title and date appear in the bottom corner for 3 seconds and fade out.

| Remote | What it does |
|---|---|
| Left or Right (click or swipe) | Previous or next photo. Stops at the ends. |
| Select | Starts or stops the slideshow. On a video clip, plays the clip. |
| Play/Pause | Starts or stops the slideshow. |
| Menu | Closes the viewer and puts focus back on the photo you were on. |

Stepping through the photos with Left or Right stops a running slideshow.

## Slideshow

Select or Play/Pause in the viewer starts a slideshow that changes photo every 4 seconds with a slow dissolve. A play or pause icon flashes when it starts or stops, and the caption stays hidden while it runs. The Apple TV will not go to sleep during a slideshow. It stops by itself if you leave the app.

Video clips are skipped. When the last photo is reached, the slideshow goes back to the first once every page of the library is loaded. There is no setting for the interval or the transition.

## Video clips

Clips sit with your photos. On Plex and Jellyfin their grid tile shows the thumbnail the server made, with a play badge. Emby has no still for a clip, so the tile shows a placeholder and the viewer is blank behind the play button. Select on a clip tile opens the viewer, and Select there plays it in the normal [player](The-Player).

## Known limits

- **HEIC files may not appear.** In my testing, Plex and Jellyfin did not index HEIC files (0 of 4 on each), so they were missing from every listing. Rivulet shows only what the server lists. I have not measured Emby.
- **No sub-folder art on Jellyfin.** A Jellyfin folder has no image of its own, so its tile shows a folder icon.
- **Folders show an item count on Jellyfin and Emby only.** Plex does not give an album count.
- **No editing.** You cannot delete, rate, tag or move photos from Rivulet.
- **Photos stay out of video.** A photo never shows up as a movie, in Continue Watching, or on a video detail page.

Related pages: [Home and Navigation](Home-and-Navigation) for the sidebar and [Music](Music) for the other media type that lives only on Apple TV.

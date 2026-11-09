# Watching Live TV

This page covers using Live TV once a source is connected: What's On, the Guide, changing channels, favorites, Multiview, scores, pausing and rewinding, and recording. To add a source (Plex DVR, Dispatcharr, Tvheadend, Threadfin, Xtream Codes, an M3U playlist, Jellyfin or Emby), see [Live TV Sources](Live-TV-Sources).

Live TV was the reason I started Rivulet. Plex's own Live TV never worked well for me, and I didn't want a second app for channels. The Apple TV app gets the most attention. The iPhone, iPad and Mac apps have most of the basics, and I list what they leave out near the end.

You don't need a Plex, Jellyfin or Emby server for this. If a Live TV source is all you add, Rivulet opens straight to Live TV.

<img src="https://raw.githubusercontent.com/l984-451/Rivulet/main/Screenshots/tvOS/03-whats-on.jpg" alt="What's On" width="100%">

## Opening Live TV

Live TV is a row in the sidebar. With Combine Sources on (the default), every source shares one Live TV row. With it off, each source gets its own row, named after the source and marked Live TV.

You can move the Live TV row up or down in Settings, Appearance, Sidebar. Hold Select on the row to pick it up, then move it. The row leaves the sidebar when you remove all your sources.

## What's On and the Guide

Live TV has two layouts. What's On is the default. The Guide is the classic grid. You pick which one opens by default in Settings, Live TV, Default Layout (the same row is under Settings, Appearance). It cycles between What's On and Guide when you press Select.

### What's On

What's On is rows of cards, modeled on the Apple TV app. The header above the rows describes whatever card has focus: the programme, the channel, the time and a summary. A clock sits at the top right. A small LIVE or ON NOW label marks each card.

The rows, in order, when they have something to show:

- **Recently Watched**: channels you played lately, newest first, so you can go straight back to one.
- **For You**: channels airing now that look like what you watch at this hour. It needs at least three suggestions to appear, and it learns on your Apple TV only. Turn it off with Settings, Live TV, Suggestions. When you do, Rivulet asks whether to erase what it learned or keep it for later.
- **Recordings**: recordings that are scheduled or in progress.
- **Favorites**: your favorite channels.
- **On Now**: every channel with something airing.
- **Starting Soon**: the next programme on each channel that starts within 90 minutes.
- **Genre rows** (Sports, News, Kids, Movies, Documentaries, Music, Entertainment): a genre needs at least three channels airing to get a row, and genre rows only show when at least two genres qualify. Cards move between rows as programmes change.
- **One row per source**, when you have several sources combined.
- **One row per channel group**, using the groups your source publishes (an M3U's group titles, or a Plex tuner's name). A group that holds every channel is skipped.

On a card, Select plays the channel. On a Starting Soon card, Select opens the programme menu instead, since there is nothing to watch yet. On a Recordings card, Select opens the Recordings list.

Hold Select on any card for the programme menu (described below).

If you only see a message about no channels, add a source in Settings. If a source can't load, check [Troubleshooting](Troubleshooting).

### The Guide

The Guide is a grid of channels down the side and time across the top. It fills in up to eight days ahead (less if your source has less) and keeps itself current. Programmes that are new episodes or airing live carry a NEW or LIVE tag. Channel numbers are shown, including sub-channels like 10.1.

Above the grid is a row of pills. They are, left to right:

1. **All Channels**
2. **Favorites** (only when you have some)
3. **One pill per source** (only when sources are combined)
4. **One pill per channel group**
5. **Recordings** (only when a source can record)

Select on a programme plays that channel. Hold Select on a programme for the programme menu. A channel with no guide data still gets a row, with a "No guide data available." block, so you can still play it.

If a source's guide fails to load, the Guide shows a "Guide data unavailable" banner naming the source and the reason, so you can tell a broken third-party guide from a Rivulet bug.

Press Menu in the Guide or What's On and focus goes to the corner player (if one is playing), then the top of the page. Press Menu again from there and the sidebar opens.

## The programme menu

Hold Select on a card or a guide programme. The menu shows the programme's title, time, channel and description, then:

- **Watch Now** (or **Watch** followed by the channel name, for a programme that has not started)
- **Watch in Multiview**, for programmes airing now
- **Add to Favorites** or **Remove from Favorites**
- Recording options, when the channel's source can record (see Recording below)

## Playing a channel

A channel opens full screen on the same glass controls the movie player uses. The programme's artwork and summary show while it tunes.

### Controls and the remote

| Button | What it does |
|---|---|
| Select (controls hidden) | Shows the controls. |
| Up (controls hidden) | Shows the controls with focus on the buttons above the bar. |
| Down (controls hidden) | Opens the last pane you used. The first time that is Info. |
| Left / Right (controls hidden) | Skips back or forward within the channel's rewind window. The distance is Settings, Playback, Remote, Skip Back and Skip Forward. Forward stops at live. |
| Swipe left or right on the touch surface | Skips the same way. |
| Play/Pause | Pauses live. |
| Left / Right while paused | Scrubs, with a preview picture, and nothing moves until you press Play. |
| Channel up and down keys (some IR and HDMI-CEC remotes) | Next or previous channel, wrapping at the ends. |
| Menu | Closes one layer at a time: an open panel, then the controls, then the timeline, then the channel. |

The buttons above the bar:

- **Multiview**: opens Multiview with this channel in it.
- **Subtitles**: pick a track, or adjust Delay and Height. Hold Select to turn subtitles on or off. Broadcast teletext channels also get a Teletext Page choice. Delay is remembered per channel. Height is one setting shared with everything else you watch.
- **Audio**: pick an audio track.
- **Stream**: shown for Dispatcharr channels that list more than one stream, when the Dispatcharr account on the source may switch them (it needs an admin account). The switch moves everyone watching that channel on your server.
- **Record**: shown when the channel's source can record. The button is filled red when the programme on screen is set to record.
- **Go to Live**: shown only while you are behind live.

Below the bar are the panes:

- **Info**: the programme and what's on next.
- **Scores**: shown only while the programme is a game (see Live scores).
- **Channels**: the channel list. Pick one and the player switches in place without closing.
- **Details**: the channel, its source, the playback route and live stream stats.

A badge near the bar says LIVE, Paused, or how far behind live you are.

If a channel drops, Rivulet tries to retune it on its own. When it can't, it says why, for example "All tuners are busy. Stop another stream and try again" for a Plex tuner that is in use.

The player closes when the app goes to the background. A Plex channel holds a tuner while you watch, and Rivulet releases it when you leave.

## Keep Playing in Guide

With Settings, Live TV, Keep Playing in Guide on (the default), pressing Menu from a channel does not stop it. The channel shrinks into a corner player, with sound, over the Guide or What's On. Select the corner player to go back to full screen without a new tune. Turn the setting off and Menu stops the channel.

Leaving Live TV for another tab ends the corner channel, as does sending the app to the background.

## Pause and rewind

Live channels keep a rewind window, so you can pause, skip back and return to live. A full screen channel on Apple TV, iPhone, iPad or Mac holds up to 30 minutes. The window starts empty when you tune in and grows as you watch, so right after a channel opens there is nothing to skip back into. The corner player keeps much less. Some channels play straight from a server's own stream and may have no window at all, and Left and Right do nothing on those. When you pause, Rivulet shows a picture preview as you scrub.

Go to Live jumps back to the live edge. Skipping forward far enough does the same.

## Favorites

Hold Select on a channel in What's On or the Guide and choose **Add to Favorites**. You can also do it from the programme menu or the player (the star button on iPhone, iPad and Mac). Favorites from every source share one list.

Settings, Live TV, Favorites sets the order. Hold Select on a channel to pick it up, move it, then press Select to drop it. Select on a channel (without holding) asks before removing it. Favorites you set inside Plex itself come after yours, in Plex's order, and removing one in Rivulet hides it without changing Plex.

Favorites show up as the Favorites row in What's On and the Favorites pill in the Guide.

## Multiview

Multiview plays up to four channels at once. Open it from the programme menu (Watch in Multiview), from the Multiview button in the player, or from the corner player's channel. The channel you were watching is the first tile.

It has two modes.

**Edit mode** is where it opens. Tiles are at the top, an Add More row is at the bottom, and a row of layout buttons sits between.

- Select on a tile opens a menu: **Full Screen**, **Make Main** (with more than one tile), **Stream** (Dispatcharr channels with several streams) and **Remove**. Holding Select on a tile opens the same menu.
- Add More starts with a Recommended row (channels like what's playing, favorites first), then the same rows as What's On, except Recordings and Starting Soon. Channels already playing are left out. Press Down or Up to page between rows. Select adds the channel as a tile. When all four slots are full, the channel replaces the tile you are listening to.
- The layout buttons are **Focus Layout** (one big tile with the others beside it), **Grid Layout**, and **Scores Layout** (only when one channel is playing and it is a game). They appear once there is more than one tile, or when Scores Layout is available.

**Watch mode** hides the extra controls. Swipe up from the tiles, or move focus up to the "Swipe up to watch" hint. Select on a tile makes it the big one. Move focus to the hint at the bottom to go back to edit mode.

Sound follows focus: the tile with focus is the one you hear. Play/Pause pauses the focused tile. Menu goes back from watch mode to edit mode, then asks "Do you want to exit Multiview?" when more than one channel is playing, then leaves. You can turn that question off with Settings, Live TV, Confirm Exit Multiview. A tile whose channel won't play shows "Channel Unavailable" and stops retrying.

Each tile is a separate stream from your source. If your source limits connections (a Plex tuner count, a provider's limit), that limit applies here too.

Channels you watch in Multiview count toward Recently Watched and For You.

## Live scores

Live scores cover NFL, College Football, NBA, MLB and NHL. When the programme on screen is one of those games, a **Scores** pane appears under the controls in the player. It has a tab for each league and a row of score cards, with the game you are watching first. Select on a card tunes the channel airing that game, when one is in your lineup. A "Watch with Scores" card opens Multiview in the scores layout, with a scores list beside the game.

In Multiview the Scores Layout button appears when the one channel playing is a game. A line by the league tabs says "Updated N min ago" when the scores are running behind, or "Scores paused" if they can't refresh. Scores come from the same service Rivulet uses for Insights.

Scores are on the Apple TV only.

## Recording

Recording works when your source can do it, and the controls appear only then:

| Source | Records? |
|---|---|
| Plex Live TV (DVR) | Yes. |
| Dispatcharr | Yes, with a Dispatcharr username and password added to the source. Without them it plays but can't record. |
| Tvheadend | Yes, when you are signed in with DVR rights. |
| Jellyfin Live TV | Yes, when your Jellyfin user is an administrator or has Live TV management rights. |
| Emby, Threadfin, Xtream Codes, M3U playlists | No. |

To record, hold Select on a programme in the Guide or What's On, or press Record in the player. Depending on the source and what the guide knows, the choices are **Record** (or **Record Episode**), **Record Series**, and **Record New Episodes**. A film gets only the single-airing option. If the guide doesn't identify a programme well enough, Rivulet says it can't record it.

Programmes set to record are marked in the Guide, What's On and the player. To cancel, open the same menu and choose **Cancel Recording** (or **Stop Recording**, while it is recording). A recording that came from a series rule also offers **Cancel Series**.

The Recordings list (the Recordings pill in the Guide, or a card in What's On's Recordings row) has up to two sections. **Upcoming** lists what is scheduled or recording. **Series and Rules** lists your standing rules and only appears when you have some. Select an entry to cancel or stop it, or to **Delete Rule**. The list is for managing what's scheduled. Finished recordings stay on your server and don't show here.

## iPhone and iPad

Live TV is a tab. A segmented control at the top switches between What's On and the Guide, and Settings sets the default. The Guide has a Now button and a filter menu (All Channels, Favorites and each group). When a source can record, a Recordings button appears in the toolbar. Touch and hold a channel for the same menu as on Apple TV, or tap a programme for its details.

The player has a scrubber for rewinding within the window, a Go Live button, audio and subtitle menus, Picture in Picture, a Channels list with search (favorites first), a star to favorite the channel, Record, and Info.

Settings are in the Account sheet, under Live TV: your sources, Favorites (drag to reorder), Default Layout, and Suggestions. The iPhone and iPad apps leave out Multiview, live scores, Combine Sources, Keep Playing in Guide and the corner player. See [iPhone and iPad](iPhone-and-iPad).

## Mac

Live TV is in the sidebar, with the same What's On and Guide layouts, a layout switch in the toolbar and a Jump to Now button (Command J) in the Guide. Right-click a channel for the programme menu, which is also how you add a favorite. The player has previous and next channel buttons, skip back and forward, volume, a channel list, favorites, Info, Record, audio and subtitle menus, Picture in Picture, AirPlay and full screen.

Live TV settings are in Settings, Live TV, with the same sources, Favorites, Default Layout and Suggestions. Multiview, live scores, Combine Sources and Keep Playing in Guide are not in the Mac app. See [Mac](Mac).

## Servers and sources

Plex, Jellyfin and Emby each bring their own Live TV when the server has it. A free Emby server answers Live TV requests with an empty list, so Live TV only appears for Emby when the server returns channels. If the same channels come from two sources, turn one off under the server's page in Settings, Servers (Show in Live TV) so you don't see duplicates. The server's libraries stay.

For more help, see [Troubleshooting](Troubleshooting) and [Settings Reference](Settings-Reference).

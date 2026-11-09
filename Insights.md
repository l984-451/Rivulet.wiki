# Insights

Insights is a panel in the Apple TV player that shows the cast and trivia for what you are watching, while the video keeps playing. Open it from the Insights tab under the scrub bar. It is Apple TV only and still a work in progress.

## Opening it

1. While something plays, press Down on the remote. The Info pane opens, with a row of tabs under the scrub bar: Info, Chapters, Up Next, Insights, Details (Chapters and Up Next only show when the title has them).
2. Move Right to **Insights**. The pane switches as focus reaches the tab.
3. Press Down to move into the cards.

A row of cards floats over the video. Menu closes the panel. Like the other panes, it closes on its own after 8 seconds if you leave focus on the tab row, and it stays open while you are inside the cards.

The Insights tab appears only when Rivulet has a cast list or at least one trivia fact for the title. No tab means there is nothing to show. It is not available on Live TV.

## What it shows

Once the panel is open, a second row of small tabs shows up to the right of Insights. It only appears when there is more than one tab to choose from. They run in this order:

| Tab | What it holds |
|---|---|
| Top 10 | Up to ten of the highest-scoring facts for the title, most interesting first. Each card is tagged with its category. A title with no fact that scores high enough has no Top 10 tab. |
| Cast | Cards with a headshot, the actor's name and the character they play. |
| Production | Stories from making it. |
| Casting | How the cast came together. |
| Adaptation | What changed from the source material. |
| Reference | References to other works and real events. |
| Lore | Fan lore. |
| Goof | Goofs and mistakes. |
| Music | Music in the title. |
| Trivia | Facts that do not fit anywhere else. |

A category tab only shows up when it has at least one fact. When trivia is showing, a small line at the bottom right says "Info from" and names where the facts came from.

Plot details are included, so open it with that in mind.

## Cast

Select an actor and the cast row crossfades into a card with their photo, a short biography and a row of posters for their other work. The video keeps playing. Select the biography to read all of it. Menu closes the actor and goes back to the cast row. Menu again closes the panel.

## Where the data comes from

**Cast** comes from The Movie Database (TMDB), matched to your title by its TMDB ID. For TV episodes, Rivulet shows the cast of that episode. If TMDB has nothing, Rivulet falls back to the cast list your Plex server holds. Jellyfin and Emby items use their TMDB match and have no server fallback.

**Trivia** is written ahead of time by a pipeline I run and served from my own service. It is built from public sources, and the panel names them at the bottom. Because a pipeline writes it, a fact can be wrong or out of date.

Coverage grows over time, and not every title has trivia yet. Popular movies and shows are the most likely to have it. For an episode with nothing of its own, Rivulet shows the show's overall trivia when it has some.

## A title with no trivia yet

If Rivulet finds that a title has no trivia, it asks the service to make some. That can take 10 to 15 minutes. While you keep watching, Rivulet checks again after about 20 seconds and then every couple of minutes, for up to about 20 minutes. When trivia arrives, the Insights tab appears (or the tabs fill in). A title the service has already looked at and found nothing to say about is not asked for again.

The request carries only the public catalog details of the title: its type, TMDB ID, name, year, and for episodes the season and episode number. It does not send your server address, your account or the file you are playing. See [Privacy](Privacy).

## Requirements

- An Apple TV. Insights is not in the iPhone, iPad or Mac apps.
- A title your server has matched to TMDB. If your Plex agent or Jellyfin and Emby metadata match the wrong movie, Insights shows the wrong movie's facts. Fix the match on your server.
- An internet connection. Cast photos, biographies and trivia are fetched as you watch. Nothing loads for a title when you are offline.

## When something looks wrong

- **No Insights tab:** the title has no cast and no trivia yet, or it did not match to TMDB. Wait a few minutes if it is a new title.
- **Wrong cast or facts:** check the title's match on your server.
- **Missing biography:** some people have none, and the card says "No biography available."

For anything else, see [Troubleshooting](Troubleshooting) and [Reporting Bugs](Reporting-Bugs).

## Related

- [The Player](The-Player)
- [Privacy](Privacy)

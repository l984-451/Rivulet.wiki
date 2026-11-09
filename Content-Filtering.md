Content Filtering mutes language and skips scenes while you watch, and leaves your files untouched. It is Apple TV only, off by default, and still a work in progress. Below: how it finds what to filter, the settings, and where it falls short.

## How it works

Everything happens on your Apple TV. Rivulet does not send your audio or subtitles anywhere. The only outside request it adds is for filter lists, to the address you enter yourself (see Filter List URL).

Language filtering gets its words from the first source below that a title has:

1. **The title's own subtitle file.** An English external text subtitle (SRT, ASS/SSA or WebVTT) that your server lists. Rivulet reads it up front and finds the words to mute. On a server transcode this is the main source, along with a text subtitle you have on screen.
2. **The subtitle track inside the file.** When your own subtitles are Off and there is no external file, Rivulet picks an English (or unlabeled) track and reads it in the background without showing it. Your subtitle setting stays Off. If you turn on a track yourself, that track is the one that gets read.
3. **Image subtitles.** PGS, VobSub and DVB tracks are read on the device (text recognition), ahead of the picture, in memory only.
4. **The speech model.** With no readable subtitles at all, Rivulet listens to the dialogue with the same on-device speech model that writes [generated subtitles](Subtitles), and mutes from that. The same model times each muted word, so Rivulet cuts the word and leaves the rest of the line.

Scene skipping comes from a different place: a filter list you import (see below). Dialogue text cannot tell Rivulet a scene is violent, so without a list the scene categories do nothing.

Direct play gets all four sources. A server transcode gets the external subtitle file and any text subtitle you have on screen, and no speech model. Plex, Jellyfin and Emby titles are supported.

## Turning it on

1. On Apple TV open Settings, Playback, then Content Filtering.
2. Turn on Content Filter. The first time, Rivulet downloads the speech model (about 230 MB) from the App Store. The toggle shows it is busy while it downloads.
3. Choose what to filter. Everything below the toggle is dimmed until the filter is on.

On a Plex profile marked restricted, the Content Filtering page is hidden and the player cannot pause it. The owner sets it up.

## Settings

All categories are on by default once the filter is on.

### Audio

| Setting | What it does |
|---------|--------------|
| Profanity | Off, Mild and up, Moderate and up, or Strong only. Starts at Moderate and up. Picking a strength turns the category on. Also applies to profanity from imported lists. |
| Blasphemy | Mutes religious names used as exclamations, such as "oh my god". The word god on its own is never muted. |
| Slurs | Mutes racial, homophobic and other slurs. |
| Crude & Sexual Language | Mutes crude and sexual language. |
| Custom Words | Your own words or short phrases. Capitals and punctuation do not matter. |

**Custom Words:** select Add Word and type one. Each word appears in a list; select a word to stop muting it (you are asked to confirm). A word matches only on its own, never inside another word.

Every other term matches whole words only, since most of them live inside innocent words (the Scunthorpe problem). The f-word is the one exception and matches inside longer words.

### Visual

Violence & Gore, Sex & Nudity, Frightening & Intense, and Drugs, Alcohol & Smoking. Each skips matching scenes, and each needs an imported filter list for the title.

### Filter List URL

Optional. Points Rivulet at per-title filter files in MCF or EDL format. Enter any of these:

- **A folder address.** Rivulet looks in it for a file named after the video's file name, then its IMDb id, then its Plex rating key, trying .mcf and then .edl for each.
- **A direct link** to one .mcf or .edl file, which is used as is.
- **An address with placeholders.** It can contain {file}, {imdb}, {tmdb}, {tvdb} or {id}, which Rivulet fills in for each title.

Imported lists are the only source of scene skips. Profanity Strength applies to profanity in lists too. EDL entries carry no severity, so they count as strong.

Rivulet caches a list per address. A list is dropped from the cache only when every address answers "not found" or holds nothing usable. A timeout, a server error, a sign-in error or a page that is not a filter list at all (a hotel login page, say) leaves your cached copy alone.

#### moviecontentfilter.com

Use the site's EDL export. Its .mcf download is rescaled to a made-up timeline, and mapping it back needs your release's exact start and end, which Rivulet cannot know. Rivulet rejects that file as unsynchronized. The EDL export asks you for the start and end and gives you a file that lines up with your copy.

An MCF file annotates every topic in a title, so Rivulet leaves out topics like product placement and kissing.

## In the player

When the filter is on, a Content Filter button appears on the player controls. It has two choices:

- **Filtering On**
- **Pause for This Title**

Pausing lasts for that title only, and the next one is filtered again. The button's symbol is filled while filtering and outlined while paused or when there is nothing to act on. When language can't be filtered, the menu's first row says why.

## Limits

- **No Readable Subtitles.** The menu's first row shows this when a title has no English (or unlabeled) subtitle track and no other source applies. It also shows for a title that has only embedded tracks while it plays through a transcode. On direct play, once the speech model is downloaded and running, you do not see it: the filter listens to the dialogue instead.
- **Use English Subtitles.** Another language's track is on screen and blocks the background read. Switch to English or turn subtitles Off.
- **English only.** The word lists and the speech model are English. A title with no English or unlabeled track cannot be language filtered from subtitles, and on a transcode that leaves nothing to filter with.
- **Scene skipping needs a list.** No list for a title, no skips.
- **Direct play gives the most sources.** On a server transcode, only the external subtitle file counts.
- **Not for live TV.** It applies to your movies and shows (on-demand titles).
- **Speech is imperfect.** The speech model is the one behind generated subtitles, and that page gives its accuracy. A missed word plays through, so expect gaps.
- **Apple TV only.** iPhone, iPad and Mac do not have Content Filtering yet.

## Privacy

No audio or subtitle text leaves the device. A filter list address you enter gets asked for the title's file name or ids, so use a source you trust. Image subtitles are read in memory and thrown away. The speech model is a one-time download from the App Store, and it runs locally. See [Privacy](Privacy).

## Related

[Subtitles](Subtitles), [The Player](The-Player), [Settings Reference](Settings-Reference), [Troubleshooting](Troubleshooting).

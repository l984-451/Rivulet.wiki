# Reporting Bugs

Open a GitHub issue, pick your platform, and fill in the template. If you're on the Apple TV app, run Send Diagnostics first and put the code it gives you in the issue.

## Where to report

Use [GitHub Issues](https://github.com/l984-451/Rivulet/issues/new/choose). The template asks for the platform: tvOS (Apple TV), iOS / iPadOS, or Both.

If the same bug happens on more than one platform, open one issue per platform. Each fix is tracked on its own that way, and a fix on Apple TV doesn't quietly close the iPhone half. The template has no Mac option yet, so for the Mac app pick the closest platform and say "Mac" in the title and the additional info box.

Search existing issues first. The template makes you tick a box for that, and it saves us both time.

I also read feedback from TestFlight if you're on the beta, but a GitHub issue is easier for me to track and for you to follow.

## What to include

The template asks for these. Fill in every one, because I can't reproduce most bugs without them.

| Field | What to put |
|---|---|
| Steps to replicate | A numbered list from a fresh launch. "Open a 4K HEVC movie, press Select on the subtitle button, pick English" beats "subtitles are broken". |
| Version | App version and build, for example `1.2.0 124`. On Apple TV it's under Settings > About > Version. On iPhone and iPad, open the Account sheet and look under About > Version. On Mac, it's Settings > General > About > Version. |
| Device | Apple TV model from Settings > General > About, or your iPhone or iPad model. |
| tvOS / iOS version | Also under Settings > General > About on the device. |
| Media server and version | For Plex, the version from Plex Web > Settings > General. For Jellyfin or Emby, your server version. Write "N/A" if the bug has nothing to do with a server. |
| Additional info | Anything else you noticed. |

Things that help beyond the template:

- Server type (Plex, Jellyfin, Emby, or a Live TV source) and whether you're on your home network or away from it.
- For playback problems, the file's video codec, audio codec, container and HDR format. Your server's media info screen shows these. Also say what your TV is (Dolby Vision or not) and what the Apple TV outputs to (TV speakers, HomePod, a receiver).
- Whether it happens with every title or one. If it's one, say which kind of file it is.
- Whether it happens on direct play or with a streaming quality set in Settings (see [Streaming Quality](Streaming-Quality)).
- A screenshot or short screen recording if it's visual.

## Send Diagnostics (Apple TV)

This is only in the Apple TV app. On Apple TV, go to Settings > About and select Send Diagnostics. Rivulet uploads a snapshot of its setup, settings, recent logs and recent playback sessions, then shows you a short code. Paste that code into your issue so I can find the report.

What's in it: counts, kinds and flags. No titles, server names, addresses or passwords. The full list is in [Privacy](Privacy).

If the upload fails, the report is saved on the device and sent with your next attempt.

Send it right after the problem happens, since the logs only go back so far (this launch and the last one).

## Remote problems

If the Siri Remote, an IR remote, a CEC remote or a keyboard does something odd, two tools in Settings > About help:

- **Input Diagnostics** shows every press on screen, how long it was held, and which remote sent it.
- **Run Input Test** asks you to press a few buttons and records what your remote sent. It runs whether or not Input Diagnostics is on. Nothing about what you watch is included.

Tell me which remote you use and what the HUD showed.

## Feature requests

Use the Feature Request template. It asks for the platform, a description, and the use case. Spend your words on the use case: tell me what you're trying to watch or do and what gets in the way.

Rivulet is opinionated. I care about speed, simplicity and a calm interface on Apple TV, so I'll decline ideas that make it busier or that Apple's frameworks should handle on their own. A camel is a horse designed by a committee, and I don't want Rivulet to be a camel. Ideas are always welcome, and a request that explains the problem tends to get further than one that names a solution.

If AetherEngine, the playback engine, ships a new release, I've probably seen it too. It usually reaches Rivulet within a week, so please wait before asking for it.

## Related pages

- [Troubleshooting](Troubleshooting) covers fixes to try first.
- [FAQ](FAQ) answers the common questions.
- [Building from Source](Building-from-Source) is for contributing a fix yourself.

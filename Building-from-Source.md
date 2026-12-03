# Building from Source

You need Xcode 27.2 and a copy of one secrets file. A real Apple TV helps. Everything else is in the repo.

## Requirements

- Xcode 27.2. That's the version pinned in `codemagic.yaml` (`xcode: 27.2`), and the GitHub build checks read the same pin. Keep your local Xcode on it. An older compiler can fail to type-check expressions a newer one accepts, so a mismatch passes locally and breaks CI.
- tvOS 26 or later. The deployment target is 26.0 and must not be raised: the embedded FFmpeg frameworks declare a minimum OS of 26.0.
- Full Xcode. Command Line Tools alone won't build it.
- Swift packages resolve on first open. AetherEngine (the player) is an upstream dependency pinned to an exact version, and FFmpeg and libdovi come in through it.

## Setup

Copy the secrets template once. Placeholder values are fine if you don't need Sentry crash reporting to work.

```bash
cp RivuletCore/Config/Secrets.swift.template RivuletCore/Config/Secrets.swift
open Rivulet.xcodeproj
```

The file is gitignored and both the tvOS and iOS targets need it to compile. The template holds only the Sentry DSN.

Files are picked up from disk by folder, so you never add a file to the project by hand.

## Schemes

| Scheme | App | Destination |
|---|---|---|
| `Rivulet` | Apple TV | tvOS Simulator or a real Apple TV |
| `Rivulet iOS` | iPhone and iPad | `generic/platform=iOS` is the usual compile check |
| `Rivulet Mac` | Mac (macOS 26+) | `platform=macOS,arch=arm64` |

```bash
# tvOS
xcodebuild -scheme Rivulet -destination 'platform=tvOS Simulator,name=Apple TV' build

# Mac
xcodebuild -project Rivulet.xcodeproj -scheme "Rivulet Mac" \
  -destination 'platform=macOS,arch=arm64' build CODE_SIGNING_ALLOWED=NO

# Unit tests (tvOS; there is no test scheme for iOS or Mac)
xcodebuild test -scheme Rivulet -destination 'platform=tvOS Simulator,name=Apple TV'
```

If the simulator name doesn't resolve on your machine, use the simulator's id in the destination instead.

## Full Dolby Vision FEL and height audio

Two playback features stay out of the App Store build because of patent licensing uncertainty. You can build them into a copy for your own Apple TV. Every build I publish leaves them off, and I can't help much with a problem that only happens in a self-built copy, so check the App Store build before you report a bug.

| Flag | What you get |
|---|---|
| `--fel` | Dolby Vision profile 7 FEL plays with both layers composed on a Dolby Vision TV, fine detail and grain included. Pick Dual Layer in Settings > Playback > Dolby Vision to turn it on. Profile 5 titles also get scrub previews when the server has none. |
| `--height-audio` | TrueHD Atmos and DTS:X keep their height channels. Pick your speaker layout in Settings > Playback > Height Speakers, from 5.1.2 up to 9.1.6. It stays Off until you pick one. |

1. Do the [Setup](#setup) step above.
2. Turn on the flags you want. Either one works alone.

   ```bash
   python3 Scripts/enthusiast-build.py --fel --height-audio
   ```

3. Set the scheme to Release: Product > Scheme > Edit Scheme > Run > Build Configuration > Release. The scheme runs Debug by default, which is unoptimized and drops frames in lists and menus.
4. Build and run the `Rivulet` scheme on your Apple TV. With `--height-audio`, Xcode fetches one more package (LibTrueHD) the first time.

The script only changes the engine's package traits in `Rivulet.xcodeproj/project.pbxproj`. Don't commit that change: CI refuses it.

To update, put the project file back, pull, and run the script again:

```bash
python3 Scripts/enthusiast-build.py
git checkout Rivulet.xcodeproj
git pull
python3 Scripts/enthusiast-build.py --fel --height-audio
```

Running the script with no flags is also how you go back to the App Store setup.

What the full FEL route gives up, per title it plays:

- No AirPlay video and no Picture in Picture.
- Atmos in an E-AC3 track plays as its 5.1 or 7.1 bed, without the Atmos objects. Pick FEL Curves instead for a title where that matters.
- A FEL title too heavy to compose in real time, and any MEL title, plays the App Store way instead (converted to 8.1 with the enhancement layer folded in).

The player's Details tab says which way a title went: Playing As reads "Dual Layer (FEL)" on the full route.

## TMDB content

Discover, title logos, cast for titles outside your library, actor bios and Insights all come from TMDB through a proxy that only answers the App Store app. A build you made can't pass that check, so those parts stay empty. Give the build your own free TMDB key to fill them:

1. Make an account at [themoviedb.org](https://www.themoviedb.org) and copy either the API Key or the API Read Access Token from Settings > API.
2. From the repo root, run:
   ```bash
   python3 Scripts/enthusiast-build.py --tmdb-key <your key>
   ```
   Add `--fel` or `--height-audio` to the same command if you use them: running the script without a flag turns that option back off, and the key is removed the same way.
3. Build and run as usual. The app then asks TMDB directly with your key.

The key goes into `RivuletCore/Config/TMDBKey.txt`, which git ignores, and sits in the built app as plain text. Don't share a build that has your key in it.

## Code layout

- `Rivulet/` is the tvOS app.
- `RivuletiOS/` is the iPhone and iPad app.
- `RivuletMac/` is the Mac app.
- `RivuletCore/` is shared by all three. It contains server and API behavior, rules and non-UI state, and it must have no `#if os(...)`.
- `TopShelfExtension/` and `AssetPackExtension/` are the Top Shelf and speech model downloader extensions.

The app folders hold UI. Anything that decides how Plex, Jellyfin, Emby or IPTV behave belongs in `RivuletCore/`, so a fix there helps every app. The primary tvOS screens are UIKit, so don't add SwiftUI to them. `CLAUDE.md` at the repo root has the full architecture notes, including rules learned the hard way.

## Running on an Apple TV

Pair your Apple TV in Xcode (Window > Devices and Simulators), pick it as the destination, and run the `Rivulet` scheme. Please test on the real thing. The simulator is close, but it doesn't match the Apple TV for focus behavior, remote input, performance or HDR. Don't call a focus or remote change fixed from simulator testing alone.

The scheme runs Debug, which is unoptimized and has the debugger attached. Judge smoothness or speed only on a Release build (set it under Edit Scheme > Run, or use Product > Profile).

## SwiftLint

Every stock rule is off. SwiftLint here only runs five project rules:

1. No SwiftUI import on a UIKit surface.
2. No `UIHostingController` in a cell.
3. No UIKit context menus on tvOS (they don't work on tvOS 26).
4. No `#if os(...)` in `RivuletCore/`.
5. No UI text that isn't localizable.

Run it with:

```bash
swiftlint lint --strict
```

or with the Docker image `ghcr.io/realm/swiftlint:0.65.0`. A pull request check runs the same thing. A clean run doesn't mean you followed the architecture rules, since some folders are outside the linter's view. Read `CLAUDE.md`.

## Contributing

I welcome contributions from any level of developer, and from LLMs as long as the output has been checked and tested by a person.

- Build and test on an actual Apple TV.
- Features are built for both apps and for each server type the app supports (Plex, Jellyfin and Emby), unless there's a written exception: Photos are tvOS only, Downloads are iOS only, and the watchlist is Plex only.
- Rivulet is opinionated, so if you're planning something big, open an issue first. A good patch can still be declined if it doesn't fit.
- One change per pull request: a single fix or feature. Don't combine unrelated changes, even small ones. A PR that mixes several is much harder and slower to review, and one part I can't take holds up the rest.
- Keep commit messages short and plain. The repo is public.
- By submitting a pull request, you agree to license your contribution under the same terms as Rivulet.

## License

Rivulet uses the [PolyForm Noncommercial License 1.0.0](https://github.com/l984-451/Rivulet/blob/main/LICENSE). You can clone it, run it, modify it, share it and contribute back for personal, educational, research, hobby or other noncommercial use. You can't sell it, charge for access to it, or bundle it or anything derived from it into a paid app, product or service. Anything derived from this code inherits the same restriction.

Third-party components keep their own licenses. FFmpeg is included under LGPL-2.1+ and libdovi under MIT. See the LICENSE file for details.

Rivulet is not affiliated with or endorsed by Plex, Inc., the Jellyfin project, or Emby LLC.

To report a bug in a build you made, see [Reporting Bugs](Reporting-Bugs).

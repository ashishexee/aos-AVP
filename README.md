# Nova Local

[![Latest release](https://img.shields.io/github/v/release/ashishexee/aos-Video?label=Latest%20release&color=blue)](https://github.com/ashishexee/aos-Video/releases/latest)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE.txt)

**Nova Local** is a local-only fork of [NOVA Video Player](https://github.com/nova-video-player/aos-AVP),
made with ❤️ by [ashishexee](https://github.com/ashishexee).

It keeps everything people love about NOVA — fast local library, TMDB scraping,
movies/series organization — and fixes the things that made daily local use painful:
new files not appearing until a manual rescan, badly-named files never scraping,
and the external-player chooser re-asking on every tap.

This repository is the entry point (manifest) fork. The app code lives in the
companion forks, all on branch **`local-only`** (the default branch here):

- [ashishexee/aos-Video](https://github.com/ashishexee/aos-Video) — app UI + player glue
- [ashishexee/aos-MediaLib](https://github.com/ashishexee/aos-MediaLib) — library, scanning, scraping, AI fallback
- [ashishexee/aos-FileCoreLibrary](https://github.com/ashishexee/aos-FileCoreLibrary) — file access

> Upstream NOVA is by the NOVA project / Archos Video Player Community Edition
> contributors. This fork is an independent personal fork under Apache-2.0
> (see `LICENSE.txt`, retained unchanged as the license requires).

## Why this fork exists

Daily-driver problems with stock NOVA on a local-only library:

1. **New episodes don’t show up.** Download a file while NOVA is closed/backgrounded,
   open the app — nothing. Stock “rescan when opening” only refreshes *network shares*
   (and is off by default); local MediaStore import is easily missed.
2. **Messy filenames never scrape.** Deterministic regex parsing fails on release-style
   names, the file lands in “Non-scraped” forever, and there’s no smart fallback.
3. **External player re-asks constantly.** A bare `ACTION_VIEW` intent shows Android’s
   resolver every time (per-mime-type “Always” defaults don’t carry across mp4 → mkv),
   after slow subtitle/DB pre-launch work.
4. **Unused surface area.** Shared folders, media servers, network shortcuts, cloud —
   menus for features a local-only user never touches.

## Nova Local vs stock NOVA

| Area | Stock NOVA | Nova Local |
|---|---|---|
| New local files on open | Import kick only; silently misses not-yet-indexed downloads | **Auto-rescan on every open:** forces a MediaStore volume scan, imports each indexed file, scrapes automatically. Bottom banner confirms it started |
| Manual rescan | Drawer button ≠ Settings behaviour; 15s debounce can swallow taps | **One shared `forceRescanStorage`** (drawer phone/TV + Settings): volume scan + import + retry-not-found scrape, row pulse animation + toast, manual taps never debounced away |
| Unparseable filenames | TLS-scraped only if regex/TMDB guess works, else stuck | **AI fallback:** OpenAI-compatible endpoint normalizes filename + folder + duration/resolution/size into a clean title/year/SxxExx, then TMDB search retries. Max **2 tries/file** (persistent), then Non-scraped for manual handling. **“Get info by AI”** button in the Get Info dialog |
| External player | System resolver every tap, varying mime types re-prompt | **REX Player is THE external player** (`xyz.mpv.rex`): explicit component, instant local launch (no prefetch/DB gates, FileProvider subs). REX absent/toggle off → built-in Nova player |
| Network/cloud UI | Shared folders, media servers, shortcuts, cloud, Trakt settings | Hidden in local-only mode (`nova_local_only`, default on; code retained, flag off restores all) |
| Help/Sponsor sidebar | Help/FAQ + sponsor entries (upstream links) | Removed |
| Identity | `org.courville.nova` | **`org.courville.nova.local`** — installs side-by-side with stock; label “Nova Local” |

## AI fallback (optional, off by default)

Settings → **AI integration**: enable toggle, Base URL (any OpenAI-compatible
endpoint, e.g. `https://api.openai.com/v1`), API key (stored only on-device,
masked in UI, never logged), Model, optional extra headers, timeout — plus a
**Test connection** button. Deterministic parsing always runs first; AI only
fires when TMDB parsing/search finds nothing (never on transient network
errors, never overriding a successful match, never for Bonus/Extras files).
Low-confidence and season/episode-less TV guesses are rejected; every failure
degrades safely to the stock unscraped state.

## External playback: REX Player

Install [REX Player](https://github.com/mpvRex/REX-Player) (stable package
`xyz.mpv.rex`), turn on Settings → Video → “Use external player”, and every
media opens in REX directly. Without REX, playback falls back to the built-in
player. Settings → Video → **External player** shows install status.

## Install

Grab the APK from [Releases](https://github.com/ashishexee/aos-Video/releases/latest)
and install it — it coexists with stock NOVA. First run builds its own library
(import + scrape happen automatically via the on-open rescan).

## Building

This manifest now resolves the four fork repos (AVP/Video/MediaLib/FileCoreLibrary)
from `ashishexee` at branch `local-only`; native builder/prebuilt projects still
come from the upstream `nova-video-player` org (unmodified binaries/scripts):

```bash
mkdir aos && cd aos
repo init -u https://github.com/ashishexee/aos-AVP -b local-only
repo sync -j4
make   # or: cd Video && ./gradlew -Puniversal assembleNoamazonDebug
```

Windows notes: install SDK platform `android-37` (`sdkmanager --channel=3 "platforms;android-37.0" "build-tools;37.0.0"`),
export `READLINK=readlink SED=sed` (upstream setup script only sets them on
Linux/macOS), and pass `-PskipNdkBuild` when native libs are already built
into `MediaLib/libs/` (fork-local guard in `MediaLib/build.gradle`).

## Credits & license

Made with ❤️ by [ashishexee](https://github.com/ashishexee) — fork design,
implementation, and releases.

Upstream NOVA / Archos Video Player Community Edition contributors — Apache-2.0
(`LICENSE.txt` retained). Movie/TV metadata by TMDB; REX Player by the mpvRex project.

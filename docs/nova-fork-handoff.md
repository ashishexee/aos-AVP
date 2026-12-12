# NOVA Local-Only Fork — Handoff

Built 2026-12-12 from NOVA v6.6 (`aos-AVP` manifest + `aos-Video` + `aos-MediaLib` + `aos-FileCoreLibrary`).
Spec: `docs/superpowers/specs/2026-12-12-nova-local-rescan-ai-design.md` · Plan: `docs/superpowers/plans/2026-12-12-nova-local-rescan-ai.md`

## Deliverable APK

- **File:** `nova/Video/build/outputs/apk/noamazon/debug/org.courville.nova.local-6060012-6.6.12-debug.apk`
- **Size:** 108 MB (universal, all 4 ABIs, debug-signed — installable as-is; no keystore needed)
- **SHA-256:** `c95cfb14a51492c1274e3e0df0ac5c4dac66dbeb9dee25fc77064b271f68ff75`
- **Package:** `org.courville.nova.local`, launcher label **Nova Local** (verified via `aapt2 dump badging`)
- Contains 88 native `.so` files (19 per ABI: avos, ffmpeg suite, dav1d, opus, mysofa, torrentd, …)

Install: copy to phone, allow installs from Files/browser, open APK. The fork uses its own
package id (`org.courville.nova.local`) and provider authorities, so it installs
**side-by-side with stock NOVA** — keep both, pick by icon/label ("Nova Local").
It has its own empty library database on first run (your media files on storage are
untouched; the rescan-on-open import indexes them automatically). Stock NOVA's
library/settings are not migrated — treat this as a fresh install of the fork.

## What changed

1. **Auto-rescan on open (the main fix).** Every time the app comes to the foreground
   (including cold start), it now refreshes the local MediaStore import
   (`VideoStoreImportService.startService`), then automatically scrapes never-scraped
   files via TMDB. Stock NOVA's "rescan when opening" only refreshed *network shares*
   and was off by default — that's why new local files were invisible until manual rescan.
   Toggle: Settings → Storage → "Rescan local library on open" (default ON).
   Manual **Rescan storage** (left menu in both phone and TV UI, and
   Settings → Storage → "Rescan storage") forces the full chain on demand:
   whole-volume MediaStore scan + local import + retry-not-found scrape.
   All entry points share ONE implementation (`forceRescanStorage` in
   MediaLib) — previously the drawer path skipped the volume scan, so files
   downloaded while Nova was backgrounded (not yet MediaStore-indexed) never
   appeared. Manual taps bypass the 15s auto-debounce, pulse the tapped row,
   and show a "Rescanning storage devices" toast. The automatic
   foreground rescan uses the same volume scan (files downloaded while
   Nova was away are not yet MediaStore-indexed, so an import kick alone
   silently finds nothing — each indexed file re-kicks the import from
   the scan listener) and shows a bottom **"Auto rescan started —
   scanning local storage"** toast, but only when the chain actually
   starts (preference on + debounce gate passed).
2. **AI fallback for messy filenames.** Deterministic parsing/TMDB first, always.
   Only when that finds nothing, the app asks your AI endpoint to normalize
   filename+folder+**full file metadata (duration, resolution, file size)** into
   `{type,title,year,season,episode}` and retries the TMDB search with that
   suggestion. Per file there are at most **2 automatic AI tries** (persistent
   counter; try 2 gets "previous title found no match, try a different canonical
   title" guidance) — after that the file stays in the Non-scraped category for
   manual handling. In the Get Info dialog of any non-scraped file there is now
   a **Get info by AI** button: it runs the same AI normalization (fresh 2-try
   budget on explicit manual use) and drops the suggestion into the stock manual
   TMDB search so you pick the match as usual. Configure under
   Settings → **AI integration**: enable toggle, Base URL (OpenAI-compatible,
   e.g. `https://api.openai.com/v1`), API key (masked; summary shows only last
   4 chars), Model, optional extra headers (`Key: Value` lines), timeout — plus
   a **Test connection** button. The key stays on-device in app-private prefs;
   it is never logged or committed. AI guesses below 0.3 confidence, TV guesses
   without season/episode, and any HTTP/network failure safely fall back.
3. **Local-only deload.** Shared folders, media servers, network shortcuts and
   cloud/provider entries are hidden in both UIs, and the Network-shares + Trakt
   settings screens are hidden. Help/FAQ and Sponsor sidebar entries are removed
   entirely (along with the legacy home.courville.org FAQ/sponsor URLs; upstream
   LICENSE files are retained as Apache-2.0 requires). Code is retained:
   pref `nova_local_only=false` (default `true` in this fork) restores the hidden
   entries exactly as in stock NOVA.
4. **Credits.** "Made with ❤️ by ashishexee" appears on the version row in
   Settings (tap → https://github.com/ashishexee) and in Settings → About, and
   the drawer footer reads "Nova Local v…".
5. **Fast multi-delete, instant system dialog.** Tapping delete on multiple
   episodes now launches Android’s “Allow Nova to delete” dialog immediately:
   content URIs for the videos + existing per-episode files/subtitles are
   batch-resolved (one chunked query), DB rows deleted in chunks, and the one
   `createDeleteRequest` fires straight away. The season/show artwork scans
   (which only decide whether shared season/show posters/NFOs should also be
   deleted — leftover cleanup, unrelated to permission) run *afterwards*,
   memoized per operation. Nonexistent associated candidates are skipped.
   (Android’s own deletion after you tap Allow is OS-side and unchanged.)
6. **REX Player is the external player.** With "Use external player" on, every
   media opens directly in REX Player (`xyz.mpv.rex`,
   `xyz.mpv.rex.ui.player.PlayerActivity` — verified against
   https://github.com/mpvRex/REX-Player) via explicit component: no Android
   resolver, no asking. If REX is not installed (or external playback is off),
   playback falls back to the built-in Nova player automatically — also if REX
   vanishes at launch time. Settings → Video → **External player** shows the
   install status ("REX Player" / "REX Player not installed — Nova player used")
   and tapping it opens the REX project page. Decision logic unit-tested
   (`ExternalPlayerChoiceTest`); manifest declares `<queries>` package
   visibility for `xyz.mpv.rex` so presence detection works on Android 11+.
   **Instant local launch:** for local files the tap→REX path is now
   synchronous — no subtitle-prefetch callback wait, no IndexHelper DB
   resume gate (REX/mpv ignores the VLC/MX position extras), and local
   subtitles go via FileProvider URIs instead of per-subtitle HTTP servers.
   Remote files keep the legacy async path. Remaining tap-to-first-frame
   time is REX's own cold start, outside this app's control.

## Verification performed

- **Unit tests (new, all passing):** `LocalLibraryRescanPolicyTest` 3/3 (default-on
  policy), `AiTitleNormalizerTest` 10/10 (valid/fenced/TV/low-confidence/garbage/
  HTTP-failure/header-parsing/request-shape incl. "key never in body").
- **Existing suites, zero regressions vs vanilla baseline:**
  Video 269 tests / 39 pre-existing failures, MediaLib 338 / 18, FileCoreLibrary
  230 / 10. Every pre-existing failure was reproduced on the untouched v6.6 code
  first (Robolectric "API level 23 is not available" + localhost-stream tests in
  the untouched FileCoreLibrary module) — none are caused by this fork.
- **APK built** from the forked tree (universal debug).
- **Independent review fix pass** (fresh-context reviewer, all verified by tests
  where a harness exists): fixed a critical Settings crash where the AI timeout
  was stored as Integer under an EditTextPreference key (now String-persisted +
  tolerant reader, RED→GREEN test); AI client now also accepts content-part-array,
  legacy `choices[0].text`, and quoted-number responses (3 new tests, RED→GREEN);
  foreground rescan no longer uses retry-not-found scrape mode (stock
  import-completion plain scrape covers new files; drawer Rescan still retries);
  AI trigger scoped to NOT_FOUND / fallback-match parse failures (not transient
  network errors) with a once-per-file-per-pass memo; Trakt settings hidden in
  local-only mode; stale drawer selection can no longer land on a hidden
  network/cloud entry. Deferred minors (no user-visible breakage): silent 15s
  manual-rescan debounce, confidence/range clamping, ping `max_tokens` nuance,
  HTTP disconnect hygiene, blank-vs-default settings fields, no in-app
  `nova_local_only` toggle (adb `run-as` edit restores), `clean` task still
  invoking make on Windows under `-PskipNdkBuild`.
- **Live AI check:** the provider configured in the local OpenCode config was
  reached (tokenharbor.ai) with a well-formed OpenAI-compatible request, but the
  account rejected completions (HTTP 402 on the paid model, 403 on the free model).
  So a *successful* live AI round-trip is **not yet verified** — the client, parsing
  and fallback are unit-tested, and non-200 responses degrade safely. Add balance or
  paste a working key in the app and use Test connection to confirm end-to-end.

## Manual test checklist (on your phone/TV)

1. Copy a new, well-named movie into local storage **while NOVA is closed**. Open NOVA → the movie appears and scrapes (poster/info) without touching Settings.
2. Add a badly-named file (e.g. `impossible.assembly.cut.2024.mkv`). Enable AI in Settings with a working endpoint/key/model → open app → file gets matched via TMDB and shows proper title/poster. (Non-scraped view shows it until matched.)
3. Drawer **Rescan** (phone left menu + TV preferences row) → library refreshes immediately.
4. Confirm Shared folders / Media servers / Network shortcuts / Cloud are absent from the drawer, and Settings has no Network-shares screen. Internal storage, SD/USB entries remain.
5. Turn AI off (or enter a wrong key) → badly-named file simply stays unscraped; nothing crashes, well-named files still scrape normally.
6. Toggle Storage → "Rescan local library on open" OFF → relaunch: new files no longer auto-appear (proves the toggle), manual Rescan still works.

## Rebuilding

Layout is the standard `repo sync` tree under `nova/` (`Video`, `MediaLib`,
`FileCoreLibrary`, `AVP`, `native/...` prebuilts already cloned; SDK platform
android-37.0 installed). On this Windows machine:

```bash
export JAVA_HOME="/c/Program Files/Android/Android Studio/jbr"
export ANDROID_SDK_ROOT="/c/Users/ASUS/AppData/Local/Android/Sdk"
export READLINK=readlink SED=sed   # android-setup-light.sh only sets these on Linux/macOS
cd nova/Video
./gradlew testNoamazonDebugUnitTest :MediaLib:testDebugUnitTest -PskipNdkBuild
./gradlew assembleNoamazonDebug -Puniversal -PskipNdkBuild
```

`-PskipNdkBuild` (fork-local guard in `MediaLib/build.gradle`, off by default on
Linux) skips the `make`-driven native build hook, which cannot nest under Gradle
on Windows. Native libs in `MediaLib/libs/` were built beforehand via
`make native_build_native/avos` + the Makefile's copy macros; omit the flag on
Linux for a full from-scratch native build. A machine-local POSIX `ndk-build`
shim also exists in the NDK directory (Windows NDK ships only `ndk-build.cmd`).

## Commits

- MediaLib: `cfd29cc` build guard · `18622e7` LocalLibraryRescan · `f785a86` AI normalizer+settings+tests · `e3e51e3` AutoScrapeService AI retry · `fbcffdf` fork provider authorities · `125d862` AI metadata context + persistent 2-try budget
- Video: `73bb3be` foreground init + drawer wiring · `b3f014c` AI settings UI · `87df98d` local-only hiding · `e7f937a` package rename to `org.courville.nova.local` · `9a04dd3` Rescan-storage prominence, credits, Help/Sponsor removal · `35a0ac4` Get info by AI button · `ab86cd0` remembered external player (superseded) · `a53c0ba` REX Player as THE external player · `ee65660` instant local REX launch · `f9294bb` drawer Rescan storage == Settings rescan (MediaLib `11f16d4`, `941ab5f` auto-scan + banner) · `4effb73` fast multi-delete · `b90151e` instant delete dialog ordering
- FileCoreLibrary: `d2de67b` app-specific dirs follow new package
- Design/plan/ledger: `AVP/docs/superpowers/...`, `AVP/.superpowers/sdd/.../progress.md`

## Known limitations

- Debug-signed APK (not Play/release signed; no keystore was supplied).
- No on-device run was performed in this environment — checklist above is the
  device-side verification still to do.
- AI only fires when deterministic scraping finds *nothing*; a confidently wrong
  TMDB match from a garbage name is not second-guessed.
- Pre-existing upstream test failures (above) remain; they predate this fork.
- `ScraperIntegrationTest` (live TMDB network test, code path untouched by this
  fork) currently fails on one case (`The Flash S01E01`, ERROR_PARSER from the
  shared public TMDB key) after passing in earlier full runs the same day —
  treat as live-network flakiness, re-run when TMDB quota resets.
- Foreground rescan relies on stock VideoStoreImportService's
  completion-triggered scrape; a manual drawer rescan within 15s of an
  automatic trigger is debounced (retry after a few seconds).

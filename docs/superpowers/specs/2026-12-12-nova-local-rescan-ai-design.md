# NOVA Local-Only Fork: Auto Rescan on Open + AI Title Fallback

Date: 2026-12-12 · Status: APPROVED by user ("yes... just dive in") · Approach: A (surgical fork)

## Intent

User uses NOVA (`aos-AVP`) to organize local-storage movies/series. Pain today:
new files added while the app is closed are not picked up on open — manual
Settings → Rescan is required, and newly indexed files do not reliably start
TMDB scraping right away. Messy filenames that deterministic parsing cannot
handle stay unscraped forever.

## Goals

1. **Rescan local storage automatically on every app foreground/open** (default ON, toggleable), detect new/changed local video files, and immediately start scraping unscraped files via the existing TMDB pipeline.
2. **Manual Rescan in the left drawer** next to Preferences (both phone and TV/leanback UIs) triggering the same chain on demand.
3. **AI fallback for unparseable titles:** deterministic regex/heuristic parsing first; only when it fails (or yields no TMDB result) call a user-configured OpenAI-compatible API to normalize filename + available file metadata into `{type, title, year, season, episode}`, then reuse the existing TMDB search unchanged.
4. **AI settings screen:** enable toggle, base URL, API key, model, extra headers, timeout, and a "test connection" action. Mirrors the shape of an OpenAI-compatible provider config (baseURL + apiKey + model).
5. **Deload unused features:** hide Shared folders, Media servers, Network shortcuts, and Cloud entries from both UIs (fork flag, code retained).
6. **Compile a final installable APK and run the existing test suite**, reporting results honestly.

## Non-goals

- No deletion of network/cloud code (rejected Approach B: high breakage risk, no user-visible benefit over hiding).
- No AI-generated TMDB IDs: AI suggests a normalized title only; TMDB search remains the source of truth.
- No embedding of any real API key in source, git, or the APK. Verification uses a local, uncommitted config/env value only.
- No redesign of playback, UI theme, or unrelated features.

## Current state (verified by reading the cloned v6.6 code)

- `aos-AVP` is manifest-only. Code: `aos-Video` (app/UI, namespace `com.archos.mediacenter.video`, compileSdk 37, minSdk 23, AGP 9.5.3), `aos-MediaLib` (library/scraping), `aos-FileCoreLibrary`. `settings.gradle` wires MediaLib/FileCoreLibrary via sibling paths — builds need all three side-by-side plus native prebuilts (`native/prebuilt/*`, `native/avos` per `v6_6.xml`).
- "Rescan when opening" exists but is **network-only and default-off**: `NetworkAutoRefresh.onStart()` → `forceRescan()` → rescans indexed network shares (`AUTO_RESCAN_ON_APP_RESTART`, default `false`). No equivalent local-storage check on foreground. ← root cause of the user's pain.
- Scrape engine: `AutoScrapeService` (MediaLib) with `RESCAN_ONLY_DESC_NOT_FOUND` mode; deterministic parse entry `SearchPreprocessor.parseFileBasedWithTitleFallback()` → movie/TV matchers + `ParseUtils`; TMDB client under `mediascraper/themoviedb3/`. Clean AI insertion point: after deterministic parse, before TMDB search.
- Drawer Rescan already exists in leanback (`MainFragment`, `Icon.ID.RESCAN`); phone UI (`browser/MainActivity`, `BrowserCategory`) has its own drawer/settings. Settings are `PreferenceFragmentCompat` (`VideoPreferencesFragment` phone, leanback settings fragment for TV).
- Local JDK 17 + Android SDK 35/36 present; compileSdk 37 platform NOT installed yet. Flavors: `noamazon` / `amazon` / `manageexternalstorage`; README build: `cd Video && ./gradlew -Puniversal assembleNoamazonRelease` (release needs signing config; debug APK is the fallback deliverable).

## Design

### 1. Local rescan-on-open (MediaLib + Video)

- New pref `local_rescan_on_open` (default `true`) + pure decision helper `LocalRescanPolicy.shouldRescanOnForeground(prefs)` (unit-testable without Android).
- Hook: process-foreground observer next to existing `NetworkAutoRefresh.init()` in `CustomApplication.onCreate()`. On foreground, if policy on: run the same local indexing path the manual local rescan already uses (exact existing entry point confirmed during the build spike — reuse, don't invent a parallel scanner).
- On local import completion (existing scanner-finished broadcast / `ImportState` signal), immediately start `AutoScrapeService` with `RESCAN_ONLY_DESC_NOT_FOUND=true` so new files scrape without waiting for any manual step. Debounce/coalesce repeated foreground events; never run two scrapes concurrently (existing service semantics).

### 2. Manual rescan drawer entry (both UIs)

- Leanback: existing `Icon.ID.RESCAN` already calls network `forceRescan` — repoint/extend it to the combined local chain from §1 (local import → auto-scrape unscraped).
- Phone: ensure the drawer/settings rescan action (where the user sees Preferences/Rescan) calls the identical chain. Same code path, two thin UI callers.

### 3. AI fallback (MediaLib)

- New `AiTitleNormalizer` in `com.archos.mediascraper.ai`:
  - Input: raw filename, parent folder path, embedded/DB title if any, duration/resolution/codecs from the video row when available, and the failed deterministic parse result.
  - Request: OpenAI-compatible `POST {baseUrl}/chat/completions`, temp 0, strict instruction to return ONLY JSON `{type:"movie"|"tv", title, year|null, season|null, episode|null, confidence:0..1}`. Extra user headers applied; `Authorization: Bearer <key>`.
  - Validate/parse defensively (strip code fences, require title, clamp confidence). On any failure/timeout: log (never the key), fall through to existing unscraped state — never crash the scrape loop, never invent a TMDB match.
  - Output feeds the existing TMDB search exactly like a deterministic `SearchInfo`.
- Trigger condition (configurable, default strict): AI runs only when deterministic parsing produced no usable title/year **or** TMDB returned zero results for the deterministic title. Deterministic success path is untouched (zero added latency/cost for well-named files).
- HTTP via `HttpURLConnection` (no new dependency risk) with explicit connect/read timeouts from settings.

### 4. AI settings screen (Video, both preference hosts)

- New category "AI integration" in phone `VideoPreferencesFragment` and leanback settings: enable toggle (default off), Base URL (default `https://api.openai.com/v1`), API key (password-masked plain-text pref), Model (e.g. `gpt-4o-mini`), Extra headers (one `Key: Value` per line), Timeout seconds, and Test connection (one minimal chat completion; reports success/error toast, never logs key).
- Keys stored only in app-private SharedPreferences on-device. Nothing secret enters git or `build.gradle`.

### 5. Hide unused features (fork flag)

- Constant/pref `nova_local_only` default `true` in this fork gates visibility of: network shortcuts, shared-folder/network-storage browse entries, media-server (UPnP) browse entries, and cloud entries/settings — in `MainFragment` (leanback rows), phone drawer/`BrowserCategory`, and settings categories.
- Code, manifest receivers, and DB schema untouched. Setting the flag false restores everything (no data loss).

## Build & verification

1. **Build spike first:** install SDK platform 37 if needed; fetch native prebuilts per `v6_6.xml`; run vanilla `./gradlew testNoamazonDebugUnitTest` + `assembleNoamazonDebug` (fallback: exact task names discovered via `./gradlew tasks`). Fix-environment-only issues before feature code.
2. Unit tests (JUnit, existing `src/test`): `LocalRescanPolicy` decision table; `AiTitleNormalizer` JSON validation/rejection cases with a fake HTTP layer; regression: existing tests stay green.
3. Final APK: `assembleNoamazonDebug` (installable, debug-signed) unless a signing config is supplied for release. Report artifact path + size + SHA-256.
4. AI live-verification: one manual smoke call using a locally supplied (uncommitted, env/file) OpenAI-compatible endpoint+key+model; result reported by status only, key never printed. If no reachable endpoint, say so plainly and ship the mocked-tested path.
5. Manual test checklist in the handoff: add new local file → open app → file appears + scrapes without touching Settings; badly-named file → AI normalizes → TMDB match; drawer Rescan button works.

## Risks / open items settled by builder calls

- Exact local-index entry point and import-finished signal: confirmed in spike (builder call, reuse existing).
- Native prebuilt availability for Windows/Gradle-only build: if the Gradle path cannot link native libs without full `repo sync`, fall back to documenting the blocker with evidence and still delivering unit-tested code + the furthest APK the environment allows. No fake success claims.
- Extra headers parsing: `Key: Value` lines, blank/`#` lines ignored (builder call).

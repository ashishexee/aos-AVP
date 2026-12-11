# NOVA Local Rescan + AI Fallback Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fork NOVA so local storage auto-rescans on app open and new files scrape immediately, with an optional OpenAI-compatible AI fallback for unparseable filenames, unused network/cloud features hidden, and a tested installable APK produced.

**Architecture:** New `LocalLibraryRescan` in MediaLib kicks the existing `VideoStoreImportService` local import and then starts the existing `AutoScrapeService` in unscraped-only mode; a foreground observer plus both existing drawer Rescan handlers call it. `AutoScrapeService`'s online-search branch gains a one-shot AI retry (`AiTitleNormalizer` → `setUserInput`/`setForceReParse` → existing `Scraper.getAutoDetails`) only when deterministic parsing/TMDB fails. Settings UI (phone + leanback) exposes AI config; a `nova_local_only` flag hides network/cloud entries.

**Tech Stack:** Java 17, Android Gradle Plugin 9.5.3, compileSdk 37 / minSdk 23, `PreferenceFragmentCompat`, JUnit 4 + Mockito (existing test deps), `HttpURLConnection` (no new dependencies).

**Spec:** `aos-AVP/docs/superpowers/specs/2026-12-12-nova-local-rescan-ai-design.md`

## Global Constraints

- Deterministic parsing first, always; AI runs only on parse-failure/no-TMDB-result (spec §3).
- No new Gradle dependencies; HTTP via `HttpURLConnection` (spec §3).
- No API key or secret in source, git history, logs, or the APK; live verification uses an uncommitted local env/file only (spec Non-goals).
- Hide, never delete, network/cloud code; `nova_local_only` default `true` in this fork, setting it false restores all entries (spec §5).
- Existing unit tests must stay green; new behavior gets unit tests first (TDD).
- Root cause (verified): `NetworkAutoRefresh.forceRescan()` only rescans `ShortcutDbAdapter.getRescanUris()` (indexed shortcuts) and no-ops without Wi-Fi; local files enter via `VideoStoreImportService` MediaStore import, whose receiver drops broadcasts while the app is not STARTED. Fix targets that gap, reusing existing entry points.

## Review Focus

- AI returns a confident but wrong title → wrong TMDB metadata attached to a file. Expect: reject TV suggestions missing season/episode; AI only fires when deterministic path already failed.
- Foreground rescan looping (import broadcast → foreground → import) draining battery. Expect: debounce + in-progress guard, like `NetworkAutoRefresh.sRescanInProgress`.
- API key leaking via logs/exceptions. Expect: key never in any log line, exception message, or test fixture committed to git.
- `skipScraping` files (Bonus/Extras folders) must never reach AI or TMDB. Expect: AI retry skipped when `searchInfo.skipScraping` is true.
- AI retry corrupting network-scan batch accounting in `AutoScrapeService`. Expect: retry only inside the online-search `else` branch; batch counters untouched.

---

## File Structure

- Create: `aos-MediaLib/src/com/archos/mediaprovider/video/LocalLibraryRescan.java` — policy prefs, foreground observer, `rescanNow()` chain (import → scrape).
- Create: `aos-MediaLib/src/com/archos/mediascraper/ai/AiTitleNormalizer.java` — OpenAI-compatible client + strict JSON validation; `AiHttpClient` functional interface inside it for tests.
- Create: `aos-MediaLib/src/com/archos/mediascraper/ai/AiScraperSettings.java` — pref keys/defaults + `read(SharedPreferences)` snapshot record-like holder.
- Modify: `aos-MediaLib/src/com/archos/mediascraper/AutoScrapeService.java` — one-shot AI retry in the online-search branch (around current line 1054 `parseFileBasedWithTitleFallback` → `scraper.getAutoDetails(searchInfo)`).
- Modify: `aos-Video/src/main/java/com/archos/mediacenter/video/CustomApplication.java` — `LocalLibraryRescan.init(this)` beside existing `NetworkAutoRefresh.init(this)` (~line 1011).
- Modify: `aos-Video/.../leanback/MainFragment.java` — RESCAN case (~line 1878) calls `LocalLibraryRescan.rescanNow(...)`.
- Modify: `aos-Video/.../browser/BrowserCategory.java` — `R.string.rescan` click (~line 365) calls `LocalLibraryRescan.rescanNow(...)`.
- Create: `aos-Video/src/main/java/com/archos/mediacenter/video/utils/AiPreferences.java` — builds the AI preference category for phone settings; leanback reuses same keys.
- Modify: `aos-Video/.../utils/VideoPreferencesFragment.java` + `leanback/settings/VideoSettingsFragment.java` — add AI category + storage-rescan toggle; gate network/cloud categories.
- Modify: `aos-Video/src/main/java/com/archos/mediacenter/video/utils/NovaForkFlags.java` (create) — `localOnly(Context)` helper.
- Modify: `aos-Video/res/values/strings.xml` — AI settings + rescan strings.
- Test: `aos-MediaLib/test/java/com/archos/mediascraper/ai/AiTitleNormalizerTest.java`, `.../mediaprovider/video/LocalLibraryRescanPolicyTest.java` (policy as static pure method on `LocalLibraryRescan`), Video test for `NovaForkFlags` if Robolectric-free logic permits.
- Modify: `.gitignore` (repo root of each clone where needed) — ignore local AI smoke-test config file.

### Task 1: Build spike (prove vanilla build works before feature code)

**Files:** none (environment only); notes appended to this plan file under "Spike log".

**Interfaces:**
- Consumes: cloned `aos-Video`, `aos-MediaLib`, `aos-FileCoreLibrary` (v6.6), `aos-AVP/v6_6.xml` prebuilt list.
- Produces: exact working Gradle commands + APK path pattern; list of any missing SDK/native pieces and how they were satisfied.

- [ ] **Step 1: Install compileSdk platform if missing**
Run: `ls ~/AppData/Local/Android/Sdk/platforms/` (expect android-35/36 only) then `sdkmanager "platforms;android-37" "build-tools;37.0.0"` (accept licenses). Expected: `platforms/android-37` exists. If sdkmanager unavailable offline, record exact error in Spike log and try building anyway (AGP may auto-download).
- [ ] **Step 2: Fetch native prebuilts per `v6_6.xml`**
Run: clone the `native/prebuilt/*` projects + `native/avos` (v6.6) listed in `aos-AVP/v6_6.xml` as siblings of `aos-Video` under the workspace root in the layout `aos-Video/build.gradle`/MediaLib expect (check `jniLibs.srcDirs`, `ndkBuild` wiring in MediaLib `build.gradle` preBuild). Expected: `./gradlew tasks` in `aos-Video` configures without missing-project errors.
- [ ] **Step 3: Discover exact test/assemble tasks**
Run: `cd aos-Video && ./gradlew tasks --all | grep -E "test.*UnitTest|assemble.*Debug"`. Expected: record exact names (likely `testNoamazonDebugUnitTest`, `assembleNoamazonDebug`) in Spike log.
- [ ] **Step 4: Run vanilla unit tests**
Run: `./gradlew <unit-test-task>`. Expected: PASS (or record pre-existing failures verbatim — baseline; later tasks must not increase failures).
- [ ] **Step 5: Assemble vanilla debug APK**
Run: `./gradlew <assemble-task>`. Expected: APK under `aos-Video/build/outputs/apk/...`; record path/size. If native linking blocks it, record the exact error + furthest successful task; do not fake success.
- [ ] **Step 6: Confirm local import + scrape entry points by reading code**
Read `VideoStoreImportService.startService(Context)` body (~line 314) and `AutoScrapeService` online-search branch (~line 1054). Expected: note exact call to kick local import and exact extras pattern (`RESCAN_ONLY_DESC_NOT_FOUND`) in Spike log for Task 2.

### Task 2: LocalLibraryRescan (auto rescan on open + rescanNow chain)

**Files:**
- Create: `aos-MediaLib/src/com/archos/mediaprovider/video/LocalLibraryRescan.java`
- Test: `aos-MediaLib/test/java/com/archos/mediascraper/video/LocalLibraryRescanPolicyTest.java` (adjust package path to MediaLib test source layout discovered in Task 1)

**Interfaces:**
- Consumes: `VideoStoreImportService.startService(Context)`; `AutoScrapeService` intent extras `RESCAN_ONLY_DESC_NOT_FOUND`; `NetworkAutoRefresh.forceRescan(Context)` (kept, called last so old network behavior is preserved when flag is off).
- Produces: `public static final String PREF_LOCAL_RESCAN_ON_OPEN = "local_rescan_on_open"` (default `true`); `public static boolean shouldRescanOnForeground(SharedPreferences p)` (pure, testable); `public static void init(Application app)`; `public static void rescanNow(Context ctx)` — starts local import, then starts `AutoScrapeService` with `RESCAN_ONLY_DESC_NOT_FOUND=true` (existing `BrowserAllVideos` intent pattern), guarded by an `AtomicBoolean` + 15s debounce analogous to `NetworkAutoRefresh.sRescanInProgress`.

- [ ] **Step 1: Write failing policy test**
Test cases: default-on when pref absent; explicit `false` → false; explicit `true` → true. Use `PreferenceManager`-free fake: pass a `SharedPreferences` mock (Mockito, existing dep) or Robolectric. Expected FAIL: class/method missing.
- [ ] **Step 2: Run test, confirm failure**
Run: `./gradlew :MediaLib:testDebugUnitTest --tests "*LocalLibraryRescanPolicyTest*"` (exact task from Spike log). Expected: compile failure / FAIL.
- [ ] **Step 3: Implement `LocalLibraryRescan`**
Foreground: `ProcessLifecycleOwner` observer like `NetworkAutoRefresh.init`/`onStart`; on STARTED call `rescanNow(appContext)` only if `shouldRescanOnForeground(...)`. `rescanNow`: guard → `VideoStoreImportService.startService(ctx)` → start-scrape intent with `RESCAN_ONLY_DESC_NOT_FOUND=true` → `NetworkAutoRefresh.forceRescan(ctx)` wrapped in try/catch. All exceptions caught+logged (no key/URI secrets beyond existing log style).
- [ ] **Step 4: Run policy test + MediaLib unit tests**
Expected: PASS, no new failures vs Task 1 baseline.
- [ ] **Step 5: Commit**
`git -C aos-MediaLib add -A && git commit -m "feat(medialib): local library rescan-on-open chain"`

### Task 3: Wire foreground init + both drawer Rescan handlers

**Files:**
- Modify: `aos-Video/src/main/java/com/archos/mediacenter/video/CustomApplication.java` (~line 1011, after `NetworkAutoRefresh.init(this);` add `LocalLibraryRescan.init(this);` + import)
- Modify: `aos-Video/src/main/java/com/archos/mediacenter/video/leanback/MainFragment.java` (RESCAN case: replace `NetworkAutoRefresh.forceRescan(vActivity)` with `LocalLibraryRescan.rescanNow(vActivity)`)
- Modify: `aos-Video/src/main/java/com/archos/mediacenter/video/browser/BrowserCategory.java` (`R.string.rescan` branch: same replacement)

**Interfaces:**
- Consumes: `LocalLibraryRescan.init(Application)`, `rescanNow(Context)` from Task 2.
- Produces: both UIs' existing Rescan entries trigger local import → scrape chain; no new UI elements needed (entries already exist — verified in recon).

- [ ] **Step 1: Make the three edits** exactly as listed (imports included). No other behavior change.
- [ ] **Step 2: Compile**
Run: `./gradlew <assemble-task>`. Expected: BUILD SUCCESSFUL.
- [ ] **Step 3: Run Video unit tests.** Expected: PASS / no new failures vs baseline.
- [ ] **Step 4: Commit** in `aos-Video`: `"feat(video): drawer rescan triggers local rescan chain"`

### Task 4: AiTitleNormalizer + AiScraperSettings (MediaLib, TDD)

**Files:**
- Create: `aos-MediaLib/src/com/archos/mediascraper/ai/AiTitleNormalizer.java`
- Create: `aos-MediaLib/src/com/archos/mediascraper/ai/AiScraperSettings.java`
- Test: `aos-MediaLib/test/java/com/archos/mediascraper/ai/AiTitleNormalizerTest.java`

**Interfaces:**
- Consumes: nothing from earlier tasks.
- Produces:
  - `AiScraperSettings` pref keys: `ai_enabled` (bool, default false), `ai_base_url` (default `https://api.openai.com/v1`), `ai_api_key` (default `""`), `ai_model` (default `gpt-4o-mini`), `ai_extra_headers` (default `""`, `Key: Value` lines), `ai_timeout_sec` (int, default 20); `public static AiScraperSettings read(SharedPreferences)`; `isConfigured()` = enabled && baseUrl non-blank && apiKey non-blank && model non-blank.
  - `AiTitleNormalizer.Result` with fields `String title; Integer year; String type ("movie"/"tv"); Integer season; Integer episode; double confidence;` and `public String toSearchSuggestion()` → `"Title (Year)"` for movies, `"Title S01E02"` for TV (year appended if present).
  - `public interface AiHttpClient { String post(String url, Map<String,String> headers, String body, int timeoutMs) throws Exception; }`
  - `public static Result normalize(AiScraperSettings s, AiHttpClient http, String fileName, String parentPath, String knownTitle, String metadataHint)` — builds chat-completions JSON (temp 0, "return ONLY JSON"), parses `choices[0].message.content`, strips code fences, validates: title non-blank; TV requires season+episode non-null (Review Focus #1); confidence clamped 0..1, reject < 0.3. Returns `null` on any failure (never throws).
  - `public static boolean ping(AiScraperSettings s, AiHttpClient http)` — minimal completion, true iff HTTP 200-shaped response parses.
  - `static Map<String,String> parseExtraHeaders(String raw)` — trims, skips blank/`#` lines, splits on first `:`.

- [ ] **Step 1: Write failing tests** (fake `AiHttpClient` returning canned bodies):
  1. Valid movie JSON → Result(title=…, year=…, suggestion `"Dune (2021)"`).
  2. Fenced ```json block → still parses.
  3. TV JSON missing episode → null.
  4. Garbage/non-JSON body → null (no exception).
  5. HTTP throws → null.
  6. `parseExtraHeaders("X-A: 1\n# comment\n\nBadLine")` → `{X-A=1}` only.
  7. Low confidence 0.1 → null.
  Expected: FAIL (classes missing).
- [ ] **Step 2: Run tests, confirm fail.** Run: MediaLib unit-test task with `--tests "*AiTitleNormalizerTest*"`. Expected: FAIL.
- [ ] **Step 3: Implement both classes.** JSON via `org.json` (already on Android classpath; MediaLib excludes `org.json:json` dep but Android framework provides it — unit tests run on JVM, so if `org.json` is unavailable in unit tests, route parsing through the fake-friendly seam: parse with a minimal hand-rolled extractor only if needed; decide from Task 1 test runtime, record choice in Spike log). Default `AiHttpClient` impl uses `HttpURLConnection`, sets `Authorization: Bearer <key>` + extra headers + `Content-Type: application/json`; reads error stream on non-200 and throws with HTTP code only (never body/headers/key).
- [ ] **Step 4: Run tests.** Expected: all 7 PASS.
- [ ] **Step 5: Commit** in `aos-MediaLib`: `"feat(medialib): AI title normalizer (OpenAI-compatible) with strict validation"`

### Task 5: AutoScrapeService one-shot AI retry

**Files:**
- Modify: `aos-MediaLib/src/com/archos/mediascraper/AutoScrapeService.java` (online-search `else` branch only: after `parseFileBasedWithTitleFallback(...)`, before/around `scraper.getAutoDetails(searchInfo)`)

**Interfaces:**
- Consumes: `AiScraperSettings.read(PreferenceManager.getDefaultSharedPreferences(this))`, `AiTitleNormalizer.normalize(...)` with a real `HttpURLConnection` client; file metadata available in-scope at that branch (fileUri, title) — pass parent path from `fileUri.getLastPathSegment()`/path and `title`; duration/resolution hint only if already a local variable in scope (no new DB queries).
- Produces: behavior — if settings configured && `!searchInfo.skipScraping` && `(searchInfo.isFallbackMatch() || first getAutoDetails result has no tag)`: one AI call; on non-null Result whose suggestion differs from `searchInfo.getSearchSuggestion()`: `searchInfo.setUserInput(suggestion); searchInfo.setForceReParse(true);` then re-run `getAutoDetails` once and use its result if it has a tag. All wrapped in try/catch; failure = original result path unchanged. At most one AI call per file per scrape pass (local boolean).

- [ ] **Step 1: Re-read the branch** (lines ~1046–1062) and `Scraper.getAutoDetails` return-type usage (`result.tag`) to write the retry against exact types. No test-first here: `AutoScrapeService` is a Service with heavy Android deps and no existing harness; normalization logic itself is already TDD'd in Task 4. (Record this rationale in Spike log.)
- [ ] **Step 2: Implement the retry** exactly per Interfaces. Never log the API key, request, or response body; log only `ai retry for <basename>: success/no-suggestion`.
- [ ] **Step 3: Compile + run MediaLib unit tests.** Expected: BUILD SUCCESSFUL, tests PASS/no new failures.
- [ ] **Step 4: Commit** in `aos-MediaLib`: `"feat(medialib): one-shot AI retry when deterministic scrape fails"`

### Task 6: AI settings UI + rescan toggle (phone + leanback) + strings

**Files:**
- Create: `aos-Video/src/main/java/com/archos/mediacenter/video/utils/AiPreferences.java` — `public static void addAiCategory(PreferenceGroup screen, Context ctx)` adding: Switch (`ai_enabled`), EditTextPrefs (base_url, api_key with password inputType, model, extra_headers multiline, timeout), a normal Preference "Test AI connection" whose click runs `AiTitleNormalizer.ping` on a background thread and toasts result; key set summary masked (`••••` + last 4) not the key itself.
- Modify: `VideoPreferencesFragment.java` — call `AiPreferences.addAiCategory(...)` following its existing category-construction pattern; add Switch for `local_rescan_on_open` (default true; summary string) near existing rescan/scraper prefs if such a group exists, else under AI category.
- Modify: `leanback/settings/VideoSettingsFragment.java` — same category via its `PrefsFragment` pattern.
- Modify: `aos-Video/res/values/strings.xml` — all AI/rescan strings (no hard-coded UI text).

**Interfaces:**
- Consumes: pref keys from `AiScraperSettings` (Task 4) — UI must write exactly those keys into default SharedPreferences.
- Produces: user-configurable AI + toggleable auto-rescan; no behavior change when AI disabled (default).

- [ ] **Step 1: Read `VideoPreferencesFragment` category pattern** and mirror it (keys, ordering, widgets). Note exact insertion point in Spike log.
- [ ] **Step 2: Implement `AiPreferences` + both call sites + strings.**
- [ ] **Step 3: Compile + Video unit tests.** Expected: SUCCESSFUL / PASS.
- [ ] **Step 4: Commit** in `aos-Video`: `"feat(video): AI integration settings (OpenAI-compatible) + rescan-on-open toggle"`

### Task 7: Hide unused features behind `nova_local_only`

**Files:**
- Create: `aos-Video/src/main/java/com/archos/mediacenter/video/utils/NovaForkFlags.java` — `public static final String PREF_NOVA_LOCAL_ONLY = "nova_local_only"` (default `true`); `public static boolean localOnly(Context)` pure-enough static reading default prefs.
- Modify: `MainFragment.java` — gate `Box(Box.ID.NETWORK, ...)` add (file-browsing row) on `!NovaForkFlags.localOnly(ctx)`.
- Modify: `BrowserCategory.java` — gate network/shared-folder/cloud category items it builds (exact list from reading its structure code) on the same flag.
- Modify: `VideoPreferencesFragment.java` + leanback settings — gate network/cloud/media-server preference categories on the same flag.

**Interfaces:**
- Consumes: `NovaForkFlags.localOnly(Context)`.
- Produces: with default prefs, Shared folders / Media servers / Network shortcuts / Cloud entries invisible in both UIs; flag false → all restored. No code/manifest/DB deletion.

- [ ] **Step 1: Inventory exact add-sites** by reading `BrowserCategory` structure building + settings category creation; list them in Spike log before editing.
- [ ] **Step 2: Implement flag + gates.** Keep diffs to condition-wrapping the existing `add(...)` calls only.
- [ ] **Step 3: Compile + Video unit tests.** Expected: SUCCESSFUL / PASS.
- [ ] **Step 4: Commit** in `aos-Video`: `"feat(video): hide network/cloud features in local-only fork mode"`

### Task 8: Full verification + APK + AI smoke test + handoff

**Files:**
- Create (uncommitted, gitignored): local AI smoke config (base URL/key/model via env vars) — never committed.
- Create: `aos-AVP/docs/nova-fork-handoff.md` — what changed, how to build, manual test checklist, APK checksum.

**Interfaces:**
- Consumes: Tasks 1–7.
- Produces: final APK path + SHA-256; test-suite results; honest AI smoke-test outcome.

- [ ] **Step 1: Run all unit tests** both modules (`:MediaLib:testDebugUnitTest`, Video unit-test task from Spike log). Expected: PASS, zero new failures vs Task 1 baseline. Record counts.
- [ ] **Step 2: Assemble final APK** (`assembleNoamazonDebug` or exact task). Record: path, size, SHA-256 (`sha256sum`).
- [ ] **Step 3: AI smoke test (no secret in git):** small throwaway Java/`curl` call using env-supplied OpenAI-compatible base URL+key+model from the user's own OpenCode provider config shape — execute via environment variables read at runtime, print only HTTP status + parsed title. If env not provided or endpoint unreachable, record exactly that; do not invent a pass.
- [ ] **Step 4: Manual checklist doc** in handoff: (1) copy new movie with clean name to local storage, open app cold → appears + scrapes w/o Settings; (2) badly-named file + AI enabled → normalized → TMDB match; (3) drawer Rescan in both UIs works; (4) network/cloud entries absent by default, present with `nova_local_only=false`; (5) AI disabled → behavior identical to stock.
- [ ] **Step 5: Final report to user** with APK path, test counts, smoke-test outcome, known limitations (e.g. on-device manual steps still needed).

## Spike log

(Updated during execution: exact Gradle tasks, SDK/native resolution, baseline test results, local-import entry confirmation, org.json-in-unit-tests decision, add-site inventory for Task 7.)

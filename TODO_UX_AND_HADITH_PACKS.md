# Hayya — Detailed Actionable To-Do (Hadith Packs & UX Audit)

> **Source:** `v1.1.3` (`90ea87e`) Hadith Pack architecture review + `/ux-audit` ([.audit/UX_AUDIT_REPORT.md](.audit/UX_AUDIT_REPORT.md))  
> **How to use:** Work through items top-to-bottom one at a time. Each item includes exact file paths, root cause, implementation steps, and a verification check.

---

## Part 1: Hadith Packs — Providing, Downloading, Reading & Sharing

### 1.1 Providing & Downloading Packs

- [ ] **HP-01: Enrich `HadithBookInfo` metadata (size, count, chapters, languages)**
  - **Where:** `core/src/main/kotlin/dev/hayya/core/domain/hadith/HadithModels.kt:161-186` (`CanonicalHadithBooks.catalog`)
  - **Problem:** Hardcoded 9 books only expose free-text `subtitle` (no total hadith count, chapter count, download size in MB, or structured language availability).
  - **Steps:**
    1. Add `totalCountEstimate: Int`, `chapterCount: Int`, `estimatedSizeMb: Float`, and `availableLanguages: Set<HadithLanguage>` to `HadithBookInfo`.
    2. Surface size & language badges in `HadithSyncSheet` (`HadithSheets.kt`) before download, plus actual disk usage after download.
  - **Verify:** Unit test in `HadithDomainTest` + visual check of `HadithSyncSheet`.

- [ ] **HP-02: Support pre-packaged compressed packs (`.json.gz` / `.sqlite.gz`) + CDN mirror fallback**
  - **Where:** `FawazHadithSyncClient.kt:36, 43-45, 66-130, 144-153, 230-245`, `AppUpdateEngine.kt:53-88, 200`, `FawazHadithJsonParser.kt:74-124`
  - **Problem:** `downloadBook` sequentially fetches up to 3 full-book raw JSONs (`ara`, `eng`, `urd`) into `String`s (capped at `MAX_TEXT_RESPONSE_BYTES = 32 MiB`), holds `arMap`, `enMap`, and `urMap` in RAM simultaneously, and relies on a single `cdn.jsdelivr.net` endpoint with no fallback.
  - **Steps:**
    1. Add `GZIPInputStream` streaming support in `HttpUrlConnectionUpdateTransport` and stream-parse JSON in chunks instead of loading 3 full-book `Map`s in RAM.
    2. Add a GitHub raw/release fallback mirror URL when `cdn.jsdelivr.net` fails.
    3. Allow users to select **which languages** to download (e.g. Arabic + Urdu only) rather than forcing all 3.
    4. *(Longer-term)* Host pre-built, SHA-256-verified `.sqlite.gz` / `.json.gz` packs via GitHub Releases with a manifest JSON.
  - **Verify:** `FawazHadithSyncClientTest` covering gzip stream parsing, mirror fallback, and selective language download.

- [ ] **HP-03: Prevent silent partial-edition loss & unintended `pickEdition` matches**
  - **Where:** `FawazHadithSyncClient.kt:66-73, 155-163`
  - **Problem:** `fetchAndIndex` uses `getOrNull() ?: return null`, so if Arabic fails while English succeeds, the book is marked downloaded with missing Arabic and no warning; `pickEdition` falls back to `startsWith("$prefix-")`, which can match unintended variants; Sindhi (`sd`) is unsupported for canonical books.
  - **Steps:**
    1. Require Arabic + at least one selected translation to succeed before marking a book downloaded, or surface an explicit warning badge with per-language retry.
    2. Tighten `pickEdition` matching to exact/preferred edition IDs before falling back.
  - **Verify:** Add failure-injection test in `FawazHadithSyncClientTest`.

- [ ] **HP-04: Move downloads to `WorkManager` with byte-level progress & cancellation**
  - **Where:** `HadithViewModel.kt:237-326`, `HadithSheets.kt:805-827`
  - **Problem:** Downloads run in `viewModelScope.launch` (aborted if the app is closed), block all other packs globally (`syncingCategoryId != null || downloadingBookId != null`), and `HadithSyncSheet` only renders an indeterminate `CircularProgressIndicator`.
  - **Steps:**
    1. Introduce a `HadithSyncWorker` (`WorkManager` + `ForegroundInfo` notification) with `workDataOf` progress (`bytesRead`, `totalBytes`, `stage`).
    2. Add a **Cancel** button in `HadithSyncSheet` and allow queuing multiple packs.
  - **Verify:** Instrumentation/unit test for `WorkManager` progress and cancellation.

- [ ] **HP-05: Fix partial-failure page skipping in HadeethEnc & reclaim SQLite space on delete**
  - **Where:** `HadithRepository.kt:94-97`, `HadithDatabase.kt:198-221, 464-476`, `HadeethEncSyncClient.kt:118, 136`
  - **Problem:** `syncCategoryBatch` calls `database.markCategoryPageSynced(category.id, page)` unconditionally even if individual hadiths in the page failed during `fetchMultilingualEntry`; `deleteBook` never reclaims freed SQLite pages.
  - **Steps:**
    1. Only advance `synced_pages` when all items in the batch succeed (or track failed item IDs for retry).
    2. Run `PRAGMA incremental_vacuum` (or `VACUUM` on background thread) after `deleteBook`.
  - **Verify:** `HadithDatabaseTest` + `HadeethEncSyncClientTest`.

---

### 1.2 Reading & Browsing UX

- [ ] **HP-06: Remove the 200-item feed cap & add pagination + jump-to-number**
  - **Where:** `HadithDatabase.kt:280, 761`, `HadithViewModel.kt:345-350`
  - **Problem:** `queryHadiths` defaults to `DEFAULT_QUERY_LIMIT = 200` with no offset, so large books (e.g., Sahih al-Bukhari) only display the first 200 entries.
  - **Steps:**
    1. Add `offset: Int = 0` to `HadithDatabase.queryHadiths` and `HadithRepository.queryHadiths`.
    2. Add incremental "Load more" pagination in `HadithScreen` `LazyColumn` and a "Jump to Hadith #" dialog/input for canonical books.
  - **Verify:** `HadithDatabaseTest` pagination test + `HadithViewModelTest`.

- [ ] **HP-07: Expose chapter / section browsing inside downloaded books**
  - **Where:** `FawazHadithSyncClient.kt:213-214`, `HadithScreen.kt:219-282`, `HadithDatabase.kt:296-315`
  - **Problem:** Section metadata (`categoryId = "${book.bookId}_s_$sectionKey"`, `categoryTitle`) is stored in SQLite, but `HadithScreen` has no chapter picker. Also, `findMatchingIds` runs FTS4/`LIKE` globally (`limit = 200`) before `WHERE h.book_id = ?` is applied, potentially missing matches inside a selected book.
  - **Steps:**
    1. Add `getChaptersForBook(bookId)` in `HadithDatabase` and a horizontal chapter selector / modal picker in `HadithScreen` when a book is selected.
    2. Scope `findMatchingIds` by `bookId` when a book filter is active.
  - **Verify:** `HadithDatabaseTest` scoped-FTS test.

- [ ] **HP-08: Debounce search & fix single-scroll + prev/next navigation in Reader**
  - **Where:** `HadithViewModel.kt:141-144, 342-374`, `HadithSheets.kt:94-407`, `HadithScreen.kt:540`
  - **Problem:** `setSearchQuery` refreshes on every keystroke and re-queries `getPriorityPoolForDailySelection`, `getTotalCount`, `getCategories`, and `getBooksCatalog`; `HadithReaderModalSheet` nests `verticalScroll` (`heightIn(max = 430.dp)`) inside an outer `verticalScroll`; `HadithScreen.kt:540` hardcodes `"powered by HadeethEnc.com"` even when viewing canonical books.
  - **Steps:**
    1. Debounce search query changes (~250ms) and only re-query `entries` on search/filter changes (skip catalog/daily-pool queries).
    2. Remove the inner `heightIn(max = 430.dp).verticalScroll(...)` in `HadithReaderModalSheet`.
    3. Add **Previous / Next** buttons in `HadithReaderModalSheet` and update the footer dynamically based on `selectedBookId`.
  - **Verify:** `HadithViewModelTest` + manual scroll check on small screen.

---

### 1.3 Sharing UX

- [ ] **HP-09: Fix silent text clipping & attribution fidelity on shared Hadith cards**
  - **Where:** `HadithStatusCardRenderer.kt:141-145, 162-200, 245, 260-276, 344-356`, `HadithSheets.kt:411-695`
  - **Problem:** `renderBitmap` clips overflowing text mid-line with `canvas.clipRect` and no ellipsis; `HadithShareSheet` renders two full-res `1080x1920` bitmaps (preview + export) without recycling; `HadithShareSheet` lacks language & `Chain: Short / Full` toggles; `buildShareImageIntent` omits the matn text in `EXTRA_TEXT`; `citationPaint` lacks `noto_naskh_arabic` fallback for RTL attributions; header draws `entry.pillar.title` instead of book/chapter name for canonical books.
  - **Steps:**
    1. Detect text overflow in `HadithStatusCardRenderer` and either render clean `…` truncation with a warning pill or support multi-slide carousel export.
    2. Scale down the preview bitmap (`540px` width) and explicitly `.recycle()` disposed preview bitmaps.
    3. Add `Language` and `Chain: Short / Full` chips to `HadithShareSheet`, plus a **"Share as Text"** button.
    4. Use `noto_naskh_arabic` typeface fallback in `citationPaint` and display book/chapter title in the card header for canonical books.
  - **Verify:** Unit test for overflow detection in `HadithStatusCardRenderer` + manual share sheet check.

---

## Part 2: UX, Accessibility & Visual Craft Polish (9-Pass Sequence)

> **`--kept` Safety Contract:** Preserve all existing navigation routes, `Modifier.testTag` / `semantics` hooks, click handlers, widget `ActionCallback`s, and user data/preferences across every pass.

### Pass 1 — Spacing & Rhythm
- [ ] **UX-01: Consolidate `HadithScreen` top bars so `DailyHadithHeroCard` sits above the fold** (`High`)
  - **Where:** `HadithScreen.kt:107-453`
  - **Fix:** Merge the language + `عربي` row into a compact reader-settings chip or collapsible filter bar so fewer than 3 control rows precede the hero card.
- [ ] **UX-02: Replace fixed `height(...)` with `heightIn(min = ...)` on nav bar & Bento tiles** (`High`)
  - **Where:** `FloatingNavBar.kt:85-92` (`height(64.dp)`), `ToolsScreen.kt:279, 357, 423, 484` (`height(166.dp)`, `height(138.dp)`)
  - **Fix:** Use `heightIn(min = ...)` so text never clips at `fontScale >= 1.5x` or `320dp` width.

### Pass 2 — Color, Contrast & Tokens
- [ ] **UX-03: Fix past-prayer row contrast & widget muted text contrast** (`Medium`)
  - **Where:** `MainDashboardScreen.kt:606-613` (`PrayerScheduleRow` `.alpha(0.58f)`), `Theme.kt:43`, `WidgetTheme.kt:39`
  - **Fix:** Apply muted color (`onSurfaceVariant`) only to past prayer text instead of `.alpha(0.58f)` on the whole row; lighten `TextMuted` / `DarkTextMuted` from `#6B7280` to `#8B93A1` (~5.6:1 contrast on `#111317`).

### Pass 3 — Icons & Touch Targets
- [ ] **UX-04: Enforce `48dp` minimum touch targets on all icon buttons & widget controls** (`High`)
  - **Where:** `HadithScreen.kt:638-659, 802-823` (`34.dp`/`32.dp`), `VisualComponents.kt:501-515` (`42.dp`), `TasbihScreen.kt:179-186, 215-224` (`42.dp`), `NextPrayerBannerWidget.kt:116-141` (`34.dp`), `CompactPrayerWidget.kt:77-92`
  - **Fix:** Use `48.dp` `IconButton` / clickable containers while keeping inner icon visuals at `18–22.dp`; increase `CompactPrayerWidget` refresh button padding to `8.dp` with `semantics { contentDescription = "Refresh widget" }`.

### Pass 4 — Copy & Dynamic Data Binding
- [ ] **UX-05: Title-case clinical all-caps labels & bind Calculation Authority dynamically** (`Medium` / `Low`)
  - **Where:** `HadithScreen.kt:628` (`"TODAY'S HADITH • ..."`), `SettingsScreen.kt:103-127` (`SettingsSubSection.title`), `SettingsScreen.kt:995-1041` (`CalculationSubScreen` hardcoded `"Pakistan Sunni Standard • Fajr 18.0° / Isha 18.0°"`)
  - **Fix:** Use title case for badges/headers and derive the authority subtitle dynamically from `userPreferences.calculationMethod`.
- [ ] **UX-06: Add inline retry CTA in `HadithSyncSheet` empty/error states** (`Medium`)
  - **Where:** `HadithSheets.kt:829-837, 983-996`
  - **Fix:** Add an inline `OutlinedButton("Load Topics", onClick = onRefreshCategories)` whenever `syncError != null` or `categories.isEmpty()`.

### Pass 5 — Typography & Localization Prep (`ROADMAP.md` v1.3)
- [ ] **UX-07: Extract hardcoded Kotlin UI & Glance widget strings to `strings.xml`** (`High` for v1.3)
  - **Where:** `MainDashboardScreen.kt`, `SettingsScreen.kt`, `ToolsScreen.kt`, `RamadanScreen.kt`, `FloatingNavBar.kt`, and all 5 `*Widget.kt` files
  - **Fix:** Migrate user-facing string literals to `res/values/strings.xml` using `stringResource(...)` / `context.getString(...)` to unblock Urdu (`ur`) and Sindhi (`sd`) translations.

### Pass 6 — Layout & Flow
- [ ] **UX-08: Convert `HadithScreen` language selector row to `FlowRow`** (`Medium`)
  - **Where:** `HadithScreen.kt:287-366`
  - **Fix:** Replace `Row` with `FlowRow` (matching `HadithSheets.kt:132`) so `English`, `اردو`, `سنڌي`, and `عربي` wrap cleanly at `320dp` + `fontScale >= 1.5x`.
- *(See also **HP-08** for removing the nested `verticalScroll` in `HadithReaderModalSheet`.)*

### Pass 7 — Interaction States & Accessibility
- [ ] **UX-09: Add TalkBack semantics to `TasbihScreen` and `DockedNavBar`** (`High`)
  - **Where:** `TasbihScreen.kt:151-156`, `FloatingNavBar.kt:140-190`
  - **Fix:** Add `semantics { role = Role.Button; contentDescription = "Tasbih counter: $count. Tap to increment" }` + `onClick` action on `TasbihScreen`'s tap surface; switch `DockedNavBar` items to `Modifier.selectable(selected = selected, role = Role.Tab, onClick = ...)`.
- [ ] **UX-10: Add non-blocking permission guardrail on Onboarding completion** (`Medium`)
  - **Where:** `OnboardingScreen.kt:174-192`
  - **Fix:** When tapping `"Get Started"` with `Notifications` or `Exact Alarm` ungranted, show a brief confirmation dialog explaining that Adhan alarms may be delayed, with a `"Continue anyway"` option.
- [ ] **UX-11: Wire or prune unused Bento/Dashboard micro-workflow callbacks** (`Low`)
  - **Where:** `MainDashboardScreen.kt:95-105`, `ToolsScreen.kt:90-92`
  - **Fix:** Wire `+1` quick-tap on `TasbihBentoTile` or remove unused parameters; consider adding a subtle 7-day prayer streak badge in `TodaysPrayersCard`.

### Pass 8 & 9 — Motion & Reduced-Motion Safety
- [ ] **UX-12: Gate `QiblaScreen` infinite pulse on alignment & system animator scale** (`Low`)
  - **Where:** `QiblaScreen.kt:169-178`
  - **Fix:** Only run `rememberInfiniteTransition` when `isAligned && ValueAnimator.areAnimatorsEnabled()`.

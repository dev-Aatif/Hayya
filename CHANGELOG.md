# Changelog

All notable changes to **Hayya** will be documented in this file.

## [1.1.4] — 2026-12-05

In-app updater reliability release on top of `1.1.3`:

### Fixed
- **In-App Updater `HTTP 403` & DNS Fallback (`AppUpdateEngine`, `GitHubReleaseParser`)**: Added automatic fallback to `https://github.com/dev-Aatif/Hayya/releases/latest` (`Accept: application/json`) whenever `api.github.com` returns `HTTP 403`/`429` (unauthenticated IP rate limit) or fails DNS resolution, while preserving strict SHA-256 verification and HTTPS host allowlisting, plus user-friendly offline/rate-limit/timeout error messages.

## [1.1.3] — 2026-12-05

Reliability, alarm control, and calculation accuracy release on top of `1.1.2`:

### Fixed
- **Unstoppable Alarm & Missing Controls (`PrayerAlarmReceiver`, `PrayerAudioService`, `MainActivity`)**: Added `Stop` and `Mute` notification actions directly to `CHANNEL_MAIN_CALL` and `CHANNEL_SUHOOR_REMINDER` heads-up notifications; raised `PrayerAudioService` foreground notification priority to `PRIORITY_HIGH` (silent) and cancelled the main call notification on stop; added a 5-minute safety ceiling (`MAX_FULL_AUDIO_SECONDS = 300`) when `FULL_AUDIO` is selected so looping OEM alarm ringtones cannot play indefinitely; and added a persistent in-app **Alarm Playing — Mute / Stop** banner in `MainActivity`.
- **Foreground Service & WakeLock Leaks (`PrayerAudioService`)**: Prevented an indefinite foreground service + 5-minute `PARTIAL_WAKE_LOCK` hold when an alarm fires during an active voice/VoIP call with `FULL_AUDIO` configured, and stopped the service immediately if `ACTION_MUTE` arrives after playback has ended.
- **Auto-Mute Concurrency Race (`AutoMuteManager`)**: Serialized `activateAutoMute()` and `restoreRingerMode()` with a shared `Mutex` so overlapping triggers cannot overwrite the saved normal ringer mode and stream volumes.
- **Hadith Feed Query Race (`HadithViewModel`)**: Cancelled in-flight `refreshFeed()` coroutines on filter, book, or search query changes so slower queries cannot overwrite newer results out of order.
- **Hijri Moonsighting Offset in Fasting & Ramadan Tracker (`NightFastingCalculator`, `FastTrackerRepository`, `PrayerViewModel`)**: Forwarded `hijriDayOffsetDays` to tomorrow's voluntary fasting resolution and Ramadan progress/daily fast observers.
- **High-Latitude Asr, Qibla Antipode & 4-Segment Version Comparator (`SolarAstronomicalCalculator`, `QiblaCalculator`, `UpdateModels`)**: Guarded polar-winter Asr altitude when `|latitude - declination| >= 90°` and clamped Asr within `[Dhuhr, Maghrib]`; clamped Haversine `a` to `[0.0, 1.0]` to prevent `NaN` at the Kaaba's antipode; and preserved the 4th numeric segment in `AppVersion` comparisons.

## [1.1.2] — 2026-11-28

Bugfix and Hadith readability release on top of `1.1.1`:

### Fixed
- **Hadith Pack & Category Sync Host Allowlist (`FawazHadithSyncClient`, `HadeethEncSyncClient`, `AppUpdateEngine`)**: Parameterized `HttpUrlConnectionUpdateTransport` with an explicit `urlValidator` so `FawazHadithSyncClient` allows `cdn.jsdelivr.net` / `*.jsdelivr.net` / GitHub CDN hosts and `HadeethEncSyncClient` allows `hadeethenc.com` / `*.hadeethenc.com` over strict HTTPS, fixing `"Refusing non-HTTPS or untrusted update host"` during Hadith book and topic downloads while keeping `AppUpdateEngine` restricted to GitHub release hosts.

### Improved
- **Concise Narration Chain Display (`HadithIsnadFormatter`, `HadithScreen`, `HadithSheets`, `HadithStatusCardRenderer`)**: Automatically condenses lengthy classical *Isnad* chains in Urdu, Sindhi, and Arabic collections down to 2–3 recognizable narrators (Companion plus 1–2 key predecessors) for effortless reading and sharing, while keeping full-text search intact and offering a `Chain: Short / Full` toggle inside the Hadith reader sheet.

## [1.1.1] — 2026-11-27

Security, reliability, performance, and UX hardening release on top of `1.1.0`:

### Developer Experience & Build Isolation
- **Side-by-Side Debug Installs (`core/build.gradle.kts`, `debug/res/values/strings.xml`)**: Added `applicationIdSuffix = ".debug"`, `versionNameSuffix = "-debug"`, and `"Hayya Debug"` label override so local debug APKs (`dev.hayya.debug`) install without conflicting with release-signed `dev.hayya` builds.

### Security & Privacy
- **Fail-Closed Updater (`AppUpdateEngine`, `MainActivity`)**: Required valid HTTPS SHA-256 verification assets (`downloadAndVerifyApk` now fails closed when missing), enforced exact HTTPS GitHub host allowlisting across redirects and external browser intents, and capped `getText` response reads at 32 MiB.
- **Zero-Network Toggle (`SettingsScreen`, `PrayerViewModel`, `UserPreferencesRepository`)**: Added **Auto-Check Updates on Launch** setting so users can disable automatic launch checks and restrict GitHub Releases access strictly to manual taps.
- **Exported Receiver & Broadcast Hardening (`SystemClockChangedReceiver`, `AndroidManifest.xml`)**: Validated incoming actions on `SystemClockChangedReceiver` against allowed system intents before acquiring WakeLock, and removed `ACTION_PRAYER_DATA_CHANGED` from public per-widget receiver filters.

### Reliability & Performance
- **Audio & Lockscreen Alarm Fixes (`PrayerAudioService`, `PrayerAlarmReceiver`, `PrayerWakeActivity`)**: Separated service foreground notification ID (`FOREGROUND_NOTIFICATION_ID = 99998`) and `PendingIntent` request codes from `CHANNEL_MAIN_CALL` / Suhoor wake alerts; added `AudioFocusRequest` handling and active voice/VoIP call suppression; scoped `ACTION_PLAYBACK_FINISHED` by notification ID; removed automatic `requestDismissKeyguard` prompt on lockscreen display.
- **Receiver Bounds, FGS Fallback & Auto-Mute Safety (`PinnedPrayerStatusService`, `PrayerAlarmScheduler`, `AutoMuteManager`)**: Tightened `SystemClockChangedReceiver` WakeLock/`goAsync()` timeout to 8s, added notification fallback when Android 12–16 blocks background `specialUse` FGS startup, expanded `cancelAllScheduledAlarms` across prior/shifted windows, preserved `AutoMuteManager` saved ringer state with an actionable recovery notification on `SecurityException`, and added `ReplaceFileCorruptionHandler` + atomic DataStore `Tasbih`/`Salawat` counters.
- **Widget Fan-Out, Countdown Isolation & SQLite FTS4 Scaling (`PrayerWidgetUpdater`, `PrayerWidgetReceiver`, `PrayerViewModel`, `HadithDatabase`, `FawazHadithSyncClient`, `HadithViewModel`)**: Eliminated `25x` redundant widget refresh broadcasts + added mutex serialization, isolated 1-second `countdownState` ticks from `MainActivity` root, migrated `HadithDatabase` (`v3`) to `docid`-mapped FTS4 deletes + safe query escaping + `synced_pages` pagination tracking, and lowered peak memory via sequential edition indexing in `FawazHadithSyncClient`.
- **CI R8 Mapping Archival (`.github/workflows/android.yml`)**: Uploaded `core/build/outputs/mapping/release/mapping.txt` with release build artifacts.

### UX, Astronomy & Accessibility
- **Regional Hijri Moonsighting Offset (`RamadanModels`, `SettingsScreen`, `PrayerViewModel`, `PrayerWidgetUpdater`)**: Added `-2..+2` day Hijri adjustment (including Pakistan Ruet-e-Hilal alignment) across dashboard, Ramadan timetable, widgets, and alarms, and replaced hardcoded Ramadan fallback with neutral `1 Muharram 1447 AH`.
- **True-North Qibla & Sensor Lifecycle (`QiblaOrientationSensor`, `QiblaScreen`)**: Applied `GeomagneticField` magnetic declination correction and tied sensor registration to `ON_RESUME`/`ON_PAUSE`.
- **Unified Arabic/Urdu/Sindhi RTL & Card Rendering (`Theme`, `HadithStatusCardRenderer`, `HadithSheets`, Companion Screens)**: Added shared `ArabicScriptText` (`Noto Naskh Arabic` + RTL) across Tools, Wake, Ramadan, Friday Guide, and Tasbih screens; added `TextDirectionHeuristics.RTL` and body clipping in `HadithStatusCardRenderer`; removed eager preview `Bitmap.recycle()`; improved `320dp`/scaled responsiveness and `48dp` accessible touch targets; moved `mipmap-anydpi-v26` to `mipmap-anydpi`.

## [1.1.0] — 2026-11-26

Feature release adding the multilingual offline-first **Hadith Hub**, **GitHub Releases In-App Updater**, and V1 polish fixes.

### Added
- **Hadith Hub (`HadithScreen`, `HadithViewModel`, `HadithDatabase`)**:
  - Dedicated `Hadith` tab in the docked 4-tab navigation bar (`DockedNavBar`) with Noto Naskh Arabic script rendering (`noto_naskh_arabic.ttf`).
  - Curated offline starter pack (`HadithStarterPack`) across 5 spiritual pillars (Prayer & Worship, Creed, Virtues, Manners, Quran & Tafsir) in Arabic, English, Urdu, and Sindhi.
  - Local SQLite + FTS4 full-text search, bookmarks, read-state tracking, and deterministic daily Hadith selection (`DailyHadithSelector`).
  - On-demand thematic sync via HadeethEnc.com (`HadeethEncSyncClient`) with non-legal spiritual topic filtering (`PriorityTopicFilter`), plus full canonical book downloads (`FawazHadithSyncClient` for 40 Nawawi, 40 Qudsi, Sahih al-Bukhari, Sahih Muslim, Tirmidhi, Abu Dawud, Nasa'i, Ibn Majah, and Muwatta Malik).
  - WhatsApp Status (`9:16`) & Square (`1:1`) shareable image card renderer (`HadithStatusCardRenderer`) exported via `FileProvider`.
  - Daily Sunrise Hadith notification scheduled via `PrayerAlarmScheduler` and dispatched by `PrayerAlarmReceiver`.
- **In-App GitHub Releases Updater (`AppUpdateEngine`, `UpdateComponents`)**:
  - Automatic launch check (6-hour throttle) and manual check in Settings against GitHub Releases (`releases/latest`), with dashboard banner, release notes modal, and notification.
  - HTTPS APK download with fail-closed SHA-256 checksum verification (`.apk.sha256`) and Android package installer handoff (`REQUEST_INSTALL_PACKAGES` + `FileProvider`).

### Fixed
- **Post-Adhan Dua Sheet Lifecycle**: `PrayerWakeActivity` now defers `finish()` on `ACTION_PLAYBACK_FINISHED` while the **Dua After Adhan** bottom sheet is open and finishes cleanly upon dismissal.
- **Pinned Status Notification Polish**: `PinnedPrayerStatusService` now formats Friday Dhuhr as `JUMU'AH`, refreshes via `ACTION_REFRESH` without flashing `"Calculating upcoming prayer window..."`, and `MainActivity` guards `stop()` with `isRunning`.
- **Dynamic Calculation Authority Label**: `SettingsScreen` now binds `userPreferences.calculationMethod.displayName` instead of a static label.
- **Lint & Code Quality**: Resolved `ModifierParameter`, `ObsoleteSdkInt`, and `DisableBaselineAlignment` Android Lint warnings across Kotlin screens, services, icons, and widget preview XML layouts.

## [1.0.0] — 2026-11-21

Initial V1 release focused on **Pakistan (Larkana Division)** offline verification.

### Added
- **Offline Astronomical Engine**: Pure offline prayer time calculation via Batoul Apps `adhan` (`1.2.1`) and fallback Jean Meeus solar solver (`SolarAstronomicalCalculator`), plus `SindhMosqueSchedule` precautionary windows (Sehri Ihtiyat, Ishraq, Zawal, and seasonal Jama'at estimates).
- **Larkana Division Offline Directory**: Complete offline catalog of 37 towns, talukas, and municipal committees across all 5 districts of Larkana Division (Larkana, Qambar Shahdadkot, Shikarpur, Jacobabad, Kashmore).
- **Unkillable Background Alarm Pipeline**:
  - `AlarmManager.setAlarmClock` exclusive scheduling across a 7-day rolling queue with deterministic request codes.
  - 3-tier alerts: Pre-Reminder (`T - 15m`), Main Call (`T0` with lockscreen `FullScreenIntent`), and Last Call (`T_end - 20m`).
  - `PrayerAudioService` routed on `USAGE_ALARM` using the device's familiar default alarm tone, with gradual volume escalation and smooth coroutine fade-out.
  - `SystemClockChangedReceiver` auto-rescheduling on boot, clock/timezone shifts, and app updates.
  - `PinnedPrayerStatusService` optional foreground LMK shield and `OemPowerManager` battery optimization helpers.
- **Mosque Auto-Mute**: Automatically switches ringer mode to Silent/Vibrate during Salah or Friday Khutbah, persists exact prior volumes in DataStore, and restores them automatically.
- **Spiritual Companion Suite**: Live Qibla compass (`QiblaOrientationSensor`), tactile OLED Tasbih counter, Prayer Habits 7-day tracker, Night & Tahajjud calculator, Friday (Jumu'ah) checklist & Salawat counter, and Ramadan & Eid Hub (Suhoor/Iftar tracker, 30-day timetable, Sunnah Duas).
- **5 Jetpack Glance Home Screen Widgets**: Compact Next Prayer (`2x2`), Full Timetable (`4x2`), Interactive Daily Prayers (`4x2`), Quick Strip (`4x1`), and Night & Fasting (`3x2`).
- **Release Hardening**: R8 minification, resource shrinking, and release APK signing configuration.

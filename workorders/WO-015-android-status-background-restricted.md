---
id: WO-015
title: Android status() answers STATUS_AVAILABLE when the user has restricted the app's background activity, where the types say STATUS_DENIED, and React Native's and Capacitor's Android configure() answer a fixed STATUS_AVAILABLE
status: verify
created: 2026-12-14
platforms: [android, docs]
submodules: [native/background-fetch, react-native/background-fetch, capacitor/background-fetch, cordova/background-fetch, flutter/background_fetch, types/background-fetch]
branch: fix/WO-015-android-status-background-restricted
issues: [transistorsoft/react-native-background-fetch#583]
supersedes: []
---

> **Found by** react-native-background-fetch#583: Xiaomi 14T, Android 16, React Native 0.88.1, plugin 4.4.2 with tsbackgroundfetch 4.1.1. The reporter restricted the app with `adb shell cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore`, sent it to the background, ran `adb shell am make-uid-idle <pkg>`, and posted `dumpsys jobscheduler` excerpts:
> - **Restricted:** job 999's satisfied constraints lack `BACKGROUND_NOT_RESTRICTED`, it reads `readyNotRestrictedInBg: false`, and the history shows `STOP-P … FetchJobService constraints`.
> - **Allowed:** `BACKGROUND_NOT_RESTRICTED` is satisfied, it reads `readyNotRestrictedInBg: true`, and `- Background Fetch event received` follows.
>
> `status()` answered 2 throughout. Triaged 2026-12-14; a reply is drafted, not posted.
>
> **Evidence markers:** **PROVEN** = read in source; **AOSP** = read in AOSP's `android16-release` source, not measured on the lab image; **MEASURED** = seen in a lab capture or read on a device by us; **REPORTED** = the reporter's capture, not ours; **INFERRED** = reasoning, not run; **NOT CHECKED** = not looked at.
> - The defect, `status()` ignoring the restriction, is PROVEN.
> - That Android holds the app's jobs and alarms while it is restricted and its uid is idle is AOSP, under conditions that are AOSP's defaults (Diagnosis), and REPORTED for job 999. No lab capture has measured it; the Test plan's lab tier exists to measure it (Chris, 2026-12-14).
>
> **Citation bases** (source read 2026-12-14):
> - **Native.** tsbackgroundfetch 4.1.1 is the reporter's version and Maven Central's `latest` (`maven-metadata.xml`); it is `351ba84` (`git log -S'VERSION_NAME=4.1.1'`).
>   - `android/tsbackgroundfetch/src` is one tree, `0d8f7f84`, at four refs: `351ba84`; native tag `4.1.1`, an iOS tag whose Android properties say 4.1.0; `399765c`; and the native checkout `916231c`, native's master.
>   - The Maven 4.1.1 AAR is bytecode-identical to the lab's build of `399765c` (WO-013 Log, 2026-11-17, MEASURED).
>   - Cited at `916231c`: iOS; the native example app, added in `b699d7e`; `CHANGELOG-Android.md`, split out in `a32e3a2`; and `scripts/publish-android.sh`, which at `351ba84` still stamps `CHANGELOG.md` (`:24`). Both commits postdate `351ba84`.
>   - Paths below shorten `android/tsbackgroundfetch/src/main/java/com/transistorsoft/tsbackgroundfetch/` to `…/tsbackgroundfetch/` and `ios/TSBackgroundFetch/TSBackgroundFetch/` to `ios/…/`.
> - **React Native** at tag `4.4.2` (the reporter's) and `4.5.1` (npm `latest`; master, `ed5e6c9`). fetch-forge `5fd4483` pins `83ee524`, one release merge behind master: the two differ only in `CHANGELOG.md` and `package.json`.
>   - `configure()`, `start()` and `status()` read the same at all three refs; `status()` is declared at `:77` at 4.4.2 and `:79` after. Other parts of the module, and `HeadlessTask.java`, changed after 4.4.2 (WO-003, WO-013, #584).
>   - Lines are cited at 4.5.1.
> - **Capacitor** `1e1ebbd` (8.2.0), **Flutter** `25d045b` (2.0.1), **Cordova** `6394125` (7.4.0) and **types** `37deca5` (tag 1.0.1): each submodule's master, and fetch-forge `5fd4483`'s pointer.
> - **fetch-forge** `5fd4483`: `docforge/` and `labs/`.
> - **Android platform.** The local SDK's `api-versions.xml` (`platforms/android-31` to `android-37.0`); developer.android.com's `ActivityManager` reference; AOSP `platform/frameworks/base` at `android16-release` (android.googlesource.com). AOSP paths are shortened to file names: `ActivityManagerConstants.java`, `ActivityManagerService.java`, `AlarmManagerService.java`, `AppOpsService.java`, `AppRestrictionController.java`, `AppStateTrackerImpl.java`, `BackgroundJobsController.java`, `JobPackageTracker.java`, `JobSchedulerService.java`, `JobSchedulerShellCommand.java`, `JobStatus.java`, `ProcessList.java`, `TimeController.java`, `UidRecord.java`. Lines the review read and this order did not re-read are marked as the review's.
> - **Robolectric.** `shadows-framework-4.12.2.jar` from the Gradle cache, and `ShadowActivityManager.java` at GitHub tag `robolectric-4.14.1`.
> - **Checked by** one Sonnet agent at medium effort, read-only: 19 claims, 16 confirmed, 3 partial, each closed by hand. **Reviewed** twice, each finding judged by three skeptics: 24 findings, then 14, all upheld (Log).

## Diagnosis

**The contract (PROVEN).** `STATUS_DENIED` is "the user explicitly disabled background behavior for this app or for the whole system", with no platform caveat in the types, docforge's descriptions, or Flutter's and Capacitor's docs:
- **The types:** `src/BackgroundFetch.ts:53`, and the `BackgroundFetchStatus` table (`src/types.ts:7`).
  - `STATUS_RESTRICTED` is a state the user "cannot enable … again" (`src/BackgroundFetch.ts:45-46`).
  - `status()`'s own doc names no platform (`:227-247`).
  - React Native 4.4.2's typings re-export these (`index.d.ts:1-8`).
- **docforge:** the same sentence (`db/BackgroundFetchStatus.STATUS_DENIED.yaml:4`, `db/BackgroundFetch.status.yaml:9`). Its native Kotlin example says otherwise: `// Android has no per-app switch — status() is always STATUS_AVAILABLE (2).` (`db/BackgroundFetch.status.yaml:53`), and the example tests only `STATUS_AVAILABLE` (`:52-57`).
- **Flutter:** the Dart doc (`lib/background_fetch.dart:399`).
- **Capacitor:** the JSDoc (`src/index.ts:100`, and its examples at `:66-67`, `:153-154`), and `status()`'s own doc (`src/index.ts:368-390`: the example's DENIED alert `:377-378`, the table's DENIED row `:388`).
- **Cordova's README says the opposite.** Its method table's `status` row ends "(**NOTE:** Android will always return `STATUS_AVAILABLE`)" (`README.md:449`).

**Android answers a constant (PROVEN, `351ba84`).**
- `status()` is `return STATUS_AVAILABLE;` (`…/tsbackgroundfetch/BackgroundFetch.java:213-217`). Its comment: "Android has no single API equivalent to iOS UIBackgroundRefreshStatus. JobScheduler/AlarmManager availability is implicit — always return available."
- `STATUS_AVAILABLE = 2` is the SDK's only status constant (`:34`).
- The behaviour is deliberate and pinned by `testStatusAlwaysReturnsAvailable` (`…/test/…/TSBackgroundFetchTest.java:603-607`). So this order is a behaviour change, not a regression fix.

**The comment's premise has been wrong since API 28.**
- **When (PROVEN):** `ActivityManager.isBackgroundRestricted()` arrived in API 28 (`api-versions.xml`: `isBackgroundRestricted()Z since="28"` in `android/app/ActivityManager`).
- **What it reads (AOSP):** the `RUN_ANY_IN_BACKGROUND` app-op the reporter set with adb: `checkOpNoThrow(OP_RUN_ANY_IN_BACKGROUND, uid, packageName) != MODE_ALLOWED` (`ActivityManagerService.java:7221-7225`). Nothing in it reads the app's foreground state.
- **What it means (Android's reference):** the user has restricted the app's background activity. For such an app, jobs and alarms do not run, at a minimum, unless one of its activities is in the foreground.
- **What the user sets (MEASURED, on the emulator only):** the app's battery setting sets that app-op. On Lab1's emulator (Android 16), Settings' **Allow background usage** switch off, which is Restricted, read the app-op `ignore` and `status()` 1; back on, `allow` and 2 (Log, 2026-12-14, "Manual: the Settings path, read as 2, 1, 2"). A physical device and the OEMs' own settings are NOT CHECKED.

**What Android does with the app's jobs and alarms while it is restricted.**
- **REPORTED (#583):** restricted, backgrounded and uid-idle, job 999 lacks `BACKGROUND_NOT_RESTRICTED` and reads `readyNotRestrictedInBg: false`; the history shows `STOP-P … FetchJobService constraints`. JobScheduler still lists the job.
- **AOSP:**
  - A job runs only when it is ready, and readiness needs the not-restricted-in-background constraint: `return mReadyNotDozing && mReadyNotRestrictedInBg && …` (`JobStatus.java:2487`). That covers every job of the app: the periodic fetch, a custom task's one-shot, and one a forced run asks for (Test plan).
  - The restriction holds only while the app's uid is not active. `areJobsRestricted()` and `areAlarmsRestricted()` both begin `if (isUidActive(uid)) return false` (`AppStateTrackerImpl.java:1169-1173`, `:1126-1129`).
  - It holds only under AOSP's defaults:
    - The app must not be on the power-save allowlist, nor, for jobs, temp-exempt (`AppStateTrackerImpl.java:1132-1134`, `:1176-1179`).
    - The DeviceConfig flag `activity_manager/bg_auto_restricted_bucket_on_bg_restricted` must be false, its default (`AppRestrictionController.java:1092-1093`, `:1162`, `:1293-1296`). With it on, the app-op holds nothing itself (`AppStateTrackerImpl.java:1135-1139`, `:1180-1186`; `BackgroundJobsController.java:354-356`), and the app is moved to the RESTRICTED standby bucket instead (`AppRestrictionController.java:2190-2192`).
    - #583's `readyNotRestrictedInBg: false` fits the flag being off on the reporter's device (INFERRED).
  - A restricted app's alarm that comes due is deferred, "Deferring alarm … due to user forced app standby" (`AlarmManagerService.java:4191`), and listed under "Pending user blocked background alarms:" (`:3190`).
- **PROVEN:** the SDK schedules the same way under either setting. `configure()` → `start()` → `registerTask()` → `BGTask.schedule()` read no status (`BackgroundFetch.java:83-101`, `:128-137`, `:246-262`; `BGTask.java:133-198`).
- **When the restriction lifts:** the app-op change re-evaluates the app's jobs and unblocks its alarms at once (`AppStateTrackerImpl.java:272-278`, AOSP). That a held job then runs, and a deferred alarm is delivered, is INFERRED; the lab's lift measures it.

**The bridges (PROVEN).**
- **React Native and Capacitor:** their Android `configure()` answers the constant without asking the SDK.
  - React Native: `promise.resolve(BackgroundFetch.STATUS_AVAILABLE)` (`RNBackgroundFetchModule.java:51`; the same at 4.4.2).
  - Capacitor: `result.put("status", BackgroundFetch.STATUS_AVAILABLE)` (`BackgroundFetchPlugin.java:94`).
  - Their `start()` and `status()` do ask the SDK: React Native `RNBackgroundFetchModule.java:65` and `:81`, Capacitor `BackgroundFetchPlugin.java:108` and `:147`.
- **Flutter** asks the SDK in all three (`BackgroundFetchModule.java:205`, `:211`, `:224`).
- **Cordova** asks the SDK for `start` and `status` (`CDVBackgroundFetch.java:84`, `:45`). Its JS `configure()` resolves or rejects on a separate `status` call (`src/typescript/index.ts:91-99`); `www/index.js:56-65`, the file Cordova loads, matches.

**Not fixed anywhere (PROVEN).**
- `git log --all -S'isBackgroundRestricted'` is empty in all six submodules and in fetch-forge.
- No commit on any ref touches `android/tsbackgroundfetch/src` after `351ba84`.

## Proposed fix

**Under D1 (a), D2 (a) and D3 (a):**
- **Native, `…/tsbackgroundfetch/BackgroundFetch.java`:**
  - Add `STATUS_RESTRICTED = 0` and `STATUS_DENIED = 1` beside `STATUS_AVAILABLE` (`:34`), with the JS and Dart values.
  - `status()` (`:213-217`) answers `STATUS_DENIED` on `Build.VERSION.SDK_INT >= P` when the application context's `ActivityManager.isBackgroundRestricted()` is true, and `STATUS_AVAILABLE` otherwise. The version guard is needed because minSdk is 19 (`tsbackgroundfetch/build.gradle:196`); compileSdk is 34 (`android/build.gradle:5`).
  - The comment at `:213-214` is replaced, with `// (WO-015)` at the change.
  - Nothing else in the SDK changes. Scheduling stays as it is (Not an acceptable shortcut).
  - The native example app's comment "Android has no per-app background-refresh switch — status() is always AVAILABLE." (`example/android/app/src/main/java/com/transistorsoft/backgroundfetch/example/MainActivity.kt:99`, `916231c`) is corrected too.
- **Bridges.** React Native's `RNBackgroundFetchModule.configure()` (`:51`) and Capacitor's `BackgroundFetchPlugin.configure()` (`:94`) answer `adapter.status()`, as Flutter's does, each with `// (WO-015)`. No Flutter, Cordova or iOS code change.
- **Docs.** Written only once the lab tier is MEASURED (D5).
  - They say what Android answers: `STATUS_DENIED` when the user has restricted the app's background activity (Android 9+), and `STATUS_RESTRICTED` never.
  - They say what that means for events, in the measured words.
  - **The types:** `src/BackgroundFetch.ts:52-57`, `:227-247`; `src/types.ts:7`.
  - **docforge:**
    - `db/BackgroundFetch.status.yaml:9`, and its Kotlin example (`:52-57`), which gets a `STATUS_DENIED` branch, not only a new comment at `:53`.
    - `db/BackgroundFetchStatus.STATUS_DENIED.yaml:4`.
    - `kotlin:` signatures for `BackgroundFetchStatus.STATUS_DENIED.yaml` and `STATUS_RESTRICTED.yaml` (`BackgroundFetch.STATUS_DENIED`, `BackgroundFetch.STATUS_RESTRICTED`), as `STATUS_AVAILABLE.yaml:9` has. The Android page shows only entries that have one (`scripts/generate_mkdocs.py:282-284`).
  - **Flutter's Dart doc:** `lib/background_fetch.dart:399`, `:534-541`.
  - **Capacitor's JSDoc:** `src/index.ts:100` and `status()`'s doc (`:368-390`).
  - **Cordova's README:** the `status` row's NOTE (`README.md:449`) gives Android's real answer. The `configure` row (`:443`) can say that `configure()` rejects on Android for a restricted app. That rejection is Cordova's existing JS check (`src/typescript/index.ts:91-97`), which the native change reaches on Android.
  - **The lab's prose:** `labs/harness/scenarios/api-smoke.yaml:17-19` ("Android's SDK answers STATUS_AVAILABLE always") and `:72-73` ("status/start answer 2 on Android whatever happens"), prose only, as WO-013 corrected api-smoke's (`WO-013-stop-no-arg-scope.md:228`).
- **CHANGELOGs.** Every submodule this order changes gets a line carrying `(WO-015)` under `## Unreleased` at the top of its CHANGELOG.
  - Only Flutter's has that heading today (WO-014's line). The others get a new one:
    - native's `CHANGELOG-Android.md` (`916231c`), whose top heading is `## 4.1.0` (4.1.1 has no entry);
    - React Native's master, `## 4.5.1`;
    - Capacitor's, `## [8.2.0]`;
    - Cordova's, `## [7.4.0]`;
    - types', `## 1.0.1`.
  - **Native:** `./forge publish native android --bump patch` (D4 a: 4.1.2) or `--bump minor` (D4 b: 4.2.0) stamps `## Unreleased` as `## <version> &mdash; <date>`. Without that heading it stamps nothing (`scripts/publish-android.sh:295-313`).
  - **npm packages:** `./forge release <pkg> prepare` needs entries under `## Unreleased` (CLAUDE.md, "npm package releases").
  - **Native's branch** is cut from native master, `916231c`, whose `android/tsbackgroundfetch/src` is `351ba84`'s tree (`0d8f7f84`).
  - **React Native's branch** is cut from `origin/master` (`ed5e6c9`), not from fetch-forge's pointer `83ee524`, where `## Unreleased` still holds #584's line, released in 4.5.1.
  - **The native line** names what changes, without a plugin release, in each plugin that takes it (D4's reach). For example:

  > * [Changed] `status()` answers `STATUS_DENIED` (1) when the user has restricted the app's background activity (Android 9+, `ActivityManager.isBackgroundRestricted()`); it answered `STATUS_AVAILABLE` (2) unconditionally. Apps on the plugins' `4.1.+` default get this without a plugin release (React Native 4.4.1+, Capacitor 8.1.1+, Flutter 1.6.1+, Cordova 7.3.0+), and older releases that depend on `+` may too. In those apps, Cordova's `configure()` now rejects with that status, as it already does on iOS. (WO-015)

**Decisions:**

| | Decision | Options | Recommendation |
|---|---|---|---|
| D1 | What Android answers for a restricted app | (a) `STATUS_DENIED`. (b) `STATUS_RESTRICTED`. (c) No code change: document that Android always answers `STATUS_AVAILABLE`, status `wont-fix`. | (a). The types' DENIED means the user turned off this app's background activity, and their RESTRICTED a state the user cannot change. Android's restriction is the user's, and the user can lift it. #583 asks for DENIED. |
| D2 | Which Android states count | (a) `isBackgroundRestricted()` only. (b) Also the system-wide Battery Saver (`PowerManager.isPowerSaveMode()`, API 21). (c) Also the RESTRICTED standby bucket, which the system assigns (`UsageStatsManager.getAppStandbyBucket()`, API 28; `STANDBY_BUCKET_RESTRICTED`, API 30). | (a). (b) is transient and system-wide, and what it does to this app's jobs is NOT CHECKED. (c) is the system's choice, not the user's, unless `bg_auto_restricted_bucket_on_bg_restricted` is on, when the user's restriction puts the app there (Diagnosis). It slows jobs down rather than holding them (INFERRED). Either can get its own order. |
| D3 | `configure()` and `start()` on Android when the status is DENIED | (a) Resolve with it: React Native's and Capacitor's `configure()` answer `adapter.status()`; `start()` already does on all four. (b) Reject or throw, as all four iOS halves do. (c) Keep the two constants; only `status()` and `start()` change, through native. | (a). Under (b), a restricted user's `await configure()` throws in Android apps that never saw that, while the job is still scheduled. Cordova's JS `configure()` rejects any non-AVAILABLE status on both OSes. So under every option, Cordova Android's `configure()` starts rejecting for restricted apps. |
| D4 | The native release | (a) tsbackgroundfetch 4.1.2. Each plugin release whose default pin is `4.1.+` takes it the next time the app resolves its dependencies, with no plugin release, the reporter's 4.4.2 included. The pins: React Native `android/build.gradle:46`, Flutter `:41`, Capacitor `:58`, Cordova `src/android/build.gradle:6`. (b) 4.2.0, with each plugin's next release bumping its pin. | (a), because it reaches the reporter and every app on a `4.1.+` pin (D4's reach, below). The cost: behaviour changes in apps that upgrade nothing, Cordova's `configure()` rejection included. (b) is opt-in for the `4.0.+` and `4.1.+` pins, which get nothing until a plugin release bumps them; a bare `+` would likely take 4.2.0 as readily (NOT CHECKED). Your call. |
| D5 | Order of work | (a) WO-002 builds the lab tier and sweeps all four bridges at the current pins before the fix. The no-fire, held and after-lift assertions are Android's, so they should be green now; `status`, `configureStatus` and Cordova's `configureOutcome` should be red. (b) Build the lab tier on the fix branch only. | (a). It measures the claim that the docs and the reply rest on before anything ships, independently of the fix. |
| D6 | How the lab tier causes events | (a) In the suite: one-shot tasks on their natural schedule, on the JobScheduler and AlarmManager paths, and the lab's forced run of the periodic job (`job:`, `run -f`), which the restriction holds too (AOSP). (b) Also a soak: the periodic fetch on its natural 15-minute schedule, restricted, then lifted. | (a) in the suite. (b) once, recorded, before the docs' claim lands: a periodic job's natural timing on the lab image is NOT CHECKED, so a soak is long, and its control may be slow. |

**Decided** by Chris, 2026-12-14 ("Approve as written"): D1–D6 as recommended. So D4 is (a), tsbackgroundfetch 4.1.2, and D6 is (a) in the suite and (b) once.

**D4's reach** (PROVEN: each plugin's `android/build.gradle` at its release tag or commit; Cordova's `src/android/build.gradle`):
- **`4.1.+`, so 4.1.2 arrives the next time the app resolves its dependencies:** React Native 4.4.1+ (`e1ccc7b`), Capacitor 8.1.1+ (`867341c`) and Flutter 1.6.1+ (`708b326`), unless the app sets `backgroundFetchVersion`; and Cordova 7.3.0+ (`09c93d8`), which has no override. The reporter's 4.4.2 is one.
- **Nothing arrives:**
  - `4.0.+`: React Native 4.4.0 (`cd4fc41`), Capacitor 8.0.0–8.1.0 (tag `8.0.0`, `539b814`, `a86bccb`), Flutter 1.5.0–1.6.0 (`b4ec1e0`, tag `1.5.1`, `1adeabc`);
  - React Native 4.2.9's `1.0.4`;
  - the AARs bundled in React Native 2.7.0–3.0.6 and in Flutter 0.5.6.
- **A bare `version: '+'`:** React Native 2.4.2–2.6.0 and 3.1.0–4.2.8, Capacitor through 7.1.0, Flutter 0.6.0–1.4.0 (`c57de0b`), Cordova before 7.3.0.
  - Gradle takes the newest version the build's repositories offer.
  - Some of these declare `mavenCentral()` beside the plugin's `./libs` (React Native 4.2.8 `:34-36`, Capacitor 7.1.0 `:58-60`, Flutter 1.4.0 `:17-19`). Others declare only `./libs` (React Native 3.1.0, Flutter 0.6.0).
  - Whether these apps take 4.1.2, or 4.2.0 under (b), and whether those bridges still build against 4.x, is NOT CHECKED.
- Older releases were not looked at.

## Scope check

- **Native callers of `status()`:** none in `src/main` (`git grep`, `351ba84`). Only the test calls it (`TSBackgroundFetchTest.java:606`).
- **What each plugin answers for a restricted app** after the native release alone (D4 a), and after this order. INFERRED from source. Nothing answers differently for an unrestricted app.

  | Plugin (Android) | `status()` | `start()` | `configure()` |
  |---|---|---|---|
  | React Native | 1 (`:81`) | 1 (`:65`) | 2 until the plugin change (`:51`), then 1 |
  | Capacitor | 1 (`:147`) | 1 (`:108`) | 2 until the plugin change (`:94`), then 1 |
  | Flutter | 1 (`:224`) | 1 (`:211`) | 1 (`:205`) |
  | Cordova | 1 (`:45`) | 1 (`:84`) | **rejects with 1** (`index.ts:91-97`) |

- **Who sees a change without choosing it (D4 a):** every app on a `4.1.+` pin, and likely those on a bare `+` (D4's reach; NOT CHECKED), for its users who have restricted it.
  - Code that tests `status() === STATUS_AVAILABLE` now takes its other branch, which is the point.
  - Cordova code that `await`s `configure()` without a catch gets a rejection on Android for those users, as it already does on iOS (INFERRED). Its events still arrive: the JS registers the callback before it asks for the status (`src/typescript/index.ts:98-99`).
- **Scheduling is unchanged.** `configure()`, `start()`, `registerTask()` and `BGTask.schedule()` read no status (`BackgroundFetch.java:83-101`, `:128-137`, `:246-262`; `BGTask.java:133-198`). The job is scheduled for a restricted app as before, and a new unit test pins that.
- **Other callers, NOT CHECKED:**
  - Apps that call tsbackgroundfetch directly get 1 from `status()`; who they are is NOT CHECKED.
  - Whether bg-forge's Android sources use tsbackgroundfetch is NOT CHECKED beyond WO-007's grep (`WO-013-stop-no-arg-scope.md:146`).
- **The lab:**
  - api-smoke and api-smoke-ios assert `status` and `start` as a number in [0, 1, 2] (`api-smoke.yaml:106-109`, `api-smoke-ios.yaml:86-89`), which admits 1. The others assert `status` as `outcome: resolved`. None sets a restriction today.
  - api-smoke's description states the old answer (`:17-19`, `:72-73`); it is corrected on the fix (Proposed fix).
  - A restriction left set would hold the next scenarios' jobs, so the tier restores it at points that always run (Test plan).
- **Left as is:** Flutter's Android comment "the status this used to answer (always STATUS_AVAILABLE on Android)" (`BackgroundFetchModule.java:217-218`, WO-011). It describes what `stop()` answered before WO-011, which stays true.
- **Unchanged:** iOS, native and bridges; the JS; the TypeScript signatures; Flutter's and Cordova's code.

## Platform parity

- **Android native:** affected, PROVEN (`BackgroundFetch.java:213-217`, `351ba84`).
- **iOS native:** not affected. `-status:` answers `[[UIApplication sharedApplication] backgroundRefreshStatus]` (`ios/…/TSBackgroundFetch.m:244-247`, `916231c`), so Background App Refresh off already reads `STATUS_DENIED`.
- **Android bridges:** React Native's and Capacitor's `configure()` answer a constant (Diagnosis). Flutter and Cordova pass the SDK's answer through.
- **iOS bridges: the reject split that D3 keeps.** All four answer the real status from `status()`, and reject or throw from `configure()` and `start()` when it is not AVAILABLE:

  | Bridge | `configure()` | `start()` | `status()` |
  |---|---|---|---|
  | React Native, `ios/RNBackgroundFetch/RNBackgroundFetch.mm` | `:56-58` | `:70-82` | `:141-146` |
  | Capacitor, `ios/Sources/BackgroundFetchPlugin/BackgroundFetchPlugin.swift` | `:60-64` | `:73-83` | `:131-133` |
  | Flutter, `ios/background_fetch/Sources/background_fetch/BackgroundFetchPlugin.m` | `:100-104` | `:113-126` | `:144-146` |
  | Cordova, `src/ios/CDVBackgroundFetch.m` | native only logs (`:67-69`); the JS rejects (`index.ts:91-97`) | `:77-89` | `:148-151` |

  Under D3 (a), Android resolves 1 where iOS rejects. The exception is Cordova's `configure()`, which rejects on both.
- **The no-fire proof:** on Android, in this order's lab tier.
  - On iOS, whether a device withholds BGAppRefresh tasks while Background App Refresh is off is NOT CHECKED.
  - The Simulator cannot show it: BGTaskScheduler is unavailable there (`WO-002-background-fetch-labkit.md:100`). Out of scope.

## Test plan

**Requirement (Chris, 2026-12-14): tests that prove fetch events don't fire for a background-restricted app.** There are two tiers:
- The unit tier proves the SDK's mapping. It cannot prove that Android holds the events.
- The lab tier proves that Android holds them.

**Unit: native, Robolectric 4.14.1.** `TSBackgroundFetchTest.java` runs at `@Config(sdk = 33)` (`:21`). `testStatusAlwaysReturnsAvailable` (`:603-607`) is replaced by four tests:
- **`testWO015StatusAvailableWhenNotRestricted`:** 2.
- **`testWO015StatusDeniedWhenBackgroundRestricted`:** after `shadowOf(activityManager).setBackgroundRestricted(true)`, 1. `setBackgroundRestricted` is in 4.12.2's jar, and at `robolectric-4.14.1` it is `ShadowActivityManager.java:379` (the checking agent's read).
- **`testWO015StatusAvailableBeforeApi28`:** at `@Config(sdk = 27)`, 2. This tests the API guard. Whether 4.14.1 runs sdk 27 here is NOT CHECKED.
- **`testWO015ConfigureSchedulesWhileRestricted`:** restricted, then `configure()`. The shadow `JobScheduler` holds job 999, so the fix does not stop scheduling.

**What the unit tier cannot show.** Robolectric's `ShadowJobScheduler` keeps the jobs it is given (`getAllPendingJobs`, `getPendingJob`, `failOnJob`), and no string in its implementation names a restriction, a readiness or a constraint. That was read in 4.12.2's jar, the only one in this Mac's Gradle cache; the build's 4.14.1 is NOT CHECKED. That it never runs a job is INFERRED. So a unit test of "no event while restricted" would pass whatever the SDK did. Run the tier with `./forge verify android` (`:tsbackgroundfetch:testReleaseUnitTest`, `forge:619`).

**Lab: what WO-002 must build first (D5).** The scenarios are the lab's; their descriptions name WO-015, as `stop-scope`'s name WO-013 (`WO-013-stop-no-arg-scope.md:161`).

**What the probes do (AOSP).**
- **`run -f`, the lab's `job:` (`fetch_pack.py:316`), is held by the restriction.**
  - It sets a full override (`JobSchedulerService.java:5449-5450`), which makes `isConstraintsSatisfied()` true (`JobStatus.java:2515-2519`).
  - The command then queues only jobs that are ready (`JobSchedulerService.java:5499-5500`), and readiness still needs the background restriction lifted (`JobStatus.java:2487`).
  - So, restricted with the uid idle, it answers `Running job [FORCED]` (`JobSchedulerShellCommand.java:237-241`) and the job does not run. The pack scores any `Running job` as present (`fetch_pack.py:320-321`), so the answer is not evidence; the hold is read from JobScheduler's side.
  - The override outlives the hold: the command resets it only where it refuses (`JobSchedulerService.java:5473-5474`, `:5495-5496`). That the held run then runs at the lift is INFERRED.
- **`run -s` is not used.** It overrides nothing but sorting (`:5450`), so it refuses a job whose timing delay is not yet met.
  - Job 999 is periodic with flex equal to its period (`BGTask.java:151`). JobScheduler runs it at once at `configure()`, the run the SDK drops (MEASURED, `events-initial-ignored.yaml:3-12`). Its next window opens about 15 minutes later (`JobSchedulerService.java:3150-3212`).
  - The restriction is an implicit constraint (`JobStatus.java:127`), outside the ones `-s` checks (`:2491-2495`).
  - So `-s` would refuse job 999 on timing in every step, and never because of the restriction.
- **The uid.** The restriction holds only while the uid is not active (`AppStateTrackerImpl.java:1169-1173`).
  - After Home the uid stays active until it is idled.
  - `am make-uid-idle` idles it only once its process state has gone background (`ActivityManagerService.java:15587`), and tells the shell nothing either way.
  - Left alone, the uid idles about 60 s after it went background (`ActivityManagerConstants.java:253`; `OomAdjuster.java:3983-4010`, the review's read).
  - **A killed app's uid is gone, not idle.** When its last process dies, AMS reports the uid gone and idle and drops it from its active uids (`ProcessList.java:3487-3495`, `ActivityManagerService.java:15359-15363`), and AppStateTrackerImpl drops it from its own (`AppStateTrackerImpl.java:999-1012`). `am make-uid-idle` walks only active uids (`ActivityManagerService.java:15584-15597`), so after a kill it does nothing.
- **What else must hold (AOSP).**
  - The hold's own conditions: the flag `bg_auto_restricted_bucket_on_bg_restricted` off, and the app not allowlisted (Diagnosis). Otherwise nothing is held, and the restricted steps go red for a reason that is not the restriction.
  - `activity_manager/kill_bg_restricted_cached_idle` off, its default (`ActivityManagerConstants.java:147`, `:255`, `:1875-1879`). With it on, a restricted app is killed once it is cached and its uid idle (`ProcessList.java:5597-5613`, called from `ActivityManagerService.java:15355-15357`). A step with `stopOnTerminate: true` would then lose its after-lift delivery to that kill, not to the restriction.
  - Piece 1 reads all three before each restricted step.

**What the lab cannot do today (PROVEN):**
- Nothing sets a restriction.
- Android has no `background` action; `background` is iOS's (`fetch_pack.py:567-568`).
- Nothing reads the value `configure()` resolves. `configureOutcome` reads only the outcome (`fetch_pack.py:1032-1049`), though every driver logs `status=<n>` (for example `labs/platforms/react-native/app/index.js:185`).
- `jobStops` keeps the history rows from the step's launch (`fetch_pack.py:1084-1122`). So job 999's run at `configure()`, made in the foreground and dropped by the SDK, is always there: `999:onStartJob_returned_false=1` (`events-initial-ignored.yaml:59`, `headless-kill.yaml:81`, `events-timeout-sdk.yaml:63`). It cannot show "no run while backgrounded".
- `jobIds` and `jobStops` read the one `dumpsys jobscheduler` taken at the step's end (`fetch_pack.py:539-552`; `run.py:610-622`), after any lift.

**Six new pieces, in `fetch_pack.py`.** That file is fetch-owned; the vendored files are not edited here (`labs/VENDORED.md:3-5`).
1. **A step key, `backgroundRestricted: true` (Android), with restores that always run.**
   - **The precedent and the seam:** `locationAccuracy`.
     - It is a step key (`labkit.py:65-76`). `run.set_accuracy` sets it and reads it back before every Android launch, and refuses the step when it does not take (`run.py:334-377`, called at `:745`).
     - The pack adds `backgroundRestricted` to `STEP_KEYS` in `register()`, as it extends `EARLY_METRICS` (`fetch_pack.py:481-484`).
     - It wraps `run.set_accuracy` under `@patches("run")`, as it rebinds `run.assert_native` (`:1332-1347`), with a `seam()` entry.
   - **Before every Android launch, restricted or not,** it sets `RUN_ANY_IN_BACKGROUND` with `cmd appops set`: `ignore` for this key, `allow` otherwise.
     - Because this comes before launch, the step's `status()` and `configure()` run under it.
     - It is the guaranteed restore: it repairs a restriction left by any earlier step, an aborted run's included.
   - **The read-back:** `cmd appops get <pkg> RUN_ANY_IN_BACKGROUND`, polled for 2 s as `_switch` polls (`backends.py:306-325`), but parsed in the pack. `_switch` passes only when the whole output equals the wanted value, and this command never prints a bare mode.
     - `ignore` is a line starting `RUN_ANY_IN_BACKGROUND: ignore`, which may carry `; time=…` suffixes (`AppOpsService.java:5910-5924`).
     - `allow` is `RUN_ANY_IN_BACKGROUND: allow…`, or `No operations.` with `Default mode: allow`: an op set back to its default is pruned (`:2311-2316`, `:5893-5899`).
     - Anything else, a `Uid mode:` line included (`:5904-5906`), refuses the step.
   - **The preconditions, read before each `backgroundRestricted: true` launch and recorded with the step:**
     - `device_config get activity_manager bg_auto_restricted_bucket_on_bg_restricted` and `… kill_bg_restricted_cached_idle` read `false` or `null`;
     - `dumpsys deviceidle whitelist` does not list the app.

     Otherwise the step is refused (What the probes do).
   - **Best-effort restores:**
     - `allow` after the step's capture;
     - `allow` in run.py's run-level `finally` (`run.py:1464-1473`), through a pack wrap of `Adb.terminate` or `Adb.close` that remembers the package.
   - **Not a restore point: the step's own `finally`** (`run.py:1331`). Its `try` opens after the capture (`:1313`). A SIGKILLed run is repaired only by the next step's pre-launch set.
2. **An Android `background` action, with a read-back.**
   - The sequence: `input keyevent KEYCODE_HOME`; wait until the uid's process state is background; `am make-uid-idle <pkg>`; then read back that the uid is idle.
   - The read: the app's uid under `dumpsys activity processes`' `UID states:` carries ` idle` (`ProcessList.java:4552-4554`, `UidRecord.java:496-497`), or logcat has `Idling uid … from package <pkg>` (`ActivityManagerService.java:15597`). Calibrate which.
   - The mark carries the read-back. A step whose read-back fails is refused, not scored.
   - **The headless steps' `kill` gets its own read-back:** the uid gone from `UID states:`, polled for 2 s, or the events log's `am_uid_stopped` (`ProcessList.java:3494`). A uid still listed refuses the step. `make-uid-idle` is never sent after a kill (What the probes do).
3. **An action, `backgroundRestricted: false`: the lift, mid-step.**
   - Just before it lifts, it reads `dumpsys jobscheduler <pkg>` and `dumpsys alarm`. Its mark carries what Android held, in the shape of `force_stop`'s `held=` (`fetch_pack.py:337-357`):
     - **The app's jobs held while due.** These are the jobs whose `Satisfied constraints:` lack `BACKGROUND_NOT_RESTRICTED`, so they read `readyNotRestrictedInBg: false`, and that are due.
       - A job is due when its `Run time: earliest=` is not in the future at the read: `none`, `0` or negative (`JobStatus.java:3136-3142`, printed relative to the dump by `:2615-2621`).
       - A job is also due when this step's own `job:` forced it, as that action's mark says. The mark only names the forced job; it is never evidence that the job ran.
     - The app's alarms under "Pending user blocked background alarms:" (`AlarmManagerService.java:3190`).
     - The app's `Job history:` rows from the same read (`JobPackageTracker.java:588`), each placed on the host clock from the read's host time, as `jobStops` places the end-of-step dump's rows (piece 5).
   - **"Due" is not read from the `TIMING_DELAY` bit:**
     - A forced run's override never shows in the dump: `overrideState` is used only at `JobStatus.java:488`, `:2516` and `:2522`.
     - Job 999's next window is about 15 minutes out, so its bit stays clear through the step.
     - For a restricted job the bit can lag. TimeController arms no delay alarm for a job its delay would not make ready, and skips such a job when it re-arms (`TimeController.java:119-124`, `:297-301`).
   - **Then it lifts:**
     - Just before `cmd appops set … allow`, it writes a device mark, `point=lift-begin` (piece 6).
     - It lifts, with piece 1's read-back.
     - A metric reads the mark's held jobs and alarms, as actionsDone reads action marks.
   - The `dumpsys` lines' format on the lab image is NOT CHECKED.
4. **A metric, `configureStatus`:** the `status=` of the driver's `configure … outcome=ok` line; `-` when `configure()` rejected.
5. **A metric of JobScheduler's history between the marks.** It counts the START and STOP rows that the lift's mark carries (piece 3) and that are later than the `background` (or `kill`) mark's `done_ms`. run_host takes `done_ms` after the handler returns, so after the read-back (`run.py:597-600`).
   - **The upper bound is the lift's read, made before its set,** so no row from after the lift can be among them.
     - The lift's mark, or its `done_ms`, would not do: the set re-evaluates the app's jobs at once (`AppStateTrackerImpl.java:272-278`), and run_host writes the mark only after the handler returns.
     - So a released job's START row comes before the mark.
   - **`-` only when the read still holds an older row of the app's.** Without one, the metric answers `unread`, never `-`.
     - The history is one ring of 100 events for the whole device, filtered by app only when dumped (`JobPackageTracker.java:43`, `:54-60`, `:594`). A busy device can evict the app's rows.
     - Each step should hold an older row: job 999's run at `configure()`, made in the foreground (`999:onStartJob_returned_false`; MEASURED in unrestricted steps).
   - `-` means JobScheduler started none of the app's jobs while it was backgrounded and restricted.
   - The same ring makes `jobStops`'s premise, "the history spans the device's life" (`fetch_pack.py:1091`), wrong. WO-002 corrects that docstring.
6. **A metric of deliveries split at the lift.** Each delivery line is placed before or after the lift's `point=lift-begin` mark by its device stamp: the driver's `app=event=`, the SDK's `event received:`, and `point=headless`. The metric gives the count before the mark, and the latency of the first delivery after it.
   - **The precedent:** run_host writes `point=move-begin` before a move, and labkit times deliveries from it (`run.py:579`; `_delivered_after`, `labkit.py:3305`).
   - **Nothing else can split them.** driverEvents, fetchTally, fetchReceived and headlessEvents.fetch count the whole step (`fetch_pack.py:1141-1146`, `:1001-1005`; `labkit.py:3602-3604`). The events' `none_after` and `min_after` take no action as their anchor (`labkit.py:153-156`).

**`restricted-android`: Android, all four bridges.**
- Each step makes one `configure()` (the `events:` declaration), with `stopOnTerminate: true` unless stated.
- Delivery over the whole step is read from driverEvents, fetchTally, fetchReceived and headlessEvents.fetch. Before and after the lift, it is read from piece 6.
- `job: 999` is the lab's existing forced run.
- D is the one-shot's delay. It must come due after the `background` read-back (calibrated).
- Each restricted step lifts only once its cause is certainly due. After the lift, delivery is bounded by a calibrated few seconds, not left open.

| Step | Setup | Cause | Expect |
|---|---|---|---|
| `control` | `background` | a one-shot task, `delay: D` (JobScheduler); then `job: 999` | both delivered; `status` 2 |
| `control-alarm` | `background` | a one-shot task, `forceAlarmManager: true`, `delay: 60000` | delivered by 105 s after scheduling, plus a margin (the inexact window, 75% of the delay: `AlarmManagerService.java:1353`) |
| `control-headless` | `stopOnTerminate: false`, `enableHeadless: true`; `kill` (`labkit.py:1779`) | `job: 999` | headlessEvents.fetch 1 |
| `restricted-task` | `backgroundRestricted`; `background` | as `control`'s one-shot; the lift after D plus a margin | nothing before the lift, and no history row between the marks; the lift's held read names the task's job; delivered within the bound after the lift; at the step's end, its job gone from jobIds |
| `restricted-alarm` | `backgroundRestricted`; `background` | as `control-alarm`; the lift after 105 s plus a margin | nothing before the lift; the lift's held read lists the alarm; delivered within the bound after the lift |
| `restricted-periodic` | `backgroundRestricted`; `background` | `job: 999`; then the lift | nothing before the lift, and no history row between the marks; the lift's held read names job 999; whether the held forced run then delivers is recorded until measured |
| `restricted-headless` | `backgroundRestricted`; as `control-headless` | `job: 999`; then the lift | no headless delivery before the lift, and no history row between the marks; the lift's held read names job 999; what the lift brings is recorded until measured |
| `restricted-foreground` | `backgroundRestricted`; the app on screen | as `control` | both delivered, because an active uid is not restricted (`AppStateTrackerImpl.java:1171-1173`); `status` 1 |

- **Every restricted step also expects:**
  - **`status` 1:** red at the current pins (2).
  - **`configureStatus` 1** on React Native, Capacitor and Flutter.
  - **On Cordova, through `platform_expect`:** `configureOutcome: "event-arm=rejected"` and `configureStatus: "-"`.
    - Without this, the pack's implicit `configureOutcome: ok` (`fetch_pack.py:470-479`) reads Cordova's rejection red on the fix.
    - `event-arm` is the `events:` declaration's source (`fetch_selftest.py:549-550`).
    - The Cordova driver carries on after a rejection (`labs/platforms/cordova/app/www/index.html:222-224`).
- **The alarm steps.** The SDK's manifest declares `SCHEDULE_EXACT_ALARM` only up to API 33 (`android/tsbackgroundfetch/src/main/AndroidManifest.xml:5`), and no `USE_EXACT_ALARM`. So on the Android 16 lab image, `canScheduleExactAlarms()` is presumably false, and the SDK falls back to an inexact `setAndAllowWhileIdle` (`BGTask.java:182-186`; INFERRED). That is why the alarm has its own control and a lift after the whole window.
- **PREDICTED at the current pins:**
  - Green on all four bridges: the no-fire, held and after-lift assertions, because they are Android's, on an image where piece 1's preconditions hold.
  - Red:
    - `status`, on all four;
    - `configureStatus`, on React Native and Capacitor until the plugin change, and on Flutter until the native release;
    - Cordova's `configureOutcome` and `configureStatus`, until the native release.
  - On the fix, everything is green.

**Soak: `restricted-soak-android` (D6 b; recorded once, outside the SUITE).**
- The periodic fetch runs on its natural schedule (`minimumFetchInterval: 15`) through three 35-minute windows, each after a `background` read-back:
  - not restricted, the control: 1 or more deliveries;
  - restricted: 0;
  - lifted: 1 or more.
- Whether the lab image runs a backgrounded app's periodic job within one period is NOT CHECKED. If the control delivers nothing, the soak shows nothing.

**Manual checks:**
- On a Pixel image, set the app's battery setting to "Restricted" in Settings: `status()` answers 1, and `cmd appops get <pkg> RUN_ANY_IN_BACKGROUND` reads `ignore`. "Optimized" and "Unrestricted" answer 2. This shows that the Settings path sets the app-op the API reads (INFERRED until done).
- The reporter's HyperOS reading: the drafted reply asks for `cmd appops get <pkg> RUN_ANY_IN_BACKGROUND` after HyperOS's own setting is applied.

**Bridges:**
- React Native and Capacitor have no plugin tests (`WO-013-stop-no-arg-scope.md:189-190`; Capacitor's are templates), so the lab's `configureStatus` carries their `configure()` change.
- Flutter's `test/` (WO-011, `f07857e`) covers `stop()` only and is unaffected by the Dart doc edit; `flutter test` stays green.
- React Native's, Capacitor's, Cordova's and types' `scripts/preflight.sh` stay green. Flutter has none.

## Out of scope

- **OEM restrictions that apps cannot read:** Xiaomi's Autostart, HyperOS's own battery policies, Samsung's sleeping apps. Whether HyperOS's setting sets the AOSP app-op is the reporter's to measure; the drafted reply asks.
- **Battery Saver and the RESTRICTED standby bucket** (D2).
- **A fetch in progress when the restriction applies.**
  - JobScheduler stops it (#583's `STOP-P … FetchJobService constraints`, REPORTED).
  - `onStopJob` then hands the app a timeout (`FetchJobService.java:63-76` → `BGTask.onTimeout`, `BGTask.java:200-211`; the path is INFERRED).
  - It gets its own order if it matters.
- **An event or listener for a change in the restriction.**
- **iOS's no-fire proof** (Platform parity).
- **The reject split between iOS and Android**, beyond D3's choice for Android.
- **Capacitor's generated `docs/` HTML**, which predates the docs site.

## Not an acceptable shortcut

- **Reading "held" from `job:`'s answer.** `run -f` answers `Running job [FORCED]` whether or not the job then runs (AOSP, Test plan), and the pack scores any `Running job` as present (`fetch_pack.py:320-321`). Read the hold from JobScheduler's history between the marks, the lift's held read and the deliveries before the lift (piece 6).
- **Judging "due" by the `TIMING_DELAY` bit.** It never shows a forced run, and it lags for a restricted job (piece 3).
- **Bounding the history at the lift's mark.** The lift releases the held job before its mark is written (piece 5).
- **Reading `-` from a history that may have turned over.** The ring holds 100 events for the whole device (piece 5).
- **Running the tier where the preconditions fail.** With `bg_auto_restricted_bucket_on_bg_restricted` on, or the app allowlisted, nothing is held, and the red would be read as Android's answer.
- **Probing with `run -s`.** It refuses job 999 on timing in every step, and never because of the restriction (AOSP, Test plan).
- **Proving it in Robolectric.** Its JobScheduler shadow reads no restriction and, as far as read, runs no job, so a "no event" unit test passes whatever the SDK does.
- **Reading "held" from the app's logs alone.** The SDK drops runs itself (`FetchJobService.java:26-31`, `:35-51`), so a quiet app is not a held job.
- **Scoring a restricted step whose read-back did not show the uid idle after `background`, or gone after `kill`.** An active uid is not restricted (`AppStateTrackerImpl.java:1171-1173`), so its quiet step proves nothing. Refuse it. After a kill, `make-uid-idle` does nothing and an idle read never comes (piece 2).
- **Lifting before the cause is due, or leaving "delivered after the lift" unbounded.** Either way, a cause that was simply late reads as held.
- **Counting a quiet restricted step whose control did not deliver.** It proves nothing.
- **Answering `STATUS_RESTRICTED` because Android's setting is called "Restricted".** The types' RESTRICTED is a state the user cannot change (`src/BackgroundFetch.ts:45-46`).
- **Using `PowerManager.isIgnoringBatteryOptimizations()` as the signal.** It is true only for apps on the Doze allowlist ("Unrestricted"). So the default, "Optimized", would read DENIED while its jobs run. #583's allowed capture ran one; that it was "Optimized" is INFERRED.
- **Reading the app-op by name.** `OPSTR_RUN_ANY_IN_BACKGROUND` is not public API: it is absent from `api-versions.xml` through android-37.0. `isBackgroundRestricted()` is the public reading.
- **Not scheduling, or cancelling, when restricted.**
  - JobScheduler keeps the job: #583 lists job 999 while restricted. It runs the job with the app in the foreground (AOSP), and after the lift (INFERRED).
  - Skipping the job loses every fetch until the app calls `configure()` again.
  - `testWO015ConfigureSchedulesWhileRestricted` pins it.
- **Detecting OEM restrictions by reflection or vendor app-ops.** Undocumented, and they break between OS versions.
- **Rejecting `configure()` or `start()` on Android** without D3 (b).
- **Changing Cordova's JS so Android resolves.** Its check is the same on both OSes and already rejects on iOS.
- **Writing the docs' claim about events before the lab tier is MEASURED** (Chris, 2026-12-14).
- **Restoring the app-op only at the step's end.** A step refused or aborted before its capture skips that, so the restore that counts is the next launch's (Test plan).
- **Keeping `testStatusAlwaysReturnsAvailable`, renamed or not.** It states the old contract.

## Verification

- [x] D1–D6 decided: as recommended (Chris, 2026-12-14)
- [x] WO-002 built the six pieces: the `backgroundRestricted` step key, with its app-op read-back, preconditions and restores; the Android `background` action with its idle read-back, and the headless `kill`'s uid-gone read-back; the lift, with its held read, `lift-begin` mark and metric; `configureStatus`; the history between the marks; the deliveries split at the lift
- [x] Calibrated on the lab image: the idle and uid-gone read-backs; `cmd appops get`'s output; the `dumpsys jobscheduler` lines read (`Satisfied constraints:`, `Run time:`, `Job history:`) and `dumpsys alarm`'s; D, the margins and the bound after a lift
- [x] Preconditions read on Lab1 and Lab2 with each sweep, and recorded: both `activity_manager` flags `false` or `null`, and the lab apps not on `dumpsys deviceidle whitelist` (every sweep and the soak: Log, 2026-12-14)
- [x] `restricted-android` and `restricted-soak-android` descriptions name WO-015
- [x] `restricted-android` swept on all four bridges at the current pins (D5 a): no-fire, held and after-lift green; `status`, `configureStatus` and Cordova's `configureOutcome` red as predicted; sweep ids: `20261214-155159`, and `20261214-161415` on the final timing
- [x] `restricted-soak-android` recorded once (D6 b, if taken) (Flutter at FIX, Lab2: PASS, both steps)
- [x] Native: the four WO015 tests pass, and `testStatusAlwaysReturnsAvailable` is gone (`./forge verify android`)
- [x] Native example app: the status comment (`MainActivity.kt:99`, `916231c`) corrected
- [x] On the fix: `restricted-android` PASS on all four bridges in the clean sweep `20261214-192743` (label `4.1.1-WO-015-3638115`, plugins at their WO-015 commits, every run.json `dirty: no`), one device per bridge: React Native and Flutter on Lab2, Capacitor and Cordova on Lab1. Each bridge's other device ran it only from dirty plugin trees: all four in `20261214-182056` (`4.1.1-WO-015-r2-dirty`, the same AAR, `61565831…`), and React Native also in `20261214-163123` (Lab1, `4.1.1-WO-015-dirty`). The RESULT lines are quoted in the Log (2026-12-15, "Test gaps")
- [x] On the fix: the Android suite as green as before. It ran only on dirty trees: `20261214-165603` (React Native, Capacitor and Cordova, Lab1) and `20261214-183733` (Flutter, Lab1 and Lab2). Re-run clean on FIX at `712b14c`: its 15 scenarios PASS on all four bridges, sweep `20261215-155316` (Log, 2026-12-15, "FIX moves to `712b14c`")
- [x] `scripts/preflight.sh` green in React Native, Capacitor, Cordova and types, and `flutter test` in Flutter (Log, 2026-12-14)
- [x] Manual, emulator only: Lab1's Settings, Android 16. Restricted (**Allow background usage** off) read the app-op `ignore` and `status()` 1, and the reverse `allow` and 2 (Log, 2026-12-14, "Manual: the Settings path, read as 2, 1, 2"). Not read: a physical device; Optimized versus Unrestricted; OEM settings (HyperOS, Samsung). The #583 reply asks the reporter
- [x] Docs written from the MEASURED tier, Cordova's README and docforge's Kotlin signatures included; `api-smoke.yaml:17-19` and `:72-73` corrected (prose only)
- [x] `// (WO-015)` at each change; each CHANGELOG line under `## Unreleased`, carrying `(WO-015)` (code and tests; the doc text carries none: Log, 2026-12-14)
- [x] Platform parity: iOS unchanged, as cited
- [x] Native: tests (a) to (c) kill the surviving mutants D, E and H (Log, 2026-12-15, "Test gaps"): (a) restricted at `@Config(sdk = 28)` answers DENIED (D); (b) one instance follows a lift and a second restriction (H); (c) no `ActivityManager` answers AVAILABLE (E). `./forge verify android` green, and the mutant table re-run (at `712b14c`: Log, 2026-12-15, "FIX moves to `712b14c`")
- [x] `restricted-status-android` red on PRE-WO-015 (`4.1.1-master-399765c`) and green on FIX `4.1.1-master-712b14c` (sweeps `20261215-154731` and `-155052`; `20261215-155316`)
- [x] Clean on FIX at `712b14c`: `restricted-android` and the Android suite PASS (`--timeout 1500`; every run.json `dirty: no`): sweep `20261215-155316`
- [x] `restricted-settle-android` on FIX at `712b14c`: FAIL on all four in the same sweep, from WO-017's grace finish, not this order (Log, 2026-12-15, "FIX moves to `712b14c`"). Ticked when the step is re-pinned or the SDK changes (WO-019). WO-019 did both: on FIX at `ff3757b`, its merge, PASS on all four bridges in all three steps (sweep `20261216-114433`, the Android board: Log, 2026-12-16)
- [x] Before 4.1.2 ships, every `configure()` example on Cordova's pages catches the rejection, merged: the Cordova README's, docforge's `src/static/cordova/examples.md` and `db/BackgroundFetch.configure.yaml`, WO-017's README example and docforge's `android-webview-freeze.md` partial (Log, 2026-12-15, "FIX moves to `712b14c`"), and the sites left for D6 (Log, 2026-12-15, "Test gaps"): the five calls that `db/BackgroundFetch.finish.yaml`, `BackgroundFetchConfig.minimumFetchInterval.yaml`, `AbstractConfig.stopOnTerminate.yaml` (two pages) and `TaskConfig.taskId.yaml` render there. All caught: on the built site, Cordova's pages show 10 `configure()` calls, each with its catch (Log, 2026-12-16)
- [x] After 4.1.2: Central's `maven-metadata.xml` lists it; `dependencyInsight` in a `4.1.+` consumer reads `4.1.+ -> 4.1.2`; Central's AAR sha256 equals the swept label's (Log, 2026-12-17)
- [ ] #583 replied to, with the drafted reply revised to what the lab measured and to D4's reach

## Log

- 2026-12-14 — **Created (draft)** from the triage of react-native-background-fetch#583.
  - **Checked** by one Sonnet agent at medium effort, read-only, on Chris's go: 19 claims, 16 confirmed, 3 partial. Each partial was closed by hand:
    - The types' DENIED sentence is at `src/BackgroundFetch.ts:53`. The agent's note said "about 50", while its own evidence said 53.
    - Flutter's and Capacitor's `4.1.+` defaults are at `android/build.gradle:41` and `:58`.
    - `isBackgroundRestricted()` dates from API 28 (`api-versions.xml`).
  - **The agent's other notes, folded in:**
    - The behaviour is deliberate and pinned by a test, so this order is a change, not a regression fix.
    - Cordova's `configure()` can never reject on Android today.
    - Android's reference says jobs and alarms are held "unless an app activity is in the foreground", not never.
  - **Reply:** drafted for #583, not posted. Its claims about held jobs and alarms rest on #583's `dumpsys` and Android's reference, not on a lab measurement.
  - **Chris:** "we need tests to prove that fetch events won't fire on a background-restricted app." That became the lab tier (D5, D6) and the docs gate.
  - **Self-check** before the review corrected four citations: the types' tag, two iOS line ranges, and `_switch`'s line.
- 2026-12-14 — **Reviewed** (three lenses, three skeptics per finding; workflow `wf_cb6c1cbe-1c0`): 24 findings, 24 upheld 3/3. Each was re-checked against the repo, and against AOSP `android16-release` for the platform claims, before it was applied. The ones that changed the order:
  - **The lab tier was rebuilt.**
    - `run -s` cannot run job 999 in any step, and `run -f` does not get past the restriction. So the lab's forced `job:` is the probe, and its answer is not evidence.
    - The restriction holds only while the uid is idle, so `background` reads that back.
    - `jobStops` and `jobIds`, read at the step's end, could not show a hold, so the lift reads what Android held.
    - Cordova's rejection needs its own expectation, and nothing read `configure()`'s value.
    - The app-op's restore moved to before each launch, at `locationAccuracy`'s seam, which needs no bg-forge change.
  - **D4's reach:** the plugin releases with a `4.1.+` default take 4.1.2 (round 2 listed the rest).
  - **Sites the draft missed:** Cordova's README, Capacitor's `status()` doc, docforge's Kotlin signatures and example, api-smoke's prose, and the missing `## Unreleased` headings.
  - **Citations:** React Native's master is `ed5e6c9`, not `83ee524`; the native example app is cited at `916231c`.
  - **Not done:** no branch, no code, no lab change, nothing run.
- 2026-12-14 — **Reviewed again** (two lenses on what round 1 changed, three skeptics per finding; workflow `wf_b47aec02-ed1`): 14 findings, 14 upheld 3/3. Each was re-checked against the repo and AOSP `android16-release` before it was applied. The ones that changed the order:
  - **The held read** judged "due" by the `TIMING_DELAY` bit. That bit can never name a forced job 999, and it lags for a restricted job. The read now uses `Run time: earliest=`, plus the job the step's own `job:` forced.
  - **The history between the marks** had no upper bound, and the lift releases the held job before its mark is written. The rows now come from the lift's own read, made before the set. A `-` from a 100-event device-wide ring counts only when an older row of the app's survives.
  - **No piece split deliveries at the lift,** so "nothing before the lift" could not be scored. Piece 6 does that.
  - **The read-backs:**
    - A killed app's uid is gone, not idle, so `kill` reads that.
    - `cmd appops get` never prints a bare mode, so the pack parses it instead of using `_switch`.
  - **The hold's conditions:** a DeviceConfig flag and the power-save allowlist turn the hold off, and a second flag kills a restricted app when it idles. The tier reads all three before each restricted step.
  - **D4's reach** now also lists the `4.0.+`, pinned, bundled and bare `+` releases. Whether a bare `+` takes a new release is NOT CHECKED.
  - **Citations:**
    - Native's `CHANGELOG-Android.md` exists only from `a32e3a2`, so it is cited at `916231c`, and native's branch is cut there.
    - Flutter has had plugin tests since WO-011, and has no `preflight.sh`.
  - **Not done:** no branch, no code, no lab change, nothing run.
- 2026-12-14 — **approved** by Chris ("Approve as written"), with the recommended decisions (Decisions). Status `approved`. No branch yet: under D5 (a), the work starts in WO-002 with the lab tier, swept at the current pins before the fix.
- 2026-12-14 — **In progress** (status `in-progress`). Under D5 (a), the lab tier is built first, in WO-002's files (`labs/harness/fetch_pack.py`, `fetch_selftest.py`, the scenarios), on fetch-forge's branch `claude/triage-issue-583-bed664`: the lab is the parent repo's own, not a submodule's. The fix branches (`fix/WO-015-android-status-background-restricted`, in each submodule) come after the sweep at the current pins.
  - **Diagnosis re-verified** against the pinned sources: `BackgroundFetch.java:213-217` (`916231c`), `TSBackgroundFetchTest.java:603-607`, React Native's `RNBackgroundFetchModule.java:51` (`ed5e6c9`), Capacitor's `BackgroundFetchPlugin.java:94`, Flutter's `BackgroundFetchModule.java:205` and Cordova's `index.ts:90-99` read as cited.
  - **Lab set up:** `./labkit setup --os android` built the four apps at the current pins and published FIX's label `4.1.1-master-399765c`. The React Native build rewrote its app's `package-lock.json` (the staged plugin's version, 4.4.2 to 4.5.0, and the types' range); that file is not part of this order and is not committed with it.
  - **Calibrated by hand on Lab1** (`emulator-5580`, Android 16, SDK 36, `BP22.250325.006`), the device claimed, with the React Native app (`u0a297`). MEASURED:
    - `cmd appops get <pkg> RUN_ANY_IN_BACKGROUND`: `No operations.` / `Default mode: allow` on a fresh install; `RUN_ANY_IN_BACKGROUND: ignore` after `set … ignore`; `RUN_ANY_IN_BACKGROUND: allow` after `set … allow` (not pruned back to `No operations.`).
    - Both `activity_manager` flags read `null`; `dumpsys deviceidle whitelist` prints `<kind>,<package>,<uid>` lines and does not list the app.
    - `dumpsys activity processes <pkg>` prints no `UID states:`; the unfiltered dump does (0.07 s): `UID u0a297: UidRecord{918da87 u0a297 TOP  change:… procs:0 seq(…)} caps=…`. About 1 s after HOME: `LAST bg:+203ms`. Right after `am make-uid-idle`: `LAST bg:+2s676ms idle change:idle|procstate`, and logcat's `W/ActivityManager: Idling uid u0a297 from package … user -1`. The record's bare ` idle` is the read-back.
    - After `run-as <pkg> kill -9 <pid>` the uid's record is gone by the first read, 0.35 s later.
    - Restricted and idle, `cmd jobscheduler run -f <pkg> 999` answered `Running job [FORCED]` and the job did not run: job 999 read `readyNotRestrictedInBg: false`, `Satisfied constraints:` without `BACKGROUND_NOT_RESTRICTED`, the `Constraint history:` row losing it when the uid idled, `User BG restricted`, and `Run time: earliest=+14m18s325ms`: due only because it was forced. Its `Job history:` held only the run at `configure()` (`START-P` / `STOP-P … onStartJob returned false`).
    - `dumpsys alarm`: `  Pending user blocked background alarms: ` then `    none`, a blank line, `  Pending alarms per uid: [`.
    - On `cmd appops set … allow` the held forced run ran at once: `- Background Fetch event received` and the driver's `app=event=fetch` within the same second, and a new `START-P` row.
- 2026-12-14 — **The lab tier built** (WO-002's files, on fetch-forge's `claude/triage-issue-583-bed664`; uncommitted). The six pieces are in `labs/harness/fetch_pack.py`, with 38 new selftest checks (`./labkit selftest`: 244, PASS; the 16 vendored files byte-identical to bg-forge `76f6536ac`). 245 since `variants/WO-015.yaml` was added: `test_shipped` checks it. Two scenarios: `restricted-android` (the Test plan's eight steps) and `restricted-soak-android` (two steps: control 35 minutes; restricted 35, then lifted 35). Neither is in `fetch_pack.SUITE`.
  - **How each piece is wired:**
    - Piece 1 wraps `run.set_accuracy`, as planned.
    - The run-level restore wraps `Adb.close`, not `Adb.terminate`: `terminate` is also called mid-step (evict, `force_stop`).
    - The lift's read takes the forced job from the step's own `job:` mark (`said=Running_job…`).
    - The `background` action keeps validate's 0 extra seconds, so iOS's windows are unchanged.
  - **The kill read-back** applies to every Android `kill: true`, not only the restricted steps. No lab app or the SDK declares `android:process`, so a uid outlives its kill only if something is wrong.
  - `restriction.txt`, `lift-jobscheduler.txt` and `lift-alarm.txt` are raw and gitignored, like `jobscheduler.txt`. summary.txt carries what was read from them.
- 2026-12-14 — **Calibrated: `restricted-android` on React Native, Lab1** (one `./labkit run`, current pins: native label `4.1.1-master-399765c`, React Native `83ee524`). MEASURED:
  - **The one-shot runs at its delay alarm's window end, not at its delay.** Control's `delay: 20000` task ran 35.0 s after `scheduleTask` (scheduled 15:39:41.288, delivered 15:40:16.297). JobScheduler's delay alarm is a non-exact `ELAPSED_REALTIME` with `WINDOW_HEURISTIC` (`TimeController.java:390-392`), a window of 75% of the time to it (`AlarmManagerService.java:1352-1363`). The SDK's alarm (`forceAlarmManager`, `delay: 60000`) ran 105.0 s after (15:40:44.249 to 15:42:29.278), its window's end too.
  - **This moved `restricted-task`'s lift.** The first board lifted 29.2 s after `scheduleTask`, before the 35 s at which an unrestricted one-shot would have run, so its "nothing before the lift" showed nothing. The lift is now 38 s after the `background` mark (which comes 3.5 to 4.1 s after `scheduleTask`), so `lift-begin` falls 42.1 to 42.6 s after `scheduleTask`, 7.1 to 7.6 s past the 35 s (the lift reads `dumpsys` before it writes the mark). At that early lift the job ran within 24 ms: the lift re-evaluates the job, and its delay had passed (`TimeController.java:170-179`).
  - **Every restricted step read as predicted:**
    - `restricted-task`: held `-1681675378`, delivered 24 ms after `lift-begin`.
    - `restricted-alarm`: `alarms=1`, delivered 20 ms after. The lift came 114.4 s after `scheduleTask`.
    - `restricted-periodic`: held `999`; the held forced run delivered 22 ms after.
    - `restricted-headless`: held `999`; the lift started a new process and the headless task ran, 249 ms after `lift-begin` (appProcesses 2).
    - All four: nothing delivered before the lift, and historyBetweenMarks `-`.
    - `restricted-foreground`: both delivered (the uid active).
    - Every restricted step: restrictionGate `null`/`null`/not allowlisted. Red where predicted: `status#0` `want-1-got-2` and configureStatus `2`. Not predicted: the finish rows of `restricted-task` and `restricted-alarm`, the React Native timers below, since recorded as `any`.
  - **The bound after a lift** is `<2000` ms (MEASURED 20 to 24 ms, the SDK's own line). The periodic and headless deliveries were recorded, not bounded, until the review's entry bounded them too.
  - **The finish is the driver's, not the restriction's.** React Native pauses JS timers while the app is in the background, and the driver's `finish()` is a 1000 ms `setTimeout` (`labs/platforms/react-native/app/index.js:56-68`, finishDelayMs). Every backgrounded delivery went unfinished through the window: fetchFinished 0, jobFinished 0, and the one-shot's job still in jobIds. Those rows are recorded (`any`) in the backgrounded steps. `control-headless` and `restricted-foreground` finished, and assert it; `restricted-headless` finished too (headless JS runs timers), and asserts it since the review's entry. The Test plan's "at the step's end, its job gone from jobIds" is dropped for that reason.
  - **The restores:** a step with a lift is allowed again by the lift itself. `restricted-foreground`, the one without a lift, printed `[restriction] … allowed in the background again after the capture`. After the run, `cmd appops get` read `RUN_ANY_IN_BACKGROUND: allow`.
  - **The kill read-back** read `uid=gone` in about 150 ms.
- 2026-12-14 — **Native fix written, tests green; uncommitted.** On `fix/WO-015-android-status-background-restricted` in `native/background-fetch`, cut from master `916231c`.
  - **The change:**
    - `status()` answers `STATUS_DENIED` on API 28+ when the application context's `ActivityManager.isBackgroundRestricted()` is true.
    - `STATUS_RESTRICTED = 0` and `STATUS_DENIED = 1` are added.
    - The example app's comment is corrected.
    - `CHANGELOG-Android.md` gets `## Unreleased` with the two lines.
  - **The tests:** the four WO015 tests replace `testStatusAlwaysReturnsAvailable`. `./forge verify android`: 40 tests, 0 failed.
  - **Mutants** (the source restored after each):
    - Without the API guard, `testWO015StatusAvailableBeforeApi28` fails with `NoSuchMethodError: … isBackgroundRestricted()`. So Robolectric 4.14.1 does run sdk 27 here, which the Test plan left NOT CHECKED.
    - With `status()` always AVAILABLE, the DENIED and configure tests fail (`expected:<1> but was:<2>`).
  - **React Native's and Capacitor's branches** are cut too: React Native's from `origin/master` `ed5e6c9`, Capacitor's from `1e1ebbd`. They hold no change yet. React Native's submodule was put back on its pin `83ee524`: `./labkit sweep` rebuilds every app from the submodules' trees (`--build all`), and the sweep at the current pins comes first.
- 2026-12-14 — **Swept at the current pins: sweep `20261214-155159`** (`restricted-android`, four bridges, Lab1 and Lab2, 21 min).
  - **Setup:** FIX, native `4.1.1-master-399765c` (clean). Plugins at fetch-forge's pins, clean: React Native `83ee524`, Capacitor `1e1ebbd`, Flutter `25d045b`, Cordova `6394125`. The scenario as calibrated, with the alarm steps still at 60 s.
  - **Every restricted step on every bridge read as predicted:**
    - Nothing was delivered before the lift, and no history row fell between the marks.
    - The lift's read named what was held. `restricted-task`: job `-1681675378`. `restricted-periodic` and `restricted-headless`: job `999`. `restricted-alarm`: one blocked alarm, no job.
    - The held work was delivered 23 to 37 ms after `lift-begin`, or 144 to 238 ms where the lift started a headless process.
    - `restricted-foreground` delivered both.
  - **Red only where predicted:**
    - Every restricted step on every bridge: `status#0` `want-1-got-2`.
    - React Native, Capacitor and Flutter: configureStatus `2`.
    - Cordova: configureOutcome `ok` where the fix's is `rejected`, and configureStatus `2` where it is `-`.
    - Capacitor's two alarm steps (below).
  - **Every control passed,** except Capacitor's `control-alarm`.
  - **Preconditions, both devices:**
    - Both `activity_manager` flags `null`, and no lab app on the deviceidle allowlist.
    - `RUN_ANY_IN_BACKGROUND` read back `ignore` in all 20 restricted steps and `allow` in all 12 controls.
  - **Found, outside this order: Capacitor's driver misses a fetch that arrives after Android freezes the app.** MEASURED, `control-alarm` and `restricted-alarm` (the alarm due 105 s after `scheduleTask`), Capacitor only:
    - Both processes were frozen 69.5 to 69.7 s after the `background` mark, about 71 s after HOME: the app's and the WebView's sandboxed renderer (`ActivityManager: freezing <pid>`). The driver's 4 s JS tick had stopped before that: its last came 58.6 to 58.8 s after HOME, and the next never did. About 60 s is when Android stops treating a backgrounded app as the previous app. INFERRED: the 60 s previous-app timeout, then the freezer's 10 s debounce.
    - The alarm unfroze both (`sync unfroze … for 3`). Within 8 ms the SDK logged `- Background Fetch event received` and the plugin `Notifying listeners for event fetch`.
    - The driver's `configure()` callback logged nothing through the capture, 21 s later: `eventAssertions` `configure@0=never-fired`. At the SDK, everything was green: fetchReceived 1, alarmsAtLift 1, deliveredAfterLiftMs 26.
    - Cordova (also a WebView), Flutter and React Native froze the same way (Cordova's renderer too), yet took the event 4 to 17 ms after the SDK.
    - NOT CHECKED: whether Capacitor's event is delayed until the app resumes, or lost; and whether a JobScheduler fetch on Capacitor meets the same after about 70 s in the background. Its own investigation, not this order (offered as a new work order).
  - **Reversal: the alarm steps went from 60 s to 20 s.** `control-alarm` and `restricted-alarm` now schedule `delay: 20000`, as the job steps do. Their lift is 38 s after the `background` mark, as `restricted-task`'s, and their window is 50 s. So every delivery and lift in the scenario falls within 45 s of HOME, before the freezer. At 60 s the alarm steps measured the freezer on Capacitor, not the restriction. Re-swept at the pins on the new timing: the next entry.
- 2026-12-14 — **Re-swept at the current pins on the final timing: sweep `20261214-161415`** (`restricted-android`, four bridges, Lab1 and Lab2, 16 min). The D5 (a) record.
  - **Setup:** as `20261214-155159` (FIX, native `4.1.1-master-399765c`, plugins at their pins, all clean), with the alarm steps at 20 s.
  - **All 12 controls passed.**
  - **All 20 restricted steps were red only where predicted:**
    - `status#0` `want-1-got-2` and configureStatus `2`.
    - On Cordova's five, also configureOutcome `ok` (the fix's: `rejected`).
  - **Every row of the restriction itself was green, on every bridge:**
    - Nothing was delivered before the lift.
    - The held job, or the one blocked alarm, was named at the lift.
    - It was delivered 19 to 26 ms after `lift-begin`, or 161 to 238 ms where a headless process started.
  - The 20 s alarms ran 35.0 s after `scheduleTask`, their window's end. Capacitor's JS took the control alarm 6 ms after the SDK.
  - The 60 s captures of the previous sweep (`control-alarm` and `restricted-alarm`, all four bridges), which this sweep overwrote, were copied to this session's scratchpad (`/private/tmp/claude-501/s/170262286666/scratchpad/freezer-evidence-20261214-155159/`), which does not survive a reboot. Two copies are mixed: React Native's and Capacitor's `control-alarm` were copied after this sweep had begun on them. Their `after-trigger.png` and `top-activity.txt` are this sweep's, and their `summary.txt` is gone; their `logcat.txt` and `run.json` are 155159's. The previous entry's figures come from the logcats and the original summaries.
- 2026-12-14 — **The fix in the lab: label `4.1.1-WO-015-dirty`, variant `WO-015`.**
  - **The label:** published by `labs/harness/publish_native_fetch.sh` from `native/background-fetch`'s own working tree on the fix branch. Provenance: commit `916231c`, `dirty: yes`. AAR sha256 `559d10ef…` (FIX's is `74b20be4…`). `javap` shows `STATUS_RESTRICTED`, `STATUS_DENIED` and the `isBackgroundRestricted()` call in its `BackgroundFetch.status()`.
  - **The variant** (`labs/harness/variants/WO-015.yaml`):
    - It has no `native_source`, so `./labkit setup` stops on a missing label (`lab_setup.py:423-425`) instead of building unfixed code under its name.
    - The plugins are each bridge's checkout. React Native's and Capacitor's are on their fix branches with `configure()` changed. React Native's branch is `origin/master` `ed5e6c9`, not the pin `83ee524`: they differ only in CHANGELOG.md and package.json (4.5.1).
  - **Sweep `20261214-163123`** (`restricted-android`, React Native, Capacitor and Cordova, Lab1): **all PASS, 24 of 24 steps.**
    - configureStatus `1` in every restricted step on React Native and Capacitor, and `2` in every control.
    - `status#0` answered `1` (`app=ret id=status#0 … value=1`).
    - Held work was delivered 22 to 36 ms after the lift, or 148 to 245 ms where a headless process started.
    - Cordova's `configure()` rejected in each restricted step (configureOutcome `event-arm=rejected`, or `boot=rejected` where the boot configures). Its callback still took the held events after the lift: eventAssertions `ok` in `restricted-task` and `restricted-alarm`, driverEvents `fetch=1` in `restricted-periodic`, both deliveries in `restricted-foreground`.
  - **Flutter is swept after the soak** (next entries). The soak runs on Flutter at FIX, on Lab2, beside these sweeps on Lab1. One bridge's app cannot be built for two variants at once: its stamp is `<apk>.lab-stamp`, beside the shared build (`run.py:276-278`).
  - **Preflights green:** `scripts/preflight.sh` in types, React Native, Capacitor and Cordova, each on its fix branch with this order's changes. Each tree held only those changes after its preflight. Notes:
    - types and Cordova installed with `npm ci --offline`.
    - React Native commits no lockfile; it installed with `npm install --offline --no-package-lock`.
    - No package was downloaded. Each preflight reads the registry's metadata by design, to compare with the published version.
  - **Docs written from the measured tier** (reworded after the review: the review's entry):
    - types: `src/BackgroundFetch.ts` and `src/types.ts`.
    - docforge: `BackgroundFetch.status.yaml`, whose Kotlin example gets a `STATUS_DENIED` branch, and both constants' descriptions and `kotlin:` signatures.
    - Capacitor's JSDoc.
    - Cordova's README `status` note.
    - `api-smoke.yaml`'s prose.
    - Flutter's Dart doc waits for the soak, which runs on Flutter's checkout.
- 2026-12-14 — **The Android suite on the fix: sweep `20261214-165603`** (variant `WO-015`, React Native, Capacitor and Cordova, Lab1, 46 min): **PASS 42 of 42**. That is the 14 Android scenarios on each bridge; the 7 iOS scenarios read n/a.
  - The Capacitor and Cordova checkouts already held their doc edits, so this sweep ran the code as it will be committed.
  - FIX's Android suite captures were all PASS, so the suite is as green as before on these three bridges. Flutter's suite follows the soak.
- 2026-12-14 — **Manual: the Settings path, read as 2, 1, 2.** On Lab1 (`sdk_gphone64_arm64`, Android 16, SDK 36): the emulator's own Settings app, not a physical Pixel.
  - **Setup:** the React Native lab app at the WO-015 build (device APK sha256 `25e9caca…` = the local build, whose stamp is WO-015's). Lab1 was held under the lab's own device claim (`devices.claim`) for the check.
  - **The path:** Settings → Apps → Fetch RN Lab → App battery usage → **Allow background usage**. Android 15+ shows a switch there in place of the older Unrestricted / Optimized / Restricted choice; off is Restricted.
  - **The readings:** each comes from a launch with one `status` hook (the driver's own `app=ret id=status#0` line).

    | Step | App-op `RUN_ANY_IN_BACKGROUND` | `configure()` | `status()` |
    |---|---|---|---|
    | Freshly installed | default `allow` | `status=2` | `value=2` |
    | Switch off | `ignore` | `status=1` | `value=1` |
    | Switch back on | `allow` | `status=2` | `value=2` |

  - **What it shows:** the switch sets the same app-op the lab sets with `cmd appops` (MEASURED: `ignore` with the switch off), and the app was not on the power allowlist. The app-op path the tier measures is the Settings path's.
  - **Restored:** the app uninstalled, as the sweep had left Lab1, which also drops its app-op; HOME; the claim released.
  - **The harness's install record** (`installed-emulator-5580-com.transistorsoft.fetchlab.react.json`) is not stale for the next run: `Adb.install` skips only when the device's `lastUpdateTime` also matches (`backends.py:714`), and an uninstalled package has none (`_last_update`, `:687-691`).
- 2026-12-14 — **Reviewed: the lab tier, scenarios, native and bridges, docs, and this Log** (five dimensions, one adversarial verifier each; workflow `wf_3bf802bf-167`). 36 findings: 29 confirmed, 4 refuted, 3 unsettled.
  - **The two that changed claims:**
    - **The hold starts once the uid is idle, not when the app leaves the screen.** `areJobsRestricted` and `areAlarmsRestricted` exempt an active uid (`AppStateTrackerImpl.java:1171-1173`, `:1127-1129`). Android idles a backgrounded uid only after `BACKGROUND_SETTLE_TIME`, 60 s (`ActivityManagerConstants.java:253`; `OomAdjuster.java:3990`). The tier's `background` action idles it at once (`am make-uid-idle`), so the docs' "while the app is in the background" claimed more than the tier measured. MEASURED next entry; the docs now say "from about a minute after the app leaves the foreground".
    - **Capacitor's callback after the freezer.** Two verifiers split on this; the evidence settles it. Android does release the held work at the lift: Capacitor's SDK and plugin logged it 26 ms after the lift, with the app frozen. Capacitor's JS misses any event that arrives once Android has frozen it, restricted or not (the unrestricted `control-alarm` missed it too). So Capacitor's CHANGELOG line now says Android *runs* the held fetch events at the lift, and does not promise the callback. The callback after the freezer is the separate investigation already offered.
  - **The scenario now asserts what was measured.**
    - `restricted-periodic`: deliveredAfterLiftMs `<2000`, fetchReceived 1, driverEvents `fetch=1`.
    - `restricted-headless`: deliveredAfterLiftMs `<2000`, fetchReceived 1, headlessEvents.fetch 1, headlessCalls `finish:ok=1`, fetchFinished 1, jobFinished 1, appProcesses 2.
    - These had been recorded (`any`), so a lift that delivered nothing would have passed. The values held in all seven captures: periodic 21 to 26 ms, headless 148 to 245 ms, one finish each.
    - **Re-scored** with `labs/harness/summarize.py` against the tightened scenario: all 56 existing captures keep their verdicts. FIX: the 12 controls pass, and the 20 restricted steps are red only on `status#0` and configureStatus, plus configureOutcome on Cordova's five. WO-015: 24 of 24 pass.
    - The FIX captures' own `summary.txt` files predate the tightening. They are the D5 (a) record at the pins, so they are not re-swept: React Native's and Capacitor's checkouts now hold the fix.
  - **The description's other corrections:**
    - The Settings claim now cites the manual check.
    - `BackgroundFetch.status()` replaces the iOS class name.
    - The hold is cited at `AppStateTrackerImpl.java:1183-1186`.
    - The freezer is INFERRED as Capacitor's cause, while the restriction being no cause is MEASURED.
    - The mark and lift times are the measured ones.
  - **Selftest:** two checks now tell the pack's rule apart (WO-002's Log). Each was shown to fail with its rule deleted: mutants run on a copy of the harness. `./labkit selftest`: 245, PASS.
  - **Other fixes:**
    - The native line now names everything 4.1.2 changes without a plugin release: on all four bridges `status()` and `start()` answer `STATUS_DENIED` (each `start()` returns `adapter.status()`), Flutter's `configure()` resolves it, and Cordova's `configure()` rejects. The constants carry their `(WO-015)` anchor.
    - Cordova's README `configure` row says it rejects on Android.
    - `api-smoke.yaml`'s prose is qualified to 4.1.2 and Android 9+.
    - `labs/README.md`'s example lift is 38 s.
    - This Log's earlier entries were corrected in place, where the review showed them wrong.
  - **Refuted, and why:**
    - **"The soak's restricted step will read duplicateJobs 1."** A job rescheduled into an open window waits for the next JobScheduler check. The soak read 0 (next entries).
    - **"Capacitor's docs promise the callback."** See above.
    - **"The docs were written before the gates."** The soak has since recorded.
    - **"Cordova's preflight predates its README note."** The `status` note went in at 16:56, before that preflight. The rewording since is covered by the preflights re-run on the final trees (below).
- 2026-12-14 — **MEASURED: the restriction in the first minute, before Android idles the uid.** Lab1, held under the lab's own device claim. The React Native app at the WO-015 build, restricted (`ignore`, read back). Two one-shot tasks resolved at 18:05:22.5: A (`delay: 20000`) and B (`delay: 60000`). HOME 0.3 s later; no `make-uid-idle`. The uid record read every second:
  - **`bg:` 1 s after HOME. Idle `bg:+1m0s963ms idle`**: Android idled the uid about 61 s after it left the foreground, as `BACKGROUND_SETTLE_TIME` says.
  - **A ran while restricted:** `- Background Fetch event received: com.transistorsoft.fetchlab.task` 35.0 s after scheduling, its window's end. The uid was not yet idle.
  - **B was held:**
    - Its delay was satisfied (`earliest=-1m6s250ms`), with only `BACKGROUND_NOT_RESTRICTED` missing (`dumpsys jobscheduler` at the lift).
    - It was delivered at the lift (`event=fetch n=3 taskId=com.transistorsoft.fetchlab.settle`), 126 s after scheduling.
  - **So:** a restricted app's job runs if it comes due in the first minute after the app leaves the foreground, and is held once the uid is idle.
  - **An artifact, not the order's:** A's job went unfinished (React Native's paused timers). The SDK's timeouts followed, and a rescheduled A ran again at the lift.
  - **Restored:** the app uninstalled, the claim released.
  - **Not a scenario step:** the tier's steps idle the uid at once. A `restricted-settle` step would make this a test (offered with the follow-ups).
- 2026-12-14 — **D6 (b): `restricted-soak-android` recorded once,** Flutter at FIX, Lab2 (`./labkit run`, 16:31 to 18:17): **PASS, both steps.**
  - **`control`:** the periodic fetch ran on its natural schedule, unrestricted, at 16:50:27 and 17:03:25.
  - **`restricted`:** the `background` mark at 17:06:48, the app frozen at 17:07:57, then 35 minutes with nothing delivered (deliveredBeforeLift 0, historyBetweenMarks `-`).
    - At the lift, job 999 was held past its deadline: `earliest=-20m5s117ms, latest=-5m5s117ms`, every constraint satisfied but `BACKGROUND_NOT_RESTRICTED`.
    - It was delivered 28 ms after `lift-begin`, and to Flutter's Dart callback 5 ms later, with the app frozen for 34 minutes.
    - Two more natural runs followed (18:00:32, 18:09:30). duplicateJobs 0.
  - **The docs' event claims rest on this, on the tier, and on the first-minute entry.**
  - **Flutter's Dart doc and CHANGELOG went in after the soak ended** (last edit 18:19:22). So the soak ran Flutter's checkout unchanged at `25d045b`.
- 2026-12-14 — **The fix's label is now r2: `4.1.1-WO-015-r2-dirty`.**
  - **Why:** the review's rewording touched comments in `BackgroundFetch.java` and the test. The line tables move, so a clean label built from the commit could not be byte-identical to r1 (`559d10ef…`).
  - **r2:** published from the same tree (provenance: `916231c`, dirty yes, 18:19:28). AAR sha256 `61565831…`, the same bytecode as r1 in all 23 classes (`javap -c -p -constants`).
  - **The variant names r2.** The suite sweep `20261214-165603` and sweep `20261214-163123` ran r1: the same code.
  - **Re-checked on the final tree:**
    - `./forge verify android`: 40 tests, 0 failed, the four WO015 tests passing.
    - `flutter test` in the plugin: all passed.
  - **A side effect, undone:** Flutter 3.50's `flutter pub get` rewrote the plugin's `analysis_options.yaml` ("Upgrading analysis_options.yaml to exclude build and platform directories"). Outside this order; restored with `git checkout`.
  - **Not anchored:** the doc-comment text (types' JSDoc, Capacitor's `src/index.ts`, Cordova's README, the Dart docs) carries no `(WO-015)`. It is published API description, and earlier orders anchored only code comments and one `@deprecated` tag there. The code, the tests and every CHANGELOG line carry it.
  - **The #583 reply draft** is revised to the measured facts and to D4's reach: the first minute, the Settings switch, the 35-minute hold. Not posted.
- 2026-12-14 — **On the fix, all four bridges, both devices: sweep `20261214-182056`** (`restricted-android`, variant `WO-015` at r2, 16 min): **PASS, 32 of 32 steps.**
  - **What it ran:** every build resolved `4.1.1-WO-015-r2-dirty`. The plugins were React Native `ed5e6c9`, Capacitor `1e1ebbd`, Cordova `6394125` and Flutter `25d045b`, each `+dirty` with this order's changes. No file in any plugin checkout or in native changed after 18:19:22, before the sweep's builds. So this sweep ran the trees as they will be committed.
  - **Placement,** as in the D5 (a) record `20261214-161415`: React Native and Flutter on Lab1, Capacitor and Cordova on Lab2. With `20261214-163123`, Capacitor and Cordova have passed on both devices, and React Native and Flutter on Lab1 only. The two images are the same build (`sdk_gphone64_arm64`, Android 16, SDK 36).
  - **The fix's answers:**
    - configureStatus `1` in every restricted step on React Native, Capacitor and Flutter, and `2` in every control.
    - Cordova's `configure()` rejected in each restricted step (`event-arm=rejected`, or `boot=rejected` where the boot configures), and its callback still took the held events.
  - **The restriction, every bridge:**
    - Nothing delivered before the lift, and no history row between the marks.
    - The held work named at the lift: the task `-1681675378`, the periodic and headless job `999`, one blocked alarm.
    - Delivered 21 to 27 ms after `lift-begin`, or 144 to 226 ms where the lift started a headless process.
  - **Preconditions:** restrictionGate `null`/`null`, not allowlisted, and the app-op `ignore`, in all 20 restricted steps; `allow` in all 12 controls.
  - **Every sweep's preconditions,** for the box:
    - `20261214-155159` and `20261214-161415`: both devices, 20 of 20 restricted steps.
    - `20261214-163123`: Lab1, 15 of 15. Read at the time; this sweep has since overwritten those captures.
    - This sweep: 20 of 20.
    - The soak's restricted step, on Lab2.
  - **Preflights re-run on the final trees,** after the review's rewording: types, React Native, Capacitor and Cordova all PASS. Each tree held only this order's files afterwards.
- 2026-12-14 — **Flutter's Android suite on the fix: sweep `20261214-183733`** (variant `WO-015` at r2, Lab1 and Lab2, 8.5 min): **PASS 14 of 14**; the 7 iOS scenarios n/a.
  - Flutter `25d045b+dirty`, the checkout as it will be committed.
  - FIX's Flutter Android suite captures were all PASS, so with `20261214-165603`'s 42 of 42 the suite is as green as before on all four bridges.
  - **Every lab and test box is now ticked.** Open: #583's reply, which is Chris's to post.
- 2026-12-14 — **Committed** on `fix/WO-015-android-status-background-restricted`, in this worktree's submodule clones only:
  - native `3638115` (on `916231c`)
  - React Native `82dbc77` (on `ed5e6c9`)
  - Capacitor `6396f9d` (on `1e1ebbd`)
  - Cordova `99b85eb` (on `6394125`)
  - types `057cce1` (on `37deca5`)
  - Flutter `856809b` (on `25d045b`)
  - Not pushed, not merged, and no parent pointer moved. Until they are fetched or pushed, these commits exist only in this worktree's clones.
  - Each commit holds exactly the tree swept in `20261214-182056` and `20261214-183733`, and checked by the preflights, `./forge verify android` and `flutter test`.
  - **Status `verify`:** every lab and test box is ticked. Open: #583's reply, Chris's to post.
- 2026-12-14 — **The variant on a clean label: `4.1.1-WO-015-3638115`; swept with the devices swapped, `20261214-192743`: PASS, 32 of 32.**
  - **The label:** built by setup's own path for a missing label. `lab_setup.native_checkout` made a detached worktree of `native/background-fetch` at `3638115` (`labs/checkouts/native-363811559`, clean), then `publish_native_fetch.sh` published it. Provenance: commit `363811559666…`, `dirty: no`.
  - **Byte-identical to r2:** the same AAR sha256 (`61565831…`), and all 29 entries the same, the 23 classes in `classes.jar` among them. So every sweep on r2 ran the committed code byte for byte.
  - **The variant** names the label, with `native_source.android: 363811559666…`, as WO-004's does. `./labkit doctor --variant WO-015` reads it as published, and `./labkit selftest` passes (245).
    - Until `fix/WO-015-android-status-background-restricted` is pushed, only this worktree's native clone has `3638115`. Another checkout's `./labkit setup` cannot rebuild the label until then.
  - **The sweep:** `restricted-android`, four bridges, `--android emulator-5582,emulator-5580`.
    - React Native and Flutter ran on Lab2, Capacitor and Cordova on Lab1: the other way round from `20261214-182056`. So every bridge has now passed on the fix on both devices.
    - The plugins were their WO-015 commits, clean: React Native `82dbc77`, Capacitor `6396f9d`, Cordova `99b85eb`, Flutter `856809b`. Every capture's run.json records native `3638115`, `dirty: no`.
    - configureStatus `1` on React Native, Capacitor and Flutter in every restricted step. Cordova's `configure()` rejected (`event-arm=rejected`, `boot=rejected`), and its callback still took the held events.
    - Nothing was delivered before the lift. Held work ran 24 to 33 ms after `lift-begin`, or 152 to 258 ms where a headless process started.
    - Preconditions `null`/`null`, not allowlisted, and the app-op `ignore`, in all 20 restricted steps; `allow` in all 12 controls.
  - **The repo's `restricted-android` WO-015 captures** are now this sweep's. They replace `20261214-182056`'s, which `b110f57` committed.
- 2026-12-15 — **Merged.** fetch-forge `0dc20b7` bumped the six submodules to their WO-015 merges: native `8ed5369`, React Native `bcdcd15`, Capacitor `7075d57`, Cordova `669c963`, Flutter `1d2543f` and types `47135c2`.
  - Each merges this order's commit into its repo's master (`3638115`, `82dbc77`, `6396f9d`, `99b85eb`, `856809b`, `057cce1`), and each is on that repo's `origin/master` (`git branch -r --contains`, as last fetched).
  - **Native master then merged WO-016 as `ab954a5`** (parents `8ed5369` and `511dbb1`), which carries `3638115`'s change: `git merge-base --is-ancestor 3638115 origin/master` holds, and WO-016's diff to `BackgroundFetch.java` touches `onFetch` only, not `status()`. fetch-forge `8af1758` pins `ab954a5`, merged in `b7dd788`.
  - **No release found** in the local refs, as last fetched. At `ab954a5`, `android/versioning/tsbackgroundfetch.properties` still reads `VERSION_NAME=4.1.1`, and `CHANGELOG-Android.md` still opens with `## Unreleased`. Each plugin's `origin/master` version equals its latest tag (React Native 4.5.1, Capacitor 8.2.0, Cordova 7.4.0, types 1.0.1, Flutter 2.0.1), and each CHANGELOG opens with `## Unreleased`. Maven Central's latest was 4.1.1 when last read, on 2026-12-14 (Citation bases); not re-read since, nor npm or pub.dev.
  - **Outdated:** "Not pushed, not merged" (2026-12-14, Committed) and "Until `fix/WO-015-android-status-background-restricted` is pushed, only this worktree's native clone has `3638115`" (2026-12-14, the clean label). `3638115` is on native's `origin/master` through `8ed5369`.
  - **Since,** read in the main checkout's native clone: native master merged WO-017 as `712b14c` at 14:31 (parents `ab954a5` and `668cd09`; in the main sources, `BGTask.java` only; still `VERSION_NAME=4.1.1`). fetch-forge `origin/master` `8faf901` pins it, with Capacitor's and Cordova's WO-017 merges. This worktree is still at `b7dd788`.
- 2026-12-15 — **Test gaps: the plan Chris approved.** An audit of this order found the fix right, but nothing standing that would notice if it were lost, and records that claimed more than was measured.
  - **Nothing standing,** at `b7dd788`: `restricted-android` is outside `fetch_pack.SUITE` (`fetch_pack.py:98-104`), and FIX's native is `4.1.1-master-399765c`, the pre-fix bytes (`variants/FIX.yaml`). So a revert would pass every default sweep (INFERRED: not swept). Mutants D, E and H of `status()` pass every native test at `3638115` (the table below). WO-016's five added tests, 44 at `ab954a5`, name neither `status()` nor the restriction (grep of `git diff 8ed5369 ab954a5`), so the three very likely survive there too (INFERRED).
  - **The records:** Verification read `restricted-android` green "on Lab1 and Lab2", the suite "as green as before", and "the Pixel Settings path". The clean captures hold one device per bridge, the suite ran only on dirty trees, and the Settings path was read on the emulator only. Verification now says so.
    - **Outdated** with it: "Every lab and test box is now ticked" (2026-12-14, Flutter's Android suite) and "every lab and test box is ticked" (2026-12-14, Committed). The suite box and five new boxes are open.
  - **Chris approved the plan's D1–D8 as recommended** ("Approve as recommended"). They are the plan's, not this order's D1–D6:
    - D1: a new 2-step foreground guard, `restricted-status-android`, in the SUITE.
    - D2: FIX moves once, to `ab954a5`. Changed to native master `712b14c` (the entry "FIX moves to `712b14c`", below).
    - D3: FIX's sweep covers the suite, `restricted-android` and `restricted-settle-android` (`--timeout 1500`).
    - D4: iOS: compare the hash of `ab954a5`'s Simulator slice with `399765c`'s; re-sweep only if it differs.
    - D5: one download of Robolectric's API 28 runtime, for native test (a).
    - D6: the Cordova README's and docforge's `configure()` catch before 4.1.2; the other doc sentences with each package's release.
    - D7: 4.1.2 is `ab954a5` plus the new tests (WO-016's D3), released before WO-017's native change merges. That change merged at 14:31 (the entry above): 4.1.2 from `ab954a5` now takes a release branch, and 4.1.2 from master a re-sweep of its bytes, as the plan foresaw. Chris's call. Chris chose master (the entry "FIX moves to `712b14c`", below).
    - D8: the raw evidence copied out of this worktree.
  - **The copy (D8):** `/Users/chris/workspace/background-geolocation/fetch-forge/labs/baselines/2026-12-14-WO-015-restricted/`, in the main checkout's gitignored `labs/baselines/`: 791 files, 122 MB (`du -sh`), with `MANIFEST.sha256` and `README.txt`.
    - It holds `restricted-android`'s FIX and WO-015 captures, `restricted-settle-android`'s FIX captures, the Flutter soak, the nine `labs/harness/.claims/sweep-*` directories from `20261214-155159` to `20261215-102127`, and the mutant runs below (`scratch/`).
    - Checked read-only: the manifest matches the copy, 792 of 792 entries (the 791 files and `README.txt`). Against this worktree, 758 of the 766 `labs/` files match. The other 8 are `restricted-settle-android`'s tracked FIX `restricted-settle` run.json and summary.txt: the copy holds `a1537b6`'s, and WO-016's `a548aac` replaced them before `b7dd788`.
  - **The dirty-tree RESULT lines,** verbatim. They are in gitignored `.claims` logs, and not found in fetch-forge's history (`git log --all -S`). Each of `20261214-182056`'s four is its bridge's other device. Of `20261214-163123`'s three, only React Native's is: Capacitor and Cordova ran on Lab1 there, as in the clean sweep.
    - `labs/harness/.claims/sweep-20261214-182056/stdout.log:12-15`, the label `4.1.1-WO-015-r2-dirty` (r2):

      ```text
      RESULT android emulator-5582 capacitor     restricted-android         PASS     479s  native=4.1.1-WO-015-r2-dirty plugin=1e1ebbd+dirty device=Lab2 end=window,window,window,window,window,window,window,window load=5.3
      RESULT android emulator-5580 react-native  restricted-android         PASS     479s  native=4.1.1-WO-015-r2-dirty plugin=ed5e6c9+dirty device=Lab1 end=window,window,window,window,window,window,window,window load=5.3
      RESULT android emulator-5582 cordova       restricted-android         PASS     480s  native=4.1.1-WO-015-r2-dirty plugin=6394125+dirty device=Lab2 end=window,window,window,window,window,window,window,window load=4.7
      RESULT android emulator-5580 flutter       restricted-android         PASS     482s  native=4.1.1-WO-015-r2-dirty plugin=25d045b+dirty device=Lab1 end=window,window,window,window,window,window,window,window load=5.2
      ```

    - `labs/harness/.claims/sweep-20261214-163123/stdout.log:9-11`, the label `4.1.1-WO-015-dirty` (r1):

      ```text
      RESULT android emulator-5580 react-native  restricted-android         PASS     479s  native=4.1.1-WO-015-dirty plugin=ed5e6c9+dirty device=Lab1 end=window,window,window,window,window,window,window,window load=5.1
      RESULT android emulator-5580 capacitor     restricted-android         PASS     480s  native=4.1.1-WO-015-dirty plugin=1e1ebbd+dirty device=Lab1 end=window,window,window,window,window,window,window,window load=5.9
      RESULT android emulator-5580 cordova       restricted-android         PASS     480s  native=4.1.1-WO-015-dirty plugin=6394125 device=Lab1 end=window,window,window,window,window,window,window,window load=7.7
      ```

  - **Mutants of `status()` at `3638115`,** read from each mutant's JUnit XML (`/private/tmp/claude-501/s/170262286666/scratchpad/wo015-mutant-evidence/results`, the same files as the copy's `scratch/`). Each run: `TSBackgroundFetchTest` 39 tests and `ExampleUnitTest` 1. The unmutated baseline was green (`baseline.log`).

    | Mutant | Mutation | Failures | Failing tests |
    |---|---|---|---|
    | B | `status()` always `STATUS_AVAILABLE` | 2 | `testWO015StatusDeniedWhenBackgroundRestricted`, `testWO015ConfigureSchedulesWhileRestricted`: `expected:<1> but was:<2>` |
    | C | no API guard | 1 | `testWO015StatusAvailableBeforeApi28`: `NoSuchMethodError` on `isBackgroundRestricted()` |
    | D | the guard `SDK_INT > P` | 0 | none: survives |
    | E | no `activityManager != null` check | 0 | none: survives |
    | F | `STATUS_RESTRICTED` where `STATUS_DENIED` | 2 | B's two: `expected:<1> but was:<0>` |
    | G | `configure()` returns before scheduling when DENIED | 1 | `testWO015ConfigureSchedulesWhileRestricted`: "configure() schedules the fetch job for a restricted app" |
    | H | `status()` caches its first answer | 0 | none: survives |

  - **Offered separately, not folded in:**
    - docforge's "Checking Status" examples write `await BackgroundFetch.status;`, which never calls `status()`: `src/static/react-native/examples.md:100`, `capacitor/examples.md:104` and `cordova/examples.md:123` (`:113` at `b7dd788`, before this entry's catch). Flutter's (`:114`) is right: there `status` is a getter.
    - Cordova's README: the `forceAlarmManager` section's `scheduleTask` example has no comma between `forceAlarmManager: true` and `periodic: false` (`README.md:358-359` on `fix/WO-015-configure-catch-docs`, `:341-342` at `669c963`), a syntax error from before this order.
    - docforge's `db/BackgroundFetch.configure.yaml` Dart `example-basic` also awaits `configure()` uncaught. On iOS, Flutter's `configure` answers a `FlutterError` when the status is not available (`BackgroundFetchPlugin.m:100-102`, `1d2543f`), and the Dart future completes with that error (`lib/background_fetch.dart:473`), so the code after it does not run. Flutter's Android resolves, so 4.1.2 changes nothing there: outside D6.
    - CLAUDE.md:87's `./forge publish native android --dry-run` exits 1: `scripts/publish-android.sh:74-76` stops unless `--bump`, `--no-bump`, `--version` or `--snapshot` is given (read at `ab954a5`, not run). `:88-89` (`--skip-tests`, `--local`) read the same.
  - **Written for D6 and these records, uncommitted:**
    - Cordova's README: its five `configure()` examples catch the rejection, with one comment at the first. On `fix/WO-015-configure-catch-docs` from Cordova master `669c963`, in a worktree under this session's scratchpad (`/private/tmp/claude-501/s/170262286666/scratchpad/cordova-docs-WO-015`), which does not survive a reboot. The lab's Cordova checkout is untouched.
    - docforge: the two `configure()` examples in `src/static/cordova/examples.md` catch it. `db/BackgroundFetch.configure.yaml` says that on Android `configure` still schedules the fetch for a restricted app, that `status()` answers `STATUS_DENIED` from 4.1.2, and how each plugin's `configure()` passes that on; its two TypeScript examples, which React Native's, Capacitor's and Cordova's pages render, catch the rejection too. React Native rejects with an `Error` and Capacitor with its message, not the status (iOS; at fetch-forge's pins, `RNBackgroundFetch.mm:58`, and Capacitor's `BackgroundFetchPlugin.swift:62` and `src/index.ts:210`), so the awaited one reads the status with `status()`. The Kotlin example in `db/BackgroundFetch.status.yaml` marks `STATUS_DENIED` (tsbackgroundfetch 4.1.2+). `UV_OFFLINE=1 ./forge docs site` builds, with the same warnings as `b7dd788`'s docforge.
    - This order: the Diagnosis' Settings line and Verification, as above.
    - **Left for D6:**
      - Cordova master is now `390fb2e` (WO-017). Its README adds a sixth `configure()`, uncaught (`:193`), so the branch needs a rebase and that example the same catch. docforge on `origin/master` adds one more, uncaught, in `src/partials/android-webview-freeze.md`, which Cordova's setup page includes.
      - Five more uncaught `configure()` calls render on docforge's Cordova pages, from `db/` files outside this entry's: `BackgroundFetch.finish.yaml` (`BackgroundFetch.md`), `BackgroundFetchConfig.minimumFetchInterval.yaml` (`BackgroundFetchConfig.md`), `AbstractConfig.stopOnTerminate.yaml` (`BackgroundFetchConfig.md` and `TaskConfig.md`) and `TaskConfig.taskId.yaml` (`TaskConfig.md`). None is awaited, so the code after each still runs; a rejection goes unhandled.
- 2026-12-15 — **FIX moves to `712b14c`, not `ab954a5`** (Chris: "712b14c, master (Recommended)", asked when native master merged WO-017 at 14:31, after the plan's approval). So D2's FIX is native master `712b14c`, D4 compares `712b14c`'s slice, and D7's 4.1.2 is native master `712b14c` plus the new tests: the bytes the FIX sweep below covers. That sweep also runs WO-017's `webview-freeze-android`, so its FIX captures, red at `399765c` in `e0c0765`, now read FIX at `712b14c`.
  - **Rebased.** This worktree fast-forwarded from `b7dd788` to fetch-forge `origin/master` `8463ef2` (WO-017's merge `7847e34` and pin bump `8faf901`, WO-018's draft `57e31bf`). The uncommitted work was re-applied three-way from a saved patch. One conflict: `fetch_pack.py`'s two metric lists, where WO-017 added `graceFinishes` to `runMs` and this work `configureRejection`; resolved as their union. The six submodules sit at `8463ef2`'s pins: native `712b14c` (the test branch, below), React Native `bcdcd15`, Capacitor `5bef295`, Cordova `390fb2e`, Flutter `1d2543f`, types `47135c2`.
  - **The labels,** each from a detached checkout, provenance `dirty: no` (MEASURED):
    - `4.1.1-master-712b14c`: AAR sha256 `c9dc93a6a685248629dc8c581850f11b06c2c162ff5edffbb57ee5f3d57e3ac0`, equal to WO-017's `4.1.1-WO-017-668cd09` (`712b14c`'s `android/` tree is `668cd09`'s, `be90f75`). Its Simulator slice: `sha256_sim` `149e24ad3710bcee…`, `swift_api` `e22762a5…`, marketing 4.2.1 (4201), all equal to `399765c`'s, so iOS is not re-swept (D4).
    - `4.1.1-master-ab954a5`, built before the target changed: AAR `f0e8e2b8…`, equal to WO-016's `4.1.1-WO-016-511dbb1`, and the same slice. No variant uses it.
    - `fetch_pack.SDK_COUNTS`: each counted string is in `712b14c`'s sources as often as at `399765c` and `ab954a5`. `BGTask.java` gains only WO-017's grace line, which `graceFinishes` counts.
  - **Native tests (a) to (c)** (WP2), on native's `fix/WO-015-status-unit-tests`, uncommitted: `TSBackgroundFetchTest.java` +35 lines, no new import, each test under a `// (WO-015)` comment naming the wrong implementation it catches.
    - (a) `testWO015StatusDeniedAtApi28WhenRestricted`, `@Config(sdk = 28)`: asserts the sandbox runs API 28, then DENIED while restricted.
    - (b) `testWO015StatusFollowsRestrictionOnSameInstance`: one adapter (`assertSame` on `getInstance`) answers DENIED restricted, AVAILABLE lifted, DENIED restricted again.
    - (c) `testWO015StatusAvailableWithoutActivityManager`: `shadowOf(RuntimeEnvironment.getApplication()).removeSystemService(Context.ACTIVITY_SERVICE)`, a null `getSystemService(ACTIVITY_SERVICE)` asserted, then AVAILABLE. Not the plan's `setSystemService(…, null)`: Robolectric 4.14.1 deprecates it, and it put a javac deprecation note on every test build, `./forge verify android`'s and `publish-android.sh`'s included.
    - Robolectric downloaded its API 28 runtime once (D5): `android-all-instrumented` `9-robolectric-4913185-2-i7`, a 106,130,412-byte jar whose SHA-512 matches the `.sha512` served beside it. Every later run was Gradle `--offline`.
    - Cut at `ab954a5`: 47 tests green in release and debug, and `./forge verify android` 48. The branch had no commits, so it moved to `712b14c`: the same patch applies cleanly, and `./forge verify android --offline` reads 51 and 1, no failure (`TSBackgroundFetchTest` holds WO-017's four tests too).
    - **Mutants re-run at `712b14c`** (`run_mutant_712b14c.sh`: a fresh copy of the tree per mutant, its `BackgroundFetch.java` checked against `712b14c`'s, the test file `fe3e39de…`; JUnit XML in `/private/tmp/claude-501/s/170262286666/scratchpad/wo015-mutant-evidence-712b14c/results`, and in the copy below). The baseline's 51 pass, and every mutant fails:

      | Mutant | Failures | Failing tests |
      |---|---|---|
      | B | 4 | (b) (its "restricted" assertion), (a), `testWO015StatusDeniedWhenBackgroundRestricted`, `testWO015ConfigureSchedulesWhileRestricted` |
      | C | 1 | `testWO015StatusAvailableBeforeApi28`: `NoSuchMethodError` |
      | D | 1 | (a) |
      | E | 1 | (c): `NullPointerException` |
      | F | 4 | B's four, `was:<0>` |
      | G | 1 | `testWO015ConfigureSchedulesWhileRestricted` |
      | H | 1 | (b): "lifted expected:<2> but was:<1>" |

      The same table at `ab954a5` with the final test file (`wo015-mutant-evidence-v3`). D, E and H had survived every test (the table above, at `3638115`).
  - **The guard on PRE-WO-015** (`4.1.1-master-399765c`, today's bridges): sweep `20261215-154731` (Capacitor and Cordova on Lab2, Flutter on Lab1) and `20261215-155052` (React Native, Lab1). React Native's build failed in the first: Metro could not resolve `react-native-background-fetch`, and watchman warned that this worktree's watch had been dropped and recrawled. `watchman watch-del` on the worktree's two watch roots fixed it; the rebuilt APK was Gradle up-to-date against the `399765c` label. All four PASS as must_fail, read row by row:
    - `control`: green on all four.
    - `restricted`: red on exactly the predicted rows. apiAssertions `status#0` and `start#1` `want-1-got-2`, and configureStatus `2`; on Cordova, configureStatus `2` (not `-`), configureOutcome `ok` (not `boot=rejected`) and configureRejection `-` (not `boot=1`). Every other row ok: the app-op `ignore`, the gate, jobsRegistered `999`, the lift.
    - The `at_s: 8` slot, the first a fetch scenario uses, came `late_ms` 3 (Capacitor), 3 (Flutter), 1 (Cordova) and 14 (React Native), 5.7 to 5.9 s after `lift-begin`. `status#2` and `start#3` answered 2 on all four.
  - **The FIX sweep at `712b14c`: `20261215-155316`** (`./labkit sweep --os android --variant FIX --scenarios suite,restricted-android,restricted-settle-android,webview-freeze-android --build all --android emulator-5580,emulator-5582 --timeout 1500`, 66 min): **PASS 68, FAIL 4**, and the 28 iOS cells n/a. Each bridge's build log reads `tsbackgroundfetch resolved=4.1.1-master-712b14c`, and each of the 132 step run.json files reads native `712b14ca3`, its bridge's pin (React Native `bcdcd15`, Capacitor `5bef295`, Cordova `390fb2e`, Flutter `1d2543f`) and `dirty: no` (MEASURED).
    - **The Android suite:** its 15 scenarios, `restricted-status-android` among them, PASS on all four bridges.
    - **`restricted-status-android`:** both steps green on all four; the `at_s: 8` slot 0 to 9 ms late.
    - **`restricted-android`:** PASS on all four, 32 of 32 steps.
    - **`webview-freeze-android`:** PASS on all four.
    - **`restricted-settle-android`: FAIL on all four. The cause is WO-017's grace finish meeting WO-016's step, not this order.**
      - `restricted-settle-withheld` reads, on every bridge: fetchFinished 2 (pinned 0), jobFinished 2 (1), fetchTimeouts 2 (1) and jobStopped 2 (1).
      - React Native's `restricted-settle` reads fetchTimeouts 2 and jobStopped 2 (1 each). That driver cannot finish in the background.
      - WO-017's Log foresaw only the finish rows changing ("re-pin the step with WO-017's lab proof").
      - Each bridge's logcat shows the same chain (MEASURED):
        1. When the uid idles, JobScheduler stops early's run (stopReason 11), and the driver gets the stop's timeout.
        2. 5 s later, the grace finish calls `finish(taskId)` (`BGTask.java:145-147` at `712b14c`). Because early is a one-shot, that also destroys its config (`BackgroundFetch.java:199-215`).
        3. At the lift, Android runs early's held job again. `onFetch` lists the new run and logs it received; fetchTally counts that line, which is why the tally rows still pass. `doFetch` then finds no config and cancels the job (`- cancel taskId=com.transistorsoft.fetchlab.early, jobId=-606182790`; `BackgroundFetch.java:284-289`).
        4. JobScheduler stops the job for that cancel (stopReason 1). The SDK answers with a second timeout, for a run the driver never got, and a second grace finish follows 5 s later.
      - On WO-016's label, the same step delivered the retry to the driver, with one timeout and the release's `- jobFinished` (sweep `20261215-115855`; its logcats, from the `gallant-williamson-a66920` worktree, are in the copy below). That holds on Flutter, React Native and Cordova; Capacitor's frozen page gets no event.
      - So at `712b14c`, an app that leaves a stopped one-shot unfinished loses Android's retry of it. It also gets an `onTimeout` with no fetch before it.
      - INFERRED from the source, not run: an app that calls `finish(taskId)` in its `onTimeout`, as the docs ask, goes through steps 2 to 4 without WO-017.
      - 4.1.2 from `712b14c` (D7) carries it.
      - Not re-pinned and not folded in: WO-019 (`WO-019-android-stopped-one-shot-loses-retry.md`, draft) has it, and leaves the release to Chris (its D3). The scenario's prose now says what FIX reads there; its pins are still WO-016's.
  - **D6, the docs.** The Cordova README branch moved to Cordova master `390fb2e` (it had no commits; the patch applies cleanly). WO-017's new README example (`:193`) and docforge's `src/partials/android-webview-freeze.md`, which Capacitor's and Cordova's setup pages include, now catch the rejection too. The partial names it `reason`, because it is not always a status: React Native rejects with an `Error` and Capacitor with the native error's message. Against a mock `configure()` rejecting with `1`, `Error('1')` and `'Failed to start'`, neither leaves a rejection unhandled. Left: the five calls the `db/` examples render on Cordova's pages (Verification).
  - **The copy (D8), this round:** `/Users/chris/workspace/background-geolocation/fetch-forge/labs/baselines/2026-12-15-WO-015-test-gaps/`, beside the first: 1,523 files, 190 MB (`du -sh`), with `MANIFEST.sha256` and `README.txt`.
    - It holds every capture step of FIX at `712b14c` and of PRE-WO-015 from these sweeps, with their three `.claims` directories.
    - From the `gallant-williamson-a66920` worktree, which the app kept on disk when WO-016's session was archived: WO-016's `restricted-settle-android` captures, both variants, and their two sweeps. They are the comparison above.
    - From this session's scratchpad: the mutant runs, the scripts they were run with, and the #583 reply draft.
    - Checked: `shasum -a 256 -c` reads OK for all 1,522 manifest entries (every file but the manifest).
- 2026-12-16 — **Cordova's pages catch every `configure()` rejection** (Chris: "Yes, fix them"). The five calls left for D6 now catch it: the `ts` examples of `db/BackgroundFetch.finish.yaml`, `BackgroundFetchConfig.minimumFetchInterval.yaml`, `AbstractConfig.stopOnTerminate.yaml` and `TaskConfig.taskId.yaml`. Each takes `BackgroundFetch.configure.yaml`'s catch. It names the value `reason` because the value is not always a status: Cordova rejects with the status, React Native with an `Error`, and Capacitor with the native error's message (at fetch-forge's pins, `RNBackgroundFetch.mm:58` and Capacitor's `src/index.ts:225`). It only warns, because none of the five is awaited. React Native's and Capacitor's pages render the same examples.
  - **The box's other sites are merged:** the Cordova README's six calls, WO-017's among them, at Cordova master `ecfe0e7` (the merge of `601ebc7`), which fetch-forge's `be6f99e` pins; docforge's `db/BackgroundFetch.configure.yaml`, `src/static/cordova/examples.md` and partial at `a701a98` (merged in `e6fbf2c`).
  - **Corrected:** D6 (2026-12-15) said Capacitor rejects with an `Error`. It now says React Native does, and that Capacitor rejects with the native error's message.
  - **Checked** on a site built from this change (`forge.py site`, offline, from this worktree's docforge environment). Each `configure(` in the generated pages' code blocks was followed to its closing parenthesis, and along any `.then()`, to a `.catch(`, skipping strings, comments and the signature's declaration. Cordova's pages: 10 calls, all caught (`BackgroundFetch.md` 3, `BackgroundFetchConfig.md` 2, `TaskConfig.md` 2, `examples.md` 2, `setup.md` 1). The built HTML carries the warning on the same pages, the same number of times. `node --check` passes on the six `db/` `ts` examples that call `configure()`.
  - **Reviewed** by two read-only agents. One traced every source that feeds Cordova's pages (the `db/` entries, the static pages, the partials) and found the same 10 calls. It ran each against Cordova's `www/index.js` with the native status mocked to 1, then 0: each caught the rejection, and four controls without a catch did not. The other reviewed the diff and found the D6 error and a miscount, both corrected here.
  - **Outside this order, not folded in:**
    - React Native's and Capacitor's examples pages (`src/static/react-native/examples.md`, `src/static/capacitor/examples.md`) each call `configure()` twice without a catch.
    - `scheduleTask()`'s promise is not caught in the `ts` examples of `db/TaskConfig.taskId.yaml` (one of the five) and `db/BackgroundFetch.scheduleTask.yaml` (both). On iOS each plugin rejects it when the OS refuses the task (at fetch-forge's pins, `RNBackgroundFetch.mm:121`, Capacitor's `BackgroundFetchPlugin.swift:119`, `CDVBackgroundFetch.m:131`), and Cordova's `call()` adds its no-op catch only when a callback is passed (`src/typescript/index.ts:33-35`).
    - This order's box covers `configure()` on Cordova's pages only.
- 2026-12-16 — **4.1.2 waits for WO-019** (its D3 (a); Chris: "Approve as recommended", to "Approve WO-019 as recommended, holding 4.1.2 for it?"). D7's 4.1.2 from `712b14c` no longer holds: 4.1.2 ships from native master with WO-019 and this order's tests, after the Android board is swept again on it.
  - The Verification box for `restricted-settle-android` is ticked by WO-019's sweep, and the "After 4.1.2" box's swept label is that sweep's, not `4.1.1-master-712b14c`.
  - **Types:** this order's JSDoc (`types/background-fetch` `057cce1`, merged in `47135c2`) is unreleased; npm's latest is 1.0.1 (checked 2026-12-16). It names tsbackgroundfetch 4.1.2, so types 1.0.2 ships with 4.1.2, not before.
  - The #583 reply still holds: it says "once 4.1.2 is published" and names no date.
- 2026-12-16 — **The Android board is green on FIX at `ff3757b`, WO-019's merge** (WO-019's D3 (a); WO-019's Log, 2026-12-16, "Committed, swept, merged").
  - FIX moved from `712b14c` to native master `ff3757b` (FIX.yaml's note). `712b14c..ff3757b` adds this order's tests (`ac4af86`, merged in `4520549`) and WO-019's fix (`2341777`); outside `android/` it changes only `CHANGELOG-Android.md`.
  - **Sweep `20261216-114433`** ran the 18 Android scenarios on four bridges, as `20261215-155316` did, on Lab1 and Lab2: **PASS 72 of 72** (MEASURED). Every run.json reads native `ff3757b`, dirty no.
    - `restricted-status-android` and `restricted-android` pass on all four.
    - `restricted-settle-android` passes on all four, in all three steps, at WO-019's pins. Its box is ticked.
  - **The "After 4.1.2" box's swept label is `4.1.1-master-ff3757b`,** AAR sha256 `b0541c7e7cf16c8a067fea33492261a6244d2f23b01f08cb5c98a6d299ba9ca2`.
    - The AAR carries no version string: none in its `AndroidManifest.xml` or `classes.jar`, and its entries are dated 1980 (MEASURED).
    - So a 4.1.2 built from `ff3757b`'s `android/` with the same toolchain should read the same; the version bump changes only `android/versioning/` (INFERRED).
  - Still open here: that box (Chris's release) and the #583 reply. Status stays `verify`.
- 2026-12-16 — **The types carry the `configure()` sentence that the plan's D6 held for their release** (the plan's D6, above: "the other doc sentences with each package's release"). Chris: "Yes, draft all", to "Draft the types notes and the two 4.1.2 doc fixes for your review?"; committed at his "Commit the working tree changes".
  - `types/background-fetch` `e961f9e` (branch `docs/4.1.2-notes`), merged in `7130ba7`:
    - `configure()`'s Android paragraph, after docforge's (`a701a98`). It adds that React Native up to 4.5.1 and Capacitor up to 8.2.0 resolve `STATUS_AVAILABLE` there, and that `status()` reads `STATUS_DENIED` once the app builds with 4.1.2.
    - The `configure()` examples catch the rejection, in docforge's forms (`a701a98`, `a86ae39`, `9a3ce56`).
    - The types CHANGELOG lists both under `## Unreleased`.
  - **Checked:** three reviewers and three adversarial verifiers read every new or changed sentence (39: the types', `CHANGELOG-Android.md`'s and the frozen-page text's) against the native code at `ff3757b` and at 4.1.1 (`351ba84`), and against each bridge's released and master code. All 10 findings were wording, and all were applied. `npm run build` and `check-entry.js` pass, and the 13 TypeScript examples in the two changed files, `src/BackgroundFetch.ts` and `src/interfaces.ts`, type-check with `tsc --strict` (MEASURED).
  - **4.1.2 now ships from native master `3aa1d21`** (local): beyond `ff3757b` it changes only `CHANGELOG-Android.md`, nothing under `android/` (`git diff --stat`). The "After 4.1.2" box's swept label stays `4.1.1-master-ff3757b` (INFERRED, as for the version bump, above).
  - Types 1.0.2 names tsbackgroundfetch 4.1.2, so it ships after it. Status stays `verify`.
- 2026-12-17 — **tsbackgroundfetch 4.1.2 is on Maven Central** (Chris: "Yes, publish it"). The "After 4.1.2" box is ticked.
  - `./forge publish native android --bump patch` released it from native master `3aa1d21`, on the branch `release/android-4.1.2` in this worktree's clone. `scripts/publish-android.sh` did the following:
    - committed `5514b98` "Release 4.1.2": `VERSION_NAME` 4.1.2, `VERSION_CODE` 4011, and `## Unreleased` stamped `## 4.1.2 &mdash; 2026-12-17`;
    - ran the unit tests (59 of 59) and `assembleRelease`;
    - published, closed and released the Sonatype staging repository;
    - tagged `5514b98` `android/4.1.2` (annotated, 11:02 EST). It is the first `android/` tag, not the first Android one. The bare `4.1.0` is Android 4.1.0's: an annotated "Release 4.1.0" on `bd34236`, which the script made before `4bf3b35` gave its tags the prefix. The other bare 4.x tags are iOS's, and Android 4.1.1 (`351ba84`) has none.
  - The main checkout's native master is `5514b98`, fast-forwarded from that branch. It and the tag are unpushed. This commit moves fetch-forge's pointer from `3aa1d21` to `5514b98`.
  - **The AAR is the swept one** (MEASURED; 2026-12-16 inferred it):
    - Before the publish, a scratch build gave an AAR byte-identical to the swept label `4.1.1-master-ff3757b`'s (`cmp`). It built `3aa1d21` at 4.1.2 with JDK 21.0.9 and Gradle 8.10, every task executed.
    - The release's own `assembleRelease` AAR has the same sha256.
  - **On Central:**
    - `maven-metadata.xml` on `repo1.maven.org` lists 4.1.2 as `latest` and `release` from 12:48 EST (`lastUpdated` 17:48:15 UTC), about 1 h 45 min after the tag. Until then a `4.1.+` app could not resolve it.
    - The 4.1.2 files are dated 16:05 UTC (`Last-Modified`), three minutes after the release call. Yet the AAR still answered 404 at 11:31 and 11:52 EST. It was served by 12:49; when it was first served is not known.
    - Sonatype's Portal read "Publishing", not "Validated", when Chris looked 49 minutes in. With the files' date, that says the script's release call published the deployment, with no hand in the Portal (INFERRED).
    - The AAR downloaded from Central: sha256 `b0541c7e7cf16c8a067fea33492261a6244d2f23b01f08cb5c98a6d299ba9ca2`, byte-identical to the swept label's. Its `.sha1` and `.md5` match. The POM names `com.transistorsoft:tsbackgroundfetch:4.1.2`, packaging `aar`.
    - A consumer asking for `4.1.+` (`dependencyInsight --refresh-dependencies`): `com.transistorsoft:tsbackgroundfetch:4.1.+ -> 4.1.2`.
  - **Types 1.0.2 is unblocked** (2026-12-16: it ships after 4.1.2). Chris: "Yes, prepare types 1.0.2".
  - **The #583 draft** now says 4.1.2 is published, and its opening says it is 4.1.1's `status()` that checks nothing. Its "Until then" section becomes "What you can do now": rebuild and read `status()`, because React Native's `configure()` resolves `STATUS_AVAILABLE` until the plugin release. Posting it is Chris's.
  - **Outside this order, not folded in: `scripts/publish-android.sh`, before the next Android release** (lines at `5514b98`). None of these touched 4.1.2: no `android/*` tag existed before it, and the changelog had `## Unreleased`.
    1. The changelog generator looks for the last `android/*` tag, but strips `android/` and tests the bare `X.Y.Z` (`:206-209`), which is iOS's tag of that number, or none. There is no bare `4.1.2`, so the next release skips generation ("No reachable tag found").
    2. Hidden by 1: it counts only `- ` entries under `## Unreleased` (`:225`), and this changelog writes `* `. Once 1 finds a tag, the generator adds commit subjects to hand-written entries.
    3. Hidden by 1: the subjects it adds. It lists every commit since the tag, iOS ones included (`:235`, no path). It drops every subject that starts with `fix` (`:236`), so the `fix(android): …` entries go, and labels the rest `[Android]` (`:237`). Over 4.1.1 to 4.1.2 (`351ba84..5514b98`), it would have dropped all four `fix(android)` subjects, and labelled `[Android]` ten that are not Android's: iOS, docs, chore and example commits.
    4. Hidden by 1: it writes the changelog (`:275`) before its only `--dry-run` check (`:280`), so a dry run changes the file. A real run opens `$EDITOR` (`:281`).
    5. The stamp leaves no `## Unreleased` behind (`:307`). Without one, `stamp_changelog` returns (`:295-298`) before its commit (`:313`). The release still bumps the version, tests, builds and publishes from the working tree. Then it tags the commit before the bump (`:353`) and leaves the bump uncommitted. The body says "Without that heading it stamps nothing"; it does not say the rest. Two ways in:
       - the next release, unless the next Android change adds `## Unreleased` with its line;
       - a `--bump` retry of a release that failed after its "Release" commit, which comes before the tests (`:313`, `:324`). It bumps again, publishes the next version and skips the failed one. Only `--no-bump` retries it cleanly.
    6. The preview that `forge help publish` and CLAUDE.md give, `./forge publish native android --dry-run`, stops at the flag check (`:74-77`). It needs `--bump`, `--no-bump`, `--version` or `--snapshot`, and forge passes its arguments through unchanged (`forge:167`).
    - A work order for these is offered, not written.
  - **The docs reach users only with `./forge publish docs`** (Chris's; WO-017's "Docs published" box tracks it). The live site is still the 2026-11-17 build, so its Cordova pages lack this order's catches. Yet a Cordova 7.3.0+ app that resolves 4.1.2 now sees `configure()` reject on Android when its background activity is restricted.
  - Still open here: the #583 reply. Status stays `verify`.
- 2026-12-17 — **`@transistorsoft/background-fetch-types` 1.0.2 is on npm, with this order's JSDoc** (Chris: "Yes, prepare types 1.0.2").
  - `./forge release types prepare 1.0.2` committed `85e90b5` "chore(release): 1.0.2", merged in `b8ef230`. `./forge release types tag 1.0.2` tagged that merge. Chris pushed master and the tag. The release workflow published 1.0.2 as `latest` at 13:45 EST, with SLSA provenance naming `b8ef230`.
  - Capacitor and Cordova lock it (`npm update @transistorsoft/background-fetch-types`, which changed only `package-lock.json`, and both preflights pass): Capacitor `011b3cc`, merged in `969ed28`; Cordova `e285fe8`, merged in `8cf01d4`. This commit moves fetch-forge's three pointers there.
  - Still open here: the #583 reply. Status stays `verify`.

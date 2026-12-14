---
id: WO-015
title: Android status() answers STATUS_AVAILABLE when the user has restricted the app's background activity, where the types say STATUS_DENIED, and React Native's and Capacitor's Android configure() answer a fixed STATUS_AVAILABLE
status: approved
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
- **What the user sets (INFERRED):** the app's battery setting, "Restricted" on current Android, sets that app-op. The Settings path is NOT CHECKED on the lab image (Manual checks).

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
- [ ] WO-002 built the six pieces: the `backgroundRestricted` step key, with its app-op read-back, preconditions and restores; the Android `background` action with its idle read-back, and the headless `kill`'s uid-gone read-back; the lift, with its held read, `lift-begin` mark and metric; `configureStatus`; the history between the marks; the deliveries split at the lift
- [ ] Calibrated on the lab image: the idle and uid-gone read-backs; `cmd appops get`'s output; the `dumpsys jobscheduler` lines read (`Satisfied constraints:`, `Run time:`, `Job history:`) and `dumpsys alarm`'s; D, the margins and the bound after a lift
- [ ] Preconditions read on Lab1 and Lab2 with each sweep, and recorded: both `activity_manager` flags `false` or `null`, and the lab apps not on `dumpsys deviceidle whitelist`
- [ ] `restricted-android` and `restricted-soak-android` descriptions name WO-015
- [ ] `restricted-android` swept on all four bridges at the current pins (D5 a): no-fire, held and after-lift green; `status`, `configureStatus` and Cordova's `configureOutcome` red as predicted; sweep ids
- [ ] `restricted-soak-android` recorded once (D6 b, if taken)
- [ ] Native: the four WO015 tests pass, and `testStatusAlwaysReturnsAvailable` is gone (`./forge verify android`)
- [ ] Native example app: the status comment (`MainActivity.kt:99`, `916231c`) corrected
- [ ] On the fix: `restricted-android` green on all four bridges, on Lab1 and Lab2; the Android suite as green as before; `scripts/preflight.sh` green in React Native, Capacitor, Cordova and types, and `flutter test` in Flutter
- [ ] Manual: the Pixel Settings path read as 1 and 2
- [ ] Docs written from the MEASURED tier, Cordova's README and docforge's Kotlin signatures included; `api-smoke.yaml:17-19` and `:72-73` corrected (prose only)
- [ ] `// (WO-015)` at each change; each CHANGELOG line under `## Unreleased`, carrying `(WO-015)`
- [ ] Platform parity: iOS unchanged, as cited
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

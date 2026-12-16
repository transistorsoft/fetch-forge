---
id: WO-002
title: background-fetch has no device lab. Nothing calls a bridge's API or fires a fetch or headless event on a real emulator or simulator. Build a LabKit for fetch on bg-forge's harness
status: in-progress
created: 2026-11-05
platforms: [android, ios, tooling]
submodules: [native/background-fetch, react-native/background-fetch, cordova/background-fetch, capacitor/background-fetch, flutter/background_fetch, types/background-fetch]
branch: feat/WO-002-fetch-labkit
issues: []
supersedes: []
---

> **Model:** bg-forge's device lab, LabKit: `/Users/chris/workspace/background-geolocation/bg-forge/labkit` and `bg-forge/labs/`. It is defined by bg-forge WO-026, WO-027 and WO-143, with board time-sharing from WO-106.
>
> **Where these facts come from:** two read-only research agents read the code on 2026-11-05.
> - **PROVEN (source):** the agents read it in code.
> - **INFERRED:** reasoning, not run.
> - **NOT CHECKED:** not looked at.
> - **SUSPECTED:** a defect inferred from source that no device run has reproduced.
>
> When it was written, nothing in this work order had been run on a device except WO-001's LLDB fetch on the iOS DemoApp. Device runs since are in the Log (from 2026-11-05: `termination-calibration` and the first slice on both Lab AVDs); a fact they settled is marked **MEASURED** where it is cited.

## Diagnosis

### What exists today (PROVEN, source)

| Asset | What it covers | What it can't cover |
|---|---|---|
| Android Robolectric suite: `native/background-fetch/android/tsbackgroundfetch/src/test/java/com/transistorsoft/tsbackgroundfetch/TSBackgroundFetchTest.java` (36 tests) | BGTask finish/timeout guards, jobId (999, `hashCode`, 0), prefs round-trip, stop all vs one, reconfigure | Every bridge, JobScheduler on a real OS, headless execution, process death, boot |
| iOS XCTest: `native/background-fetch/ios/TSBackgroundFetch/TSBackgroundFetchTests/TSBackgroundFetchTests.m` (39 tests) | TSBGTask persistence, main-queue callbacks, multi-subscriber finish counting driven through `performFetchWithCompletionHandler` (`:625-705`) | Every bridge, app lifecycle (UIScene), a real app process |
| Example apps per bridge, plus the native Kotlin and SwiftUI examples | Manual demos | Nothing is scored or repeatable |

**No test calls a bridge's public API and checks the result,** and no test fires an event into a running app. That is the gap bg-forge closed for background-geolocation with WO-026 (one lab per platform over a shared harness) and WO-027 (an API conformance suite).

### The regressions that a lab would have caught (PROVEN, source)

Every one of these shipped and was fixed in a bridge or native release. A unit test could not have caught any of them, because each needs a real process, lifecycle or build:

- **RN 4.4.2:** a cold-start race in headless mode (`HeadlessTask.java:135,158`). Also bridgeless headless (4.2.6) and the `isTaskRunning` guard (4.2.7). (Corrected 2026-11-09: 4.2.7's guard cannot be pinned on the lab's RN 0.88, whose `HeadlessJsTaskContext.finishTask` ignores an id it does not run, `HeadlessJsTaskContext.kt:141-152`.)
- **Flutter:**
  - 1.6.2: `MissingPluginException` after a relaunch while a foreground service kept the process alive.
  - 1.1.3: "FlutterJNI was detached" on the back button.
  - 1.2.0: a launch with the screen off was detected as headless.
  - 1.1.2: the release-build entry point `@pragma('vm:entry-point')`.
- **Capacitor 8.1.4:** `proguard-rules.pro` was missing from the npm package, so R8 stripped `BackgroundFetchHeadlessTask` in release builds.
- **Cordova:** 7.1.3, `onDestroy` → `setHeadless(true)`; 7.2.3, a missing `scheduleProcessingTask` argument.
- **Native Android:**
  - `stopOnTerminate` didn't cancel jobs (2020; 786b557: `save()` skipped a `stopOnTerminate:true` config. The same commit added a silent "no config: cancel by jobId" fallback, so "the job is gone" alone does not catch a revert);
  - an NPE after upgrading (2020);
  - `onBoot` didn't re-arm AlarmManager tasks (2020);
  - headless detection moved to `LifecycleManager` (2022);
  - Android 14 exact alarms (2023);
  - the 5 s duplicate-job guard (2023).
- **Native iOS 4.1.0:** BGTask handlers auto-register from `+load` (UIScene hosts depend on it), `TSBGTask` delay and type persistence, and subscriber counting.
- **Types / docforge:** the `NETWORK_TYPE_UNMETERED`, `NOT_ROAMING` and `CELLULAR` constants were transposed (types `7be684d`, docforge `37af5f2`). (Corrected 2026-11-09: in documentation only — the types' JSDoc `Value:` and table for a day, 9c296a8 → 7be684d, and docforge from 2cec8ae to 37af5f2. No bridge ever shipped a wrong runtime value; the live site was republished 13 minutes after 37af5f2.)

### Suspected defects for the lab to confirm or rule out (SUSPECTED; none reproduced)

Each one that a scenario confirms becomes its own work order.

1. **Capacitor iOS `start()`** is declared `CAPPluginReturnCallback` (`capacitor/background-fetch/ios/Sources/BackgroundFetchPlugin/BackgroundFetchPlugin.swift:13`), so it probably resolves a callbackId, not a status.  **MEASURED 2026-11-13** on the Capacitor iOS host (FIX and FIX-SPM: `start` resolves undefined), a regression from 7.1.0: **WO-008**, done: fixed in the plugin's `3fa169a`.
2. **Android `start()` after `stop()` does nothing.** `stop` destroys the config (`BackgroundFetch.java:166-173`), so `registerTask` logs "failed to find BackgroundFetchConfig" (`:249-251`). Every bridge still resolves `start()`.
3. **A headless class that can't be loaded strands the BGTask.** This happens with a missing Cordova class, a Capacitor `applicationIdSuffix`, or an R8 strip. The BGTask is never finished (`BackgroundFetch.java:280-284`, `BGTask.java:215-219`). (Corrected 2026-11-09: the error does not repeat every 60 s. The timer is one-shot (`BGTask.java:85`), so it logs at delivery, once at +60 s, and again only on onStopJob; the stranded BGTask then shadows later tasks with the same taskId, `BGTask.java:32-39`.)
4. **Capacitor Android has no `onDestroy`/`setHeadless` hook.** With the Activity finished but the process alive, events go to a dead bridge and are never finished. `ProcessLifecycleOwner` never dispatches `ON_DESTROY` (`LifecycleManager.java:161-166`). **MEASURED on Capacitor Android 2026-11-12** (sweep `20261112-113743`: `stop-on-terminate`'s `finish` step and `headless-activity-destroyed` red; React Native green on both): **WO-007**. Green on its fix from sweep `20261113-094121`; the fix also needed React Native's current-Activity rule, after a self-restart regression MEASURED by an `adb` probe (WO-007's Log, 2026-11-13).
5. **Flutter headless burst:** a second event during isolate start-up is stranded until it times out (`flutter/background_fetch/android/.../HeadlessTask.java:114-123`).
6. **iOS stale subscriber:** a subscriber persisted from a previous run, now without a callback, blocks completion until the task expires (`TSBGAppRefreshSubscriber.m:27-43,133-134`, `TSBackgroundFetch.m:358-368`).
7. **iOS reconfigure is ignored:** a new `minimumFetchInterval` is dropped by the `fetchScheduled` guard (`TSBackgroundFetch.m:104`). Flutter's Dart `configure` also binds its callbacks only once (`lib/background_fetch.dart:442`).
8. **The Swift API's `@discardableResult` `onFetch`/`scheduleTask`** remove the listener or stop the task at once if the caller doesn't keep the result (`SwiftInterface/BackgroundFetch.swift:132,147-149,189,210-212`).
9. **A `delay` above 2³¹−1 ms** breaks the `getInt`/`getInteger`/`Integer` casts in RN, Capacitor and Flutter.
10. **RN: a configuration-change recreation leaves the SDK headless** (added 2026-11-09, INFERRED from code). React Native runs the old Activity's `onHostDestroy` on a recreation, and the plugin calls `LifecycleManager.setHeadless(true)` (`RNBackgroundFetchModule.java:113-117`). Nothing resets it: `onHostResume` does not (`:98-103`), and `ProcessLifecycleOwner` sends no ON_START/ON_RESUME when the new Activity resumes within 700 ms. The next fetch, with the app on screen, is then stopped (`stopOnTerminate: true`, the default: `- Stopping on terminate`) or silently stranded (`false`: `HeadlessTask.java:68-70`). `recreate-foreground-android` measures it. **MEASURED** red 2026-11-09 on Lab1 (`Stopping on terminate` with the app on screen): **WO-003**.
11. **iOS: a timed-out fetch is reported to the OS as a success** (added 2026-11-10; PROVEN in source, legacy path MEASURED, device path NOT MEASURED). Once every subscriber has finished, the SDK's `finish` calls `setTaskCompletedWithSuccess:YES` on a BGAppRefreshTask, or the legacy handler with `UIBackgroundFetchResultNewData`, however the fetch ended (`TSBackgroundFetch.m:368-377`). So a fetch the plugin finishes from its onTimeout is reported as a success, which may skew iOS's scheduling of later refreshes. `ios-timeout-sim` measured the legacy half on the Simulator (`newData`, SpringBoard `RetrievedNewData`). The device half needs the manual tier.
12. **iOS (Simulator): `stop()` leaves the legacy fetch armed, and a fetch after it is never completed** (added 2026-11-11; MEASURED on the Simulator, not a device).
    - Where BGTaskScheduler is unavailable, configure() falls back to UIKit's legacy minimum fetch interval (`TSBackgroundFetch.m:117-122`). `stop()`'s `cancelBGAppRefresh` only cancels the BGTaskScheduler request on iOS 13+ and leaves that interval set (`:142-145`).
    - A SpringBoard fetch after `stop()` still reaches `performFetchWithCompletionHandler`, which requests the fetch again (`:182-183`), holds UIKit's completion handler with no listener to finish it, and never calls it when its UIBackgroundTask expires (`:188-196`; `TSBGAppRefreshSubscriber.m:80-96`). SpringBoard records `with result: Error`.
    - `ios-stop-start` measures it: its `stopped` step read red on both channels at native `5de5242` (sweeps `20261111-122633` and `20261111-122826`; captures in git at `3f74ec3`). **WO-004** (`done` 2026-11-12): the fix is native `0670713`, released in TSBackgroundFetch 4.2.1 (`399765c`). `stopped` is green on both channels on `0670713`'s label, `4.1.1-WO-004-0670713` (variants `WO-004` and `WO-004-SPM`, sweeps `20261111-164604` and `20261111-165050`), and, since 2026-11-12, on `FIX` and `FIX-SPM` at 4.2.1 (sweeps `20261112-085802` and `20261112-090249`).
    - Simulator-only on iOS 13+ as far as checked: on a device configure() takes BGTaskScheduler's path and never sets the legacy interval. NOT CHECKED: anywhere else BGTaskScheduler answers Unavailable (an iOS app on a Mac, for one).
      - (Corrected 2026-11-11, WO-004.) Not Simulator-only: an app that does not permit `com.transistorsoft.fetch` sets the legacy interval at `:129-131`, on iOS 13+ and on a device too (PROVEN in source, not measured). (2026-11-12, WO-004's device check: MEASURED on an iPhone for an app with no `BGTaskSchedulerPermittedIdentifiers` key. Apple documents that the key's presence disables the legacy fetch methods on iOS 13+, so that is the device case.) Nor does the interval decide whether the fetch arrives: SpringBoard's fetch reaches the delegate whatever the interval (MEASURED, WO-004 Log).

### How events can be forced (PROVEN from source; each device command is INFERRED until a lab has run it — those marked MEASURED have, see the Log)

Fetch differs from background-geolocation in one fundamental way: **the OS schedules events; no API call causes them.** A lab therefore needs host actions that fire them.

**Android (emulator and device)**

| Event | How to force it |
|---|---|
| Periodic fetch | `adb shell cmd jobscheduler run -f <pkg> 999`, the fetch job id (`BackgroundFetchConfig.java:265,302-308`). Wait ≥ 1.5 s after `configure`: runs < 1 s after `scheduled_at` are ignored (`FetchJobService.java:24-31`). Space repeats ≥ 5 s apart: duplicates are dropped (`:38-51`). **MEASURED** (RN, Android 16): two forced runs 6.4 s apart, two deliveries (`events-fetch-android`). |
| Custom task | `run -f <pkg> <Java String.hashCode(taskId)>`. The log line `registerTask: <id> (jobId: N)` gives the id. |
| Timeout | Withhold `finish` for the SDK's 60 s (`BGTask.java:28,80-85`), or `cmd jobscheduler timeout <pkg> <jobId>` (API 28+; NOT CHECKED on the lab image) → `onStopJob` (`FetchJobService.java:63-76`). |
| Headless | `stopOnTerminate:false`, `enableHeadless:true`. Kill with `run-as <pkg> kill -9` (bg-forge's `AndroidBackend.kill`), then `run -f 999`. **MEASURED** (RN, Android 16, both Lab AVDs): a new process, the RN headless task, finish, `jobFinished` (`termination-calibration`). `am force-stop` instead cancels job 999. |
| Activity destroyed, process alive | bg-forge's `finishNow` (`trigger: finish`), then `run -f 999`. (Corrected 2026-11-09: not `KEYCODE_BACK` — on Android 12+ Back moves a root launcher Activity's task to the back without destroying it, INFERRED; the harness has no back-key cause either.) |
| Boot | `adb reboot` with `startOnBoot:true, stopOnTerminate:false, enableHeadless:true`. Only that combination persists the JobInfo (`BGTask.java:147`). |
| Package replaced | `adb install -r`, which triggers `BootReceiver` via `MY_PACKAGE_REPLACED`. |
| AlarmManager (`forceAlarmManager`) | adb **cannot** fire it, because the receiver is not exported. Wait for it on time; an exact alarm needs `USE_EXACT_ALARM` in the lab app (`BGTask.java:180-189`). |

**iOS**

| Where | What works |
|---|---|
| Simulator | `BGTaskScheduler` is unavailable there; the SDK falls back to the legacy API (`TSBackgroundFetch.m:117-122`). A **lab hook** in the app must drive events: `[[TSBackgroundFetch sharedInstance] performFetchWithCompletionHandler:applicationState:]` for a fetch; `[TSBGAppRefreshSubscriber onTimeout]` for a timeout; `[[TSBGTask get:id] execute]` / `onTimeout` for a custom task. **PROVEN** in this repo on 2026-11-05: LLDB calling `performFetchWithCompletionHandler:` on the DemoApp delivered the event and the finish. |
| Device only | LLDB `_simulateLaunchForTaskWithIdentifier:` / `_simulateExpirationForTaskWithIdentifier:`. A manual tier. |
| Not available | iOS has no headless mode. `stopOnTerminate` is a no-op property (`TSBackgroundFetch.m:388-393`). NOT CHECKED: whether any `simctl` command can fire a real BGTask. |

### How bg-forge's LabKit is built (PROVEN, source)

**Size and scope**
- One Python harness: 22.5k lines. `labkit.py` alone is 11.5k: about 4.8k of library and 6.7k of offline selftest, with 727 checks.
- 79 scenario YAMLs and 15 variants.
- Five platforms (RN, Cordova, Capacitor, Flutter, and native Kotlin/Swift since WO-143), each run on Android and iOS: 10 cells.
- Four Lab devices: AVDs Lab1/Lab2 on emulator-5580/5582, and iPhone 17 Pro Simulators Lab1/Lab2 on iOS 27.2.
- About 15 GB on disk, mostly regenerable.

**How a platform plugs in.** A platform contributes only `app/`, `build.sh <native label> <plugin checkout>` and `lab.yaml`. Native SDK snapshots are pinned by label: `labs/m2` (Maven) and `labs/xcframeworks` (a CocoaPods `:path` pod), each with a provenance file.

**The lab protocol**
- Args go in as base64 launch payloads.
- One log vocabulary: `LAB app=` from the driver, `LAB point=` from native code.
- API hooks and event assertions are scored **on the host only**; the device never learns what is expected.
- A step ends on evidence, not on a timer.
- Every capture records which SDK and plugin it exercised.

**What can be reused for fetch**

| Classification | Components |
|---|---|
| Generic | the `labkit` CLI; `devices.py` (machine-wide claims in `~/Library/Caches/transistorsoft-lab/claims`); `lab_devices.py` + `avd/`; the comparator engine, `apiAssertions`, `eventAssertions` and score/report (`labkit.py:3697-4762`); `_shared/labapi.js` and `labevents.js`. `labevents.js`'s args-then-callbacks `arm()` (`:195-197`) already fits `configure(config, onEvent, onTimeout)`. |
| Mixed | the spec loader, Capture, METRICS, Grace, `backends.py`, `run.py`, `sweep.py`, `summarize.py`, `lab_setup.py`, the native publish scripts. They carry background-geolocation names at known seams: `SDK_TAG`/`SDK_SUBSYSTEM` (`backends.py:39-40`), the iOS tap predicate (`:1291`), `Capture.sdk` reading `transistor_log.db` (`labkit.py:3193-3215`), `STANDING_FIX` and geo moves, `FGS_PROMOTED` (`:4428`), permission and dialog tables (`backends.py:732-806`), the `SUITE` lists (`sweep.py:64-165`), `assert_native` (`run.py:307`), eviction (`run.py:708-714`), `lab_setup` `SUBMODULES`/`published` (`:42-45,227-239`), and `publish_native.sh:38-40`. |
| Specific to background-geolocation | the vocabulary and its State/Config typing, roundtrip/`invalid_values`/declared, the 79 scenarios, platform apps and build scripts, and most of the selftest. |

**Fetch is small by comparison:**
- 7 methods, 10 flat config keys (`BackgroundFetchConfig`, checked against the types by the lab's selftest), no State object.
- 34 `docforge/db` entries, against background-geolocation's 518. All 34 carry `signatures:`.
- The SDK logs with the `TSBackgroundFetch` tag (`Log.d` on Android, `NSLog "[TSBackgroundFetch]"` on iOS); it has no SQLite log.

## Proposed fix

### Approach (DECISION D1)

**Recommended: vendor the core now, extract a shared core later.**

**Phase A (this work order):** build `fetch-forge/labs/` with bg-forge's generic harness files **vendored byte-identical**, with the bg-forge commit recorded in `labs/VENDORED.md`. Fetch-specific "packs" sit on top: vocabulary, metrics, SDK log adapter, host actions, platforms, scenarios and variants. They plug in through the seams listed in Diagnosis. Where a vendored file has to change, change it upstream in bg-forge first (a bg-forge work order) and re-vendor. Never fork it in place.

**Phase B (follow-up, separate work orders in both repos):** extract the vendored files into a shared LabKit core used by both forges (a repo or submodule), with each product as a pack. Gate: bg-forge's `summarize --all` re-scores all ~1,265 existing captures identically, plus one pilot board.

**Alternatives considered:**
- **(B) Extract the core first.** This is the right end state, but it means refactoring an 11.5k-line module while bg-forge WO-027 and WO-143 are in progress.
- **(C) Fetch as a second product inside bg-forge's labs.** Rejected; see "Not an acceptable shortcut".

### CLI and location (DECISION D2)

Use `fetch-forge/labs/` with a root `./labkit`, so bg-forge's commands and README carry over unchanged. The alternative is a `./forge lab …` subcommand.

### Lab devices: shared with bg-forge, never duplicated

**Same devices, same claims.** Use the same four Lab devices and the **same claims directory** and sweep lock (`devices.py:21-22`, unchanged). The two labs then queue instead of fighting over Lab1/Lab2.

**Distinct package ids and evict by prefix (needs a bg-forge change).**
- Fetch lab apps use package ids distinct from `com.transistorsoft.labs.<p>`, e.g. `com.transistorsoft.fetchlab.<p>`.
- Both labs must evict *every* Transistor lab app by package prefix, not just their own `platforms()` (the eviction loop, `run.py:708-714`).
- Why, corrected 2026-11-05 (review of the first slice):
  - A lab app left installed can deliver a fetch during the other lab's capture. Both labs' apps link TSBackgroundFetch.
  - bg-forge's contamination check (`devices.contamination`, `devices.py:167`, called at `run.py:403`) would **not** see it: it reads foreign launch marks and `app=` lines, and a headless fetch process logs neither (only `point=headless` / `point=task-…`).
  - It would show instead in bg-forge's headless metrics (`labkit.py:3171`, `:3378-3431`), which read `point=headless` / `point=task-api` lines from every process.
  - The risk is smaller than first written: run.py force-stops the app before and after every step and at exit, and force-stop cancels the fetch job (MEASURED, `termination-calibration`). A job is left behind only by a run that died before its cleanup.
  - Until eviction lands, the fetch pack scopes the SDK's lines to the app's own processes and scores every other process's SDK / headless / task lines as `foreignLines` (implicit 0) — fetch's side only; a bg-forge capture is not protected by it.
- This requires a bg-forge work order.

### Pack contents (fetch-specific)

**1. SDK log adapter**
- Android: the logcat tag `TSBackgroundFetch`.
- iOS: messages containing `[TSBackgroundFetch]`; there is no os_log subsystem.
- No DB pull.

**2. Vocabulary.** Seeded from `types/background-fetch` (methods, `BackgroundFetchConfig`/`TaskConfig`/`HeadlessEvent`, the `STATUS_*` and `NETWORK_TYPE_*` constants) and cross-checked against `docforge/db` signatures. No State tree; no roundtrip or `invalid_values` tables until a scenario needs them.

**3. Metrics:**
- fetch, timeout and finish counts per taskId;
- headless events;
- `jobFinished`;
- job scheduled/cancelled, read from `dumpsys jobscheduler <pkg>`;
- `Stopping on terminate`;
- `Caught duplicate Job`;
- completion-handler result;
- iOS `finish <id> (n of m)`;
- `crashes` (generic).

**4. Host actions.** Each is new unless marked reused. Built in the first slice: `job:`, `force_stop:`, and the reused `kill:`; the rest are for later slices.

| Action | What it does | State |
|---|---|---|
| `job:` | `cmd jobscheduler run -f <pkg> <jobId>`, honouring the ≥ 1.5 s and ≥ 5 s guards; `expect: present \| absent` says whether JobScheduler should hold the job, and its answer rides in the mark (`said=`). A dated `unspaced:` fires a repeat inside the 5 s guard on purpose, only where the step states `duplicateJobs` (Tier 1, `events-duplicate`) | built |
| `force_stop:` | `am force-stop <pkg>`, after reading the jobs JobScheduler holds (`held=`, the `jobsAtForceStop` metric) | built (added for `termination-calibration`) |
| `kill:` | Reused from bg-forge: `run-as kill -9` | reused |
| `job_timeout:` | `cmd jobscheduler timeout` | later |
| `back` | `KEYCODE_BACK` | later |
| `reboot` | `adb reboot`, then wait for boot | later |
| `reinstall` | `adb install -r` | later |
| iOS `fire:` | Sends the lab hook a command. **DECISION D3** picks the transport: `xcrun simctl openurl <udid> fetchlab://fire?...` handled by the app (INFERRED to work; unverified), or an `at_s` slot in the launch payload. | later (no iOS host yet) |

**5. Platforms: five**
- RN, Cordova, Capacitor, Flutter, and native Kotlin/Swift.
- Start from the existing example apps. The native SwiftUI example has no AppDelegate, so it needs an adaptor for the hook.
- Each host carries the lab hook (iOS) and the reflective probe of fetch state: Android `LifecycleManager.isHeadless`, the configs in SharedPreferences, and iOS subscribers and tasks in NSUserDefaults.

**6. Native pinning**
- Android: `publish_native.sh` adapted to `:tsbackgroundfetch:publishToMavenLocal`, reading the version from `android/versioning/tsbackgroundfetch.properties` first (`tsbackgroundfetch/build.gradle:103-108`).
- iOS: `build_native_ios.sh` adapted to the TSBackgroundFetch scheme. The simulator slice only, ad-hoc signed, as `scripts/build-ios.sh` already does.
- The Cordova build must defeat the plugin's hardcoded `4.1.+` floor, as bg-forge's does for its own.

**7. iOS delivery channel (DECISION D4).** WO-001 makes SwiftPM the main iOS channel. bg-forge's lab pins CocoaPods `:path` pods and disables SwiftPM.
- **Recommended:** add a variant axis (`channel: pods | spm`). That lets the lab run WO-001's open verification items: mixed channels, the one-channel rule, and the CocoaPods freeze.
- The local SwiftPM pin is `forge link-ios`'s local-path rewrite.

### Scenarios

**Tier 1 (the first board):**

| Scenario | What it pins |
|---|---|
| `api-smoke` | every method on every bridge and OS |
| `api-constants` | the transposed NETWORK_TYPE regression |
| `events-fetch-android` | |
| `events-initial-ignored` | |
| `events-duplicate` | |
| `events-task-android` | |
| `events-timeout-sdk` | |
| `termination-calibration` | see below |
| `stop-on-terminate` | |
| `headless-kill` | |
| `headless-activity-destroyed` | suspected defect 4 |
| `restart-foreground-android` | (added 2026-11-13) WO-007's regression: an app that restarts itself |
| `ios-fetch-sim` | |
| `ios-timeout-sim` | |
| `ios-task-sim` | |
| `ios-registration` | UIScene hosts |

`termination-calibration` comes **first**. It compares `am force-stop` with `run-as kill -9` and decides how every headless scenario terminates the app.

**Tier 2:**
- `config-jobinfo-android`, `config-validation-android`
- `alarm-task-android`
- `stop-scope`, `stop-start` (suspected defect 2), `reconfigure` (7), `task-without-configure`
- `headless-kill-timeout` (note RN's 30 s HeadlessJS limit against the SDK's 60 s), `headless-burst` (5), `headless-api-calls`, `headless-missing-class` (3), `headless-relaunch-flutter`, `headless-cold-js-rn`
- `launch-screen-off-flutter`, `boot-persisted`, `package-replaced`, `release-build-headless` (R8 / `vm:entry-point`)
- `ios-fetch-before-configure`, `ios-multi-subscriber`, `ios-stale-subscriber` (6), `ios-stop-start`, `ios-capacitor-start` (1), `swift-overlay-subscription` (8)

**Manual device tier:** `ios-device-bgtask`, using LLDB `_simulateLaunchForTaskWithIdentifier` and `_simulateExpirationForTaskWithIdentifier`.

**Mutation variants** (`must_fail`, as in bg-forge): at least `MUT-no-finish` and `MUT-headless-class-missing`, to prove the scenarios can fail.

### Phases

| Phase | Work |
|---|---|
| 0 | Decisions D1–D4; the bg-forge prefix-eviction work order filed |
| 1 | Vendored core plus `labs/VENDORED.md`; the seam adapters; `./labkit doctor` / `up` / `status` / `down` working against the shared devices |
| 2 | Native pinning for both OSes; the five platform apps building against a pinned label |
| 3 | Tier 1 scenarios, `termination-calibration` first; first board (its captures' `summary.txt` + `run.json` committed); replay baselines kept locally; README |
| 4 | Tier 2; mutation variants; a work order filed for each confirmed suspected defect |
| 5 (separate work orders) | Phase B shared-core extraction |

## Scope check

**What this touches**
- New: `labs/` and `./labkit` in fetch-forge.
- Lab-only host code; no plugin or native source changes. Each plugin needs only what its lab host consumes: a published package or checkout, and `safeExtGet` version overrides that already exist.
- **Cross-repo:** bg-forge needs prefix eviction so the two labs can share devices safely. Every later change to a vendored file goes upstream first.

**What it reads:** `types/background-fetch` and `docforge/db` (vocabulary seed); `native/background-fetch` scripts, adapted rather than modified.

**Disk:** bg-forge's lab is about 15 GB, 8.6 GB of it `platforms/` build output. Keep `labs/platforms/*/app` build output, `labs/m2`, `labs/xcframeworks`, `labs/checkouts` and capture binaries gitignored, as bg-forge does.

**Repo size:** fetch-forge is 5.5 GB.

## Platform parity

| | Android | iOS |
|---|---|---|
| Fetch | forced through JobScheduler (`run -f`) | forced through the lab hook on the simulator; LLDB on a device |
| Custom tasks | forced through JobScheduler | lab hook (simulator); device |
| Timeout | the SDK's 60 s, or `cmd jobscheduler timeout` | lab hook (simulator); device |
| Headless, `stopOnTerminate`, boot, package-replaced, AlarmManager | first-class lab targets | N/A: iOS has no headless mode, and `stopOnTerminate` is a no-op (`TSBackgroundFetch.m:388-393`) |
| iOS-only scenarios | | lifecycle and registration (UIScene, `+load`), subscriber persistence |

**Not yet confirmed (NOT CHECKED):**
- whether a real BGTask can be fired on the simulator by any means other than the lab hook;
- `cmd jobscheduler timeout` on the lab's android-36 image.

## Test plan

- **Selftest:** the harness's offline selftest (vendored core checks plus fetch-pack checks) passes with no devices. Every scenario and variant loads.
- **Termination calibration:** `termination-calibration` runs on both Lab AVDs, and its result is recorded in the Log before any headless scenario is trusted.
- **First board:** tier 1 on 5 platforms × 2 OSes, its captures' `summary.txt` and `run.json` committed (the scored result, as in bg-forge); the full-window capture set copied to `labs/baselines/<date>-<label>/` for `summarize.py --replay-end` / `--trace-diff` (gitignored and local, as in bg-forge). Each mutation variant fails as intended (`must_fail`).
- **Device sharing:** a bg-forge sweep and a fetch sweep started back to back on the same machine queue on the shared claims and neither capture is contaminated. This needs the bg-forge eviction work order.
- **Manual tier:** `ios-device-bgtask` on one physical iPhone, documented step by step.

## Out of scope

- Fixing any of the suspected defects. Each confirmed one gets its own work order.
- Phase B shared-core extraction: its own work orders in both repos.
- Changes to bg-forge's lab beyond the prefix-eviction work order.
- CI or cloud runners: the lab is a local Mac with emulators and simulators, as in bg-forge.
- Android physical devices.

## Not an acceptable shortcut

- **(C) Fetch as a second product inside bg-forge's labs.** Mechanically the cheapest (devices, claims and eviction are already unified, and TSBackgroundFetch is already linked into every background-geolocation lab app), but:
  - the harness is single-product by construction: one vocabulary singleton (`labkit.py:188-197`); a closed `platforms()` world that every API scenario must list or excuse (README `:379-386`), so 4–5 fetch platforms would force edits to all 79 background-geolocation scenarios and the reverse; a single `native:` label per variant;
  - `lab_setup` assumes `TSLocationManager.xcframework` (`lab_setup.py:229`);
  - the fetch sources, work orders and releases live in fetch-forge, so the lab's evidence would sit in a different repo from the code it judges.

  Doing C properly needs the same core/pack split as B anyway.
- **A plain fork of the harness** (copy, then edit freely). It recreates exactly the copy-adapted forks bg-forge WO-026 was written to end, and every hard-won rule (claims, Grace, preflight/App Nap, contamination, transport limits) would then be maintained twice. Vendored files stay byte-identical with a recorded commit.
- **Waiting for the OS to schedule real fetches.** `minimumFetchInterval` is at least 15 minutes and timing is up to the OS. Force events with JobScheduler or the lab hook.
- **Firing events inside the SDK's guards.** A `run -f` less than 1 s after scheduling, or a repeat within 5 s, is dropped on purpose (`FetchJobService.java:24-31,38-51`). A scenario that does this will show false failures. The one exception (2026-11-09) is a step that measures the guard and asserts the drop: each such `job:` carries a dated `unspaced:`, which the pack accepts only where the step states `duplicateJobs` as a number (`events-duplicate`). `events-initial-ignored` fires nothing inside a guard: the run it measures is JobScheduler's own, at configure().
- **`_simulateLaunchForTaskWithIdentifier` on the simulator.** It works on a device only; `BGTaskScheduler` is unavailable on the simulator. An iOS `scheduleTask` rejection on the simulator is expected (`BGTaskSchedulerErrorDomain` code 1), not a defect.
- **Using `am force-stop` to "terminate" in a headless scenario.** Force-stop cancels the app's fetch job (MEASURED 2026-11-05 by `termination-calibration` on both Lab AVDs: `Could not find job 999` afterwards), so a headless scenario would test nothing. Use `run-as kill -9`, which is what bg-forge's `kill` does and which keeps the job. Not yet measured: a custom task's job, and AlarmManager tasks.
- **A separate claims directory or sweep lock.** The two labs would then use Lab1/Lab2 at the same time and corrupt each other's captures.
- **Firing the AlarmManager receiver via adb.** It isn't exported. Scenarios must wait for the alarm on time.
- **Copying bg-forge's vocabulary typing** (State tree, roundtrip, `invalid_values`, declared). Fetch has no State object and 10 flat config keys. Seed from `types/background-fetch`.
- **Scoring from an SDK SQLite log.** Fetch has none. Use the `TSBackgroundFetch` logcat tag and the iOS `[TSBackgroundFetch]` messages.

## Verification

- [x] Decisions D1–D4 recorded in the Log
- [x] bg-forge prefix-eviction work order filed and done (bg-forge WO-191, `done` 2026-11-09: on-device eviction on Android and iOS, and D4)
- [x] `labs/VENDORED.md` names the bg-forge commit, and the vendored files are byte-identical with it
- [ ] `./labkit doctor` / `up` / `status` / `down` work against the shared Lab devices
- [x] Offline selftest passes
- [x] `termination-calibration` result recorded
- [ ] Tier 1 board green, or each failure linked to a work order; board captures (`summary.txt` + `run.json`) committed; full-window replay set saved under `labs/baselines/`
- [ ] Mutation variants fail as intended
- [x] Back-to-back bg-forge and fetch sweeps: no contamination (Android Lab1, api-smoke, 2026-11-08/09: bg-forge `20261108-133031`, fetch `20261108-133328` and `20261108-155938`, bg-forge `20261109-083338`, each PASS; iOS Lab1, react-native, 2026-11-11: bg-forge `20261111-121719` (api-smoke), fetch `20261111-121805` (api-smoke-ios), bg-forge `20261111-121932`, each PASS)
- [ ] Manual iOS device tier run once and documented
- [ ] Each confirmed suspected defect has its own work order

## Log

- 2026-11-05 — created at Chris's request ("A LabKit implementation for background-fetch like bg-forge/labs").
  - Facts come from two read-only research agents (LabKit architecture with coupling classification; the fetch test surface, event triggers and regression history).
  - The only device evidence is from WO-001's session: an LLDB-driven `performFetchWithCompletionHandler:` on the iOS simulator DemoApp delivered fetch → finish.
  - Nothing else has been run.
- 2026-11-05 — **approved** by Chris ("approved") with the recommended decisions, and moved to in-progress on branch `feat/WO-002-fetch-labkit`.
  - **D1:** vendor bg-forge's harness core byte-identical, with the commit recorded (`49d38d47f`, bg-forge `master`), plus fetch packs; extract a shared core later.
  - **D2:** `fetch-forge/labs/` plus a root `./labkit`.
  - **D3:** iOS events through a lab hook triggered by `simctl openurl` (to be verified), with a launch-payload `at_s` slot as the fallback.
  - **D4:** a `channel: pods | spm` variant axis.
  - **First slice:**
    - the vendored core with `./labkit doctor` / `up` / `status` / `down`;
    - native pinning;
    - React Native on Android;
    - the scenarios `termination-calibration`, `api-smoke` and `events-fetch-android`.
- 2026-11-05 — **first slice built** on `feat/WO-002-fetch-labkit` (not committed when this entry was written).
  - **Vendored core (D1).** 16 files byte-identical with bg-forge `49d38d47f` (`labs/VENDORED.md`, sha256 and mode per file). `labs/harness/vendor_check.sh` re-extracts each from bg-forge and passes.
  - **The pack.** Every fetch difference is in `labs/harness/fetch_pack.py`. It rebinds names in vendored modules after import, each with a seam row naming the vendored line (`./labkit pack`). `./labkit` activates it in every process the harness starts (`labs/harness/pack/sitecustomize.py`); a process that asked for it and cannot apply it exits 2.
  - **Native pin.** `com.transistorsoft:tsbackgroundfetch:4.1.1-master-5de5242` in `labs/m2`, from a detached worktree of native at `5de52423e` (dirty no; AAR sha256 `74b20be4…`), by `labs/harness/publish_native_fetch.sh`. Android only; no iOS pin yet.
  - **Platform.** React Native on Android: `labs/platforms/react-native`, package `com.transistorsoft.fetchlab.react`, RN 0.88.0. Its build resolves `tsbackgroundfetch` only from `labs/m2` and refuses an APK whose resolved version or AAR sha256 is not the label's. The plugin checkout is staged as a copy, so Gradle never writes into the submodule.
  - **Plugin under test.** The react-native checkout was on `fix/WO-001-spm-first` at `2acdc21` while the parent pins `75d3ed0` (4.4.2). The difference touches only iOS, podspec, changelog and `package.json` `swiftpmConfig`, so the Android plugin built is 4.4.2's either way (`labs/harness/variants/FIX.yaml`).
  - **Scenarios.** `termination-calibration`, `api-smoke`, `events-fetch-android`.
  - **Selftest.** `./labkit selftest` runs `fetch_selftest.py` (132 offline checks: activation through sweep's own launcher, the vocabulary against `types/background-fetch`, the loader, the metrics, the host actions, the drift guard, every shipped scenario and variant), the vendored `slots_selftest.js`, and `vendor_check.sh`. bg-forge's 727-check `_selftest` is bg-geo data and is not run.
  - **CLI.** `./labkit up --os android` and `down --os android` started and stopped both Lab AVDs twice (14:16 and 13:41 runs); `status` and `doctor` work. iOS Simulators: not exercised (no iOS host yet).
- 2026-11-05 — **decisions by Chris** on the first review's two open questions:
  - **The `run_host` copy is kept, with a drift guard.** bg-forge's host-action dispatch is closed (`run.py:581-601`), so the pack runs `job:` / `force_stop:` on a ~30-line copy of `run.run_host`'s wait-then-act loop. This is a deliberate exception to "never fork in place" (Approach) and "A plain fork" (Not an acceptable shortcut). Condition: `fetch_pack.PINNED` holds the source sha256 of `run.run_host` and of every other vendored function the pack copies or re-implements, and the pack refuses to run (exit 2) when a re-vendor changes one. A bg-forge work order for an `ACTION_HANDLERS` seam deletes the copy.
  - **`termination-calibration`'s force-stop step keeps the measurement:** `job: 999` with `expect: absent`, scored green when JobScheduler no longer holds the job. Rejected: dropping the `job:` action (the step would no longer measure) and leaving the step red by design.
- 2026-11-05 — **`termination-calibration` result (MEASURED), on both Lab AVDs.** React Native, Android 16 / API 36, Play services 263635035; native `4.1.1-master-5de5242`, plugin `2acdc21`.
  - **`run-as kill -9` keeps the fetch job; `am force-stop` cancels it.** So every headless scenario terminates with `kill: true`, never `force_stop`.
  - **Kill, Lab1** (sweep 20261105-141801): `registerTask … (jobId: 999)` 14:18:03.303 → pid 4103 died 06.466 → `run -f … 999` 09.725, mark `said=Running_job_FORCED` → `Start proc 4162 … for service … FetchJobService` → `- Background Fetch event received` 09.940 → RN `point=headless event=fetch` 10.010 → `- finish:` and `- jobFinished` 11.025 → job 999 still registered at the step's end.
  - **Kill, Lab2** (14:16, kept in `labs/baselines/2026-11-05-termination-calibration-lab2-141801`, gitignored): the same sequence — pid 3223 died 14:16:30.535, run 33.833, received 34.043 (new pid 3939), headless 34.118, finish and jobFinished 35.123, job 999 still registered.
  - **Force-stop, Lab1:** `registerTask` 14:18:50.779; JobScheduler held 999 just before (mark `held=999`, read from `dumpsys jobscheduler`); `Force stopping com.transistorsoft.fetchlab.react` 53.941; `run -f … 999` 57.317 answered `Could not find job 999 in package com.transistorsoft.fetchla…` (`said=`); no process started, no SDK or headless line; no job of the package at the step's end.
  - **Force-stop, Lab2:** `registerTask` 14:17:14.657, `held=999`, force-stop 17.804, run 21.183 answered `Could not find job 999…`.
  - **Run 1** (Lab1, 13:04-13:05, with the step as first specified, force-stop then a plain `job: 999`): kill green, force-stop red `actionsDone action1=missed(no-job)`. That is the same finding scored as a failure; its capture is `labs/baselines/2026-11-05-termination-calibration-run1` (gitignored).
  - All green with the current file: sweeps 20261105-134121 and -141801 (Lab1) and the Lab2 runs at 13:44 and 14:16. Committed captures are sweep 141801's (Lab1). A capture path has no device in it, so a later run of the same cell overwrites the earlier one; Lab2's raw logs survive only in the gitignored baseline, and their decisive lines are quoted here.
  - **Consequences.**
    - run.py force-stops the app before and after every step (`backends.Adb.terminate`), which cancels its jobs. Every step configures again (the RN driver does at boot), and no job carries across a step boundary except through a `process: live` step.
    - Not yet measured: whether force-stop also cancels a custom task's job or an AlarmManager task. The finding is worded for job 999 only.
- 2026-11-05 — **other observations from the first slice (MEASURED unless marked)**.
  - **`api-smoke`:** `stop(taskId)` then `stop()` leaves the app holding no job (jobIds `-` at the step's end, read before run.py's end-of-step force-stop). Android `status()` and `start()` answer 2 whatever happens, which is why the scenario also asserts jobs and configureOutcome.
  - **`events-fetch-android`:** two forced runs 6.4 s apart give two deliveries to `configure@0` with the bare taskId `react-native-background-fetch`; no duplicate-job drop. At configure, JobScheduler starts the periodic job immediately and the SDK ignores it (`onStartJob returned false`, < 1 s after scheduling) — `events-initial-ignored` (tier 1) should pin this.
  - **`- registerTask:` proves only that the SDK asked.** It is logged before `BGTask.schedule()`, whose result is discarded (`BackgroundFetch.java:259-261`, `BGTask.java:169`). JobScheduler's side is read from `dumpsys` (`jobIds`, `jobsAtForceStop`).
  - **BOOT_COMPLETED at launch.** On Android 16, a launch after an `am force-stop` of an app already launched delivers BOOT_COMPLETED to the SDK's BootReceiver, and run.py force-stops before every step. It does not arrive after a fresh install: Lab1's kill step had none, Lab2's, where the install was skipped, had one.
    - SUSPECTED, not reproduced: the SDK's `onBoot` clears a `startOnBoot:false` config off the UI thread about 0.3 s before configure() saves it (`BackgroundFetch.java:101-121`). If the clear lands after the save, a later headless start finds no config.
    - The `bootBroadcasts` metric records it in every step.
    - Boot scenarios (tier 2) must key on a real `adb reboot` mark, not on BootReceiver lines.
  - **Foreign apps wake on the Lab devices.** In Lab2's kill step, `com.transistorsoft.backgroundgeolocation.react` (bg-geo's RN example, not a lab app) was started for a boot broadcast. It logged nothing of TSBackgroundFetch's (`foreignLines` 0).
- 2026-11-05 — **two review rounds**, read-only, before commit. Round 1: one reviewer after the build. Round 2: three independent reviewers (pack code, device evidence, docs and this work order), each should-fix finding then checked by a refuter. Applied:
  - The drift guard: `_rebind` refuses a vanished seam, `_extend` refuses a name the vendored side grew, and any patch-time failure exits 2. `CALLBACK_ARG` and `FGS_PROMOTED` are derived from the vendored patterns.
  - `Capture.sdk` counts only processes tied to the capture's package (`point=appCreate process=<pkg>` or `Start proc <pid>:<pkg>/`; on a `process: live` step also the driver's `app=boot` pid). `foreignLines` (implicit 0) counts every other process's SDK, `point=headless` and `point=task-` lines, which bg-forge's headless metrics would otherwise count as the app's.
  - New metrics:
    - `configureOutcome` (implicit `ok`; `-` on a `process: live` step; `unsettled=<n>` for a configure() that never settled). It is an early metric, and the evidence end waits for a pending configure.
    - `jobsRegistered`, `jobsAtForceStop`, `bootBroadcasts`.
  - `job:` gained `expect: present | absent` and records JobScheduler's answer as `said=`. `force_stop:` records `held=`.
  - `api-smoke` asserts jobs and `measure_from: launch`. The selftest now loads every shipped scenario and variant.
  - Docs: `labs/README.md` (a Pinning section, the driver's configure lines, process scoping, the drift guard's limits); `labs/VENDORED.md` (the scan's scope); `labs/.gitignore` (`platforms/*/.stage/`). This work order's stale labels were corrected (the device-run note, "INFERRED" device commands, force-stop "NOT CHECKED", 14 → 10 config keys, the prefix-eviction reasoning, the host-action table, "baselines committed").
  - **Declined:**
    - `npm ci` in the RN build: bg-forge's RN lab runs `npm install`, and `npm ci` would wipe node_modules on every build.
    - Recording the linked AAR's sha256 in each `run.json`: a follow-up. Today the build-time check plus the source stamp tie the APK to the label.
- 2026-11-05 — **upstream seams the pack works around** (for bg-forge work orders; Phase 0's prefix eviction first):
  - prefix eviction of every Transistor lab app (`run.py:708-714`), plus process scoping in bg-forge's headless metrics and `devices.contamination` for `point=headless` / `point=task-` lines;
  - `ACTION_HANDLERS` for host actions (`run.py:581-601`, `labkit._validate_moves` `ACTION_DOES` `:1565`), which deletes the `run_host` copy;
  - a pack hook imported by `labkit.py` itself (so a bare `python3 run.py` cannot run bg-geo's seams in this repo), plus hooks for headless names (`labkit.py:3383-3411`), implicit expectations, evidence, the SDK log adapter and per-capture extras;
  - `lab_devices up/down --name Lab1|Lab2` (today both start together);
  - a per-product native publish descriptor for `publish_native.sh` and `lab_setup` (`published`, `ensure_native`).
- 2026-11-05 — **state.** Verification: D1–D4, VENDORED, the selftest and the calibration are ticked.
  - Not ticked:
    - `doctor` / `up` / `status` / `down` (Android only so far);
    - the bg-forge prefix-eviction work order (not filed);
    - the tier 1 board (3 of 15 scenarios, 1 of 10 cells);
    - mutation variants;
    - back-to-back sweeps;
    - the manual iOS tier;
    - suspected-defect work orders.
  - Next slices: the remaining tier 1 scenarios on RN Android; the iOS pin and hook (D3, D4); the other four platforms.
- 2026-11-07 — **Re-vendored onto bg-forge WO-191, and the pack moved onto its hooks** (uncommitted, awaiting Chris's diff review). Branch `feat/WO-002-revendor-wo191`, from `master` `05b5959`.
  - **The upstream work order:** the seams listed on 2026-11-05 became bg-forge WO-191, Parts 1–5. Its status there is `verify`: the code is in, its device proof is Chris's.
  - **Vendor commit:** `23f448c42`, the WO-191 branch tip. bg-forge `master` (`dc13cac37`) held Parts 1–4 then. `23f448c42` adds Part 5, and only Part 5's four files differ. The commit stays in `master`'s history once merged, so `vendor_check` holds either way.
    - Eight of the 16 vendored files changed: `labkit`, `backends`, `run`, `devices`, `summarize`, `lab_devices`, `lab_setup`, `inventory`. `VENDORED.md` records every sha256, mode and line count.
  - **The new `labs/harness/lab_product.py`:** fetch-owned, at a path bg-forge does not have. The vendored `labkit.py` loads it and calls `register(labkit)`, which calls `fetch_pack.register()`.
    - It refuses (`labkit` exits 2) without `FETCH_LABKIT_PACK=1`, without the activation, or with another checkout's pack: WO-191 Part 3 was narrowed to labkit's seams, so a process without the activation would mix fetch's labkit seams with bg-geo's backends and run.
  - **Moved onto hooks:**
    - `Capture.sdk` replacement → `SDK_LOG`;
    - the `IMPLICIT`/`EARLY_METRICS` rebinds → in-place additions;
    - the `evidence_state` wrap → `EVIDENCE`;
    - the `Adb.end_log` and `run_step` wraps → `CAPTURE_EXTRAS`;
    - the vocabulary's `enums.Event` convention → `HEADLESS_NAMES`, and the entry is removed;
    - the `_validate_moves` wrap (a `kill` stand-in) and the `run_host` companion runner → `ACTION_HANDLERS` `job` (`keys=("expect",)`; a repeat found by identity) and `force_stop`;
    - the `lab_setup.published`/`ensure_native` copies and the `inventory` rebind → `NATIVE`. Fetch's own Android slot calls `publish_native_fetch.sh` in a worktree named `native`, as before; the iOS slot stops at "WO-002 phase 2".
    - `CALLBACK_ARG`, `FGS_PROMOTED` and the `_validate_hooks` and `expectations` wraps moved into `register()` verbatim, so `labkit` gets no post-import patch.
  - **Deleted:** those copies, their four PINNED rows, `_fetch_runner`, the `GRADLE_PLACEHOLDERS` rebind (no reader on fetch's slot) and `threading`.
  - **Kept, for Phase B:** the activation and the `backends`/`run`/`sweep`/`lab_setup` rows, including `SUBMODULES` (WO-191 D4 option A).
  - **Every seam row re-cited** against the new lines (`./labkit pack`).
  - **Behaviour:**
    - All 10 captured steps (4 board captures, 6 `termination-calibration` baselines, from the WO-002 worktree) re-score byte-identical: every metric row, every verdict.
    - The review's old/new differential found no difference in what loads or refuses, the resolved steps, runner calls and marks, SDK lines, evidence, expectations, jobscheduler.txt or the native setup commands, beyond the ones below.
  - **Intended differences** (each in README or here):
    - The metric names `headlessEvents.locationerror` and `headlessFired.locationerror` are gone: a bg-geo name that fetch never used.
    - A bare process (no `FETCH_LABKIT_PACK`) now exits 2, where it ran "inert" with bg-geo's seams.
    - **Actions share one loop:** `job`/`force_stop` now share `run_host`'s single loop, so a slow one delays an action due at the same time, and a failing one stops the rest. No shipped scenario shows it: `termination-calibration`'s kill→job chain moves by one 0.25 s poll.
    - **iOS stop:** it no longer makes a `native/background-fetch` worktree before stopping.
    - **Capture timing:** `jobscheduler.txt` is written after `logcat.txt`, so a failed read keeps the log. run.json `timings` show a `capture_extras` phase and a shorter `end_log`.
    - **Wording:** some refusal texts differ for the same inputs (vendored checks run first).
    - **Key order:** a resolved item keeps its author's key order.
  - **Fetch selftest:** 110 → 140 checks, all PASS with `types/background-fetch` checked out. `slots_selftest` and `vendor_check` pass.
    - Checks that pinned the old rebinds now check the hooks.
    - The runner test drives the vendored `run_host`.
    - New: `test_hooks` (`CAPTURE_EXTRAS`; `NATIVE`'s `published()` and both slots through the real `ensure_native`; `inventory`; the `check_repo` exit-2 pass-through), the repeat budget with equal items, each half of the guard, a symlinked harness path, and another checkout's pack.
  - **Mutants:** 17, each failing a named check.
  - **Review:** read-only; a Sonnet-high behaviour differential, an Opus-max guard and activation lens, a Sonnet-medium docs/scope/tests lens, and verifiers on the other model. Fixed:
    - **Medium, verified real:** the README still described the pinned `run_host` copy.
    - **Medium, verified real:** the guard passed when the active pack's hook would not patch this harness (a symlinked path, which the pack compared by `abspath` while Python uses the realpath; or another checkout's pack). The pack now compares real paths, and the guard requires this harness's own pack.
    - **Lows:**
      - the pack's `check_repo` wrapper swallowed labkit's exit 2 as "missing variant";
      - the selftest run on its own exited 2;
      - stale citations in `VENDORED.md`, `FIX.yaml` and the selftest docstring;
      - no `inventory` check.
    - **Not fixed (pre-existing, out of scope):** two pack dirs on `PYTHONPATH` make the sitecustomize shims chain each other to `RecursionError`. It needs a realpath compare and a sentinel in `pack/sitecustomize.py`; worth its own small change.
  - **Verification:** "bg-forge prefix-eviction work order filed and done" stays unticked. It was filed and its code is in (WO-191 Part 1), but its on-device proof is Chris's. "Back-to-back sweeps" still waits for those runs.
- 2026-11-08 — **Committed** (`80a0b26` labs, `b6450b2` Log) after Chris's diff review.
- 2026-11-08 — **The pack's sitecustomize recursion, fixed** (uncommitted, awaiting Chris's diff review), on Chris's approval of the plan.
  - **Diagnosis** (pre-existing; found by the re-vendor review): `pack/sitecustomize.py` chained the first other `sitecustomize.py` on `sys.path`, by `abspath`. A second fetch pack on `PYTHONPATH` counted as "other" and chained the first one back, until `RecursionError`, and every harness process exited 2.
    - Reproduced both ways: another checkout's pack (`eval "$(./labkit env)"` in the main checkout, then `./labkit selftest` in a worktree), and this pack spelled through a symlink.
  - **Fix:** the shim skips any fetch pack's shim (a pack dir beside a `fetch_pack.py`) and chains the first other one, the interpreter's own (Homebrew's here), comparing real paths. `./labkit` puts its own checkout's pack first, so that one loads. A hand-run shell whose first pack is another checkout's now gets lab_product's "another checkout's" refusal instead of a recursion.
  - **Proof:**
    - The selftest's new `test_shim` covers two packs, and a symlinked spelling first. Each loads the first pack and chains exactly the sitecustomize a bare interpreter imports. 140 → 141 checks, PASS.
    - Mutants: no skip of fetch shims, and never chaining anything, each fail it. Reverting the candidate compare to `abspath` passes, as an equivalent mutant: the skip rule alone already catches a symlinked spelling, so the realpath compare is defence in depth.
    - The documented case, run for real: the main checkout's env, then `./labkit selftest` here, PASS. With `HEAD`'s shim in the same shell, `RecursionError`.
- 2026-11-08 — **Committed** (`78b9ba7` labs, `b704bc1` Log) after Chris's diff review. Both of this branch's commits are merged in `master`: the re-vendor in `f03a087`, the sitecustomize fix in `e744105`.
- 2026-11-09 — **Back-to-back sweeps with bg-forge: no contamination** (Chris's runs on Android Lab1 `emulator-5580`, checked from their captures). The full account is in bg-forge WO-191's Log, 2026-11-09.
  - **fetch's side first:** `./labkit setup --os android` (`setup-20261108-133239`) published `4.1.1-master-5de5242` into the main checkout's `labs/m2` (commit `5de52423e1c5`, `dirty=no`) and built the react-native app.
    - The fetch sweep before it (`20261108-133134`) stopped at its build: the label was not in `labs/m2` yet, and the build's guard refused. Nothing reached the device.
  - **The sweeps,** api-smoke, each with `--devices 1 --build stale --no-uninstall`. A sweep uninstalls its own Android app after its last cell, so without `--no-uninstall` the next lab's sweep finds nothing to evict.
    - bg-forge `20261108-133031`, PASS: the baseline. No fetch app was installed yet.
    - fetch `20261108-133328` and `20261108-155938`, PASS, 43 s each. `evicted`: `com.transistorsoft.backgroundgeolocation.react` and `com.transistorsoft.labs.react`. `foreignTransistorApps`: the first. The only `Start proc` line is `fetchlab.react`'s.
    - bg-forge `20261109-083338`, PASS. fetch's app had been launched just before it, with job 999 run and scheduled. The step evicted it, and the force-stop cancelled the job (`get-job-state … 999` → `Could not find job 999`).
    - `summarize` scores every capture PASS, with no `CONTAMINATED`.
  - **Still open in this box's neighbours:**
    - "bg-forge prefix-eviction work order filed and done": WO-191 is filed but still `verify`, with iOS eviction, parity and D4's `setup --os ios` open.
    - The fetch captures from these sweeps are not committed. That belongs to the Tier 1 box.
- 2026-11-09 — **bg-forge WO-191 is `done`**, so the prefix-eviction box is ticked. The details are in WO-191's Log, 2026-11-09.
  - **iOS:** bg-forge's react-native api-smoke on the Lab1 Simulator uninstalled a `com.transistorsoft.fetchlab.` app at its first step. The app was a stand-in, bg-forge's `NativeLab.app` re-identified as `com.transistorsoft.fetchlab.standin`, because fetch has no iOS app yet. Eviction matches on the prefix alone, so phase 2's real app takes the same path; its first iOS run's `evicted` will show it.
  - **D4:** bg-geo's `./labkit setup --os ios` rebuilt and published its label through Part 5's default iOS slot. fetch's own iOS slot (`fetch_pack._native_ios`) still stops at "WO-002 phase 2".
- 2026-11-09 — **Tier 1 on react-native Android: eight scenarios and one measurement** (uncommitted, awaiting Chris's diff review), on Chris's approval of the plan. Branch `feat/WO-002-tier1-android`, from `master` `efe59ce`.
  - **How it was designed.**
    - Five read-only research agents covered: the native SDK and RN bridge at the pin, the harness, the RN driver, the regression history, and bg-forge's precedents. They read the native pin `5de5242`, the RN plugin `c6dff5f` (now `a3c6996`, which changes only npm publishing, not `android/`, `index.js` or `src/`), and the measured captures.
    - Three adversarial reviewers then read the draft: one for harness validity, one for device behaviour, one for regression coverage.
    - Their 4 blockers were load refusals: a hook id, missing `status` hooks, and a configure declaration without `args`/`returns`.
    - Their 4 majors, all fixed in what was built:
      - a timeout metric that floored at the 60 s boundary;
      - a warm headless job with only ~0.3 s of margin past the SDK's duplicate window;
      - RN 4.4.2 left unpinned by a latency recorded as `any`;
      - a control job inside the initial run's 5 s window, which hid a revert of c88f7d8.
  - **Scenarios** (`labs/harness/scenarios/`, all in SUITE):
    - `api-constants`: the eight constants probed against the vocabulary.
    - `events-initial-ignored`: configure()'s immediate run ignored; a control run 6 s later delivered.
    - `events-duplicate`: job 999, then a custom task, then 999 `unspaced` at +3 s (dropped), then 999 `unspaced` at +6.5 s (delivered). This pins the 5 s window, the queue (not 9f75ea1's single slot), and that a dropped run does not restart the window.
    - `events-task-android`: scheduleTask, the task fired by its hashCode, then `expect: absent`.
    - `events-timeout-sdk`: finish withheld, the SDK's 60 s timeout, about 95 s a cell.
    - `stop-on-terminate`: a kill step and a finishNow step, each with job present, then absent. It pins both halves of 786b557.
    - `headless-kill`: cold then warm job. It pins 4.2.6, 4.2.7's start/end lines, and 4.4.2 (latency `<500` ms). 4.2.7's isTaskRunning guard behaviour cannot be pinned on RN 0.88.
    - `headless-activity-destroyed`: RN's control for suspected defect 4.
    - `recreate-foreground-android`: the measurement for suspected defect 10, PREDICTED RED.
  - **Pack** (`fetch_pack.py`):
    - **`job:` gains a dated `unspaced:`.** It skips the host's 5.5 s repeat wait and is refused unless an earlier action fires the same job and the step states `duplicateJobs` as a number. The mark carries `unspaced since_ms=`.
    - **New metrics:**
      - `jobStops`: JobScheduler's `Job history:` STOP reasons, windowed by the host clock now written in jobscheduler.txt's header (`host_ms=`), else run.json's capture_extras phase;
      - `jobsCancelled`;
      - `rnHeadlessInit` / `rnHeadlessStarts` / `rnHeadlessEnds` / `rnHeadlessErrors`;
      - `headlessNoTask`;
      - `headlessLatencyMs`;
      - `driverEvents` / `driverFinishes`;
      - `appProcesses`;
      - `fetchTimeoutSkewMs`;
      - `lifecycleTally`.
    - No driver change. No vendored file touched: `vendor_check` passes.
  - **Offline half of api-constants:** the selftest now holds the types package's JSDoc `Value: N` and its types.ts tables to the vocabulary. That is where the NETWORK_TYPE transposition shipped.
  - **Selftest:** 141 → 164 checks, PASS. Re-scored on today's real captures (main checkout, gitignored):
    - events-fetch-android: `jobStops` `999:app_called_jobFinished=2,999:onStartJob_returned_false=1`, the pattern events-initial-ignored asserts;
    - termination-calibration's kill step: `appProcesses` 2, `rnHeadlessInit`/`Starts`/`Ends` 1/1/1, `headlessLatencyMs` 71.
  - **Corrections to this work order** (amended in place above, each marked 2026-11-09):
    - **`onStartJob returned false`** is JobScheduler's job-history stop reason, not an SDK line. The SDK logs nothing on that path (`FetchJobService.java:26-31`). This corrects the 2026-11-05 Log's wording.
    - **The Activity-destroyed cause is `finishNow`,** not `KEYCODE_BACK`.
    - **Suspected defect 3** does not repeat every 60 s.
    - **RN 4.2.7's isTaskRunning guard** cannot be pinned on RN 0.88. A revert of b640726 still shows, because its start/end lines go missing.
    - **The NETWORK_TYPE transposition** was in documentation only.
    - **786b557** has two halves.
    - **New suspected defect 10:** an RN recreation leaves the SDK headless.
    - **"Not an acceptable shortcut"** now names its one exception, `unspaced:`.
  - **The docs site** (checked at Chris's request): fetch.transistorsoft.com shows the correct NETWORK_TYPE values on every page and in its search index (`Last-Modified` 2026-06-29 16:09:58 GMT, 13 minutes after 37af5f2). The local `deploy/gh-pages` ref is behind its remote (`8a2d8aa`). fetch-forge's own `origin/gh-pages` (`ac1bb1b`, April) still carries the wrong values but is not what the site serves.
  - **PREDICTED, for the first board to settle:**
    - the dropped duplicate's stop reason, `onStartJob returned false`;
    - the one-shot task's job gone after its finish;
    - whether RN 0.88's JS timers run after its Activity is destroyed (headless-activity-destroyed's 1 s finish);
    - the first `[BGTask] timeout` line in any capture;
    - recreate-foreground-android red. If it is, file a work order for suspected defect 10.
  - **Not pinned:**
    - the behaviour of RN 4.2.7's isTaskRunning guard (its log lines are pinned);
    - HeadlessTask's old-architecture branch (the lab app is bridgeless);
    - the R8 keeps (Tier 2's `release-build-headless`);
    - the 1000 ms threshold's exact value, because no run between ~0.2 and 0.9 s after scheduling can be forced.
  - **Review and mutation, after the build.**
    - **Two read-only reviewers** read the built change: one on the pack code, run against the real captures; one on the scenarios, against the source. They found no blocker or major issue. Eight minor findings, all applied:
      - the action handler never ran with `unspaced`;
      - taskId pairing and the header's `host_ms` were not really exercised by the fixture;
      - `headlessLatencyMs` counted a headless timeout as a hand-over (now `event=fetch` only);
      - 4.2.7, not 4.2.6, added the start/end lines;
      - api-smoke's history shows a cancelled second run, not a second ignored one;
      - `jobsRegistered` is a set, so it cannot show "asked once";
      - the README's `lifecycleTally` example was in the wrong order;
      - the check count.
    - **Mutation testing:** 30 mutants of the new pack code, each in its own scratch copy of the harness, and each fails the selftest. They cover every `unspaced` rule, the no-wait primitive and the handler, the `host_ms` header, `jobStops`' window, row, package, block, mark and clock rules, the age parser, and each other new metric's scoping, pairing and arithmetic. The baseline passes.
  - **Next:** Chris's device run, `./labkit sweep --os android --devices 1 --build stale` (twelve scenarios, about 12 minutes; the first three took 184 s on 2026-11-09).
- 2026-11-09 — **The first board column: React Native on Android, Lab1.** Chris ran the sweep from the main checkout, 11:33–11:43, after the Tier 1 merge (`303a51f`).
  - **Inputs:** Lab1 `emulator-5580`, Android 16 / API 36, Play services 263635035. Native `4.1.1-master-5de5242` (`5de52423e1c5`, clean); react-native plugin `a3c6996` (clean).
  - **Result: 13 of 14 steps PASS** (12 scenarios). `recreate-foreground-android` FAILs, as predicted.
  - **The Log's PREDICTED items, now MEASURED:**
    - **The dropped duplicate's stop reason** is `onStartJob returned false`. `events-duplicate` reads `jobStops 999:onStartJob_returned_false=2` (configure's immediate run and the +3 s repeat), with `duplicateJobs 1` and three deliveries.
    - **The one-shot task's job is gone after its finish.** `events-task-android` ends holding only `999`. The task (`-1681675378`) was finished 1.005 s after delivery.
    - **RN 0.88's JS timers run after its Activity is destroyed.** In `headless-activity-destroyed`, the headless task's finish came at `after_ms=1000` (delivery 11:42:09.733, finish 10.751), on the warm context (`rnHeadlessInit 0`).
    - **The first `[BGTask] timeout` line:** `events-timeout-sdk`, 11:38:57.682, 60.001 s after delivery (`fetchTimeoutSkewMs 1`). The driver finished on the timeout (`timeout:ok=1`).
    - **`recreate-foreground-android` is red: suspected defect 10 is confirmed.**
      - Bold text recreates the Activity (`isChangingConfigurations=true`) and logs `☯️  HeadlessMode? true`, with no `☯️` line after it.
      - The job 4 s later is stopped with the app on screen: `Stopping on terminate`, `cancel … jobId=999`, `configure@0=never-fired`.
      - Its work order is **WO-003** (draft).
  - **Also measured:** `headless-kill` `headlessLatencyMs 69` (< 500, so 4.4.2 is pinned) over a cold and a warm job: `rnHeadlessInit 1`, `Starts`/`Ends` 2/2. `stop-on-terminate`: both steps stopped the fetch and cancelled job 999.
  - **Kept:**
    - The 14 steps' `summary.txt` + `run.json` are committed. The four steps captured before replace their 2026-11-05 run.json files; their summary.txt files are unchanged.
    - The full-window set is in `labs/baselines/2026-11-09-tier1-react-native-android-lab1` (main checkout, gitignored, 98 files). The WO-003 fix run will overwrite these capture paths.
  - **Not run:** Lab2 for these scenarios; the board's other nine cells.
  - **Verification:**
    - The Tier 1 box stays unticked (1 of 10 cells).
    - Defect 10 has its work order (WO-003). "Each confirmed suspected defect" stays open while the board grows.
  - **Next:** the iOS host (phase 2: the iOS native pin, the D3 hook, the D4 channel), planned for Chris's approval.
- 2026-11-10 — **Phase 2 planned: React Native on iOS. Chris approved the plan ("Approve the plan").** One read-only research agent covered the harness's iOS paths, bg-forge's RN iOS host and native iOS publish, and the fetch plugin's iOS bridge. Nothing is built yet.
  - **What exists (source):**
    - the harness's Simulator backend (install, launch with argv, the log stream, prefix eviction);
    - the pack's retag of `[TSB…` NSLog lines to `SDK_TAG` (`fetch_pack.py:50-52,200-214`).
  - **What is missing:**
    - the iOS pin (`fetch_pack._native_ios` stops at "WO-002 phase 2", `:575-580`);
    - an iOS app;
    - a host action that fires an event in the running app;
    - every iOS scenario (all twelve excuse iOS).
  - **Not usable as the template:** fetch's RN example is RN 0.85, an orphan gitlink, with no SceneDelegate.
  - **Slice 2a, CocoaPods channel:**
    1. **The iOS pin.** `_native_ios` builds a Simulator-only `TSBackgroundFetch.xcframework` from a `native/background-fetch` worktree at the variant's commit: a Release archive with `BUILD_LIBRARY_FOR_DISTRIBUTION=YES`, `CODE_SIGNING_ALLOWED=NO`, then an ad-hoc signature, as bg-forge's `build_native_ios.sh:37-59`. It publishes to `labs/xcframeworks/<label>/` with:
       - a podspec stamped with the iOS marketing version;
       - a `Package.swift` `binaryTarget(path:)` for 2b;
       - a provenance file: marketing, build, `sha256_sim`, commit, dirty.
    2. **The app.** `labs/platforms/react-native/app/ios`, from RN 0.88's template, with module `FetchLab` and bundle id `com.transistorsoft.fetchlab.react`.
       - `native-ios/`: AppDelegate, SceneDelegate, and a `LabModule` holding the argv parse, the probe and the hook.
       - Podfile: `TSBackgroundFetch` by `:path` to the label, and `LabModule`.
       - Info.plist: UIBackgroundModes `fetch`/`processing`, `BGTaskSchedulerPermittedIdentifiers`, and a `fetchlab` URL scheme.
       - An iOS branch in `build.sh`, after bg-forge RN's `build.sh:74-264`: the `pod install` guards, then post-build proofs (the linked slice's sha256, the `PROJECT:TSBackgroundFetch-<build>` string, the bundle id, a production JS bundle).
       - An `ios:` block in `lab.yaml`.
    3. **The fire action (D3).** A pack `ACTION_HANDLERS` `fire` with `oses=("ios",)` runs `xcrun simctl openurl <udid> fetchlab://fire?kind=fetch|timeout|task&id=…`. SceneDelegate hands the URL to `LabModule`, which calls the SDK's entry points (the Simulator rows of "How events can be forced") and logs `LAB point=fire`.
       - **INFERRED until the spike below:** that `openurl` reaches a running app, and what it does to the scene and app state.
       - Fallback: the 2026-11-05 launch-payload `at_s` slot (a step's `extras:` reach launch argv, `run.py:809-813`).
    4. **The pack.**
       - An optional `CAPTURE_EXTRAS` read of the SDK's prefs plist.
       - iOS metrics: `finish <id> (n of m)` and the completion result.
       - A gap to note: the plugin's own NSLogs do not open with `[TSB` (`RNBackgroundFetch.mm:57,80`, "`- … failed to start`"), so the log tap misses them.
    5. **Scenarios.**
       - `api-smoke` and `api-constants` stop excusing iOS.
       - New: `ios-fetch-sim`, `ios-timeout-sim`, `ios-task-sim`; then `ios-registration` (UIScene, `+load`).
    6. **Proof.** The selftest grows over the iOS pieces, then a sweep on the Lab1 and Lab2 iPhone 17 Pro Simulators (iOS 27.2).
  - **Slice 2b, SwiftPM channel (D4), after 2a.**
    - The channel reaches neither `build.sh` (whose placeholders are `{native}` and `{plugin}` only, `run.py:51-52`) nor the source stamp (`native|plugin`, `:214`). Vendored files change upstream first, so this needs a small bg-forge work order.
    - Then:
      - the SPM host gets its own build directory (RN's SwiftPM setup refuses a Pods xcconfig);
      - the staged copy of the plugin's `ios/Package.swift` points `transistor-background-fetch` at the label's local package.
    - This is the variant that exercises the plugins' `from: "4.2.0"` (WO-001).
  - **Decisions (Chris, with the plan):**
    - **D5:** commit an RN 0.88 template `app/ios`, as `app/android` is, rather than generating it on every build.
    - **D6:** one label per variant, named as today (`4.1.1-master-5de5242`). Each OS's provenance records its real version. At `5de5242` that is iOS 4.2.0 (build 4200) and Android 4.1.1, and the plugin podspec's `~> 4.2` needs the iOS one.
    - **D4 order:** CocoaPods first (2a), SwiftPM second (2b).
  - **First:** the `openurl` spike, with a throwaway app on a scratch Simulator, not the shared Lab devices.
- 2026-11-10 — **The D3 spike: `simctl openurl` is unusable, and `simctl push` delivers a real legacy background fetch (MEASURED).**
  - **Setup:**
    - A throwaway Swift app with a UIScene, UIBackgroundModes `fetch`/`processing`, and no SDK.
    - A scratch iPhone 17 Pro Simulator on iOS 27.2 (`FetchSpike`), created for the spike and deleted after it. The shared Lab devices were not touched.
    - The app's source and logs stayed in the session scratchpad and were not kept.
  - **`simctl openurl <udid> fetchlabspike://…` is rejected.**
    - iOS asks "Open in “Spike”?" for every open of a custom scheme, even with the app in front, and waits for a tap. Nothing reached `scene:openURLContexts:` in any state: foreground, suspended or not running.
    - While the alert is up, the app is held `inactive` (SpringBoard's deactivation reason `systemModalAlert`). The alert outlived an uninstall and reinstall of the app and went only when the Simulator was rebooted, so any later step would start contaminated.
  - **A Darwin notification** (`simctl spawn <udid> notifyutil -p <name>`) reaches a foreground app in 0.19 s (one try). A suspended app gets it only at its next resume: posted 09:42:11, delivered 09:42:15.791, when a push woke the app.
  - **Suspension:** a backgrounded app is suspended within 1 s of `sceneDidEnterBackground` (0.26 s where runningboard logged it) (runningboard `Suspending task`; its 1 s timer stops).
  - **`simctl push <udid> <bundle>` with `{"aps":{"content-available":1}}`:**
    - **The sequence:**
      - CoreSimulatorBridge asks SpringBoard to launch the app with `event_type = background_fetch`.
      - SpringBoard sends `UIFetchContentInBackgroundAction` and runs an `SBBackgroundFetchTask`.
      - UIKit calls `application:performFetchWithCompletionHandler:` on the app delegate, in a UIScene app too.
      - Only then does simctl try to post the notification. It fails with exit 121, `Notification has no user visible content`, after the fetch has been delivered.
    - **Foreground:** the delegate is called 0.10 s after the command, with `state=active` and `backgroundTimeRemaining` 30.0 s.
    - **Suspended:** the app resumes in the background (`BG-Active`). The delegate is called after 0.11 s with `state=background` and 30.0 s, and the app is suspended again after its completion.
    - **Not running** (after `simctl terminate`): the app is launched in the background, with no `sceneWillEnterForeground`. The delegate is called 0.31 s after the command, with 29.8 s.
    - **Two pushes 1 s apart:** two deliveries, the second in the same wake with 28.8 s.
    - **SpringBoard logs the completion result:** `Finished <SBBackgroundFetchTask …> with result: RetrievedNewData` (`.newData`), `NoNewDataAvailable`, or `Error` (`.failed`). That is an OS-side witness of what the app passed to the completion handler.
    - **Requirements:** UIBackgroundModes `fetch`, and a minimum fetch interval other than Never.
      - With Never (a fresh install that never set an interval), UIKit answered `NoNewDataAvailable` in 2 ms without calling the delegate.
        - (Corrected 2026-11-11, WO-004 Log: not reproduced.) A controlled re-run on an iOS 27.2 Simulator found the opposite: a push-triggered fetch reached the delegate whatever the interval (never set, 900, 900 then Never, Never), with the app in front and suspended, 8 of 8.
        - The round-2 app that gave `NoNewDataAvailable` logged no delegate call and was rebuilt afterwards. Whether it implemented the delegate method then is unknown.
        - So the interval is not a requirement for this delivery. `NoNewDataAvailable` is what a `.noData` completion gives (MEASURED 2026-11-11).
      - An interval of 900 s works as well as the minimum.
      - Not needed, each tried both ways: `remote-notification`, an `aps-environment` entitlement, push registration.
  - **The legacy timeout:** the completion was withheld, and a UIBackgroundTask was begun as `TSBackgroundFetch.m:186-195` does. Its expiration handler ran 26.0 s after delivery, with 4.0 s left (runningboard: `Assertions for process will expire soon`). Completing then gave `with result: Error`, and the app was suspended 5 s later.
  - **What the SDK does with a legacy fetch** (source, at HEAD; no commit since `5de5242` touches these files):
    - On the Simulator, `scheduleBGAppRefresh` gets `BGTaskSchedulerErrorCodeUnavailable` and calls `setMinimumFetchInterval` with configure's interval (`TSBackgroundFetch.m:117-122,154-158`). So configure itself meets the interval requirement.
    - `performFetchWithCompletionHandler:applicationState:` (`:179-197`) reschedules, keeps the handler, and begins the UIBackgroundTask whose expiration calls `[TSBGAppRefreshSubscriber onTimeout]`.
    - **Nothing in an RN 0.88 app forwards UIKit's delegate call to it.** The plugin's `RNBackgroundFetch+AppDelegate.m`, which does, is left out by both the podspec (`source_files`, `:22`) and `ios/Package.swift:35`, and the install docs no longer mention it. So the lab app's AppDelegate must forward the call. SUSPECTED, not measured with the plugin: a stock RN app on the Simulator never receives a fetch event.
  - **Custom tasks still need the in-app hook.**
    - `scheduleTask` cannot submit on the Simulator, but `TSBGTask`'s initializer has already added the task to its list (`TSBGTask.m:119-133`). So `[[TSBGTask get:id] execute]` should reach its callback (INFERRED, source).
    - Its trigger would be the Darwin notification, with the app in the foreground.
  - **Proposed for Chris: D3 revised.** Fetch and timeout events on the Simulator come from SpringBoard through `simctl push`, not from a lab hook.
    - A pack `fire` action with `oses=("ios",)` runs `simctl push` with `content-available`. It accepts exit 121 only with that message.
    - The lab AppDelegate forwards `application:performFetchWithCompletionHandler:` to the SDK, as the plugin's excluded category did.
    - The `fetchlab://` URL scheme is dropped.
    - SpringBoard's `SBBackgroundFetchTask` lines join the iOS log tap, so the completion result is scored from the OS's side.
    - `ios-timeout-sim` becomes OS-driven (about 26 s).
    - Only `ios-task-sim` keeps a hook, fired by a Darwin notification.
    - What the Simulator still cannot exercise: the BGTaskScheduler path (`handleBGAppRefreshTask`, its expiration handler, and processing tasks). That stays the manual device tier.
- 2026-11-10 — **D3 revised, by Chris ("Yes, use simctl push").** It replaces 2026-11-05's D3 (an `openurl`-triggered lab hook, with a launch-payload fallback).
  - **Fetch and timeout events:** on the Simulator, they come from SpringBoard through `simctl push` with `content-available`, which the lab AppDelegate forwards to the SDK.
  - **Custom tasks:** they keep an in-app hook, fired by a Darwin notification with the app in the foreground.
  - Phase 2's plan (2026-11-10, above) changes to match:
    - step 2's Info.plist gets no URL scheme;
    - step 3's `fire` action runs `simctl push`;
    - the SpringBoard `SBBackgroundFetchTask` lines join the iOS log tap.
- 2026-11-10 — **Phase 2a, step 1: the iOS pin is built** (uncommitted, awaiting Chris's diff review).
  - **`labs/harness/publish_native_fetch_ios.sh LABEL [NATIVE_DIR]`** is fetch's own. It follows bg-forge's `build_native_ios.sh` + `publish_native_ios.sh` (`0fe0eb14c`): the same layout and provenance keys, and an ad-hoc signature. Unlike bg-forge's publish, it builds from the checkout itself, as the Android script does, so `commit` is the build's.
    - The build is the release `scripts/build-ios.sh`'s Simulator archive alone (`:131-139` at `5de5242`) with `CODE_SIGNING_ALLOWED=NO`, its derived data in a scratch directory that is removed on exit. The checkout's committed `TSBackgroundFetch.xcframework` (the last release's binary) is never read.
    - **Checks before anything is published:**
      - exactly one `ios-*-simulator` slice, with arm64;
      - the slice's version and build equal `versioning/TSBackgroundFetch.properties`;
      - a `PROJECT:TSBackgroundFetch-<build>` string;
      - `TSBackgroundFetch.h`, `TSBGTask.h` and `TSBGAppRefreshSubscriber.h` public.
    - **Published:**
      - the xcframework;
      - the checkout's podspec, its version stamped;
      - the checkout's `Package.swift`, its binary target pointed at the label's xcframework by `path:`, with `ios/TSBackgroundFetch/SwiftInterface` copied to the path it names;
      - the provenance, written last: commit, dirty, `built`, `slice`, marketing, build, `sha256_sim`, `swift_api`.
  - **The pack:** `_native_ios` runs it from the `native` worktree the Android slot uses, with `LANG=en_US.UTF-8`. `assert_native`'s refusal now names the script. `FIX.yaml` gains `native_source.ios` (the same commit), and README's Pinning section covers iOS and D6.
  - **Proof (MEASURED, in this worktree's `labs/`):**
    - **The label:** `4.1.1-master-5de5242` from `labs/checkouts/native-5de52423e` (dirty no): slice `ios-arm64_x86_64-simulator`, 4.2.0 (4200), `sha256_sim` `cfe07435…89d`, `swift_api` 4 files. Three seconds; the checkout is still clean after it.
    - **Rebuilt through setup's real `ensure_native`:** the label removed, then rebuilt by `_native_ios` with the same `sha256_sim`. A second call printed `ok: ios … is published` and built nothing. `TSL_TAG` (the build date) is in no `.m`/`.h`, so a rebuild on another day should give the same binary (INFERRED).
    - **SwiftPM:** a scratch package depending on the label by `path:` built for the Simulator, compiling the `BackgroundFetch` overlay and a target that calls `TSBackgroundFetch.sharedInstance().perform(completionHandler:applicationState:)` and `TSBGTask.get(_:)`. Xcode writes a `.swiftpm/` into a path dependency's directory, which slice 2b must expect.
    - **CocoaPods:** `pod ipc spec` reads `TSBackgroundFetch 4.2.0`, `vendored_frameworks` `TSBackgroundFetch.xcframework`, iOS 15.0, static.
    - **`./labkit doctor --os ios`:** `native ios … (published)` and `native ios Swift API … beside the xcframework`; both Lab Simulators booted.
    - **Selftest:** 164 checks PASS with `types/background-fetch` checked out. One expectation changed: the iOS slot now builds instead of stopping. `slots_selftest` and `vendor_check` pass.
  - **Not covered offline:** the script itself, which needs Xcode (the Android script isn't selftested either). The run above is its proof.
  - **Next (2a step 2):** the RN iOS app (`app/ios` from RN 0.88's template, AppDelegate forwarding the legacy fetch, Podfile `:path` pin, the `build.sh` iOS branch).
- 2026-11-10 — **Phase 2a, step 2: the React Native iOS app builds and receives fetches from `simctl push` (MEASURED)** (uncommitted, awaiting Chris's diff review). Branch `feat/WO-002-ios-react-native`, from `master` `273af07`.
  - **`app/ios` is committed (D5):** `@react-native-community/template@0.88.0` (from the local npm cache), renamed FetchLab as `init` does; `ios/.lab-template` records it. It is staged as its own first commit, so the lab's edits read as a diff against it:
    - `AppDelegate.swift`:
      - a `LAB point=didFinishLaunching` line;
      - `TSBackgroundFetch.sharedInstance().didFinishLaunching()`, as the plugin's install docs say (the SDK's `launched` flag makes its `+load` path and this one call);
      - the legacy-fetch forward (D3), with `LAB point=legacyFetch` and `legacyFetchComplete` lines.
    - `SceneDelegate.swift`: a `LAB point=sceneWillConnect` line, no dev-loading view, and the embedded bundle always, as bg-forge's host does.
    - `Info.plist`: UIBackgroundModes `fetch` and `processing`; BGTask ids `com.transistorsoft.fetch` and `com.transistorsoft.fetchlab.task`; display name "Fetch RN Lab".
    - The bundle id `com.transistorsoft.fetchlab.react`.
    - `Podfile`: `pod 'TSBackgroundFetch', :path => ENV.fetch('LAB_TSBF')`, `pod 'LabModule'`, and bg-forge's fmt-as-C++17 fix (MEASURED there on Xcode 26.4+, not re-measured here).
    - `LabModule/`: argv args with Android's keys, `knobs()`, the probe, the verdict, and the fatal-JS-error abort.
  - **`build.sh`'s iOS branch** checks the committed host and edits no tracked file:
    - the template's React Native version against `node_modules`;
    - the plist's modes and ids, and the bundle id;
    - the Podfile's pin;
    - `pod install` when the lock, sandbox, Podfile or development pods differ (bg-forge's rule);
    - `xcodebuild` with `FORCE_BUNDLING`;
    - then the proofs: the linked slice's sha256 and version against the provenance; the lock's EXTERNAL SOURCES; `PROJECT:TSBackgroundFetch-<build>` and the legacy-fetch forward in `FetchLab.debug.dylib`; the bundle id; a `--dev false` `main.jsbundle`.
    - `lab.yaml` gains the `ios:` block; `labkit.hosts("react-native")` is now `[android, ios]`.
  - **Found on the way (MEASURED):**
    - **The version string was missing.** TSBackgroundFetch's slice is a static archive, and nothing in the SDK references its own version string. So the app linked 72 TSBackgroundFetch symbols and no `PROJECT:TSBackgroundFetch-4200`, which the harness's `assert_native` (via `fetch_pack.Simctl.native_resolved`) reads for every iOS run. `LabModule.m` now references `TSBackgroundFetchVersionString` and reports it as the probe's `sdkBuild=`.
    - **An apostrophe in `"${VAR:?…}"` is a quote in bash.** Two of them in `build.sh`'s messages paired up and swallowed an assignment, and `bash -n` passed. The messages were reworded.
  - **The build:** 71 s for the first one (`pod install` and a clean `xcodebuild`), 8 s for an incremental one.
  - **On a scratch iPhone 17 Pro Simulator (iOS 27.2, deleted after; the shared Lab devices untouched),** launched with `--scenario --nativeLabel --finishDelayMs=1000`:
    - **Boot:** `configure … outcome=ok status=2`. The probe reads `sdkBuild=4200 configured=true subscribers=react-native-background-fetch`.
    - **Foreground push:** `SBBackgroundFetchTask` Executing, then `legacyFetch state=active remaining=30.0`, then the SDK's `performFetchWithCompletionHandler`, then `LAB app=event=fetch n=1`. `finish … after_ms=1000 outcome=ok` came 1.0 s later, then `legacyFetchComplete result=newData`, `[TSBackgroundFetch finish] … (1 of 1)` and SpringBoard `with result: RetrievedNewData`.
    - **Suspended push:** the same, with `state=background` and the probe's `pendingFetch=true` during the second.
    - **Not running** (after `simctl terminate`): a background launch (`didFinishLaunching state=background`, `argv=[]`). `legacyFetch` came at +0.03 s, before JavaScript booted at +0.05 s. The fetch was still delivered and finished 1.0 s later: the subscriber the SDK reloads at `+load` (`TSBGAppRefreshSubscriber load`) held it until the driver configured.
  - **`pod install` writes into the committed host (MEASURED, found after the build).** React Native's `react_native_post_install` rewrote the tracked `project.pbxproj` (a `PrivacyInfo.xcprivacy` resource, `OTHER_CFLAGS -DRCT_REMOVE_LEGACY_ARCH=1`, `REACT_NATIVE_PATH`, `USE_HERMES`, `PODFILE_DIR`, the Debug compilation condition) and reordered `PrivacyInfo.xcprivacy`'s entries. bg-forge never sees this because its `ios/` is gitignored. Done:
    - That output is committed as part of the host.
    - A second `pod install` changed neither file (MEASURED).
    - `build.sh` now hashes the tracked `ios/` files around `pod install` and refuses one that rewrites any, naming the file. Tested both ways: with the privacy manifest put back to the template's order it refused (`pod install rewrote tracked files under app/: ios/FetchLab/PrivacyInfo.xcprivacy`); on the committed state it built and passed every proof.
  - **Noise, not a defect:** a Debug React Native app asks `localhost:8081/status` once at launch and logs `-1004 Could not connect`, although the bundle is embedded.
  - **Not done yet (2a steps 3–6):** the pack's `fire` action and the SpringBoard lines in the log tap; the scenarios; a sweep on the Lab Simulators.
- 2026-11-10 — **D4's route chosen by Chris ("Variant axis"):** the SwiftPM channel is a variant key (`channel: spm`, e.g. a `FIX-SPM` variant), not a separate `react-native-spm` platform.
  - **Why it needs bg-forge first.** The vendored `run.build` hands a build only `{native}` and `{plugin}` (`run.py:51-52`). Its env expands only `{labs}`/`{repo}`, and `source_stamp` hashes only `native|plugin` (`:214`). So a variant's `channel:` reaches neither `build.sh` nor the staleness check. (It already reaches the native slot: `lab_setup.ensure_native` hands it the whole variant, `:426`; and `labkit.variant()` accepts any key.) Vendored files change upstream first, so this is a bg-forge work order. Its WO-189 already lists "a SwiftPM variant of the RN lab" as out of scope there, so both labs need it.
  - **Captures:** keyed by variant name (`run.py:618`), so `FIX-SPM` gets its own rows on the board without further change.
  - **Rejected: a separate SwiftPM platform.** No upstream change, but every scenario would have to list or excuse it (the closed `platforms()` world), and the board would show SwiftPM as another platform rather than as another way of installing one.
- 2026-11-10 — **Re-vendored onto bg-forge `76f6536ac`** (bg-forge WO-192 merged and pushed: a variant's `channel:` reaches builds and source stamps) at Chris's request ("Yes, re-vendor"). Branch `feat/WO-002-revendor-wo192`, from `master` `31eed1e` (uncommitted, awaiting Chris's diff review).
  - **Only WO-192 changed vendored files** since `23f448c42` (`git log 23f448c42..76f6536ac` over the 16 rows: one commit, `741b5bde5`): `labkit.py`, `run.py`, `sweep.py`, `lab_setup.py`, extracted with `git show 76f6536ac:<path>`. `labs/VENDORED.md` names the new commit, sha256 and line counts.
  - **25 citations of vendored lines in fetch-owned files re-cited** (the pack's seam rows, the README, the selftest's docstring, `pack/sitecustomize.py`, the React Native `lab.yaml`). Each was mapped from the old line through `git diff -U0`'s hunks, and none fell inside a changed hunk. Three more (`ios_grace :4650`, `(:307 wording)`, `(:382 prints …)`) sat after text and were found by a second scan. 15 were checked by hand to land on the code they name, and the three by their own lines. The Log's dated entries keep the lines of their own day.
  - **Proof:**
    - `vendor_check` PASS against `76f6536ac`.
    - Fetch selftest 164 PASS, `slots_selftest` PASS. The pack's drift guard passes: no function it pins changed.
    - **Re-score:** 43 full-window steps (the main checkout's 14 board captures, its 2026-11-09 baseline, and this worktree's 15-step WO-003 baseline) re-score byte-identical under the old and new harness: 41 PASS, and 2 FAIL, the pre-fix `recreate-foreground-android` capture and its copy.
  - **What fetch gains:** a variant's `channel:` now reaches `build.sh` (`LAB_CHANNEL`, `{channel}`) and the source stamp, `run.json` records it, and a platform view lists the channels its build implements in `build.channels`. None of fetch's views lists one yet, and `FIX` has no `channel:`, so nothing runs differently. That is slice 2b's first step.
- 2026-11-10 — **Slice 2b: the React Native SwiftPM channel builds, and `FIX-SPM` runs through it (MEASURED)**, at Chris's request ("Yes, start 2b"). Branch `feat/WO-002-ios-react-native-spm`, from `master` `077cddc` (uncommitted, awaiting Chris's diff review).
  - **The SwiftPM host, `app/ios-spm`** (committed beside `app/ios`):
    - **How it was made:** the template at `b94e95e`, converted by React Native 0.88.0's own `setup-apple-spm.js add --deintegrate --config-command '["node","ios-spm/lab-config.js"]'`. 0.88.0 ships the tool; WO-001 had proved the mode on 0.88.1. Its core, dependency and Hermes tarballs were already in `~/Library/Caches/ReactNative`, so nothing was downloaded.
    - **What gets committed:** the injected `project.pbxproj`, the injection record (`.spm-injected.json`, which remembers the config command), the scheme with its "Sync SPM Autolinking" pre-action, `.gitignore` and `.lab-template`. `FetchLab/` and `.xcode.env` are symlinks to `app/ios`'s, so both hosts run one AppDelegate and SceneDelegate.
    - **`lab-config.js`:** React Native's SwiftPM setup asks the CLI's `config` where the iOS project is, and the CLI always answers `ios/`. Without this, autolinking wrote to `app/ios/build` and found no plugin (MEASURED: "Using only built-in modules"). The script prints the config with `ios-spm` as `sourceDir`.
    - **LabModule:** an app module (`app/package.json` `swiftpmConfig.modules`, path `ios/LabModule`), so one `LabModule.m` serves both hosts with no project-file edit. React Native's wrapper for an app module gives it React's headers and nothing else. So `LabModule.m` no longer imports the SDK's headers: it reads the SDK's state through the Objective-C runtime and KVC, and keeps its `extern` of the version string, which the app's link resolves in both hosts. The CocoaPods host was rebuilt with it and passes every proof.
    - **Rejected:** editing the project to add LabModule. CocoaPods' `xcodeproj` gem would not load outside `pod`'s own environment here, and a module of the app's own is React Native's documented route.
  - **The native SDK through SwiftPM, with the plugin's manifest untouched.** A SwiftPM mirror (`ios-spm`'s `project.xcworkspace/xcshareddata/swiftpm/configuration/mirrors.json`, written by `build.sh`, gitignored) maps the plugin's `github.com/transistorsoft/transistor-background-fetch.git` to a local git repo of the label, tagged with its iOS version (`build/lab-mirror/transistor-background-fetch`, remade when the label changes). The plugin's own `from: "4.2.0"` is what resolves (MEASURED: `Checking out 4.2.0`).
    - The repo must carry the URL's name: `Package.resolved` keys the pin by the mirror directory's name (MEASURED: `identity: tbf-mirror` in the spike).
    - **Rejected:** rewriting the staged plugin's `Package.swift` to a path dependency. It would fail the stage's byte-for-byte check, and it would never test the plugin's version requirement.
  - **`build.sh`:** the iOS branch splits on `LAB_CHANNEL` (empty or `pods`, or `spm`), and the proofs are shared.
    - **SwiftPM:**
      - the checks: the symlink, the template version, the bundle id, the injection record's config command, the plugin's `ios/Package.swift`;
      - the mirror and `mirrors.json`;
      - `setup-apple-spm.js update` only when `build/xcframeworks` or `build/generated/autolinking` is missing (`sync` alone does not make `build/xcframeworks`; MEASURED);
      - `xcodebuild -project … -clonedSourcePackagesDirPath`;
      - a refusal if `update` or the build rewrote a tracked file under `ios-spm` or `ios` (MEASURED: `update` on the committed host changes none);
      - `Package.resolved`'s pin for the plugin's URL: identity `transistor-background-fetch`, version = the label's iOS version, revision = the mirror's commit.
    - **Both channels:** the slice the build linked (CocoaPods' `XCFrameworkIntermediates/…`, SwiftPM's `Build/Products/…/TSBackgroundFetch.framework`) against `sha256_sim` and the marketing version; the `PROJECT:` string and the legacy-fetch forward in `FetchLab.debug.dylib`; the bundle id; a `--dev false` bundle. The proven app is then copied to `app/build/lab-ios/FetchLab.app`, `lab.yaml`'s one iOS artifact (bg-forge WO-192 D2).
  - **`lab.yaml`:** the `ios:` view gains `build.channels: [pods, spm]` and the shared `app:` path.
  - **`variants/FIX-SPM.yaml`:** FIX plus `channel: spm`.
  - **A SwiftPM app's bundle (MEASURED, for the record):** the app embeds `Frameworks/TSBackgroundFetch.framework`, a 33 KB dylib with no symbols that nothing links, which carries the SDK's privacy manifest. The SDK itself is linked statically into `FetchLab.debug.dylib`, which defines its three classes. So there is no second copy of TSBackgroundFetch (WO-001's §6 crash).
  - **Proof:**
    - **Through the harness** (`run.py --build-only`, so the vendored `run.build` sets `LAB_CHANNEL`):
      - `FIX-SPM` from a clean `ios-spm/build` in 20.5 s: mirror, `update`, build, every proof, with `Package.resolved` pinning `transistor-background-fetch 4.2.0` at the mirror's commit and slice `cfe07435…`;
      - then `FIX` (CocoaPods) into the same artifact in 6.4 s, its stamp different from `FIX-SPM`'s;
      - `FIX-SPM` on Android refused: `react-native (android) builds no channel spm (build.channels: none)`.
    - **On a scratch Simulator** (deleted after), the harness-built SwiftPM app: `simctl push` in the foreground, suspended and not running each reached `legacyFetch`, then the SDK, the JavaScript event and `finish` 1.0 s later, then `newData` and SpringBoard `RetrievedNewData`. The probe read `sdkBuild=4200 configured=true` through the header-free LabModule.
    - **Selftest** 165 PASS (the new variant loads), `vendor_check` PASS. The plugin checkout stays clean (`git status` empty).
  - **Not done:** iOS scenarios (phase 2a step 4). Every scenario still excuses iOS, so neither channel has a scored run yet. A sweep can't run `FIX` or `FIX-SPM` on the Lab Simulators until one does.
  - **bg-forge WO-192:** its last box ("fetch re-vendors, and its `FIX-SPM` React Native iOS build runs through SwiftPM") is now MEASURED. Its status change is a bg-forge commit, waiting on Chris.
- 2026-11-10 — **A bug in slice 2b's `build.sh`, found by Chris's `./labkit setup --os ios --variant FIX-SPM`, and fixed** on Chris's approval of the plan ("Yes, fix it"). Branch `fix/WO-002-tracked-sums-symlink`, from `master` `2d40109` (uncommitted, awaiting Chris's diff review).
  - **The bug (MEASURED):** `tracked_sums` hashed every tracked path with `shasum`. Once `ios-spm` was committed, `git ls-files` listed `ios-spm/FetchLab`, a symlink to a directory. `shasum` followed it and exited 1 (`Is a directory`), and `set -euo pipefail` ended the build. That stopped every iOS build, CocoaPods too, since both guards pass `ios`.
    - Reproduced in this worktree through `run.py --build-only` (exit 2, the same two lines as Chris's run).
    - My earlier proofs missed it because every SwiftPM build ran while `ios-spm` was still untracked, and none ran after the commit.
  - **The fix:**
    - `tracked_sums` reads a symlink as `link:<target>` (never followed), a missing tracked file as `missing`, and a regular file by its sha1, as before.
    - `refuse_rewrites` takes the path after the state's two spaces whatever the state, so a retargeted symlink or a deleted file is caught and named, not silently passed.
    - Its callers are unchanged: the `pod install` guard and the SwiftPM guard.
  - **Proof (MEASURED):**
    - `FIX-SPM` then `FIX` through `run.py --build-only`: both build and pass every proof.
    - Three refusals, each naming the path:
      - a `pod install` forced over the template-order privacy manifest (`ios/FetchLab/PrivacyInfo.xcprivacy`), through the real CocoaPods path;
      - `ios-spm/FetchLab` retargeted;
      - `ios-spm/lab-config.js` moved away.
      The last two used `build.sh`'s own two functions, extracted verbatim, around each change, restored by git. An unchanged tree passes.
    - Selftest 165 PASS.
- 2026-11-10 — **Phase 2a steps 3–5: the first scored iOS runs, CocoaPods and SwiftPM, both Lab Simulators (MEASURED)**, at Chris's request ("Yes, start them"). Branch `feat/WO-002-ios-scenarios`, from `master` `17e1fc3` (uncommitted, awaiting Chris's diff review). A read-only research agent first mapped the harness's iOS run path.
  - **The pack:**
    - **Actions:** three iOS-only kinds (`oses=("ios",)`):
      - `fire: fetch`, `simctl push` with `content-available`, where exit 121 counts as a fired fetch only with simctl's "no user visible content" message;
      - `background: true`, which launches Settings over the app;
      - `terminate: true`, `simctl terminate`, after which the next `fire` launches the app in the background.
    - **Log filter:** the iOS filter's splice also keeps SpringBoard's `SBBackgroundFetchTask` lines (`I/SpringBoard`).
    - **Counts:** `fetchReceived`/`fetchFinished` count the iOS SDK's lines on iOS (`performFetchWithCompletionHandler`, and `finish … (n of m)`, not "Called without a task"). Android's other counts read `-` there.
    - **New metrics:** `legacyFetchStates`, `legacyResults`, `springboardResults` and `legacyTimeoutAfterMs`.
    - **A wrap of the vendored `devices.contamination`.** On iOS it counts any second `app=boot` as another lab's app (`devices.py:225-228`, "no trigger relaunches it"), so the first cold run read CONTAMINATED although it was the same app (pid 30305). The wrap excuses one boot after each of the step's own `action=terminate` marks. The rule is right for bg-forge, which never relaunches on iOS, so it is fetch's own exception, not an upstream change.
  - **Scenarios:**
    - **`ios-fetch-sim`:** steps foreground, background and cold.
    - **`ios-timeout-sim`:** the finish withheld in the background.
    - **`api-constants`:** no longer excuses iOS.
    - Both new scenarios are in `SUITE` and excuse android.
    - **`api-smoke` still excuses iOS.** Two of its expectations (`jobsRegistered`, `jobIds`) are JobScheduler's, and the harness has no per-OS expectation, so that needs its own design.
  - **Measured, `FIX` on Lab1 and `FIX-SPM` on Lab1 and Lab2, all PASS:**
    - **`ios-fetch-sim`:** each step gives `fetchReceived 1`, `fetchFinished 1`, `driverEvents fetch=1`, `legacyResults newData=1`, `springboardResults RetrievedNewData=1`; `legacyFetchStates` reads `active=1`, `background=1` and `background=1`. In the cold step SpringBoard launched the terminated app (a new pid) for the push, and the fetch still reached the driver.
    - **`ios-timeout-sim`:** the timeout came 25.996 s after delivery on Lab1 (`FIX`), and 25.999 s and 25.990 s on `FIX-SPM` (Lab1, Lab2). The driver finished on it, the SDK logged `finish … (1 of 1)`, and UIKit's handler got `newData`, which SpringBoard records as `RetrievedNewData`.
      - **The SDK reports a timed-out fetch as a success;** a Swift spike's `.failed` gave SpringBoard `Error`. It is pinned as today's behaviour, not judged right. The source (PROVEN): once every subscriber has finished, the SDK's `finish` signals the OS with success however the fetch ended, `setTaskCompletedWithSuccess:YES` on the BGTaskScheduler path and `UIBackgroundFetchResultNewData` on the legacy one (`TSBackgroundFetch.m:368-377` at `5de5242`). The research agent had cited `RNBackgroundFetch.mm:377`, which is the wrong file. **New suspected defect 11 (SUSPECTED, device path NOT MEASURED):** on a device, a BGAppRefreshTask whose expiration reaches the plugin's onTimeout, which finishes it, is reported to iOS as completed successfully, which may skew the system's scheduling of later refreshes. It gets a work order of its own if a device run confirms it.
    - **`api-constants`:** the eight constants pass on iOS.
    - **Provenance:** `run.json` records `channel: spm` for `FIX-SPM`, and `assert_native` read build 4200 from both apps.
  - **Selftest:** 170 PASS. New checks:
    - `push_fetch`'s exits;
    - `to_background`'s command;
    - the iOS metrics on a synthetic capture (a non-finish and another lab app's SpringBoard line are not counted);
    - the contamination wrap (excused after a terminate; not without one; not a second boot after one).
    - The action-kind, predicate and patched-module checks were updated.
  - **Kept:** the 10 steps' `summary.txt` + `run.json` under `labs/captures/react-native-ios/` (`FIX` from Lab1, `FIX-SPM` from Lab2, the last run of each cell).
  - **Not done:**
    - `ios-task-sim`: the custom-task hook, a Darwin notification into LabModule.
    - `ios-registration`.
    - `api-smoke` on iOS.
    - An iOS sweep: the harness also counted a non-Lab booted Simulator (`iPhone 17`, C8041EF8) as free, so each run here named its device with `--serial`.
- 2026-11-10 — **Phase 2a step 6: the first iOS sweeps, react-native `FIX` and `FIX-SPM`, both Lab Simulators (MEASURED)**, at Chris's request ("The iOS sweep"). Branch `feat/WO-002-ios-sweep`, from `master` `b0f4ab3`.
  - **A correction to the entry above.** The sweep never had the non-Lab Simulator problem. A sweep's devices come from `lab_devices.resolve`, which reads Lab1 and Lab2 by name (`lab_devices.py:620-657`). Only a plain `run` without `--serial` lists every booted iPhone Simulator (`devices.pick`, `devices.py:139-161`). There it refused, "several free emulators … pass --serial", which is that function's intended answer. No harness change was needed.
  - **The sweeps,** `./labkit sweep --platforms react-native --os ios --variant <V> --scenarios suite`, from this worktree:
    - **`20261110-202256`, `FIX`:** the build said `channel=pods`, `Podfile.lock: TSBackgroundFetch from the snapshot`.
    - **`20261110-202503`, `FIX-SPM`:** the build said `channel=spm`, `Package.resolved: transistor-background-fetch 4.2.0 from the mirror of the snapshot`.
    - Both builds linked the same slice (`sha256:cfe074357f4a`, native 4.1.1-master-5de5242 = 4.2.0/4200) and plugin `85a6bf4`, and were incremental (7.3 s, 8.8 s).
  - **Each board:** `api-constants`, `ios-fetch-sim` and `ios-timeout-sim` PASS; the other 11 suite scenarios excuse iOS (`·`). Two lanes: `ios-fetch-sim` on Lab1 (89–90 s), `api-constants` then `ios-timeout-sim` on Lab2 (72 s). Wall 97 s and 99 s. Load at most 5.2 and 7.4; memory pressure normal.
  - **The timeout** came 25.999 s (`FIX`) and 25.998 s (`FIX-SPM`) after delivery, both on Lab2.
  - **`api-smoke`'s iOS excusal** now gives today's reason. The old one said no platform had an iOS host. Now: `jobsRegistered` and `jobIds` are JobScheduler's, and an expectation cannot differ by OS yet.
  - **Kept:** the sweeps' captures replace the committed ones. A capture path has no device in it, so `api-constants` and `ios-timeout-sim` are now Lab2's and `ios-fetch-sim` Lab1's, for both variants. Only device, serial, timings and timeout values changed. `ios-fetch-sim/FIX-SPM/foreground` no longer lists an eviction: bg-forge's `nativeapi` app was gone from Lab1 by then.
  - **Selftest:** 170 PASS; `vendor_check` PASS.
  - **Still not done:** `ios-task-sim`, `ios-registration`, `api-smoke` on iOS (per-OS expectations), back-to-back bg-forge and fetch sweeps on iOS (Verification), and the other platforms' iOS hosts.
- 2026-11-10 — **Phase 2a: `ios-task-sim`, a custom task on the Simulator through the lab app's hook (MEASURED)**, at Chris's request ("Yes, ios-task-sim"). Branch `feat/WO-002-ios-task-sim`, from `master` `4d060be`. It follows D3 as revised: custom tasks keep an in-app hook, fired by a Darwin notification with the app in the foreground.
  - **The route** (source at `5de5242`, PROVEN by the runs below):
    - On the Simulator, `scheduleTask` creates the `TSBGTask` with the plugin's callback, and the task joins TSBGTask's list before its submit fails (`TSBackgroundFetch.m:241-252`, `TSBGTask.m:119-133`). The submit error is logged at `:253-255`, and the promise rejects.
    - `[[TSBGTask get:id] execute]` / `onTimeout` call that callback, as BGTaskScheduler's launch handler (via `setTask:`) and the task's expiration handler do on a device (`TSBGTask.m:203-248`). The plugin sends it to configure()'s callbacks (`RNBackgroundFetch.mm:168-176` at `85a6bf4`).
    - The driver's `finish(taskId)` → `_finishProcessingTask` → `[TSBGTask finish:YES]`, which destroys a non-periodic task (`TSBackgroundFetch.m:325-341`, `TSBGTask.m:250-260`).
  - **The hook, `LabModule.m` (both iOS hosts):**
    - At its first `args()`, LabModule observes two Darwin notifications, `<bundle>/task/<taskId>` and `<bundle>/task-timeout/<taskId>`, for each task identifier the app's Info.plist permits other than the fetch's. A Darwin notification carries no payload, so the name carries the task.
    - On one, it calls the task's `execute` or `onTimeout` through the runtime (still no SDK headers) and logs `LAB point=fire kind= taskId= found= ran=`. At arming it logs `point=fireArmed taskIds=…`.
  - **The pack:**
    - **`fire:`** also takes `task` and `task-timeout` with a `taskId:`. Validation refuses a `taskId:` on a fetch, a task kind without one, any other kind, and an id that isn't an identifier.
    - **`Simctl.fire_task`** posts the notification with `simctl spawn <udid> notifyutil -p`. A non-zero exit refuses.
    - **New metrics:**
      - `taskFires`: the hook's outcome per fire (`ran`, `noCallback`, `missing`).
      - `taskSubmitErrors`: `<domain>:<code>` of the SDK's submit error.
      - `sdkTasks`: the last tick's `tasks=`.
      - `driverTally`: the driver's deliveries by kind and taskId (both OSes).
    - **`SUITE`** gains `ios-task-sim`.
  - **The scenario, steps `run` and `timeout`:**
    - **`run`:** `scheduleTask` (`outcome: rejected`), a fire at +3 s, and a second fire 3 s after the delivery.
    - **`timeout`:** `withholdFinish`, a fire, then `task-timeout` 5 s after the delivery.
    - Android is excused, dated.
  - **Measured.** Hand run on Lab1 (`FIX`), then sweeps `20261110-215151` (`FIX`, `channel=pods`) and `20261110-215436` (`FIX-SPM`, `channel=spm`), both on Lab1. Every step PASS.
    - **The rejection:** `Error Domain=BGTaskSchedulerErrorDomain Code=1 "BGTaskScheduler is not available on this platform."` The SDK had registered the permitted identifier at launch (`registerForTaskWithIdentifier: com.transistorsoft.fetchlab.task`), so it is the Simulator's Unavailable, not `TSBackgroundFetch:0` (identifier not permitted).
    - **The hook:** the app logged the fire 131–144 ms after the host sent it (`simctl spawn` included), and the driver's `event=` line came in the same millisecond.
    - **`run`:** one delivery of `com.transistorsoft.fetchlab.task` to configure@0, finished 1 s later. Then `[TSBGTask destroy] com.transistorsoft.fetchlab.task`. The first tick (before the finish) listed the task, and every later one `tasks=-`. The second fire read `found=false`.
    - **`timeout`:** the first delivery's finish was withheld. `task-timeout` reached the declaration's onTimeout (`errors: true`), and the driver finished it 8–14 ms later (8 in the hand run, 11 and 14 in the sweeps). The task was then destroyed.
    - `fetchReceived 0` in both: no legacy fetch was involved.
  - **The other iOS cells, rebuilt with the new LabModule:** `api-constants`, `ios-fetch-sim` and `ios-timeout-sim` PASS in both sweeps. The timeout came at 25.999 s (`FIX`) and 25.996 s (`FIX-SPM`). Their captures replace the step-6 ones, with `ios-fetch-sim` now Lab2's and the others Lab1's.
  - **What this cannot show:** BGTaskScheduler launching the task, its expiration handler firing on its own, and what `setTaskCompletedWithSuccess:YES` (`TSBGTask.m:252`) tells the system after a timeout. That stays the manual device tier (`ios-device-bgtask`).
  - **Selftest:** 174 PASS. The new checks cover `fire_task`'s command and refusal, the `fire:` validation, and the four metrics on a synthetic capture. `vendor_check` PASS.
  - **Still not done:** `ios-registration`, `api-smoke` on iOS (per-OS expectations), back-to-back bg-forge and fetch sweeps on iOS, and the other platforms' iOS hosts.
- 2026-11-11 — **`ios-registration`: the SDK's BGTaskScheduler registration in a UIScene host, MEASURED on both channels** (uncommitted, awaiting Chris's diff review). Branch `feat/WO-002-ios-registration`, from `master` `9a3895c`. Chris chose it ("ios-registration").
  - **What it pins:**
    - **The `+load` path.** Since native 4.1.0 (`5099007`), `+load` creates the singleton, which observes `UIApplicationDidFinishLaunchingNotification` and registers a launch handler for every permitted `com.transistorsoft…` identifier (`TSBackgroundFetch.m:28-32`, `:59`, `:64-79`).
    - **The `launched` flag** (`:65-66`), which makes an explicit `didFinishLaunching()` call, made before or after, the same one registration.
    - **Who calls it:**
      - Cordova (`CDVBackgroundFetch.m:47`, `pluginInitialize`), Capacitor (`BackgroundFetchPlugin.swift:33`, `load()`) and Flutter (`BackgroundFetchPlugin.m:40`) still call it from their own code, "for backward compatibility".
      - React Native's install docs have the app call it (`docs/INSTALL-AUTO-IOS.md:136`, `:158` at `85a6bf4`); the plugin itself does not.
  - **The spike (MEASURED).**
    - **Setup:**
      - a throwaway Swift UIScene app with no SDK and two permitted identifiers, registering at one moment per launch;
      - on a scratch iPhone 17 Pro Simulator (iOS 27.2, `RegSpike`), created for it and deleted after; the Lab devices were not touched.
      - The source stayed in the session scratchpad.
    - **BGTaskScheduler logs in the app's own process,** under subsystem `com.apple.BackgroundTasks`, category Framework:
      - `registerForTaskWithIdentifier: <id>` for each registration (debug level);
      - `Application finished launching` from its observer of the same notification (debug);
      - `Handling app launch`, dispatched after it (default level).
    - **No deadline on the Simulator.** A registration in the delegate, in a notification observer, in `scene(_:willConnectTo:)` and 2 s after the launch each returned `true`, with no complaint logged.
    - **A second registration of one identifier crashes the app:** `NSInternalInconsistencyException`, `Launch handler for task with identifier com.transistorsoft.spike.a has already been registered` (assertion at `BGTaskScheduler.m:279`).
    - **An identifier the Info.plist does not list:** `Registration rejected; … is not advertised in the application's Info.plist`, and `false`.
    - **The framework's own messages** (strings of the iOS 27.2 runtime's dyld_sim shared cache):
      - It has `No launch handler registered for task with identifier %@`, and no message about registering before the launch finishes.
      - INFERRED: on a device, the risk of a late registration is a task that launched the app finding no handler when it runs. It is not an assertion at registration.
      - The device's binary was not read.
  - **The host (both channels; `FetchLab/` is shared):**
    - **`AppDelegate.swift`** reads `--sdkLaunchCall=delegate|scene|none` (a step's `extras:`). The default is `delegate`, which is also what an OS launch, with no arguments, gets. Any other value stops the app (`fatalError`).
      - It makes the call in the delegate only for `delegate`.
      - It logs `LAB point=didFinishLaunching … sdkLaunchCall=<value>`, `LAB point=sdkLaunchCall at=delegate` before the call, and `LAB point=didFinishLaunchingReturn`.
    - **`SceneDelegate.swift`** makes the call in `willConnect` for `scene`, after `LAB point=sdkLaunchCall at=scene`.
    - `lab.yaml` notes the argument.
  - **The pack:**
    - **The tap's predicate** gains `(subsystem == "com.apple.BackgroundTasks")`.
      - Other apps log there too (the spike saw MobileCal's `Handling app launch`), so the metrics keep the app's processes.
      - Those are the pids of `LAB point=didFinishLaunching`, which also covers a process that dies before JavaScript boots.
    - **New metrics:**
      - `bgRegistrations`: the framework's registrations per process, placed against its two launch lines: `launching`, `finished`, `late`, `unplaced`, or `rejected`.
      - `sdkLaunchCalls`: where the host made its call.
    - **`SUITE`** gains `ios-registration`.
  - **The scenario, steps:**
    - **`delegate`:** the install docs' call. It catches the flag's loss: +load's observer, which comes after, would register again and crash the app.
    - **`scene`:** the call made late. It catches the same, for a call after +load's registration.
    - **`none`:** no call, so only +load can register. It catches +load's loss: nothing would register.
    - **`cold`:** terminate, then `fire: fetch`. The background launch registers too.
    - Android is excused, dated.
  - **Measured.** Hand runs on Lab1 (`FIX`) and Lab2 (`FIX-SPM`, built), then two pairs of sweeps, every step PASS in each:
    - `20261111-112547` (`FIX`) and `20261111-112852` (`FIX-SPM`);
    - after a comment-only change to `SceneDelegate.swift`, `20261111-113410` (`FIX`) and `20261111-113708` (`FIX-SPM`). The committed captures are these, with `ios-registration` on Lab1 in both.
    - The ranges below are over all four sweeps.
    - **`delegate`:**
      - `registerForTaskWithIdentifier: com.transistorsoft.fetch`;
      - the SDK's `[TSBackgroundFetch registerForTaskWithIdentifier: com.transistorsoft.fetchlab.task`, and the framework's line for it;
      - all within 1 ms of the delegate's start, before it returned.
      - Then `Application finished launching`, and no second registration.
    - **`scene` and `none`:** the delegate returned, `Application finished launching` came, then the two registrations within 1 ms. The framework's observer runs before the SDK's in every launch.
    - **`scene`:** the late call (24–33 ms after the launch) added no registration and no crash.
    - **`Handling app launch` came after the scene connected in every launch:** 42–85 ms after the launch, with the scene at 14–35 ms. So `finished` alone does not mean +load: a call from `willConnect` lands before it too. `none` is the step that says +load.
    - **`cold`:**
      - the background launch had `argv=[]` and made the delegate call;
      - registrations at +0–1 ms, the legacy fetch at 35–46 ms, `Handling app launch` at 42–55 ms;
      - the fetch was delivered, `newData`.
    - **The fetch identifier has no SDK line.** The SDK's registration of `com.transistorsoft.fetch` logs nothing of its own (`TSBackgroundFetch.m:87-95`; only custom tasks log, `TSBGTask.m:32`), so the framework's line is the only witness for it.
    - **The `cold` step prints `LAB DEFECT: anchor tickGcp=on, the host expects off`.** The vendored schedule report prints it for the OS relaunch, whose driver has no arguments; `ios-fetch-sim`'s `cold` prints it too. It is not a verdict.
  - **The other iOS cells, re-swept with the new host and tap:**
    - `api-constants`, `ios-fetch-sim`, `ios-timeout-sim` and `ios-task-sim` PASS in all four sweeps. In the final pair the timeout came at 25.999 s (`FIX`) and 25.998 s (`FIX-SPM`).
    - Their captures replace `ios-task-sim`'s. In both variants `ios-fetch-sim` and `ios-registration` are Lab1's, and the others Lab2's.
  - **What this cannot show:**
    - BGTaskScheduler launching the app for a task and running its handler at `Handling app launch`;
    - whether a device's BackgroundTasks enforces anything the Simulator's does not;
    - +load alone in a background launch, since no launch argument reaches that process.

    The first two are the manual device tier (`ios-device-bgtask`).
  - **Red paths are proven offline only:** no registration (`-`), a `late` one, and a second (`crashes` 1, from the spike's crash). No SDK was mutated; phase 4's mutation variants could do it.
  - **Selftest:** 177 PASS. New checks: `bgRegistrations` and `sdkLaunchCalls` on a synthetic capture (all five places, the SDK's look-alike line and another app's lines left out), and the predicate. `vendor_check` PASS.
  - **Still not done:** `api-smoke` on iOS (per-OS expectations), back-to-back bg-forge and fetch sweeps on iOS (Verification), and the other platforms' iOS hosts.
- 2026-11-11 — **`api-smoke-ios`: `api-smoke`'s hooks on iOS, MEASURED on both channels** (uncommitted, awaiting Chris's diff review). Branch `feat/WO-002-api-smoke-ios`, from `master` `4fa5467`. Chris chose it ("api-smoke on iOS").
  - **The per-OS design: a scenario per OS, as bg-forge does** (`api-config-invalid-ios` / `-android`, `api-roundtrip-ios` / `-android`).
    - Each one marks the other OS not applicable, so the vendored harness needs no change.
    - Per-OS expectations alone would not have been enough: on iOS a hook's outcome differs too (`scheduleTask` rejects on the Simulator).
    - A per-OS `expect` key would have needed a bg-forge work order first (the vendored scenario loader refuses unknown keys, `labkit.py:66`).
    - `api-smoke` keeps Android, its iOS reason re-dated to point at `api-smoke-ios`.
  - **The hooks, `api-smoke`'s, with one difference:**
    - `scheduleTask` takes the identifier the iOS host's Info.plist permits (`com.transistorsoft.fetchlab.task`), with `outcome: rejected`.
    - With `api-smoke`'s `…fetchlab.smoke`, a rejection could have been the app's misconfiguration rather than the Simulator's Unavailable.
  - **What the iOS bridge does** (`RNBackgroundFetch.mm` at `85a6bf4`):
    - `start()` resolves only when `backgroundRefreshStatus` is Available, and rejects otherwise (`:65-84`).
    - `stop()` and `stop(taskId)` resolve `YES` whatever the SDK did (`:86-97`).
    - `stop()` also removes the plugin's listener, which cancels the fetch request once no listener is left (`TSBackgroundFetch.m:288-290`, `:142-145`).
    - `stop(taskId)` destroys the TSBGTask and cancels its request (`TSBGTask.m:192-199`).
  - **New metrics** (iOS; `-` / `no-probe` on Android). The first two read BGTaskScheduler's own lines in the app's processes, which ios-registration's log filter already keeps.
    - `bgSubmits`: `submitTaskRequest: <BG<Kind>TaskRequest: <id>, …>`, by kind (`appRefresh` / `processing`). It is the counterpart of `jobsRegistered`.
    - `bgCancels`: `cancelTaskRequestWithIdentifier: <id>`.
    - `sdkSubscribers`: the last tick's `subscribers=`. With `sdkTasks`, it is the counterpart of `jobIds`.
    - `SUITE` gains `api-smoke-ios`.
  - **Measured.** A draft on Lab1 (`FIX`), sweeps `20261111-114804` (`FIX`) and `20261111-114854` (`FIX-SPM`), both on Lab1, and a hand run on Lab2 (`FIX-SPM`). Every one PASS. The committed captures are the sweeps'.
    - **Every hook settled with its declared shape:**
      - `status` and `start`: 2;
      - `scheduleTask`: rejected, `Error Domain=BGTaskSchedulerErrorDomain Code=1`;
      - both `stop`s: `true`;
      - `finish`: `undefined`, and the SDK logged `Called without a task to finish.  Ignoring.`
    - **The OS's record:**
      - configure at boot submitted the `BGAppRefreshTaskRequest`, which the Simulator refused, and the SDK fell back to the legacy API;
      - `start()` submitted nothing (the `fetchScheduled` guard, `TSBackgroundFetch.m:104`);
      - `scheduleTask` submitted the `BGProcessingTaskRequest`;
      - `stop(taskId)`: `[TSBGTask destroy]`, then `cancelTaskRequestWithIdentifier: com.transistorsoft.fetchlab.task`;
      - `stop()`: `cancelTaskRequestWithIdentifier: com.transistorsoft.fetch`.
    - **Every probe tick after the hooks:** `subscribers=- tasks=-`.
  - **Seen on the way (INFERRED from source, not measured):** on the Simulator, `stop()` does not stop the legacy fetch.
    - With BGTaskScheduler unavailable, configure set the legacy minimum fetch interval (`TSBackgroundFetch.m:117-122`).
    - `cancelBGAppRefresh`'s iOS 13+ branch only cancels the BGTaskScheduler request and leaves that interval set (`:142-145`).
    - So a SpringBoard fetch after `stop()` would still reach `performFetchWithCompletionHandler`. It re-arms the interval (`:182-183`), holds the completion handler with no listener to finish it, and calls `onTimeout` with none when the UIBackgroundTask expires (`:188-196`).
    - Simulator-only: on a device the SDK takes the BGTaskScheduler path and never sets the legacy interval. Tier 2's `ios-stop-start` would measure it.
  - **Selftest:** 179 PASS. The new check covers the three metrics on a synthetic capture: by kind, another app's requests left out, `no-probe`. `vendor_check` PASS.
  - **Not re-swept:** the other iOS cells and Android's `api-smoke`. No app source changed, and the pack's new metrics are read by `api-smoke-ios` alone.
  - **Still not done:** back-to-back bg-forge and fetch sweeps on iOS (Verification), and the other platforms' iOS hosts. The manual device tier is still open.
- 2026-11-11 — **Back-to-back sweeps with bg-forge on iOS: no contamination** (Lab1 Simulator `B1070F11`, iOS 27.2). bg-forge's two sweeps were Chris's, run in its main checkout ("You run bg-forge's sweeps"), and fetch's was mine. I read bg-forge's results without changing its tree (906 uncommitted changes there before and after).
  - **The protocol, as on Android:** one cell each with `--devices 1 --build stale`, so both labs claim Lab1.
    - On iOS a sweep never uninstalls its own app (`sweep.py:697-701` uninstalls on Android only), so each lab's sweep found the other's app still installed.
    - fetch's app had been left on Lab1 by the `api-smoke-ios` sweeps.
  - **The sweeps:**
    - **bg-forge `20261111-121719`,** react-native `api-smoke`, PASS in 10 s, with its build current. It evicted `com.transistorsoft.fetchlab.react`, so this is the first iOS eviction of fetch's real app: WO-191 had used a stand-in. `foreignTransistorApps`: none.
    - **fetch `20261111-121805`,** `api-smoke-ios`, PASS. It evicted `com.transistorsoft.labs.react`, and `foreignTransistorApps` was none.
      - The capture's only app process is fetch's (pid 59200, 112 `LAB` lines, its SDK and BackgroundTasks lines). The three other `LAB` pids are the harness's own launch, trigger and capture marks.
      - No line names bg-forge's app. `foreignLines` 0.
    - **bg-forge `20261111-121932`,** `api-smoke`, PASS. It evicted `com.transistorsoft.fetchlab.react` again, and `foreignTransistorApps` was none.
      - Its only app process is bg-forge's (pid 60036: 70 `LAB` lines, 109 `TSLocationManager`), apart from the three marks.
      - Nothing from fetch.
  - **`summarize`** scores fetch's capture and bg-forge's latest PASS, with no `CONTAMINATED`.
    - The first bg-forge sweep's capture was overwritten by the second, at the same path. Its PASS is in its sweep log, and its `evicted` was read before the second ran.
  - **Not exercised:** two sweeps started at the same moment, so that one queues on the other's claim. Like the Android runs, these were back to back, one after the other.
  - **Committed with this entry:** fetch's `api-smoke-ios/FIX` `run.json` from `20261111-121805`, which records the eviction. Its `summary.txt` is unchanged.
  - **Verification:** the back-to-back box now cites the iOS runs.
  - **Still not done:** the other platforms' iOS hosts, Tier 2 (including `ios-stop-start`, for the Simulator `stop()` question in the `api-smoke-ios` entry), the mutation variants, and the manual device tier.
- 2026-11-11 — **`ios-stop-start` (Tier 2): `start()` after `stop()` works on iOS, and `stop()` leaves the Simulator's legacy fetch armed, MEASURED red** (uncommitted, awaiting Chris's diff review). Branch `feat/WO-002-ios-stop-start`, from `master` `5f1c7b4`. Chris chose it ("ios-stop-start"). It is suspected defect 12, added to the Diagnosis.
  - **The scenario (no host or pack change; existing metrics):**
    - **`stopped`:** `stop()`, then `fire: fetch` 3 s later, the app in front. It asserts what `stop()` should leave, without prescribing the fix:
      - no delivery to the driver;
      - no new fetch request (`bgSubmits` = configure's alone);
      - SpringBoard's `NoNewDataAvailable` rather than `Error`.
    - **`restarted`:** `stop()`, `start()`, then `fire: fetch` 3 s later.
    - Both steps run their full window (`end: window`), so the held fetch's expiry and SpringBoard's verdict are inside it.
    - Android is excused, dated.
    - `SUITE` and the README's suite row gain it.
  - **Measured:** a draft on Lab1 (`FIX`), then sweeps `20261111-122633` (`FIX`) and `20261111-122826` (`FIX-SPM`), both on Lab1. Each reads `stopped` FAIL and `restarted` PASS.
    - **`stopped`, the same on both channels:**
      - `stop()`: `cancelTaskRequestWithIdentifier: com.transistorsoft.fetch`, then `[TSBackgroundFetch stop] (null)`; the probe then shows no subscriber.
      - The push 3 s later: SpringBoard `Executing <SBBackgroundFetchTask …>`, UIKit called the delegate (`legacyFetch state=active remaining=30.0`), and the SDK's `performFetchWithCompletionHandler` ran.
      - The SDK then made a second `submitTaskRequest: <BGAppRefreshTaskRequest: com.transistorsoft.fetch …>`, refused and fallen back to the legacy API again: `bgSubmits` `appRefresh=2`, red.
      - No driver event. The probe read `pendingFetch=true bgTask=true` until the UIBackgroundTask ended (between +24.6 and +28.7 s after the delivery), and `pendingFetch=true` to the end: the completion handler was never called.
      - SpringBoard at +31.2 s (`FIX`) and +31.3 s (`FIX-SPM`): `Error completing <SBBackgroundFetchTask …>: invalid response (the process probably exited)`, then `with result: Error` (`springboardResults` `Error=1`, red).
      - `bgCancels`, `driverEvents` and `crashes` held.
    - **`restarted`, the same on both:**
      - the cancel; `[TSBackgroundFetch start] (null)` with a new request (`stop()` had cleared `fetchScheduled`);
      - the fetch delivered to configure()'s callback, finished 1.005 s (`FIX`) and 1.015 s (`FIX-SPM`) later, `newData`, SpringBoard `RetrievedNewData`;
      - the plugin's listener back (`sdkSubscribers`), and `bgSubmits` `appRefresh=3`: configure, `start()`, and the fetch's own reschedule.
      - Unlike Android's suspected defect 2, `start()` after `stop()` works here.
  - **What this cannot show:**
    - whether anything other than the Simulator answers BGTaskScheduler Unavailable to a configured app, which is where defect 12 would reach users;
    - what the right fix is. Two candidates would turn `stopped` green: setting the legacy interval to Never in `cancelBGAppRefresh`, or completing a fetch with no listener at once with `noData`. The second alone would still leave `bgSubmits` red, because the fetch is requested again.
  - **Selftest:** 180 PASS (the new scenario loads). `vendor_check` PASS.
  - **Not re-swept:** the other iOS cells, since no app source or pack code changed.
  - **Still not done:** a work order for defect 12, if Chris wants one; the other platforms' iOS hosts; the rest of Tier 2; the mutation variants; and the manual device tier.
- 2026-11-11 — **WO-004 drafted** for suspected defect 12 at Chris's request ("Yes, write it"). Also corrected: `cancelBGAppRefresh`'s iOS 13+ branch is `TSBackgroundFetch.m:142-145`, not `:140-145`, in this work order, `ios-stop-start.yaml` and the pack's `bgCancels` docstring.
- 2026-11-11 — **The SwiftPM channel's mirror, one per label, with a deterministic commit** (`labs/platforms/react-native/build.sh`; found while proving WO-004 on `WO-004-SPM`; committed with WO-004's lab changes).
  - **The failure (MEASURED):** the first build of a second label (`4.1.1-WO-004-r2-dirty`) stopped at package resolution: `Revision 64c1ef9c… for transistor-background-fetch … version 4.2.0 does not match previously recorded value 51f657ca…`.
  - **Why:** SwiftPM keeps, per package location, the revision of every version it has resolved (`~/Library/org.swift.swiftpm/security/fingerprints/transistor-background-fetch-<hash>.json`, one file per origin URL), and refuses that version at another revision.
    - The mirror has one path, and every label is tagged with its iOS version (`4.2.0` for both). So a second label could never build.
    - Nor could the same label after its mirror was remade, because the commit time changes the revision. FIX-SPM would have failed the next time its mirror was rebuilt.
  - **The fix:**
    - The mirror lives under `build/lab-mirror/<label>/transistor-background-fetch`, so each label has its own record. The last path component stays the package's name.
    - Its commit uses fixed author and committer dates, so a mirror of one label remade from the same snapshot and provenance gets the same revision.
    - When `mirrors.json` changes (another label's mirror was in use), SwiftPM's checkouts and `Package.resolved` are cleared, as they already were when a mirror was remade.
    - The user's SwiftPM fingerprint files are left alone. The old path's record is simply no longer consulted.
  - **Verified (MEASURED):**
    - After the fix, `WO-004-SPM` swept green (`20261111-135517`).
    - `FIX-SPM` and `WO-004-SPM` then built one after the other, each switching the mirror.
    - Each later label built at its own mirror on its first SwiftPM build: `4.1.1-WO-004-r3-dirty` in sweep `20261111-142842`, `4.1.1-WO-004-0670713` in sweep `20261111-165050`.
  - **Limit, not fixed** (found by WO-004's commit-time review):
    - A label re-published with other content (another slice, commit or version) is remade at its own path with a new revision. SwiftPM refuses that, as before.
    - Such a build needs a new label, or the removal of that location's fingerprint file.
    - Keying the mirror's path by content as well as by label would lift the limit. Offered to Chris as a follow-up.
- 2026-11-11 — **WO-004 committed for suspected defect 12** (native `0670713` on `fix/WO-004-ios-stop-legacy-fetch`, not yet merged). WO-004 is `verify`: its device check is outstanding.
  - On its variants `WO-004` and `WO-004-SPM`, all seven react-native iOS cells pass, `ios-stop-start` included (sweeps `20261111-164604` and `20261111-165050`).
  - `FIX` and `FIX-SPM` keep native `5de5242`. So `ios-stop-start` stays red on them, as it should, until their pin moves to a native commit with the fix.
- 2026-11-12 — **`FIX` and `FIX-SPM` moved to native 4.2.1, which carries WO-004's fix; `ios-stop-start` is green on them** (WO-004 is `done`).
  - Label `4.1.1-master-399765c`, from the release commit `399765c` (iOS 4.2.1, 4201; Android still 4.1.1). The Android AAR is byte-identical to `4.1.1-master-5de5242`'s (`74b20be4…`), so FIX's Android captures were not re-swept and still name the old label.
  - React Native iOS: `FIX` (`20261112-085802`) and `FIX-SPM` (`20261112-090249`), 7 of 7 each.
    - `ios-stop-start`'s `stopped` went from FAIL to PASS.
    - The other cells' results are unchanged; `ios-timeout-sim`'s `legacyTimeoutAfterMs` moved 1 ms on each channel (`FIX` 25999 to 26000, `FIX-SPM` 25998 to 25997).
    - `api-smoke-ios` now comes from Lab2 in both variants (Lab1 before), and its `FIX` `run.json` no longer records the iOS back-to-back eviction of `com.transistorsoft.labs.react`. That capture (`20261111-121805`, behind the back-to-back Verification box) stays in git at `6e5856b`.
    - The red captures stay in git at `3f74ec3`.
  - **The first device run** was WO-004's check, by hand and outside the lab's tooling, on iPhone 17 Pro, iOS 26.7.1. It is not the manual tier: `ios-device-bgtask` is still not designed, so its Verification box stays open. FetchLab was built by hand for iphoneos, launched suspended by `devicectl`, and driven by LLDB through CoreDevice, with simulated BGTaskScheduler launches and an in-process legacy fetch. What it found for the tier's design:
    - BackgroundTasks' `_simulateLaunchForTaskWithIdentifier:` works from LLDB on a device. With no pending request it logs "No task request … has been scheduled" and runs nothing.
    - Neither Xcode 27.2's debugger nor `devicectl` delivers a legacy fetch to a device. Instruments 27.2 still has a Background Fetch simulation (`simulateBackgroundFetchForPID:`, through the device's process-control service), not yet tried on a device (NOT CHECKED).
    - `device process attach` returns before the attach completes, so wait for the process to be stopped.
    - `log collect` from a device needs root and ignores `--predicate`. The lab's `LAB` lines are `<private>` in a device log, so LLDB carried the values.
- 2026-11-12 — **Capacitor host, Android: the first slice (MEASURED).** Chris chose the order Capacitor, Flutter, Cordova; Capacitor iOS on CocoaPods and SwiftPM; Android first; Capacitor 8.5.3.
  - **`labs/platforms/capacitor`**, ported from bg-forge's Capacitor host (`addc50501`) with the React Native fetch host's driver, staging and native pin:
    - `lab.yaml`: column 3, `cap`, package `com.transistorsoft.fetchlab.capacitor`, Android only for now.
    - `build.sh`: it stages the checkout, refuses an APK that doesn't resolve the label with labs/m2's AAR, and proves which `bg.js` and `index.html` the APK carries.
    - `app/`: the Capacitor 8.5.3 template, a `www/index.html` driver, and four Java classes (`MainActivity`, `LabApplication`, `LabPlugin`, `BackgroundFetchHeadlessTask`).
  - **The driver** is React Native's, except that a recreation reloads the page. So it calls `configure()` on every page boot, and runs the first api batch on boot 1 only.
  - **The closed world.** `api-constants` and `termination-calibration` list `capacitor`. The other 14 api scenarios excuse it with a dated reason:
    - the 8 Android ones until the shared scenarios are made bridge-neutral, since they carry React Native's taskId, returns and metrics;
    - the 6 iOS ones until the Capacitor iOS host exists.
  - **The build** (`FIX`, label `4.1.1-master-399765c`): the plugin is staged from `capacitor/background-fetch` `9dd204a`, clean. `tsbackgroundfetch` resolves to the label with labs/m2's AAR (`74b20be4…`). `bg.js` inlines `@capacitor/core` 8.5.3 from the lab app; the checkout's own lock holds 8.3.0.
  - **Found on the first run (MEASURED): `bg.js` died at load with `ReferenceError: BackgroundFetch is not defined`,** so no driver line ran.
    - The cause: the plugin's `src/definitions.ts` re-exports three interfaces from `@transistorsoft/background-fetch-types` with a value-form `export {…} from`. The plugin's own `tsc` build erases them, but esbuild keeps the import.
    - And the types package's runtime JS throws on load (1.0.0 `dist/BackgroundFetch.js`: `exports.default = BackgroundFetch;`, never defined).
    - The lab now aliases the package to an empty module. A guard refuses that if `src` ever takes anything from it but the erased type names.
    - Customers on the plugin's `tsc`-built `dist` are not affected: its `dist/esm/definitions.js` imports nothing from the package (PROVEN by reading).
    - The types package's runtime JS is a finding for `types/background-fetch`: any runtime import of it throws. Not yet a work order.
  - **Scored on Lab1** (`emulator-5580`):
    - `api-constants` PASS: all 8 probes OK.
    - `termination-calibration` PASS. `kill`: a headless fetch through the lab's Java task, finished OK, with `jobFinished`. `force-stop`: job 999 removed.
    - Sweep `20261112-110552`: PASS 2, n/a 16 (14 excused, 2 not listed).
  - **The selftest** now checks each platform's board column, board name and hosts (189 checks).
  - **Next:**
    1. Make the shared scenarios bridge-neutral and run Capacitor Android Tier 1. `stop-on-terminate`'s `finish` and `headless-activity-destroyed` are predicted red there (suspected defect 4).
    2. Capacitor iOS: a WKWebView background spike first, then CocoaPods and SwiftPM.
    3. Flutter, then Cordova.
- 2026-11-12 — **Capacitor Android Tier 1: the shared Android scenarios made bridge-neutral (MEASURED).** React Native is unchanged. Capacitor passes 9 of 12, and its 3 reds are two findings. Chris chose "Capacitor Tier 1", on the policy recommended for it:
  - **Conformance stays in `api-smoke`:**
    - it holds every bridge to the types;
    - `registerHeadlessTask` carries `absent_on: capacitor`, since Capacitor's headless task is Java only.
  - **Elsewhere, setup and anchor hooks are bridge-neutral:**
    - they assert only `outcome: resolved`;
    - event taskIds accept the four bridges' ids, with each platform's own id pinned through `driverTally` in `platform_expect`;
    - the `rn*` metrics read their no-React-Native value on Capacitor.
  - **42 edits across 10 scenarios:** `api-smoke`, the five `events-*`, `headless-kill`, `stop-on-terminate`, `headless-activity-destroyed` and `recreate-foreground-android`. Three agents designed them, and each was applied only if it matched exactly once. `capacitor` is now listed in all ten, and its excusals are removed.
  - **React Native, unchanged:** sweep `20261112-113743`, all 12 Android scenarios PASS, as committed.
    - Its summary rows differ only by the new `driverTally` rows, which pin its own taskId, and by run-to-run noise in rows that accept any value (`bootBroadcasts`, `headlessLatencyMs` under 500).
    - Offline, its old captures re-read `spec-changed-since-capture` wherever a hook changed, so this live re-run replaced them.
  - **Capacitor Android, same sweep:** 9 PASS and 3 FAIL. All three reds were predicted from source before the run:
    - `api-smoke`: `scheduleTask#4`, `stop#5` and `stop#7` resolve undefined where the types declare `true`. That is **WO-006** (`draft`).
    - `stop-on-terminate`'s `finish` step and `headless-activity-destroyed`: suspected defect 4, confirmed. After a real destroy the SDK stays non-headless (`headless false`), so the next fetch goes to the destroyed page. It is never finished, and stopOnTerminate never cancels the job. That is **WO-007** (`draft`).
  - **The two drafts** were written by agents and checked by two skeptics each. The skeptics' corrections were applied, or the draft's Log says why one was declined.
  - **Next:** Capacitor iOS, on CocoaPods and SwiftPM, starting with a spike on whether a Capacitor WebView runs JavaScript while iOS wakes the app for a fetch. Then Flutter, then Cordova.

- 2026-11-13 — **WO-006 and WO-007 implemented** (Capacitor plugin branches `fix/WO-006-capacitor-void-returns` and `fix/WO-007-capacitor-android-destroy-not-headless`, from `5cf84f0`). Details are in each work order's Log.
  - **Sweeps, all `FIX` on native `4.1.1-master-399765c`:**
    - `20261113-091839`: React Native 12/12 on `8d9ab19`, its checkout after fetch-forge `master` moved. Capacitor did not compile: WO-007 needed `compileOnly` appcompat and lifecycle-common.
    - `20261113-092854` and `20261113-094121`: Capacitor 11/12 on WO-007, with `api-smoke` red only for WO-006's finding.
    - `20261113-095342`: Capacitor **12/12** with both fixes. WO-006's `src/index.ts` was overlaid on WO-007's working tree for that sweep, then reversed. The committed Capacitor captures are this sweep's.
  - **A gap in the lab:** no scenario relaunches the app after a finish. WO-007's first approved fix broke exactly that case, and only an `adb` probe outside labkit caught it.
    - **Follow-up for this order (Chris, 2026-11-13):** a `restart` trigger and scenario. `finishNow`, then an `am start` within about 300 ms, then the new page's `configure()`, then job 999.
    - **Expected:** `headless false`, the fetch delivered to the page, the job still held.
    - **Run on React Native and Capacitor.** React Native's immunity is PROVEN in source, not MEASURED.
- 2026-11-13 — **`restart-foreground-android`: WO-007's lab guard.** No vendored file changed.
  - **Why not a `restart` trigger:** the trigger code is vendored (`backends.py:619-625`). Instead, both hosts honour a `restartOnFinish` launch extra. They answer the `finish` trigger's `finishNow` with `finish()`, then `startActivity()` of a copy of their own launch intent, without `finishNow`. That is how real apps restart themselves.
  - **New metric `restartOrder`** (`fetch_pack.py`; `fetch_selftest.py` `test_restart`, 7 checks after review; the new scenario's load is one more). It reads the finishing Activity's `point=onDestroy … current=` probe line, from the app's own processes, inside the window. `resumed-first` means another Activity had resumed first, so the step is not vacuous.
    - Re-scored offline on today's real captures: the plain finishes (`stop-on-terminate/finish`, `headless-activity-destroyed`) read `destroyed-first` on both bridges, and the recreations read `-`.
  - **The scenario:** two steps mirroring `recreate-foreground-android` (`stopOnTerminate` true; false with `enableHeadless`). The job runs 4 s after the old Activity's `point=onDestroy`. It is in `SUITE` after `recreate-foreground-android`.
  - **Red, MEASURED** (Capacitor, Lab1). The regression patch put back WO-007's first approved condition (`activity == null || !isChangingConfigurations()`) over plugin `4d431c1`. Both steps FAIL with `restartOrder resumed-first`:
    - `run`: `stoppingOnTerminate 1`, `driverEvents -`, `jobIds -`, `headless true`, `configure@0=never-fired`.
    - `stop-on-terminate-false`: `headlessEvents.fetch 1`, `driverEvents -`, `headless true`.
    - The patch was reversed and the checkout is clean.
    - **Provenance:** both red steps' `run.json` read plugin `4d431c1` `dirty: yes`, AVD Lab1. The only dirt was that one-line patch. The green sweep then overwrote `labs/captures/capacitor/restart-foreground-android/FIX`, so the red survives only in this Log and in an ephemeral scratchpad copy (a review lens flagged this). To reproduce, put the condition back over `4d431c1` and run `./labkit run --platform capacitor --os android --scenario restart-foreground-android --variant FIX --serial <emulator> --build`.
  - **Green, MEASURED:** sweep `20261113-104449`. React Native (`8d9ab19`, Lab1) and Capacitor (`4d431c1`, Lab2) PASS both steps, `restartOrder resumed-first` in each. So React Native's immunity, PROVEN in source until now (`ReactHostImpl` acts only on its current Activity), is MEASURED.
  - selftest passes (196 checks); vendor_check passes.
- 2026-11-13 — **Capacitor iOS host, on CocoaPods and Swift Package Manager (Simulator).** Branch `feat/WO-002-capacitor-ios`.
  - **The host.** Ported from bg-forge's Capacitor iOS host (`addc50501`, CocoaPods only), with the fetch React Native host's proofs and SwiftPM recipe.
    - build.sh generates the host from @capacitor/cli 8.5.3's own templates: `app/ios/` (pods) or `app/build/ios-spm/` (spm), both gitignored and under directories run.py's source stamp skips. It writes by hand what `cap sync` would.
    - The one tracked native file is `app/native-ios/AppDelegate.swift`: the template's AppDelegate, plus LabPlugin (args, knobs, probe, verdict, the Darwin custom-task hook) and LabConsolePlugin (JS console → NSLog, without which the harness sees no driver line).
    - **The pins.**
      - pods: Podfile `:path` to the stage and the labelled snapshot.
      - spm: CapApp-SPM as `cap sync` writes it, with capacitor-swift-pm exact 8.5.3. The plugin's `transistor-background-fetch from: 4.2.0` resolves through a per-label SwiftPM mirror tagged 4.2.1.
    - **The SDK's version string** is linked with `-Wl,-u,_TSBackgroundFetchVersionString` on the App target. A Swift file cannot name the C array the React Native host references.
  - **The spike: does a WKWebView run JavaScript when iOS wakes the app?** It ran ios-fetch-sim and ios-timeout-sim on the pods host.
    - **Arm B, the driver as on Android: all PASS, but vacuously.** The driver's periodic native calls kept the app from EVER being suspended in the background: Lab.verdict every 250 ms, and the probe tick every 4 s. Its beat logged every second from the background action to the push (sweep `20261113-113204`).
    - **Arm A, those calls off: the app is suspended ~1.1 s after backgrounding, as the React Native host's is.**
      - The push woke it, and the delivery reached the page 2 ms after `legacyFetch`.
      - The 1 s finish timer fired on time, and the SDK logged `finish … (1 of 1)` and `newData`. SpringBoard logged `RetrievedNewData`.
      - Only the driver's `app=finish … outcome=ok` was missing: iOS suspends the app the moment the SDK completes the fetch, before the reply to `await finish()` reaches the page.
      - ios-timeout-sim: timers ran (~1 s, throttled) through the 26 s the SDK held background time, the timeout reached the page at +26.003 s, and its finish reply arrived 64 ms later. So the missing reply is a race (sweep `20261113-113435`).
    - **Cold background launch, both arms.** A scene connects (`state=background`) and the bridge loads (`pluginLoad n=1 state=background`). The page boots hidden in ~1.2 s while the SDK holds the fetch, then configure() delivers it.
    - The Simulator does not show WebKit's device-only rule: it suspends web processes with ≤15 s of run time left. Device check NOT DONE.
  - **Chris's decisions (2026-11-13):**
    - (1) The Capacitor driver pauses its native polling while the page is hidden, on iOS only (`www/index.html` PAUSE_HIDDEN). Android keeps its timers as measured.
    - (2) ios-fetch-sim `background` does not pin driverFinishes for Capacitor (`any`). fetchFinished, legacyResults and RetrievedNewData inside the window stay the proof.
    - Re-run on the final driver (sweep `20261113-114442`): the page logs `visibility hidden=true` and its two polls pause, the beat stops, and the push wakes it. All PASS. The cold page boots `hidden=true`, so it never polls.
  - **The six iOS scenarios list Capacitor.**
    - `returns` takes either bridge's fetch taskId, and driverTally / sdkSubscribers are pinned per platform.
    - api-smoke-ios marks registerHeadlessTask `absent_on: capacitor`.
    - ios-registration notes that the plugin's load() makes the SDK's launch call from the scene too, so `none` no longer isolates +load there.
  - **Sweeps, native 4.1.1-master-399765c (4.2.1):**

    | Sweep | Variant | React Native (`8d9ab19`) | Capacitor (`4d431c1`) |
    |---|---|---|---|
    | `20261113-114636` | FIX (pods) | 7/7 PASS | 5/7 PASS |
    | `20261113-115848` | FIX-SPM | 7/7 PASS | 5/7 PASS |

    Both Capacitor reds are WO-002 suspected defect 1, MEASURED: `start()` resolves undefined on iOS (`api-smoke-ios start#3`, `ios-stop-start restarted start#2`: `want-number-got-undefined`). BackgroundFetchPlugin.swift declares `start` as `CAPPluginReturnCallback`, so @capacitor/core makes it a callback call, and the wrapper's promise gets no status. The native start still runs: the restarted step's delivery and finish pass. This is a finding for its own work order, not relaxed. Android declares a promise and passes.
  - **Re-scored on the final scenarios:** 52 iOS step captures PASS, the 4 Capacitor `start` steps FAIL, none `spec-changed`. selftest passes (198 checks); vendor_check passes.
  - **Final Capacitor sweeps after the review's fixes** (the committed Capacitor iOS captures): `20261113-122423` (FIX) and `20261113-122851` (FIX-SPM).
    - Each 5/7, with the same two `start` reds.
    - `pluginLoad n=1` in all 32 launches.
    - bgSilenceMs 3382-4560 ms across both bridges and channels.
    - The React Native iOS captures are those of the earlier two sweeps.
  - **Review (three lenses: build, host, scenarios), and what it changed.** No finding changed a verdict.
    - **A guard against the vacuous pass:** new metric `bgSilenceMs` (fetch_pack.py, with a selftest case). It is the longest silence in the woken process's `app=beat` from its last beat before the `background` action to `point=legacyFetch`. It is expected `>=2000` in ios-fetch-sim `background` and ios-timeout-sim, on both bridges.
      - Measured: arm B 1246 / 1001 ms; every committed capture 2644-4560 ms (Capacitor 2644-3815, React Native 4240-4560).
    - **The overlay restores the template's `configurationForConnecting`.** It was dropped in the port, so UIKit read the Info.plist scene manifest, whose storyboard names a second CAPBridgeViewController. `pluginLoad n=1` held in all 32 launches anyway.
    - **The scene notification:** its comment and ios-registration now say what was MEASURED. UIKit posts it AFTER the template's SceneDelegate has built the bridge, so on Capacitor `--sdkLaunchCall=scene` is the third call.
    - **build.sh:**
      - the carrier grep needs the SDK's digits, since the overlay holds the literal prefix;
      - the SDK's class must be defined in that one carrier alone (bg-forge's TSConfig check, lost in the port);
      - the artifact's `.lab-stamp` goes with a replaced app;
      - pods refuses a `TSBackgroundFetch.framework` at the snapshot root, which is on -F before the proven slice.
    - **The SwiftPM host moved from `app/ios-spm/` to `app/build/ios-spm/`.** run.py's source stamp skips `build`, so an SPM build no longer makes the Android and pods stamps stale.
    - **Not changed:**
      - The Android build's generated assets are still hashed into the iOS stamps (fail-safe: an extra rebuild). That predates this order and is bg-forge's shape.
      - ios-fetch-sim `cold` still pins driverFinishes for Capacitor (the reply came 81-82 ms after the SDK's finish in every capture); its comment names the race.
      - The six WO-004 / WO-004-SPM React Native captures of ios-fetch-sim and ios-timeout-sim predate the `returns: in` change and re-score as `spec-changed-since-capture` (WO-004 is done).
    - **Wording:**
      - the `background` comment says "can", not "usually";
      - the 64 ms timeout reply is a different path: the app keeps running ~5 s after an expiry;
      - "~1 s" to suspension is 1-2.5 s;
      - api-smoke-ios documents Capacitor's finish id and its start red.
  - **Open, for work orders:**
    - the `start()` red above: **WO-008**, fixed (one word: `CAPPluginReturnPromise`). Capacitor iOS is **7/7** on FIX and FIX-SPM with it (sweeps `20261113-124007`, `20261113-124436`); the committed Capacitor iOS captures are those sweeps';
    - a docs note: on iOS, code after `await BackgroundFetch.finish()` may not run until the next wake;
    - INFERRED, not measured: the plugin's `deinit` calls `removeListener`, which deletes the persisted subscriber if a background scene disconnect frees the bridge while the process lives;
    - the device-only 15 s WebKit cutoff.
- 2026-11-13 — **Flutter host, Android (MEASURED): 11 of 13, and the two reds are findings.** Branch `feat/WO-002-flutter-host`, from `master` `7b586f7`. Chris chose it ("Yes, start Flutter"): Android first, then iOS on CocoaPods and SwiftPM.
  - **The host** (`labs/platforms/flutter`, column 1, `flt`; package `com.transistorsoft.fetchlab.flutter`). Flutter 3.47.5's `flutter create` template (Gradle 9.3.1, AGP 9.1.0, Kotlin 2.4.0, KTS), with bg-forge's Flutter host (`addc50501`) as the model and the Capacitor host's fetch semantics.
    - **The lab's native side is a plugin, `app/lab_probe`** (channel `lab/probe`: args, knobs, probe, verdict). The background_fetch plugin's HeadlessTask builds `new FlutterEngine(ctx)`, which registers only pubspec plugins, so a channel MainActivity registered would not exist in the headless isolate.
    - **The Dart driver, `app/lib/main.dart`.** bg-forge's generic half verbatim (the view, `_armEvents`, `_runApiBatch`, `_ret`, the slots), and the Capacitor page's fetch half. Each FlutterActivity owns its engine, so `main()` runs again on a recreation or a restart, and the driver configures on EVERY boot. Dart's configure() keeps the first callbacks an isolate hands it (background_fetch.dart:442), so every configure() passes one stable pair, and the driver routes deliveries to the `events:` declarations itself. The headless task is a top-level `@pragma('vm:entry-point')` function printing the Capacitor Java task's lines.
    - **The proofs (build.sh).**
      - The plugin is staged (git ls-files minus example/) into `.stage/background_fetch`, and `package_config.json` must resolve it there.
      - tsbackgroundfetch is resolved from labs/m2 alone (`exclusiveContent`, `rootProject.ext.backgroundFetchVersion` set to the label); the resolved version must be the label and the AAR byte-identical to labs/m2's.
      - The dex defines the SDK's, the plugin's, LabProbePlugin's and MainActivity's classes.
      - The debug kernel carries `app/lib/main.dart` and the stage's `lib/**/*.dart` byte for byte.
    - **Triggers `[bold, finish, none]`:** the template's configChanges list fontScale but not fontWeightAdjustment, so `fontscale` recreates nothing.
  - **Chris's decisions (2026-11-13):**
    - (1) api-smoke `stop#5`/`stop#7` stay red on Flutter, a finding: Dart's `stop()` is `Future<int>` (background_fetch.dart:524).
    - (2) `finish` is asserted `{type: null|undefined}` in api-smoke and api-smoke-ios, and React Native and Capacitor were re-swept on it: sweeps `20261113-175459` (Android), `-175553` (iOS FIX), `-175657` (iOS FIX-SPM), all PASS.
    - (3) NETWORK_TYPE_* are aliased to `NetworkType.<X>.index`.
    - (4) headless-kill's headlessLatencyMs: measured first, then a Flutter bound.
  - **The scenarios.** The 13 Android scenarios list flutter, with its taskId (`flutter_background_fetch`) in driverTally/fetchTally, `jobsCancelled 999` on recreate and restart (a new engine configures again: the reschedule Capacitor shows), and `rnHeadless*` 0. The six iOS-only scenarios excuse flutter with a dated reason until its iOS slice. selftest registers flutter (column 1, Android only; board order flutter, react-native, capacitor).
  - **Sweeps, native 4.1.1-master-399765c, plugin `11d53b8`:**

    | Sweep | What | Result |
    |---|---|---|
    | `20261113-175923` | the suite, first run | 11/13 PASS, n/a 6 |
    | `-180713`, `-180859`, `-181045`, `-181230` | headless-kill, termination-calibration, headless-activity-destroyed (latency) | all PASS |
    | `20261113-183048` | the suite, `--build all`, after the review's fixes (the committed captures) | 11/13 PASS, n/a 6 |
    | `20261113-183802` | React Native and Capacitor headless-kill, headless-activity-destroyed (new `flutterHeadlessInit: 0`) | 4/4 PASS |

  - **The two reds, both PREDICTED from source and MEASURED:**
    - api-smoke: `stop#5.$=want-boolean-got-number`, `stop#7` the same. Every other hook green; `finish#6` reads null.
    - restart-foreground-android: the plugin's `onDetachedFromActivity` (BackgroundFetchPlugin.java:47-50) → `setActivity(null, null)` sets headless and clears the process-wide event channel (BackgroundFetchModule.java:108-114), with no check of which Activity is current. On a restart it runs after the new Activity attached: the old one's `onDestroy:afterSuper` reads headless=true with the new one current. `run`: stoppingOnTerminate 1, driverEvents `-`, jobIds `-`. `stop-on-terminate-false`: the fetch goes to a headless FlutterEngine started in the same process beside the live UI. WO-007's parity line ("Flutter: not affected") holds only for a plain finish and a recreation.
    - recreate-foreground-android is green, as predicted: a recreation calls `onDetachedFromActivityForConfigChanges`, empty in the plugin.
  - **headless-kill's Flutter bound:** ten cold hand-overs (SDK receipt to `point=headless`, a FlutterEngine and a debug Dart isolate in the new process) 165-187 ms across both AVDs; the warm second run 1-2 ms; headless-activity-destroyed (process alive, Activity gone) 87-90 ms. Pinned `<400`, about twice the slowest. React Native keeps `<500`.
  - **Review (four lenses, three skeptics per finding: 10 findings, 8 upheld), and what it changed.** No finding changed a verdict.
    - **`finish` could never read red on Flutter.** The row wrapped finish in a `Future<void>` parameter, which accepts any Future, so it always reported null. It now reports what finish()'s DECLARED type hands a caller, with the type inferred at the call site (`_declared<T>`): null for `Future<void>`, the value for anything else (checked with a standalone Dart program: `Future<bool>` reports true).
    - **headless-kill could not tell "cold once, then warm" from "cold twice" on Flutter** (the latency is the slower of the two). New metric `flutterHeadlessInit` (fetch_pack.py, with a selftest case): the plugin's `$ initialized` lines, one per background FlutterEngine (HeadlessTask.java:87). Pinned 1 for Flutter in headless-kill and headless-activity-destroyed, 0 for the others: React Native's rnHeadlessInit, for the Dart bridge.
    - **build.sh:** it removes run.py's `.lab-stamp` before the build replaces the APK; the kernel check is byte for byte (it was two marker strings).
    - **The SDK levels** (compileSdk 36, minSdk 24, targetSdk 36) are literals, not `flutter.*`.
    - **Wording:** MainActivity's doc names both destroy paths; api-smoke says Flutter's no-argument `stop()` cancels every task (below); the finish notes say where the null comes from.
    - **Not changed: run.py's source stamp hashes nothing of the Flutter SDK** (the engine, the embedding, the framework). After a `flutter upgrade`, `--build stale` keeps the APK the previous SDK built. run.py is vendored (bg-forge's Flutter host has the same gap), so lab.yaml records it: sweep with `--build all` after an SDK change.
  - **Re-scored on the final scenarios:** 135 captures, 11 not PASS — the three Flutter reds above, and eight React Native iOS captures of the done WO-004 variants that read `spec-changed-since-capture`: the six ios-fetch-sim / ios-timeout-sim ones already recorded, and api-smoke-ios on WO-004 and WO-004-SPM, whose `finish` assertion is the one widened here. selftest passes (201 checks); vendor_check passes.
  - **Open, for work orders:**
    - Flutter `stop()` resolves the status (`Future<int>`), not the types' boolean (api-smoke).
    - Flutter restart ordering: the WO-007 rule (act on the current Activity alone), plus the EventChannel held on the plugin instance, not the process singleton.
    - `stop()` with no argument: Flutter cancels every task, as the types' doc says; React Native and Capacitor map null to their own fetch taskId (RNBackgroundFetchModule.java:70, BackgroundFetchPlugin.java:115). api-smoke cannot tell them apart; a scenario that keeps a second task across `stop()` would.
    - bg-forge: hash the Flutter SDK's revisions into run.py's stamp. Also the stale-stamp one-liner for the Capacitor and React Native Android builds (found here; not changed).
- 2026-11-14 — **Flutter iOS host, on CocoaPods and Swift Package Manager (Simulator, MEASURED): 5 of 7 on each, and the two reds are the `stop()` finding.** Branch `feat/WO-002-flutter-ios`, from `master` `df3465a`. Chris: "continue on to next task" (his order: Flutter Android, then iOS on both channels, then Cordova).
  - **The host.** Flutter takes `enable-swift-package-manager` from the pubspec of the project it runs in, which outranks the global setting (`true` on this Mac; flutter_tools flutter_features_config.dart:104-115). So each channel builds its own GENERATED Flutter project, `app/build/ios-pods` and `app/build/ios-spm` (gitignored, skipped by run.py's stamp). build.sh writes each one's pubspec (the stage, the switch, no lab_probe), copies `app/lib/main.dart` in, and runs `flutter create --platforms=ios` inside it, regenerating `ios/` when the SDK or the channel changes. `app/` stays the Android project.
    - The one tracked iOS source is `app/native-ios/AppDelegate.swift`: Flutter 3.47.5's template AppDelegate (a UIScene app), plus `lab/probe` on the engine (`didInitializeImplicitFlutterEngine`, bg-forge's way; lab_probe stays Android-only, so the spm host has no CocoaPods), the launch-call and scene lines, and the Darwin custom-task hook. It reaches the SDK by name, never by import.
    - **The legacy fetch takes the customer's path:** the plugin forwards it (BackgroundFetchPlugin.m:29-34) through FlutterAppDelegate's lifecycle forwarding, and the host only wraps it (`point=legacyFetch`, `point=legacyFetchForward plugins=`). Measured in all three ios-fetch-sim states, `cold` included.
    - **The pins.** pods: Flutter's Podfile template with static linkage (the plugin's install docs) and the snapshot by a literal `:path`; the plugin as Flutter's development pod (`.symlinks` → the stage). spm: the plugin's own `transistor-background-fetch from: 4.2.0` through the per-label mirror. Flutter prefetches packages on the project and builds the workspace, so `mirrors.json` goes in both containers. MEASURED: both `Package.resolved` files pin the mirror's commit, the fetch is from `file://`, nothing from GitHub, and build.sh requires both pins.
    - **The proofs** are the Capacitor host's, plus the kernel byte for byte: the slice's sha256 and version, one binary carrying `PROJECT:TSBackgroundFetch-4201` (Runner.debug.dylib), the plugin's and SDK's classes, the overlay's lines. The app is copied to `app/build/lab-ios/Runner.app`.
  - **The scenarios.** The six iOS scenarios list flutter (the dated excusal removed), with `flutter_background_fetch` in the `returns` lists, driverTally and sdkSubscribers. ios-registration and ios-fetch-sim describe Flutter's path; selftest's flutter hosts are android and ios; FIX-SPM's note names all three hosts.
  - **Sweeps, native 4.1.1-master-399765c (4.2.1), plugin `11d53b8`, Flutter 3.47.5:**

    | Sweep | What | Result |
    |---|---|---|
    | `20261114-114801` / `-115249` | Flutter suite, FIX / FIX-SPM, first runs | 5/7 each |
    | `-115848` … `-120704` | Flutter ios-fetch-sim + ios-timeout-sim, three rounds per channel (time to suspend) | 12/12 PASS |
    | `20261114-123454` / `-123933` | Flutter suite, FIX / FIX-SPM, after the review's fixes (the committed captures) | 5/7 each |
    | `20261114-124412` / `-124702` | React Native and Capacitor ios-fetch-sim + ios-timeout-sim, FIX / FIX-SPM (the push moved) | 8/8 PASS |

  - **The reds:** api-smoke-ios `stop#5`/`stop#7` and ios-stop-start `stop#1` (both steps) read `want-boolean-got-number`: Dart's `stop()` is `Future<int>`, as on Android. Left red (Chris's Android decision). Every other assertion in those steps holds.
  - **ios-registration:** every step reads as on the other bridges. The plugin makes a launch call too, when the engine replays the launch at the scene (INFERRED for the replay: nothing logs it), so `none` no longer isolates +load, as on Capacitor. Flutter's install docs ask for no AppDelegate call (CHANGELOG 0.5.1 has customers remove theirs): its documented setup is the `none` step.
  - **The driver's polling does not keep a Flutter app awake** (unlike the Capacitor page's), so it does not pause while hidden. With the push 5 s after the `background` action, the Simulator suspended the app 0.5-0.6 s after the action in 12 of 12 round launches. In the first pods sweep it took 2.0 and 3.0 s (cause not established; every step reinstalls), and one sound run read bgSilenceMs 2047, 47 ms above the bound.
  - **Review (three lenses, three skeptics per finding: 14 findings, 7 upheld, two of them the same).** No finding changed a verdict.
    - **A latent false PASS in ios-stop-start `stopped`:** the host completed UIKit's handler with noData when no plugin took the fetch, which a customer's app never does (FlutterPluginAppLifeCycleDelegate.mm:646-658 returns NO and completes nothing). A plugin that dropped the fetch would have passed `stopped`. The fallback is gone: the handler is left uncalled, and SpringBoard records the failure, as for a customer.
    - **The bgSilenceMs margin:** ios-fetch-sim `background` and ios-timeout-sim now push 8 s after the action (was 5 s; `background`'s window 20 s, was 15, still ending before the SDK's own expiry). bgSilenceMs then reads 5866-7413 on all three bridges and both channels; a driver kept awake still reads ~1000.
    - **Wording:** pluginLoad is 3-5 ms before sceneWillConnect (not 2-3); the round range is 4407-4499 with the first SwiftPM sweep's 4471/4509; the overlay no longer claims Flutter's install docs ask for the delegate call; main.dart's verdict poll runs on iOS too.
  - **Re-scored on the final scenarios:** 163 captures, 17 not PASS — Flutter iOS's six `stop` reds, Flutter Android's three findings, and the eight WO-004 captures already recorded as `spec-changed-since-capture`. selftest passes (201 checks); vendor_check passes. The Flutter Android captures predate a comment-only main.dart change; the next Android sweep rebuilds.
- 2026-11-15 — **Cordova host, Android (MEASURED): 11 of 13, and the two reds are findings.** Branch `feat/WO-002-cordova-host`, from `master` `4f48b95`. Chris: "proceed next task" (his order ends with Cordova: Android first, then iOS).
  - **The host** (`labs/platforms/cordova`, column 4, `cdv`; package and widget id `com.transistorsoft.fetchlab.cordova`). bg-forge's Cordova doctrine (`addc50501`), kept: no decision goes through `cordova build` or prepare; the plugin under test is re-added `--nosave` every build; the lab's sources and the driver are copied in by hand; `./gradlew` builds; the one `cordova build` bootstraps the Gradle wrapper on a fresh platform. What the fetch host adds or changes:
    - **The project:** cordova-android 15.0.0 pinned exactly, with a committed lock and `npm ci`; `platforms/android` is regenerated when its inputs change (`.lab-host`: cordova-android, the CLI, config.xml). `cordova platform rm` npm-uninstalls cordova-android, so build.sh re-runs `npm ci` before the add and proves the add left the lock's tree untouched. A checksum guard proves cordova never rewrote package.json, the lock or config.xml.
    - **The plugin is staged** (`.stage/cordova-background-fetch`, `.lab-source`), never added from the checkout: npm 11 links a directory dependency. build.sh requires cordova's `Installing "<id>" for android` line for both plugins and compares every installed source file with its origin.
    - **The native pin:** the plugin hard-codes `tsbackgroundfetch:4.1.+` with no ext variable, so `app/lab-native.gradle` (applied from the generated root build.gradle) makes labs/m2 the only repository for the module and forces the label. MEASURED: either label in labs/m2 resolves exactly, `reason=…the lab's native label`.
    - **The lab plugin** (`app/lab-plugin`, `window.Lab`: args, knobs, probe, verdict, log). The driver logs through `Lab.log`, verbatim under the tag LAB with no reply: cordova-android 15 does not intercept the WebView console, whose own format would cut a line's last field.
    - **Native overlays** (`app/native`): MainActivity on CordovaActivity (the Capacitor host's extras, knobs, probe, finishNow/restartOnFinish, onCreate/onDestroy lines; never setIntent), LabApplication (named in the generated manifest), and the headless task at the FIXED class name CDVBackgroundFetch hands the SDK, `com.transistorsoft.cordova.backgroundfetch.BackgroundFetchHeadlessTask` (the plugin installs none). The Java goes in before the bootstrap (LabPlugin calls into MainActivity); the driver and the manifest patch after it (its prepare rewrites both).
    - **The driver** (`app/www/index.html`) is the Capacitor page re-bound: it starts on `deviceready`, logs through `Lab.log`, and its own calls use Cordova's callbacks — the tick reads `status()` through one (bounded at 2 s: its failure callback is an empty function), and a delivery's finish waits for finish's success or failure.
    - **The proofs:** the resolved label and the AAR's sha256; the dex defines the SDK's, the plugin's, the headless task's, LabPlugin's, LabApplication's and MainActivity's classes, and the overlay's own literal; the driver and the shared scripts byte for byte in the APK's assets; the plugin's `www/index.js` whole inside cordova's wrapped copy; the stage verified.
  - **Chris's decision (2026-11-15), on Cordova's callback-style JS:** findings, with neutral anchors. api-smoke keeps its reds; `registerHeadlessTask` gets `absent_on: cordova` (headless is Java, as on Capacitor); termination-calibration's two `status` anchors assert `outcome: resolved` (headless-kill's precedent). React Native, Capacitor and Flutter were re-swept there: `20261115-184215`, 3/3 PASS.
  - **The scenarios.** The 13 Android scenarios list cordova, with its taskId `cordova-background-fetch` in driverTally/fetchTally (the `returns` lists already named it), `jobsCancelled 999` on recreate and restart (the page reloads and configures again), and the `rnHeadless*` zeros. The six iOS scenarios excuse it with a date until its iOS slice. selftest registers cordova (column 4, Android only; board order flutter, react-native, capacitor, cordova).
  - **Sweeps, native 4.1.1-master-399765c, plugin `368eb85`:** `20261115-183522` (first) and `20261115-190943` (after the review's fixes, from a fresh project: the committed captures), 11/13 each, n/a 6.
  - **The reds, both PREDICTED from source and MEASURED:**
    - **api-smoke:** status#2, start#3, scheduleTask#4, stop#5 and stop#7 read `want-…-got-undefined`. And stop(taskId), the types' form, is not Cordova's: its stop(success, failure) takes the id as the success callback and sends the native side no taskId, so stop#5 cancels EVERY task (CDVBackgroundFetch.java:81-88), then cordova.js throws `TypeError: callback.success.apply is not a function` (logcat).
    - **restart-foreground-android:** CDVBackgroundFetch.onDestroy goes headless for any destroy that is not a recreation (:160-170), WO-007's first approved condition, with no check of which Activity is current. MEASURED order: the new Activity resumed and its plugin was created before the old destroy set the flag. `run` reads the regression exactly; `stop-on-terminate-false` sends the fetch to the Java headless task with the UI on screen.
    - Green as predicted: recreate (WO-003's `isChangingConfigurations` guard), and headless-kill (the Java hand-over 2 ms).
  - **Review (three lenses, three skeptics per finding: 9 findings, 6 upheld, all low).** No finding changed a verdict.
    - `cordova platform rm` had removed the lock's cordova-android, and the add re-installed it from the registry (same version, same tree, by npm's logs): build.sh now re-runs `npm ci` and proves the add reused that tree.
    - The plugin-install proof covered one file, and a failed `plugin rm` was swallowed: now both install lines are required and every installed source compared.
    - **Wording:** restart's Cordova paragraph gave a second cause the captures refute (lazy creation matters only to a fix); lab.yaml counted `finish` among the broken Promise returns (it is void in the types, and green); lab.yaml's reason for having no `web:` block; a copied "kill's anchor" comment in termination-calibration's force-stop step.
  - **Re-scored on the final scenarios:** 180 captures, 20 not PASS — Cordova's three, Flutter iOS's six and Flutter Android's three findings, and the eight WO-004 captures already recorded as `spec-changed-since-capture`. selftest passes (204 checks); vendor_check passes.
  - **Open, for work orders:**
    - Cordova's JS surface: start, stop, status and scheduleTask return nothing where the types declare Promises, and stop(taskId) cancels every task (the id becomes the success callback). INFERRED, not measured: a native configure error reaches the page as a fetch `timeout` (configure's failure callback is onTimeout), and configure rejects with a bare number.
    - Cordova restart ordering: the WO-007 rule (act on the current Activity alone). The plugin is created lazily, so the fix needs another record of the current Activity (onload, or ActivityLifecycleCallbacks).
    - **The Cordova iOS slice:** on cordova-ios 8 the plugin builds from `Package.swift` only (`package="swift"`, the pod `nospm`), and cordova-ios 7 crashes on Xcode 27 (WO-001), so its channel is SwiftPM; a CocoaPods channel would need a lab-modified plugin.xml. Also needed: the `deployment-target 15.0` preference, the per-label mirror, the plugin's legacy-fetch category on CDVAppDelegate wrapped and not shadowed, no tracked source under a directory named `ios`, and the hidden-page pause measured.
    - KNOWN GAP (lab.yaml): the global cordova CLI is in the `.lab-host` but not in run.py's stamp.
- 2026-11-15 — **Cordova iOS host, on Swift Package Manager (Simulator, MEASURED): 5 of 7, and the two reds are the callback-style finding.** Branch `feat/WO-002-cordova-ios`, from `master` `28c34c6`. Chris: "proceed next task" (the last slice of his order).
  - **Chris's decisions (2026-11-15):**
    - (1) **SwiftPM only.** On cordova-ios 8 the plugin builds from its Package.swift alone (plugin.xml `package="swift"`, its pod `nospm`), and cordova-ios 7 crashes on Xcode 27. lab.yaml declares `channels: [spm]`; FIX (no channel) builds the same SwiftPM app as FIX-SPM.
    - (2) **Neutral anchors on iOS too:** the 12 `status` anchors in ios-fetch-sim, ios-timeout-sim, ios-registration, ios-stop-start and ios-task-sim assert `outcome: resolved`. api-smoke-ios still scores the returns; ios-stop-start keeps its stop/start return checks.
    - (3) **ios-task-sim's two `scheduleTask` hooks anchor the fire:** `outcome: settled 2026-11-15 …` for every bridge. The Simulator's rejection stays proven by taskSubmitErrors and scored by api-smoke-ios.
  - **The host.**
    - **A Cordova project of its own, `app/build/ios-spm`** (gitignored, skipped by run.py's stamp), not a second platform in `app/`: `cordova plugin add/rm` act on every installed platform. It sits under `app/` so cordova-fetch takes the cordova-ios 8.1.1 that `npm ci` installed from the committed lock (`app/package.json` now pins cordova-ios too). Its `platforms/` is made first (cordova takes the first ancestor with www + config.xml + platforms/ for the root), and it is regenerated with rm -rf when its `.lab-host` changes.
    - **CocoaPods runs, installing nothing:** cordova-ios 8 requires CocoaPods ≥ 1.16 and runs `pod install` on every plugin add and rm even for a SwiftPM plugin (its `<podspec>` carries a `<source>`). build.sh proves the Podfile names no pod and Podfile.lock no TSBackgroundFetch.
    - **config.xml's iOS block:** the `deployment-target 15.0` preference (it lifts the CordovaPlugins package to the plugin's iOS 15) and the lab's custom task id, the route the plugin's README gives customers.
    - **`app/native-ios/AppDelegate.swift`:** the template's `@objc @implementation` AppDelegate, plus the launch lines and a wrapper around the legacy fetch whose `super` IS the plugin's category on CDVAppDelegate — the plugin forwards the fetch, as in a customer's app.
    - **The lab plugin's iOS half** (`app/lab-plugin/src/apple/LabPlugin.m`, never under a directory named `ios`: run.py's stamp skips them): onload (`pluginLoad n=`, the Darwin custom-task hook), the Android half's keys and types, and an `extern` reference that links the SDK's version string in. It logs each driver line as `LAB <line>`.
  - **The proofs:**
    - cordova did not take `app/` for the root, did not touch `app/node_modules`, and installed no cordova-ios of its own; the platform is 8.1.1;
    - both plugins installed for iOS; the installed package is the stage's (its Package.swift but for cordova-ios's one rewrite); the CordovaPlugins package names it at iOS 15; LabPlugin.m is in the App target;
    - the per-label mirror pinned in the workspace's Package.resolved, with nothing fetched from GitHub;
    - from the artifact: the slice's sha256 and version; one carrier of the version string (`FetchCordovaLab.debug.dylib`); the SDK's, the plugin's and LabPlugin's classes; the plugin's CDVAppDelegate category; the driver, the shared scripts and the plugin JS; the stage verified. The app (built at the template's DSTROOT, `platforms/ios/build`) is copied to `app/build/lab-ios`.
  - **Reversal, MEASURED:** the first sweeps (`20261115-212810`, `-213250`) failed 7/7 with every native line present and no driver line. LabPlugin.m logged `app=…` verbatim, as the Android half does under the tag LAB; os_log has no tag, and the harness's tap keeps only messages containing `LAB `. Logged as `LAB <line>`, api-constants and ios-fetch-sim passed at once.
  - **Sweeps, native 4.1.1-master-399765c, plugin `368eb85`, cordova-ios 8.1.1:**

    | Sweep | What | Result |
    |---|---|---|
    | `20261115-195448` / `-200600` | React Native, Capacitor, Flutter: the five anchor-edited iOS scenarios, FIX / FIX-SPM | 14/15 each (Flutter's known `stop#1`) |
    | `20261115-213730` / `-214427` | the same three: ios-fetch-sim, ios-timeout-sim, ios-task-sim after the `returns` and `settled` edits | 9/9 each |
    | `20261115-215127` | Cordova Android (config.xml and package.json changed: the platform regenerated) | 11/13, as before |
    | `20261115-223641` / `-224122` | Cordova iOS FIX / FIX-SPM, from a freshly generated project (the committed captures) | 5/7 each |

  - **The reds, the callback-style finding (Chris: findings):**
    - **ios-stop-start:** `stop#1` and `start#2` read undefined; every metric of the stop and the restart holds.
    - **api-smoke-ios:** status#2, start#3 and stop#7 read undefined; scheduleTask#4 resolves (it returns nothing to reject); **stop#5 throws**: stop(taskId) hands the id to cordova.js as the success callback, and iOSExec refuses a string as exec's first argument, so nothing reaches native. Two metrics read red with them: bgSubmits `appRefresh=2` and sdkSubscribers left. The plugin's start does its work in the SDK's asynchronous status callback, and the callback-style start gives a caller nothing to wait on, so start's native half landed AFTER stop#7's (`[TSBackgroundFetch stop]` .647, `[TSBackgroundFetch start]` with a second submit .648). A customer who calls start() then stop() without chaining the callbacks gets the same.
    - **Green:** api-constants, ios-registration (the plugin is onload on iOS: its pluginInitialize makes the launch call at scene connect, ~40 ms before `Handling app launch`), ios-task-sim, ios-timeout-sim, and ios-fetch-sim in all three states: the fetch goes through the plugin's category, and bgSilenceMs reads 5933-6312 with the driver's iOS pause.
  - **Review (three lenses, three skeptics per finding: 11 findings, 8 upheld, two pairs the same).** No finding changed a verdict.
    - **The platform-add proof was vacuous:** it watched `app/node_modules`, but a cordova-ios that cordova-fetch installed itself would land in the project's own node_modules. It now requires none there, and checks that the platform's cordova.js is 8.1.1.
    - **ios-fetch-sim `background`:** Cordova's finish reply crosses Capacitor's WKWebView race (the plugin finishes the SDK, completing UIKit's handler, before it replies: 73-76 ms). It gets Capacitor's `driverFinishes: any`; `cold` stays pinned.
    - **api-smoke-ios's bgCancels and sdkTasks cannot show stop(taskId)'s effect:** both are end-of-step tallies, and stop() also cancels every task — on Cordova they read the task gone from stop#7 alone. The bullets now say so.
    - **Wording:** ios-registration's Cordova paragraph (the plugin is onload on iOS, not created on first exec), a `platform rm` comment, lab.yaml's onload sentence (Android only), FIX-SPM's note.
  - **Re-scored on the final scenarios:** 208 captures, 44 not PASS. 18 are the findings: Cordova iOS 6, Cordova Android 3, Flutter iOS 6, Flutter Android 3. 26 are React Native captures of the done WO-004 variants, all `spec-changed-since-capture` and none failing a measurement: every iOS scenario's hooks changed in this slice (precedent: left, WO-004 is done). selftest passes (204 checks); vendor_check passes.
  - **Open, for work orders:**
    - The Cordova JS surface, on iOS too: start, stop, status and scheduleTask return nothing; stop(taskId) throws on iOS and cancels every task on Android; start's native half is asynchronous and unordered against a later stop.
    - api-smoke-ios: an ordered reading of stop(taskId)'s own cancel, between stop#5 and stop#7, on every bridge.
    - The 26 WO-004 captures: re-sweep or retire.
- 2026-11-16 — **Work orders WO-009 to WO-013 drafted for the board's findings: every FAIL capture now names one.** Branch `docs/workorders-bridge-findings`, from `master` `0c596d2`. Chris: "proceed next task" (the bridge order done, the next unticked box: "each failure linked to a work order"). All five are `draft`; no code until Chris approves each.
  - **The red captures and their work orders** (18 FAIL captures, each claimed by exactly one):

    | Work order | Bridge, OS | Red captures |
    |---|---|---|
    | WO-009, Cordova's callback-style API | Cordova, both | `cordova/api-smoke/FIX/run`; `cordova-ios/api-smoke-ios/{FIX,FIX-SPM}/run`; `cordova-ios/ios-stop-start/{FIX,FIX-SPM}/{stopped,restarted}` |
    | WO-010, Cordova Android restart ordering | Cordova, Android | `cordova/restart-foreground-android/FIX/{run,stop-on-terminate-false}` |
    | WO-011, Flutter's `stop()` is `Future<int>` | Flutter, both | `flutter/api-smoke/FIX/run`; `flutter-ios/api-smoke-ios/{FIX,FIX-SPM}/run`; `flutter-ios/ios-stop-start/{FIX,FIX-SPM}/{stopped,restarted}` |
    | WO-012, Flutter Android restart ordering | Flutter, Android | `flutter/restart-foreground-android/FIX/{run,stop-on-terminate-false}` |
    | WO-013, `stop()` with no argument on React Native and Capacitor Android | React Native, Capacitor, Android | none: unmeasured; it describes the scenario that would measure it, for WO-002 to build |

    The other 26 not-PASS captures are React Native's WO-004 captures, `spec-changed-since-capture` and no failed measurement (2026-11-15 entry).
  - **The open items** of the earlier entries:
    - Flutter Android (`:1221-1223`): WO-011, WO-012, WO-013. The bg-forge stamp item (`:1224`) stays open: run.py is vendored, so it is a bg-forge work order.
    - Cordova Android (`:1271`): WO-009, except its two configure points (the error that reaches the page through onTimeout, and the rejection with a bare number), which WO-009 puts out of scope (the onTimeout path SUSPECTED; the bare-number rejection PROVEN in source, `index.ts:63-69`). They stay open here: first a WO-002 lab step that feeds configure a bad option, then their own work order. `:1272`: WO-010. `:1273`: done (the Cordova iOS entry). The cordova CLI stamp gap (`:1274`) stays open.
    - Cordova iOS (`:1312`): WO-009, except the order of an un-awaited `start()` then `stop()`, which WO-009 records as out of scope: unordered on every iOS bridge (MEASURED on Cordova only), and ordered by awaiting once start returns a Promise. The ordered `stop(taskId)` reading (`:1313`) and the 26 WO-004 captures (`:1314`) stay WO-002's.
    - Capacitor iOS (`:1179-1181`): the `await finish()` docs note, the INFERRED `deinit` removeListener and the device-only WebKit cutoff stay open.
  - **How they were drafted:** one drafter per work order, re-reading the captures and the source at the measured commits (cordova `368eb85`, flutter `11d53b8`, react-native `8d9ab19`, capacitor `3fa169a`, types `dc4f5b8`, native `399765c`), then three review lenses each (citations; evidence and labels; the fix and its guard rails), three skeptics per finding, kept on two of three. 130 findings, 111 upheld and applied. Then a cross-check of the five together against the board and these open lists (12 consistency findings, applied, none declined), and two re-checks, whose remaining findings were all in this entry and the scenario comments, corrected below.
  - **Beyond this Log** (each PROVEN or MEASURED in its work order):
    - WO-009: Android's `execute()` returns false for scheduleTask (`CDVBackgroundFetch.java:47-49`), so cordova-android also answers "Invalid action" (`cordova/api-smoke/FIX/run/logcat.txt:370`). Both native halves reply to start only after the native start (PROVEN: `CDVBackgroundFetch.java:74-79`, `CDVBackgroundFetch.m:77-91`), so a Promise the caller awaits would order it (INFERRED: WO-009's proposed fix).
    - WO-010: the new Activity resumed (36.324) and the page created the plugin (36.351) before the old Activity's onDestroy (36.800) set headless, in the committed `run`.
    - WO-013: the split is Android-only. On iOS React Native and Capacitor remove the listener and pass nil (`RNBackgroundFetch.mm:92-95`, `BackgroundFetchPlugin.swift:91-94`; MEASURED `[TSBackgroundFetch stop] (null)` in both bridges' api-smoke-ios captures).
  - **Corrections to earlier entries** (found by the drafters and the cross-check, checked against the committed captures):
    - **Captures the Cordova iOS slice replaced (`82d306e`).** Its re-sweeps were committed over earlier captures, so where an entry calls a sweep "the committed captures" for these, git now holds:

      | Host | Scenarios | Sweeps now in git |
      |---|---|---|
      | Cordova (Android) | all 13 | `20261115-215127` (the Cordova Android entry, `:1260`, names `-190943`, committed in `1796d96`) |
      | React Native, Capacitor, Flutter (iOS) | ios-registration, ios-stop-start | `20261115-195448` FIX, `-200600` FIX-SPM |
      | React Native, Capacitor, Flutter (iOS) | ios-fetch-sim, ios-timeout-sim, ios-task-sim | `20261115-213730` FIX, `-214427` FIX-SPM |

      Their api-constants and api-smoke-ios captures are unchanged (Capacitor iOS: api-constants `:1178`, api-smoke-ios `:1194`; Flutter iOS `:1238`), as are React Native's WO-004 variants.
    - **Cordova iOS (2026-11-15, `:1303`):** bgSubmits `appRefresh=2` and sdkSubscribers are a race, not a constant red. The committed FIX capture (`-223641`) reads both ok (`[TSBackgroundFetch start]` 40.344, `stop` 40.345); the committed FIX-SPM (`-224122`) reads both red (stop 13.427, start 13.428). The `.647`/`.648` quoted there are in no committed capture or sweep record: that they are `-220040`'s is INFERRED from the scenario's own citation, and `-212810` (also FIX, also `appRefresh=2`) is the other candidate (WO-009, which lists every sweep's reading). Both captures still FAIL on apiAssertions.
    - **Cordova iOS (2026-11-15, `:1307`):** in the committed `background` captures the driver's `app=finish … outcome=ok` came 69 ms (FIX) and 64 ms (FIX-SPM) after the SDK's finish, not 73-76 ms.
    - **Scenario comments:** api-smoke-ios.yaml, ios-stop-start.yaml, ios-fetch-sim.yaml and ios-registration.yaml cited the pre-review Cordova iOS sweeps `-220040`/`-220507`; they now cite `-223641`/`-224122`. api-smoke-ios.yaml describes the race with the committed times, and ios-fetch-sim.yaml the committed 64-69 ms. restart-foreground-android.yaml's Cordova paragraph cited only the first sweep `-183522` and its times, which no committed capture holds; it now adds `-215127`, whose captures are committed, and its times. Its Flutter paragraph adds `20261113-183048`, likewise. Comments only: all 208 captures re-score as before (164 PASS, 44 not).
    - **Flutter Android (2026-11-13, `:1223`):** the no-argument `stop()` divergence is Android-only (WO-013).
- 2026-11-16 — **`stop-scope` and `stop-scope-ios` (Tier 2), for WO-013's D3 (a).** Branch `feat/WO-002-stop-scope`, from `master` `b43af97`. WO-013 (approved by Chris, "Approve as recommended") defines both; this entry builds them from idioms the lab already has (`job: … expect: absent`, `fire: task` with taskFires `missing`, a configure declaration with `min: 0, max: 0`), and, for the record-only step, labkit's dated `arm_only` (`labkit.py:1502-1512`), its first use in a fetch-forge scenario.
  - **`stop-scope`** (Android, all four bridges): `held` (status, scheduleTask, one no-argument stop(); jobsRegistered, jobsCancelled and jobIds assert its scope), `fired` (the task's job 3 s after the stop, `expect: absent`; nothing may reach configure()), `rescheduled` (WO-013 D4: stop(), scheduleTask again, the job; recorded only). **`stop-scope-ios`** (Simulator): `run` (the same hooks, `fire: task` after the stop; bgCancels, taskFires `task:missing=1`, sdkTasks and sdkSubscribers assert it) and `rescheduled` (recorded).
  - **MEASURED red as predicted** (sweeps `20261116-232354` Android, `-231623` / `-231952` iOS FIX / FIX-SPM; details in WO-013's Log): React Native and Capacitor Android FAIL `held` and `fired`; Flutter and Cordova Android PASS; every iOS cell PASS. The Android emulators had stopped since the last sweep: `./labkit up --os android` first.
  - selftest passes (206 checks: the two scenarios load); 236 captures, 30 not PASS (the 4 reds, the 26 WO-004 captures).
  - **Reviewed** (three lenses, three skeptics per finding: 17 findings, 12 upheld, all applied; WO-013's Log lists them). `fired` gained jobsRegistered in its own step, as every other absent-job step has it; re-swept `20261116-234720`, the same readings (the committed Android captures).
- 2026-11-17 — **`stop-scope` and `stop-scope-ios` join `fetch_pack.SUITE`** (WO-013's lab guard), on WO-013's branch `fix/WO-013-stop-no-arg-scope`: built and swept on 2026-11-16 but not added to the suite, so a default sweep (19 scenarios) skipped them. WO-013's fix turns React Native and Capacitor Android green on `stop-scope` (WO-013 Log). `labs/README.md`'s Suite row lists them.
- 2026-11-17 — **The 26 WO-004 captures re-swept: the board is green, 236 of 236** (Chris: "Re-sweep them"). Branch `chore/WO-002-resweep-wo004`, from `master` `74f00ce`.
  - **Why they were red:** React Native iOS's `WO-004` and `WO-004-SPM` captures predated the 2026-11-15 hook edits to every iOS scenario (the neutral `status` anchors, ios-task-sim's `settled` hooks), so each read `spec-changed-since-capture` and no failed measurement (2026-11-15 entry). Six scenarios, two variants: api-smoke-ios, ios-fetch-sim, ios-registration, ios-stop-start, ios-task-sim, ios-timeout-sim.
  - **Re-swept** on native `4.1.1-WO-004-0670713` (the variants' label, still published: provenance commit `0670713`, clean) and React Native `065c6a1` (the tree of `master` `9383a60`, WO-013 merged): sweeps `20261117-094026` (WO-004) and `-094502` (WO-004-SPM), 6/6 each, Lab1 and Lab2.
  - **Re-scored:** 236 captures, 0 not PASS. Only the 26 WO-004 captures changed. selftest passes (206 checks).
  - **Verification:** the board is green and its captures are committed; the "Tier 1 board green" box stays open for its last clause, the full-window replay set under `labs/baselines/`, which is not saved yet.
- 2026-12-14 — **The background-restriction tier, for WO-015 (D5 a: built and swept at the current pins before WO-015's fix).** On fetch-forge's `claude/triage-issue-583-bed664`, from `master` `5fd4483` plus WO-015's commit `5594f6d`. WO-015's Test plan defines the six pieces; this entry records how they sit in the lab.
  - **`fetch_pack.py`** (no vendored file edited; vendor_check PASS):
    - **Step key.** `backgroundRestricted` is added to `labkit.STEP_KEYS`. Per step it must be `true`, and the scenario must excuse ios (the `_validate_hooks` wrap). At the top level it is refused (a `labkit.scenario` wrap), since nothing copies a top-level key to the steps.
    - **The app-op.** A wrap of `run.set_accuracy` calls `restrict()` before every Android launch: it sets `RUN_ANY_IN_BACKGROUND` (`ignore` or `allow`) and reads it back, and before `ignore` it reads the preconditions (restrictionGate).
    - **The restores:** after the capture (`CAPTURE_EXTRAS`), and at the run's end (a wrap of `Adb.close`, which run.py's run-level `finally` calls).
    - **New on `Adb`:** `app_op`, `set_app_op`, `restriction_gate`, `app_uid`, `uid_state`, `to_background` and `lift_restriction`.
    - **Wrapped on `Adb`:** `kill`, which now reads the uid back gone.
    - **Action kinds:** `background` now runs on Android too (`oses` `("android", "ios")`). `backgroundRestricted: false` is a new kind, the lift.
    - **Eight new metrics:** configureStatus (early), appOpAtLaunch, restrictionGate, jobsAtLift, alarmsAtLift, historyBetweenMarks, deliveredBeforeLift, deliveredAfterLiftMs.
    - Seams for each, in `./labkit pack`.
  - **Correction:** `jobStops`'s docstring said the history "spans the device's life". It is one ring of 100 events for the whole device (`JobPackageTracker.java:43`, `:54-60`), so a busy device evicts the app's rows. The docstring now says so (WO-015's Test plan, piece 5).
  - **`fetch_selftest.py`:** 38 new checks (244, PASS), and a 39th once `variants/WO-015.yaml` was added (`test_shipped`): 245. They cover:
    - the parsers, over output read on the lab image;
    - each device primitive and wrap, over a recorded shell stand-in, with no device;
    - `restrict()` in each case;
    - the capture files and restores;
    - each metric's empty cases;
    - six load refusals.
    - After WO-015's review, two checks assert more, each shown to fail with its rule deleted (mutants run on a copy of the harness):
      - The missing-ios-excuse refusal now matches the pack's own message. Without the excuse, the vendored `_validate_moves` also refuses the step's Android-only actions with "excuses ios", so the old match passed with the pack's rule gone.
      - The failed `historyBetweenMarks` read now carries a history that scores `999:START=1` at exit 0, so only the exit code makes it `unread`.
  - **Scenarios:** `restricted-android` (eight steps) and `restricted-soak-android` (D6 b, about 106 minutes a bridge). Neither is in `SUITE`: `restricted-android` reads red at the current pins until WO-015's release.
  - **`labs/README.md`** gets a section on the restriction. `labs/.gitignore` ignores the three new raw files.
  - **Measured:**
    - React Native, Lab1: WO-015's Log (2026-12-14, "Calibrated").
    - On Android, React Native's JS timers stop while its app is in the background, so the driver's `finish()` (a `setTimeout`) does not run there within the window: any backgrounded Android step. Not on iOS, where the same `finish()` ran in `ios-fetch-sim`'s backgrounded step (FIX, FIX-SPM, WO-004 and WO-004-SPM: fetchFinished 1).
- 2026-12-15 — **`restricted-settle-android`: a restricted app's first minute in the background** (the step WO-015:596 offers; Chris: "Lab step for a restricted app's first minute"). On fetch-forge's `claude/triage-issue-583-bed664` at `82367f7`, uncommitted. Android holds a restricted app's jobs and alarms only while its uid is not active, and a backgrounded uid idles 60 s after it went background. `restricted-android`'s `background: true` idles it at once, so none of its steps sees that minute.
  - **A scenario of its own, not a ninth step in `restricted-android`.** Its step needs the uid left to idle on its own and runs about 160 s, three times theirs. It asserts no status, so it reads the same at the current pins and after 4.1.2, while `restricted-android` reads red until that release. React Native needs rows of its own. Not in `SUITE`.
  - **The step.** Two one-shot tasks are scheduled together while the app is on screen. HOME comes 2 s later, with `forceIdle: false`.
    - Early (20 s) comes due while the uid is still active, and runs although the app is restricted.
    - Late (75 s) is never runnable before the uid idles, and is held until the lift, 133 s after the `background` mark.
  - **`fetch_pack.py`** (no vendored file edited; vendor_check PASS):
    - **`forceIdle: false`** beside `background: true`. `Adb.to_background(force_idle=False)` presses HOME and reads the uid back background and not idle, with no `am make-uid-idle`. A uid that already reads idle refuses the step. `Simctl.to_background` refuses the option.
    - **`_background_ok`**, the action's validate. `forceIdle` may only be false, and it budgets `BACKGROUND_S` to the action's own span. The `_validate_hooks` wrap refuses it in a scenario that does not excuse ios.
    - **Two metrics:** `fetchTallyBeforeLift` and `fetchTallyAfterLift`. They read the SDK's delivery lines by taskId, split at the lift's mark: before is earlier than `lift-begin`, as for `deliveredBeforeLift`; after is at or after it, as for `deliveredAfterLiftMs`. Without the mark, both read `no-lift`.
    - Seams for each, in `./labkit pack`.
  - **The window is the whole chain, to the second:** 12 + 2 + 5 + 133 + 4 + 4 = 160 s (settle 10, after 150).
    - The vendored load check starts an action that waits on `{point: host}` at the first batch, not at the end of the action whose mark it waits for. So it would accept `after: 143`.
    - The YAML, `_background_ok`'s docstring and the README say so. A pack-side chain was not added, because it would change other scenarios' load checks.
    - In the runs the lift was sent about 137 s after launch, 23 s inside the window.
  - **`fetch_selftest.py`:** 16 new checks, 261 in all (PASS; 245 at `82367f7`). slots selftest PASS.
  - **Calibrated** on React Native, Lab1, FIX (native `4.1.1-master-399765c`, React Native `82dbc77`). The base expectations, which the other bridges keep, failed on five rows, so React Native got its own.
    - HOME came 2.3 s after scheduleTask#1. The uid read background and not idle 1.2 s after HOME.
    - Early was delivered 35.5 s after scheduleTask.
    - React Native's JS timers stop in the background (2026-12-14 entry), so its `finish()` never ran.
    - JobScheduler stopped early when the uid idled, 61.1 s after HOME, with reason `constraints`. The SDK answered with a timeout and `true`. Early was rescheduled (`earliest=none` at the lift's read) and held with late.
    - The SDK's own 60 s timer outlived that stop, so the driver got a second timeout for the same run, 60.0 s after its delivery (fetchTimeouts 2). See the adjacent defect below.
    - The app was frozen 131 s after HOME: 70.1 s after the stop, and 3.5 s before the lift.
    - The lift came 137.0 s after scheduleTask. Early and late were delivered 21 and 22 ms after its mark.
  - **Swept** on all four bridges, on Lab1 and Lab2. Native `4.1.1-master-399765c`; plugins `82dbc77`, `6396f9d`, `856809b` and `99b85eb` (WO-015's branches).
    - `20261215-100431`: three PASS. Cordova failed with fetchFinished 1 and jobFinished 1, where 2 was predicted.
    - Cordova once more on its own, on Lab1: the same.
    - `20261215-102127`, against the final YAML: **4/4 PASS**. Its captures are the ones committed.
  - **Measured on every bridge (both sweeps):**
    - Early was delivered 32.7-32.9 s after HOME, while the uid was still active, so it ran although the app was restricted. `historyBetweenMarks` shows the run.
    - Late was held: `jobsAtLift` names it held while due. It was delivered 19-43 ms after the lift.
    - On Capacitor, Flutter and Cordova, early finished 1.0-1.9 s after its delivery. Each app was frozen 70.0-70.1 s after that finish, 103.7-104.9 s after HOME. So the freezer counts from the app's last job, not from HOME.
    - Flutter finished late 1.0 s after its delivery (2 finishes). Capacitor's driver JS did not get late (one `app=event=fetch`), as with an alarm in `restricted-android`, so one finish.
  - **Found: a WebView's JS timers stop about a minute after HOME.**
    - Cordova's JS got late (`app=event=fetch n=2`, 2 ms after the SDK's line) and armed its 1000 ms finish (`finishPer`, a `setTimeout`). The finish had not run 24 s later, when the window closed. This held on both devices, in three runs. On Lab2 the app logged nothing more before the harness stopped it.
    - The driver's 500 ms beat (a `setInterval`, `app=beat`) shows why. On both WebView bridges its last line came about 60 s after HOME (Cordova 59.8-60.7 s, Capacitor 60.3-60.8 s), about 44 s before the freeze, and never again.
    - In `restricted-android`, whose `background: true` idles the uid at once, the beat ran to each window's end, 58-59 s after HOME, restricted or not. So neither the restriction nor an idle uid stops it within that time.
    - **NOT CHECKED:** what stops the timers, and whether it needs the restriction. The end of the "previous app" state and the uid's own idle both fall about 60 s after HOME; neither is cited.
    - INFERRED: a Cordova or Capacitor app whose fetch callback waits on a JS timer would not reach `finish()` for a delivery that comes more than about a minute after HOME.
    - Offered as a follow-up.
  - **Adjacent defect, not folded in: the SDK's 60 s timer outlives JobScheduler's stop.**
    - `FetchJobService.onStopJob` calls `task.onTimeout()` and `jobFinished(params, false)`, then returns `true` (`FetchJobService.java:64-76`).
    - BGTask's timer (`MAX_TIME`, 60000 ms) is removed only by `finish()`, and `onTimeout` checks only `mFinished` (`BGTask.java:80-85`, `:106-120`, `:200-203`).
    - So a stopped run gets a second timeout 60 s after its delivery (MEASURED above, React Native).
    - INFERRED: a `finish(taskId)` that answers that second timeout may finish the wrong BGTask, or cancel the rescheduled one-shot.
    - Offered as its own work order.
  - **Reviewed** by a workflow: four lenses (harness code, scenario claims, selftest mutation, docs), each finding checked by an adversarial verifier. Of 23 findings, 22 were upheld and applied, and 1 was refuted: `onStopJob`'s `jobFinished(params, false)` has no effect, because JobScheduler acts on the `true` acknowledgement first. The reschedule is therefore the framework's doing, not the device's. Applied:
    - Seven selftest checks, each shown to fail under a mutant that had passed before (run on a copy of the harness): the lift boundary, the window bound, `forceIdle` handed to the device, `background: false` still refused, `forceIdle` on a later action, `bg_ms` in ms, and a `change:idle` record that is not idle.
    - The budget's reach (above), in the docstring, the README and the registration comment.
    - Wording fixes:
      - the freeze's timing: from the last job, not from HOME;
      - what `deliveredAfterLiftMs` reads on React Native: early's run;
      - the uid-idle time: 61 s after HOME;
      - the window of the shared delay alarm;
      - "not active" covering a gone uid;
      - the Adb seam and the `_validate_hooks` docstring.
    - The PREDICTED rows were labelled until swept, then replaced by the sweeps' readings.
  - **Not changed (pre-existing):** `fetch_pack.py:445` and WO-015:219 cite `AppStateTrackerImpl.java:1169-1173` for the active-uid exemption, where `restricted-android.yaml` and this scenario cite `:1171-1173`.
- 2026-12-15 — **What stops a WebView's JS about a minute after HOME: Blink freezes the hidden page (MEASURED). Since Chromium 143 it does so after 1 minute; before, after 5.** This is the follow-up the entry above offers. The #583 session asked for it with four questions, (a) to (d) below. On fetch-forge's `claude/practical-tereshkova-23ffcd`, fast-forwarded to `a1537b6`. No harness, scenario or app file changed.
  - **How it was measured:** six manual runs on Lab1 (`emulator-5580`, Android 16, WebView `com.google.android.webview` 153.0.8010.36), each under Lab1's claim and the sweep lock. No labkit run was involved.
    - **The apps:** the FIX APKs that sweep `20261215-102127` installed. They were built at 10:05 in the #583 worktree: native `4.1.1-master-399765c`, Cordova `99b85eb` (cordova-android 15.0.0), Capacitor `6396f9d` (Capacitor 8.5.3). Lab1 had lost both apps since the sweep, so the same files were reinstalled there. The harness's install stamps were not touched.
    - **No background restriction:** `RUN_ANY_IN_BACKGROUND allow` on every run.
    - **A probe**, injected through the WebView's DevTools socket 6 s after launch (the lab apps are debug builds). It logs the Page Lifecycle `freeze` and `resume` events and `visibilitychange`, through the driver's `log`. It also adds a subscriber whose callback logs itself and then, each with its delay: a microtask, `setTimeout` 0 and 1000, a `MessageChannel` message, and a `fetch()` of the app's own page.
    - **Each run:** HOME, then a forced job (`cmd jobscheduler run -f <pkg> 999`) at a chosen time. `dumpsys activity processes` was read every 1.5-5 s. `am make-uid-idle` was used only in run 2.
    - **Raw logs and probe scripts:** outside the repo, at `~/Library/Application Support/Claude/side-session-notes/local_f7b10d10-2902-4b4f-be17-480300342955/wo002-webview-freeze/` (its `README.md` lists the runs). They are not durable, so the lines this entry rests on are given here.
  - **(a) What stops the timers: Blink freezes the page. MEASURED, and PROVEN in Chromium's source.**
    - **MEASURED:** in every run, the page got `freeze` 60.001-60.002 s after its `visibilitychange` to hidden. It got `resume` when it was shown again.

      | Run | Hidden | `freeze` |
      |---|---|---|
      | 1 | 10:47:05.138 | 10:48:05.140 |
      | 2 | 10:51:33.637 | 10:52:33.638 |
      | 3 | 10:53:27.288 | 10:54:27.289 |
      | 5 | 10:58:37.270 | 10:59:37.271 |
      | 6 | 11:05:47.038 | 11:06:47.039 |

    - **PROVEN, in Chromium `153.0.8010.36`:**
      - **When it freezes.** `PageSchedulerImpl::UpdateFrozenState` freezes a backgrounded page at `max(page_visibility_changed_time_, audio_state_changed_time_) + delay_for_background_tab_freezing_`, when `kStopInBackground` is on (`third_party/blink/renderer/platform/scheduler/main_thread/page_scheduler_impl.cc:827-881`, `:850-859`).
      - **Backgrounded** means hidden and not playing audio (`:807-814`).
      - **The delay is 1 minute** (`:55-56`). It is a field-trial parameter of `kStopInBackground` (`:127-131`).
      - **The gate.** `kStopInBackground` is on by default on Android, apart from Cast and desktop Android (`third_party/blink/common/features.cc:2212-2222`).
      - **WebView changes neither.** `android_webview/browser/aw_field_trials.cc`, `android_webview/lib/aw_main_delegate.cc` and `aw_features.cc` do not mention it. WebView reads its flags file only on a debuggable build (`CommandLineUtil.java:21`, `:28`), so these `user` emulators cannot change it either.
      - **What a frozen page holds.** It disables every task queue that can be frozen (`third_party/blink/renderer/platform/scheduler/main_thread/frame_scheduler_impl.cc:981-995`; the comment there still says 5 minutes). That includes:
        - JS timers (`:494-505`, throttleable);
        - `postMessage` (`:567-581`, pausable);
        - networking (`:509-510`, loading).

        All of these are `SetCanBeFrozen(true)` (`:1501-1537`).
    - **The beat's step from 500 ms to 1 s after HOME** is Blink limiting a hidden page's timers to one wake-up a second: `kDefaultThrottledWakeUpInterval` (`page_scheduler_impl.h:51-52`, used at `page_scheduler_impl.cc:666`, `:759-775`). PROVEN. Intensive wake-up throttling allows one wake-up a minute (`page_scheduler_impl.h:55-56`), and its grace for a loaded page is also 60 s (`third_party/blink/renderer/platform/scheduler/common/features.h:40-41`). It is not the cause: it would let a timer run once a minute, and it does not hold `MessageChannel` or `fetch()`. Both of those stopped too.
    - **The minute is new: PROVEN in Chromium's history.**
      - Chromium `fffc79a` (2025-10-06, "Enable FasterBackgroundFreezing by default", crrev.com/c/7013707) cut the delay from 5 minutes to 1. It followed a 50 % field trial on Android Stable, which set `DelayForBackgroundTabFreezingMills` to 60000.
      - Bisected over branch-point tags: `143.0.7457.0` reads 5 minutes and `143.0.7458.0` reads 1. `130.0.6723.0` and `140.0.7339.0` read 5 minutes behind the same gate.
      - So WebView 143 and later freeze after 1 minute, and older WebViews after 5. The older behaviour is INFERRED from source: no older WebView was run. Whether WebView was in the field trial is NOT CHECKED.
    - **Not the OS: MEASURED.** From the process states:
      - **Runs 1 and 3:** the app stayed `prev` (adj 700), with its uid active, to about 58 s after HOME. By about 61 s it was `cch` (adj 900, previous-expired), with its uid idle (`bg:+1m1s`). The freeze, at 60.0 s after the page was hidden, came before both.
      - **Run 2:** `am make-uid-idle` 3 s after HOME and a job from 6 s held the process at `TRNB` (adj 250, service), with its uid idle, for the whole minute. Its page still froze 60.001 s after it was hidden.
      - **Android's cached-app freezer is a separate thing** (run 4, under (c)).
  - **(b) The background restriction is not needed: MEASURED.** Runs 1, 3, 5 and 6 had neither a restriction nor a forced idle. Their pages froze 60.0 s after they were hidden, as in `restricted-settle-android`.
  - **(c) Capacitor's missed delivery is the same freeze, and the event waits for the resume: MEASURED.**
    - **Run 3 (Capacitor):** the job ran 68 s after HOME, 7 s into the freeze.
      - The SDK delivered at 10:54:34.313, and the plugin logged `Notifying listeners for event fetch`. The JS logged nothing.
      - The SDK's timeout, at 10:55:34.321, went the same way.
      - The app was brought back at 10:55:48.697. At 48.746 came `visibilitychange` and `resume`, then the fetch event at 48.747, 74.4 s after the SDK's delivery, and the timeout at 48.748.
      - The probe's timers then ran, and the driver's finish sent `jobFinished` at 48.754.
    - **So the event is delayed, not lost, while the process lives.** A process that Android kills while its page is frozen would lose it (INFERRED).
    - **The two bridges reach JS by different paths:**
      - **Cordova** sends each plugin result with `WebView.evaluateJavascript` (`NativeToJsMessageQueue.java:364-380`; `cordova.js:953` selects `EVAL_BRIDGE`). The plugin sends fetch and timeout as kept callbacks (`CDVBackgroundFetch.java:67-75`). In a frozen page its JS ran: the event, the callback and their microtasks, 1-4 ms after the SDK's line (runs 1, 2 and 5).
      - **Capacitor** sends them with the WebMessageListener's `JavaScriptReplyProxy.postMessage` (`MessageHandler.java:125-126`). The plugin sends fetch and timeout with `notifyListeners` (`BackgroundFetchPlugin.java:79`, `:85`). With `android.useLegacyBridge` set, Capacitor uses `evaluateJavascript` instead (`MessageHandler.java:123-124`, `:141-144`). The lab app does not set it.
      - **Why one path runs in a frozen page and the other waits: NOT CHECKED.** The source read for this entry does not settle it.
        - `evaluateJavascript` reaches the renderer as `LocalFrame.JavaScriptExecuteRequest` (`content/browser/renderer_host/render_frame_host_impl.cc:3890-3899`, `third_party/blink/renderer/core/frame/local_frame_mojo_handler.cc:854-880`). Its receiver is bound to `kInternalDefault` (`:459-468`), whose queue is deferrable and can be frozen (`frame_scheduler_impl.cc:547-558`, `:1516`).
        - The reply proxy's message arrives as `JsBinding::OnPostMessage` (`components/js_injection/renderer/js_binding.cc:144`).
    - **The cached-app freezer alone does not hold delivery: MEASURED (run 4, Capacitor).**
      - Settings was opened 9 s after HOME, and HOME pressed again at 12 s. Android froze the app at 10:57:09.404, 23 s after HOME and before the page's minute.
      - The job at 38 s unfroze it (`sync unfroze`, 10:57:24.348). The SDK delivered at 24.380, and the JS got the event at 24.382.
      - Everything ran: `setTimeout(0)` after 1 ms, the `MessageChannel` message, `fetch()` after 3 ms, and `setTimeout(1000)` after 1070 ms.
      - Its finish sent `jobFinished` at 25.454, and Android froze the app again at 10:57:35.466.
  - **(d) What a fetch callback gets in a frozen page: MEASURED.**
    - **Cordova:**
      - **What runs:** the callback, the code it runs synchronously, and microtasks.
      - **What waits** until the page is visible again: `setTimeout`, `MessageChannel` and a `fetch()`'s response. In run 1, the `setTimeout(0)` ran 74 067 ms late, at the resume.
      - **A call from JS to native works.** In run 5, onTimeout called `BackgroundFetch.finish(taskId)` synchronously. The SDK logged `- jobFinished` 5 ms after its own timeout line, and the call's success callback ran.
      - So a callback that awaits a `fetch()` or a timer before `finish()` does not end its run while the app stays in the background.
    - **Capacitor:** nothing reaches its JS until the app is visible again (run 3).
    - **The SDK's own 60 s timer fires on time in a frozen app,** 60.004-60.008 s after the delivery (runs 1, 2, 3, 5 and 6). Outside headless mode, `BGTask.onTimeout` only hands the timeout to the bridge (`BGTask.java:207-211`). It never finishes the run.
      - **Cordova's JS gets it.** A synchronous finish ends the run (run 5). The driver finishes behind `setTimeout(0)`, and that waited for the resume (runs 1 and 2). Every bridge's default onTimeout finishes at once (WO-016), so a Cordova app on the default ends its run here (INFERRED from run 5).
      - **Capacitor's JS does not get it** (runs 3 and 6), so nothing finishes the run.
    - **How long a run that nobody finishes lasts (run 6, Capacitor, default knobs):** MEASURED. The job ran 5 s into the freeze (delivered at 11:06:52.022).
      - Neither the fetch nor the SDK's timeout (11:07:52.029) reached the JS.
      - At 10 min, JobScheduler logged `Letting … FetchJobService continue to run past min execution time` (11:16:52.123; `JobServiceContext.java:1454-1500`, AOSP `android16-release`).
      - The run ended only when the app was brought back. The held fetch and timeout reached the JS at 11:17:27.236, 10 min 35 s after the delivery, and the driver's finish sent `jobFinished` at 27.238.
      - The driver's second finish, 1 s later, logged `- finish:` with no `jobFinished`: a no-op.
      - **JobScheduler counted the run as a timeout, although the app finished it.** At the finish, `timeout-reg` and `timeout-total` went from 0 to 1 in their 24 h windows (`dumpsys jobscheduler` at 11:17:06 and 11:17:42).
      - **PROVEN in AOSP `android16-release`:** a completed job that ran for at least `RUNTIME_MIN_GUARANTEE_MS` (10 min) counts as timed out (`JobSchedulerService.java:3238-3262`, called from `onJobCompletedLocked` at `:3298`).
        - Past 3 `timeout-reg` in 24 h, the app's regular jobs get at most 10 min instead of 30 (`:4239-4266`).
        - Past 10 `timeout-total`, JobScheduler asks App Standby to restrict the app, with reason `REASON_SUB_FORCED_SYSTEM_FLAG_BUGGY` (`:3260-3263`). This device's limits are 3 and 10 per 24 h (`dumpsys jobscheduler`).
        - INFERRED: a Capacitor app left in the background, with a periodic fetch and its page frozen, can reach 10 such runs within a day and then be restricted by the system. NOT MEASURED. What App Standby does with that reason was NOT CHECKED.
    - **While a run is open, JobScheduler holds a partial wake lock for it, charged to the app's uid.** In run 6, `*job*r/<pkg>/…FetchJobService` was held at 5 s, 1 min 6 s, 5 min 35 s and 10 min 15 s, and was gone after the finish (`dumpsys power`). The process stays `TRNB` (adj 250, service), out of the cached-app freezer (runs 1, 2, 5 and 6). The device's limits: `runtime_min_guarantee_ms=600000` and `runtime_free_quota_max_limit_ms=1800000` (`dumpsys jobscheduler`).
    - **At the resume, the held work runs in order:** Capacitor's events, the timers, the `MessageChannel` messages, the network responses and the finishes (runs 1, 2, 3 and 6).
  - **Field reports match: INFERRED.** None of these was measured.
    - **Cordova:**
      - `cordova-plugin-background-fetch#101` (2018-09): after about 5 minutes in the background the event still came, but its async code no longer ran.
      - `#142` (2020-12): an awaited `fetch()` stayed pending.
    - **Capacitor:**
      - `capacitor-background-fetch#10` (2022-04): an API call stayed pending until the task timed out.
      - `#28` (2024-09): the reporter confirmed that `android.useLegacyBridge: true` made the events arrive.
      - `#32` (2025-02, "After 5 minutes Event Listener … no longer responds"): it was answered with the same setting.
    - So the freeze has been there at 5 minutes for years, and Chromium 143 brought it to 1. A periodic fetch (15 minutes at least) in an app left in the background already met a frozen page. The change also catches work that falls due between 1 and 5 minutes after HOME (INFERRED).
  - **Other bridges:**
    - **React Native and Flutter are not affected,** because they run no WebView. Flutter's Dart timers ran through the step (the entry above). React Native's timers stop for their own reason (2026-12-14).
    - **iOS: NOT CHECKED.** WKWebView in a background launch was not looked at.
  - **The draft work order:** **WO-017** (`workorders/WO-017-android-webview-freeze.md`, draft). It has two decisions: D1, Capacitor's delivery path; D2, the SDK ending a run that nobody else ends. It also has a docs change.
  - **No lab scenario was added.** `restricted-settle-android` already pins the symptom in its Cordova and Capacitor rows. A scenario that reads the freeze itself would need the probe's listeners in the drivers, and that driver change was not made.
- 2026-12-15 — **`restricted-status-android` joins `fetch_pack.SUITE`** (WO-015's lab guard: its test-gap plan, D1, approved by Chris, "Approve as recommended"), on fetch-forge's `claude/triage-issue-583-bed664`. `restricted-android` stays outside the SUITE: its cells take about 480 s, past sweep's default `--timeout 300`. The guard keeps only the answers, with the app on screen, about a minute a cell: `control`, and `restricted`, which reads `status()`, `start()` and `configure()` for a restricted app, lifts the restriction 2 s after `start#1`, and reads `status()` and `start()` again in an `at_s: 8` slot, the first a fetch scenario uses. A default sweep now runs 22 scenarios, 15 of them on Android.
  - **New metric `configureRejection`:** what each `configure()` the driver made rejected with, `<source>=<message>` (Cordova's on a restricted app: `boot=1`, `event-arm=1`); early, not implicit. `restricted-android`'s five Cordova rows read it too.
  - **New variant `PRE-WO-015`,** the guard's "before" arm: released 4.1.1's native (`4.1.1-master-399765c`) with whatever bridges are checked out, `must_fail` on `restricted-status-android/restricted` and `restricted-android`'s five restricted steps. Swept on the guard: `20261215-154731` and `20261215-155052`, red on all four bridges on exactly the rows WO-015 predicts (WO-015 Log).
  - **FIX moved** from `399765c` to native master `712b14c` (WO-015, D2, at Chris's word), and FIX-SPM with it: swept in `20261215-155316` with `restricted-android`, `restricted-settle-android` and `webview-freeze-android` (`--timeout 1500`). PASS but for `restricted-settle-android`, red on all four bridges: WO-017's grace finish ends a stopped one-shot, so at the lift the SDK cancels Android's retry of it and hands the driver a second timeout (WO-015's Log, 2026-12-15, "FIX moves to `712b14c`"). Its pins stay WO-016's, and its prose says what FIX reads now.
  - **Selftest:** 282 checks pass (271 on `b7dd788` with this entry's nine new, before WO-017's merge added its own); `./labkit vendor-check` passes. `labs/README.md`'s Suite row lists the guard.

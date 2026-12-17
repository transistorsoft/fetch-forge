---
id: WO-017
title: On Android, a WebView page frozen 60 s after HOME (Chromium 143 and later) holds a Capacitor app's fetch and timeout until the app comes back, and the SDK never ends the run itself, so the job keeps a wake lock and, once past 10 minutes, counts against the app's JobScheduler timeout quota
status: verify
created: 2026-12-15
platforms: [android]
submodules: [native/background-fetch, capacitor/background-fetch, cordova/background-fetch, docforge]
branch: fix/WO-017-android-webview-freeze
issues: [transistorsoft/capacitor-background-fetch#28, transistorsoft/capacitor-background-fetch#32]
supersedes: []
---

> **Found by** WO-002's follow-up to `restricted-settle-android` (WO-002 Log, 2026-12-15, "What stops a WebView's JS about a minute after HOME"), which the #583 session asked for. That entry has the measurements, and this work order cites the lines it rests on. The two Capacitor issues in `issues:` are field reports that match the symptom (INFERRED); neither prompted this work.
>
> **Evidence markers:** **MEASURED** = seen in a log or capture; **PROVEN** = read in source (the SDK's, a bridge's, Capacitor's, Cordova's, Chromium's or AOSP's); **INFERRED** = reasoning, not run; **NOT CHECKED** = not looked at.
>
> **Citations:**
> - **Native:** `399765c` (Android `tsbackgroundfetch` 4.1.1, the lab's `4.1.1-master-399765c`). `BGTask.java` and `FetchJobService.java` are the same at WO-015's `3638115`.
> - **Capacitor plugin:** `6396f9d`. Its `BackgroundFetchPlugin.java` and `src/index.ts` match the plugin's master, `7075d57`. Capacitor 8.5.3, the lab app's `@capacitor/android`.
> - **Cordova:** plugin `99b85eb`; `cordova-android` 15.0.0, the lab app's.
> - **Chromium:** `153.0.8010.36`, the emulators' WebView.
> - **AOSP:** `platform/frameworks/base` at `android16-release`; the lab devices run Android 16.
> - **The runs:** six manual probe runs on Lab1, 2026-12-15 (WO-002's entry). The raw logs are outside the repo, in `~/Library/Application Support/Claude/side-session-notes/local_f7b10d10-2902-4b4f-be17-480300342955/wo002-webview-freeze/`.

## Diagnosis

**1. The page freezes 60 s after it is hidden. MEASURED, and PROVEN in Chromium.**
- **The rule.** Blink freezes a hidden, silent page `delay_for_background_tab_freezing_` after it was hidden (`third_party/blink/renderer/platform/scheduler/main_thread/page_scheduler_impl.cc:827-881`). The delay is 1 minute (`:55-56`), behind `kStopInBackground`, which is on by default on Android (`third_party/blink/common/features.cc:2212-2222`). WebView overrides neither.
- **What it holds.** A frozen page holds JS timers, posted messages and network responses (`frame_scheduler_impl.cc`, in the same directory: `:981-995`, `:494-581`, `:1501-1537`).
- **MEASURED.** In every run, the Page Lifecycle `freeze` came 60.001-60.002 s after the page was hidden.
- **Not the OS.** The idle uid, the end of the previous-app state, the background restriction and Android's cached-app freezer were each ruled out (WO-002's entry, (a) to (c)).
- **It used to be 5 minutes.** Chromium `fffc79a` (2025-10-06, crrev.com/c/7013707) cut the delay to 1 minute, first in `143.0.7458.0`. A WebView older than 143 freezes after 5 minutes (INFERRED from source; not run).

**2. Capacitor's events wait for the resume. MEASURED, and PROVEN in source.**
- **The path.** The plugin sends fetch and timeout as one `fetch` event, with `notifyListeners` (`BackgroundFetchPlugin.java:74-86`). Its JS receives them through `NativeModule.addListener` (`src/index.ts:195-201`).
- **Capacitor 8.5.3 answers a listener with `JavaScriptReplyProxy.postMessage`,** the WebMessageListener's (`MessageHandler.java:101-128`, `:125-126`). Only with `android.useLegacyBridge` set does it use `evaluateJavascript` (`:123-124`, `:141-144`; `CapConfig.java:285`).
- **Run 3:** the job ran 7 s into the freeze.
  - The plugin logged `Notifying listeners for event fetch` at the SDK's delivery, 10:54:34.313. The JS logged nothing, and the SDK's timeout went the same way.
  - Both reached the JS at the resume (10:55:48.747-748), 74.4 s after the delivery, in order and not lost.
- **Run 6:** the job ran 5 s into the freeze. Neither the fetch (11:06:52.022) nor the timeout (11:07:52.029) reached the JS until the app was brought back, 10 min 35 s later.
- **Cordova is not held.** It sends results with `evaluateJavascript` (`NativeToJsMessageQueue.java:364-380`). In a frozen page its fetch and timeout callbacks ran 1-4 ms after the SDK's line (runs 1, 2 and 5). Why the two paths differ inside Chromium was NOT CHECKED (WO-002's entry names where it was looked for).
- **The field (INFERRED to be this mechanism, at the old 5-minute delay):**
  - in `capacitor-background-fetch#28` (2024-09), the reporter confirmed that `useLegacyBridge: true` made the events arrive;
  - `#32` (2025-02) was answered with the same setting.

**3. Nothing then ends the run. PROVEN in source, and MEASURED.**
- **The SDK's timer still fires.** It came 60.004-60.008 s after the delivery in a frozen app (runs 1, 2, 3, 5 and 6).
- **Outside headless mode, `BGTask.onTimeout` only hands the timeout to the bridge** (`BGTask.java:207-211`). Only `finish()` ends a run (`:106-121`).
- **The bridges' default onTimeout finishes at once** (Capacitor `src/index.ts:181-187`; the others in WO-016). In a frozen Capacitor page, though, neither the timeout nor that default runs.
- **Run 6 (Capacitor, the driver's defaults):**
  - At 10 minutes, JobScheduler logged `Letting … FetchJobService continue to run past min execution time` (11:16:52.123; `JobServiceContext.java:1454-1500`).
  - The run ended only when the app came back, 10 min 35 s after the delivery. The held events then reached the JS and its finish sent `jobFinished` (11:17:27.238).
  - The whole time:
    - JobScheduler held a partial wake lock, `*job*r/<pkg>/…FetchJobService`, charged to the app's uid. It was held at 5 s, 1 min 6 s, 5 min 35 s and 10 min 15 s (`dumpsys power`).
    - The process was `TRNB` (adj 250), out of the cached-app freezer.
- **JobScheduler counted that run as a timeout, although the app finished it. MEASURED, and PROVEN in AOSP.**
  - At the finish, `timeout-reg` and `timeout-total` went from 0 to 1 in their 24 h windows (`dumpsys jobscheduler`).
  - A completed job that ran for at least `RUNTIME_MIN_GUARANTEE_MS` (10 min) counts as timed out (`JobSchedulerService.java:3238-3262`, from `onJobCompletedLocked` at `:3298`).
  - **Past 3 `timeout-reg` in 24 h,** the app's regular jobs get at most 10 minutes instead of 30 (`:4239-4266`).
  - **Past 10 `timeout-total`,** JobScheduler asks App Standby to restrict the app, with reason `REASON_SUB_FORCED_SYSTEM_FLAG_BUGGY` (`:3260-3263`). The lab devices' limits are 3 and 10 per 24 h (`dumpsys jobscheduler`; defaults at `:782-785`).
  - NOT MEASURED: a run left until JobScheduler's own maximum (30 minutes, or less on the app's quota), and the restriction itself. What App Standby does with that reason was NOT CHECKED.
- **Cordova (MEASURED, run 5):** a synchronous `finish()` in onTimeout ended the run from a frozen page, 5 ms after the SDK's timeout. A Cordova app on the default onTimeout therefore ends its run at the timeout (INFERRED). A callback that finishes after awaiting the network or a timer waits for the resume (runs 1 and 2), and its run stays open as Capacitor's does.

**Who is affected: INFERRED, from the above.**
- **Capacitor apps alive in the background.** This hits every run that falls due 1 minute or more after HOME (5 minutes before WebView 143), and so every periodic fetch, whose interval is at least 15 minutes.
  - The run waits for the resume, with a wake lock held.
  - A run left 10 minutes or more counts as a JobScheduler timeout. An app whose page stays frozen can reach 10 of those within a day and then be restricted by the system.
- **Cordova apps whose fetch callback awaits the network or a timer before `finish()`.** Their work waits for the resume. If onTimeout does not finish synchronously, the run stays open as above.
- **React Native apps whose onTimeout finishes behind a timer.** React Native's timers stop in the background (WO-002 Log, 2026-12-14), so their runs stay open too. No WebView is involved there.
- **Not affected:**
  - Flutter;
  - a terminated app in headless mode, which runs native code with no WebView.

**Not a regression in this repo: PROVEN on Chromium's side.**
- The minute is Chromium's change (`fffc79a`).
- `BGTask.onTimeout`'s path outside headless mode dates from `fbae69c` (2021; WO-016).
- Since when the plugin has used `notifyListeners`: NOT CHECKED.

## Proposed fix

**D1: Capacitor's delivery path.**
- **(a) Deliver fetch and timeout through `evaluateJavascript`, as Cordova does, whatever the bridge mode.**
  - Native: `BackgroundFetchPlugin` sends the event with the bridge's `eval` or `triggerWindowJSEvent` (`Bridge.java:874-876`, `:895-901`) instead of `notifyListeners` (`BackgroundFetchPlugin.java:79`, `:85`).
  - JS: `src/index.ts` listens for it in place of `NativeModule.addListener` (`:195-201`), and drops that listener where it removes the subscriber (`:190-193`).
  - Two preconditions must be MEASURED first:
    1. the plugin's `eval` runs in a frozen Capacitor page. INFERRED from Cordova, which calls the same WebView method.
    2. a `finish()` called from that event reaches native. It goes JS-to-native through `androidBridge.postMessage`, the WebMessageListener's JS object. NOT MEASURED.
- **(b) Document `android.useLegacyBridge: true`** as required on Android for fetch events in the background. The field has confirmed it (#28). It changes the whole app's bridge; Capacitor's own account of what that costs was NOT CHECKED.
- **(c) Both:** (b) now, for the released versions, and (a) in the next plugin release.
- **Recommended: (c)**, with (a) held until its two preconditions are measured.

**D2: The SDK ends a run that nobody else ends.**
- **(a) After `BGTask.onTimeout` hands a timeout to the bridge** (`BGTask.java:207-211`), the SDK waits a short grace, proposed at 5 s. If the run is still not finished, the SDK ends it through `BackgroundFetch.finish(taskId)` (`BackgroundFetch.java:195-211`) and logs a warning that names the taskId.
  - **It bounds the wake lock and the `TRNB` state** to about 65 s from the delivery, against 10 min 35 s in run 6, and keeps every run under JobScheduler's 10-minute mark. So no run counts against the timeout quota.
  - **It helps every bridge:** Capacitor in a frozen page, and Cordova's and React Native's finishes behind a timer or the network.
  - **The app's own later `finish(taskId)` is then a no-op.** No BGTask is listed, and a one-shot's config is gone (`BackgroundFetch.java:198-210`). PROVEN, and MEASURED in run 6: a second finish logged `- finish:` with no `jobFinished`.
- **(b) No change.** The contract stays "the app must finish". The docs say so, and run 6 is the cost: a wake lock for 10 minutes or more per run, and a timeout counted for each.
- **Coordinate with WO-016** (approved, not yet executed). WO-016's Change 1 cancels the timer at JobScheduler's stop and allows one timeout per run. D2 adds an end after the timer's own timeout, so it lands on WO-016, or after it.
- **Recommended: (a).**

**Change 3 (docs, in every case):** what a frozen page does to a Cordova or Capacitor fetch callback.
- **Where:** the plugin READMEs and fetch.transistorsoft.com (`docforge`).
- **What they say:**
  - the WebView freezes the page a minute after it leaves the screen (5 minutes before WebView 143);
  - from then until the app is reopened, timers, network responses and the promises that wait on them do not run;
  - onTimeout should call `finish(taskId)` synchronously;
  - Capacitor needs `useLegacyBridge` until D1 (a) ships.

**Decided** by Chris, 2026-12-15 ("Approve as recommended"):
- D1 (c): (b) now, for the released versions; (a) in the next plugin release, held until its two preconditions are MEASURED.
- D2 (a): 5 s after `BGTask.onTimeout` hands a timeout to the bridge, the SDK ends a run that nobody has finished, and logs a warning. It lands on WO-016's change, or after it.
- Change 3: as written.

## Scope check

- **D1 (a):**
  - `BackgroundFetchPlugin.java:79` and `:85` are the plugin's only `notifyListeners` calls (`EVENT_FETCH`, `:25`).
  - `configure` (`src/index.ts:177-201`) is the only subscriber.
  - NOT CHECKED: whether `stop()` (`:339`) or a `removeAllListeners` path also has to drop the new listener.
  - The plugin's iOS side sends its events its own way and does not change.
- **D2 (a):**
  - `BGTask.onTimeout` has two callers: its timer (`BGTask.java:80-85`) and `FetchJobService.onStopJob` (`FetchJobService.java:72`), which WO-016 changes. The headless branch (`BGTask.java:212-228`) does not change.
  - **The risk:** a late `finish(taskId)` meant for an ended run can reach a newer run of the same taskId (WO-016's item 1).
    - D1 makes late finishes common on Capacitor, because the held events arrive at the resume.
    - D2 ends the runs those finishes belong to first, so the finishes find nothing.
    - The exception is a new run of the same taskId that is live at the resume (INFERRED).
- **Change 3:** documentation only.

## Platform parity

- **Android:** affected, as in the Diagnosis.
- **iOS, the SDK side:** it also leaves the finish to the app after expiry, whenever a subscriber has an onTimeout (`TSBackgroundFetch.m:167-171`, `TSBGAppRefreshSubscriber.m:80-96`, `TSBGTask.m:208-213`, where `[self finish:NO]` is commented out).
  - INFERRED, from Apple's documented behaviour and NOT CHECKED here: iOS bounds this itself by ending an app that does not complete an expired task.
  - So D2 is Android-only.
- **iOS, the WebView side:** NOT CHECKED. Whether WKWebView runs a Cordova or Capacitor page's JS in a background launch was not looked at.
- **Bridges:**
  - Capacitor: D1, D2 and Change 3.
  - Cordova: delivery works; D2 and Change 3 apply.
  - React Native: D2 helps its finishes behind a timer.
  - Flutter: nothing needed; D2 is harmless there.

## Test plan

- **D1 (a)'s preconditions:** a probe run like WO-002's, on the plugin branch. It shows the event reaching a frozen page's JS, and that JS's `finish()` reaching native.
- **A new lab scenario, `webview-freeze-android`, on all four bridges:**
  - HOME with `forceIdle: false` (`fetch_pack.py`, `a1537b6`), and no restriction.
  - A one-shot that falls due about 75 s after HOME.
  - It reads whether the JS got the event while hidden, and how long the run lasted from delivery to `jobFinished`.
  - At the current pins, the Capacitor row should read not delivered and its run open at the window's end. After the fix it should read delivered, with the run ended within 60 s plus the grace.
  - The scenario stays well under 10 minutes, so it adds nothing to the timeout quota.
- **The Cordova and Capacitor drivers log the Page Lifecycle `freeze` and `resume`** (`labs/platforms/{cordova,capacitor}/app/www/index.html`), so a capture shows the freeze itself.
- **D2:** a unit test in the Android SDK, `test_wo_017_timeout_ends_unfinished_run`.
- **On-device:** Lab1 and Lab2 (WebView 153). An older WebView (before 143, with the 5-minute delay) is not planned.

## Out of scope

- **Keeping a page unfrozen during a run,** for example by telling the WebView its window is visible, or by playing audio. NOT CHECKED, and it changes what the whole page does in the background.
- **JobScheduler's stop:** WO-016.
- **React Native's stopped timers:** WO-002 Log, 2026-12-14.
- **WKWebView on iOS.**
- **Headless mode,** which has no WebView and is not affected.

## Not an acceptable shortcut

- **Treating it as Android's process state.** The idle uid, the previous-app expiry, the cached-app freezer and the background restriction were each MEASURED not to be the trigger (WO-002's entry). A foreground service or an allowlist does not unfreeze the page.
- **Changing the delay from the app.** `DelayForBackgroundTabFreezingMills` is a field-trial parameter. WebView reads its flags file only on a debuggable build (`CommandLineUtil.java:21`, `:28`), and it has no API for this.
- **Keeping the page "audible" so it stays unfrozen.** A backgrounded page is one that is hidden and silent (`page_scheduler_impl.cc:807-814`). Faking audio defeats the platform's power policy for the whole page; it is not something an SDK should do.
- **Re-sending Capacitor's event because it looks lost.** It is delayed, not lost (MEASURED, run 3). A re-send would deliver it twice at the resume.
- **Leaving JobScheduler's limit to end the run.** That keeps a wake lock for 10 minutes or more per run and counts each such run as a timeout (MEASURED, run 6). Past 10 a day, the app gets restricted (PROVEN in AOSP). WO-016's second timeout comes with it.
- **Raising `MAX_TIME`.** It lengthens the hold.
- **Making the lab drivers finish synchronously so the rows go green.** Their timer-bound finish is what exposes the defect, and `restricted-settle-android`'s Cordova and Capacitor rows pin it.

## Verification

- [x] D1 and D2 decided: as recommended (Chris, 2026-12-15)
- [x] D1 (a)'s two preconditions MEASURED on a frozen Capacitor page (Lab1, probe runs A-E and A-T: Log, 2026-12-15, "In progress")
- [x] The D2 unit test passes (`testWO017TimeoutEndsUnfinishedRun`, with three more; `TSBackgroundFetchTest` 48/48 on the native branch: Log, 2026-12-15)
- [x] `webview-freeze-android` PASS on all four bridges, on Lab1 and Lab2 (sweeps `20261215-134251`, Lab1, and `20261215-135612`, Lab2; FIX red where predicted, `20261215-140923`: Log, 2026-12-15, "`webview-freeze-android` written and swept")
- [ ] Docs published (Change 3) (written, and built with `forge.py site`; publishing, `./forge publish docs`, is Chris's)
- [ ] iOS: WKWebView in a background launch looked at, or left out by decision (no decision yet; Out of scope lists it)
- [x] `capacitor-background-fetch#28` and `#32` are closed (#28 by the stale bot, 2024-10-27; #32 on 2025-02-20); replying there is Chris's call (replies drafted in the hand-over note, not posted)

## Log

- 2026-12-15 — created as a draft from the WebView-freeze investigation (WO-002 Log, 2026-12-15). Nothing implemented.
  - Run 6 left Lab1's Capacitor lab app with one JobScheduler timeout counted (`timeout-reg` 1 of 3, `timeout-total` 1 of 10). It falls out of the 24 h window at about 11:17 on 2026-12-16.
- 2026-12-15 — **Approved by Chris** ("Approve as recommended"), with the recommended decisions:
  - D1 (c): document `useLegacyBridge` now; deliver through `evaluateJavascript` (D1 a) once its two preconditions are MEASURED;
  - D2 (a): the SDK ends an unfinished run 5 s after its timeout, on WO-016's change or after it;
  - Change 3: the docs.

  Status `approved`. No branch yet.
- 2026-12-15 — **In progress,** on the brief from the WebView-freeze session: D1 (b) and Change 3 first; D1 (a) held until its two preconditions are MEASURED; D2 (a) once WO-016's change is merged. Worktree `happy-jang-cf90ed`.
  - **Branches,** each `fix/WO-017-android-webview-freeze`, none pushed: fetch-forge from `5970d7d`; capacitor from master `7075d57`; cordova from master `669c963`; native from master `ab954a5`, WO-016's merge.
  - **Re-verified before code:**
    - Capacitor `7075d57` and Capacitor 8.5.3: every cited line matches.
    - Native `ab954a5`: the lines moved, the code did not.
      - The non-headless `onTimeout` hands the timeout over at `BGTask.java:214-218`.
      - `finish()` is `:106-118`, `BackgroundFetch.finish(taskId)` `:198-215`.
      - WO-016 added `cancelTimeout()` and `onTimeout`'s early return on `mTimedout`.
  - **Change 3 and D1 (b), the docs:**
    - docforge: a shared partial, `src/partials/android-webview-freeze.md`, on Cordova's and Capacitor's Setup pages. Capacitor's Setup page gets a `useLegacyBridge` section. Both Examples pages carry a warning that links there. `forge.py site` builds, and both anchors resolve.
    - The Capacitor and Cordova READMEs: an "Android: the frozen page" section, and a bullet under Android.
    - **Capacitor's account of `useLegacyBridge`** (NOT CHECKED in D1 (b)): "Use legacy addJavascriptInterface instead of the new and more secure addWebMessageListener", since 4.5.0, default `false` (`@capacitor/cli` 8.5.3, `dist/declarations.d.ts:254-261`; capacitorjs.com/docs/config). The Capacitor docs quote it.
    - The docs say JobScheduler holds the wake lock. The alarm path (`forceAlarmManager`) holds its own for only 64 s (`FetchAlarmReceiver.java:20-22`).
    - No changelog entry: docs only.
  - **Scope check, D1 (a)'s NOT CHECKED item:** `stop()` (`src/index.ts:339`) does not touch the listener, and the plugin has no `removeAllListeners`. Only `configure` adds the listener and drops it.
  - **D2 (a), native, on WO-016's merge (`ab954a5`):**
    - **Merged first:** native master `ab954a5` is "Merge branch 'fix/WO-016-android-stop-leaves-bgtask-live'" (Chris, 2026-12-15 11:56), over WO-016's `511dbb1`. WO-016's own Log still said `in-progress` when D2 started.
    - **As built:**
      - Once `BGTask.onTimeout` has handed a timeout to the bridge's callback (outside headless mode), it starts a grace of `FINISH_GRACE_TIME` (5000 ms).
      - If the run is still unfinished and still the one listed for its taskId when the grace runs out, the SDK logs a warning, `[BGTask] <taskId> not finished 5000 ms after its timeout: the SDK finishes it. …`, and calls `BackgroundFetch.finish(taskId)`.
      - `finish()` cancels the grace. `cancelTimeout()` does not: `onStopJob` calls it, and a stop that comes inside the grace must not cancel it.
      - The listed-run check exists because `finish(taskId)` ends whichever run is listed for the taskId, and that must never be a newer run.
      - The headless branch and `onTimeout`'s other paths do not change. A timeout that finds no callback starts no grace: see "Adjacent" below.
    - **Red, MEASURED** (Robolectric, `testDebugUnitTest --tests '*TSBackgroundFetchTest.testWO01*'`), with the tests and the constant only: `testWO017TimeoutEndsUnfinishedRun`, `testWO017StopInsideGraceStillEndsRun` and the changed `testWO016StopThenTimerDeliversOneTimeout` failed with `the SDK's finish expected:<1> but was:<0>`. The guards passed: `testWO017AppFinishInsideGraceEndsRunOnce` and `testWO017GraceEndsOnlyItsOwnRun`.
    - **Green on the fix:** the module's unit tests, `TSBackgroundFetchTest` 48/48 and `ExampleUnitTest` 1/1, also on a forced re-run (`--rerun`). Lint: 3 warnings, none new (`ObsoleteSdkInt` at `BGTask.java`'s KITKAT check, `StaticFieldLeak` at `BackgroundFetch.java:40`, `ObsoleteLintCustomCheck`).
    - **The guards pin their lines (MEASURED by mutation):**
      - With the grace cancelled in `cancelTimeout()`, `testWO017StopInsideGraceStillEndsRun` fails.
      - Without the listed-run check, `testWO017GraceEndsOnlyItsOwnRun` fails.
    - **The test's name** is the module's form, beside `testWO015…` and `testWO016…`: `testWO017TimeoutEndsUnfinishedRun` for the Test plan's `test_wo_017_timeout_ends_unfinished_run`.
    - **WO-016's tests:**
      - `testWO016StopThenTimerDeliversOneTimeout` asserted that the stopped run was still listed and unfinished 88 s after the delivery. D2 ends it 5 s after the stop's timeout. So its "stays listed" check moved to right after the stop, and its end now expects the SDK's finish.
      - `testWO016TimerOnlyDeliversOneTimeout`'s comment no longer says that the app's late finish ends the run.
      - One timeout per run, which those tests pin, is unchanged.
    - **What changes from WO-016:** outside headless mode, a stopped run stays open for the app's `finish(taskId)` for 5 s, no longer until the next run of its taskId. WO-017's changelog entry says so. WO-016's entry, also unreleased, is left as it is: reconcile the two at the release.
    - **Adjacent, not folded in** (pre-existing): outside headless mode with no fetch callback (`mFetchCallback` null), `doFetch` delivers nothing and `onTimeout` hands nothing over, so the run stays open as before. That happens when a job runs before `configure()` in a process that is not headless. It gets its own work order, if wanted.
  - **D1 (a), drafted on the capacitor branch:**
    - `BackgroundFetchPlugin` sends fetch and timeout as the window event `BackgroundFetch.fetch` with `getBridge().triggerWindowJSEvent` (`Bridge.java:895-901`: `eval` → `evaluateJavascript`). This replaces `notifyListeners`, and the Java `EVENT_FETCH` constant is dropped.
    - `src/index.ts` listens with `window.addEventListener` on Android only, because iOS still sends through `notifyListeners` (`BackgroundFetchPlugin.swift:143`, `:153`, `:164`). `configure` drops the previous window listener as it drops the old subscriber.
    - `tsc --noEmit` and the plugin's `scripts/preflight.sh` pass: the tarball has 22 files against 8.2.0's npm tarball, none added or removed, and the strict TS consumer compiles.
  - **D1 (a)'s preconditions, MEASURED on Lab1** (manual probe runs, as WO-002's). The script and raw logs are outside the repo, beside the hand-over note.
    - **The builds** are the fetch lab's Capacitor app with native `4.1.1-master-399765c`:
      - A: the plugin branch's D1 (a) draft, default bridge;
      - B: the released plugin, `7075d57`, with `android.useLegacyBridge: true`.
    - **The probe** logs the Page Lifecycle `freeze`/`resume`, and calls `BackgroundFetch.finish(taskId)` synchronously in the fetch callback (mode E) or in the timeout callback only (mode T).
    - **Each run:** HOME; a `cmd jobscheduler run -f` about 70 s after HOME, about 10 s into the freeze; the app brought back about 90 s (E) or 145 s (T) after HOME.
    - **A-E** (D1 (a), sync finish in the fetch callback):
      - HOME 12:10:20.3; `freeze` 12:11:21.221.
      - The SDK's delivery 12:11:31.794; the probe's callback ran 5 ms later, `hidden=true`, 10.6 s into the freeze.
      - Its `finish()` call 31.799; native `- finish:` and `- jobFinished` 31.801.
      - The probe's `setTimeout(0)` and the promise `finish()` returned resolved only at the resume, 12:11:53.435 (`dt=21637`).
      - A second `- finish:` at 53.437, with no `jobFinished`, is the lab driver's own finish: it is behind a 1 s timer.
    - **A-T** (D1 (a), sync finish in the timeout callback):
      - Hidden 12:12:21.072; `freeze` 12:13:21.073.
      - Delivery 12:13:31.687, callback 31.691.
      - The SDK's timeout 12:14:31.698; the timeout callback 31.703; its `finish()` 31.703; native `- finish:` and `- jobFinished` 31.706.
      - Resume 12:14:48.796: the two callbacks' `setTimeout(0)` ran then (`dt=77106`, `dt=17094`), and the driver's two finishes, each only `- finish:`.
    - **So both preconditions hold on a frozen page, on Capacitor's default bridge:**
      1. the plugin's `evaluateJavascript` event runs in it, 4-5 ms after the SDK's line, for the fetch and for the timeout;
      2. a `finish()` called from it reaches native at once, 2-3 ms, through `androidBridge.postMessage`. Only the reply to that call, the promise's resolve, waits for the resume.
    - **Also logged, not looked into:** ActivityManager froze the WebView's sandboxed renderer (`freezing 14626 com.google.android.webview:sandboxed_process0…`, 12:11:31.257). It unfroze it 0.5 s later, `sync unfroze … for 6`, 5 ms before the delivery, as the job started. By its wording, that is Android's cached-app freezer acting on the renderer process, apart from Blink's page freeze (INFERRED); what `6` means was NOT CHECKED.
    - **B-T** (released plugin with `useLegacyBridge`, sync finish in the timeout callback):
      - Hidden 12:15:13.506; `freeze` 12:16:13.505.
      - Delivery 12:16:24.153 (`Notifying listeners for event fetch`); callback 24.156.
      - Timeout 12:17:24.155; callback 24.159; `finish()` 24.159; native `- finish:` and `- jobFinished` 24.160.
      - **`finish()`'s promise resolved 4 ms later, still frozen** (`dt=4`). On the default bridge (A) it resolved only at the resume.
      - Timers held all the same: at the resume, 12:17:38.285, `dt=74129` and `dt=14127`.
    - **What B adds, for D1 (b):** with `useLegacyBridge`, the released plugin's events run in a frozen page, `finish()` reaches native, and the reply to a plugin call comes back while the page is still frozen.
    - **What it means for D1 (a): it delivers the events and `finish()`, not the replies.** On the default bridge, a frozen page gets a plugin call's result only at the resume. MEASURED for `finish()`'s promise. PROVEN in Capacitor 8.5.3 for any plugin's call. `PluginCall.resolve` and `reject` (`PluginCall.java:50-91`) and a listener's event (`Plugin.java:685`) all take `MessageHandler.sendResponseMessage` (`:101-139`). It posts through `javaScriptReplyProxy` unless `useLegacyBridge` is set (`:123-129`); the legacy path is `evaluateJavascript` (`:141-144`).
      - So an app whose fetch callback awaits a plugin call (Preferences, Filesystem, CapacitorHttp…) still needs `useLegacyBridge` for that await to finish in the background.
      - The changelog entry says so.
      - At D1 (a)'s release, the docs change from "required" to "required up to 8.2.0; after that, only if your callbacks await plugin calls".
    - **B-E** (released plugin with `useLegacyBridge`, sync finish in the fetch callback):
      - Hidden 12:18:05.973; `freeze` 12:19:05.973.
      - Delivery 12:19:16.676; callback 16.680; `finish()` 16.681; native `- finish:` and `- jobFinished` 16.681; its promise resolved 16.683 (`dt=3`).
      - Resume 12:19:38.391: `setTimeout(0)` `dt=21710`; the driver's finish, `- finish:` only.
    - **Lab1 afterwards:**
      - Nothing was counted against the quota: `timeout-reg` and `timeout-total` are each still 1 in their window, run 6's at 11:17:27.
      - The fetch lab's Capacitor app was reinstalled from the triage worktree's FIX APK (sha256 `77687e57…`, as before the runs). The harness's stamp still names it, and its `lastUpdateTime` is now 12:20:13, so the next sweep reinstalls its own build.
      - The claim and the sweep lock were released at 12:20:17. The lock was taken at 12:10:08 after WO-016's sweep, with a heads-up to its session.
  - **Not done:**
    - **`webview-freeze-android`** is not written. The harness has the marks, the per-taskId tallies and the finish and stop counts. It lacks the scenario's two readings: whether the driver's JS got the event while the page was frozen, and the run's length from the delivery to `jobFinished`. Those need new `fetch_pack.py` metrics, with selftests, and the Page Lifecycle logs in the Cordova and Capacitor drivers. Its PASS on the fix also needs a lab native pin built from the native branch and the Capacitor lab app built from the plugin branch.
    - **Lab2:** none of these probes ran there.
    - **Where D2 meets WO-016's lab proof:** WO-016's session is adding a step, `restricted-settle-withheld`, to `restricted-settle-android` (uncommitted in `gallant-williamson-a66920`). It withholds the driver's finish and pins `fetchTimeouts` 1 and `jobFinished` 1. On a lab native pin with D2, the SDK finishes that run 5 s after its timeout (the `[BGTask] … not finished` warning, `- finish:`, `- jobFinished`). So its finish and `jobFinished` counts change: re-pin the step with WO-017's lab proof.
    - **At D1 (a)'s release:** the docs and READMEs change from "set `useLegacyBridge`" to "set it up to 8.2.0; after that, only if your callbacks await plugin calls".
    - **At D2's release:** the docs' "its task stays open" becomes "the SDK finishes it 5 s after its timeout".
    - **Cordova, NOT MEASURED:** Cordova sends every plugin result with `evaluateJavascript` (Diagnosis 2), so a frozen Cordova page probably gets other plugins' results too (INFERRED). The docs say nothing about it.
- 2026-12-15 — **Committed** at Chris's word ("Commit all"), on each repo's `fix/WO-017-android-webview-freeze`. Nothing pushed: until it is, each submodule commit exists only in the `happy-jang-cf90ed` worktree.
  - capacitor `064489f` (README, the docs) and `4740e61` (D1 (a), with its CHANGELOG entry);
  - cordova `a03eae0` (README);
  - native `668cd09` (D2 (a), its tests and its CHANGELOG-Android entry);
  - fetch-forge: docforge and this work order, then the submodule pointers in a separate commit.

  Status `verify`: `webview-freeze-android` (written, then PASS on Lab1 and Lab2), the docs' publication and the iOS decision remain (Verification).
- 2026-12-15 — **Pushed** at Chris's word ("Push all four"): each repo's `fix/WO-017-android-webview-freeze`, with `-u`. The remote heads match the commits above: native `668cd09`, capacitor `4740e61`, cordova `a03eae0`, fetch-forge `fad5915`.
- 2026-12-15 — **`webview-freeze-android` written and swept,** at Chris's word ("Write it here"), on fetch-forge's `fix/WO-017-android-webview-freeze`. PASS on all four bridges on Lab1 and on Lab2; FIX red where this work order says.
  - **The scenario** (Test plan): one step, `frozen`.
    - A one-shot (`com.transistorsoft.fetchlab.frozen`, jobId -1567544727, delay 10 minutes) is scheduled with the app on screen.
    - HOME comes 2 s later, with `forceIdle: false` and no restriction.
    - 75 s after HOME, 15 s after the freeze, the host runs the job (`job:`, `cmd jobscheduler run -f`).
    - The window is 190 s from launch. The drivers keep their default knobs.
    - The pins are this work order's. Flutter, whose Dart timers run, finishes its own run: a control.
  - **The drivers** (Test plan): on Android, Cordova's and Capacitor's log `app=page lifecycle=<hidden|visible|freeze|resume>`. iOS is unchanged.
  - **Metrics** (`fetch_pack.py`): `pageLifecycle`, `pageFreezeMs`, `pageAtDelivery`, `driverLatencyMs`, `runMs`, and `graceFinishes` (D2's warning). `labs/README.md` documents them in "A page the WebView froze". `./labkit selftest`: PASS, 272 checks (261 before; `test_webview_freeze` is new); slots PASS; vendor_check PASS.
  - **Variant `WO-017`:** native `4.1.1-WO-017-668cd09`, published from the detached checkout `labs/checkouts/native-668cd09dc` (`.provenance`: commit `668cd09`, dirty no). D2's warning is in its `BGTask$2.class`, and in no class of FIX's `4.1.1-master-399765c`. Plugins: `worktree`, so Capacitor at `4740e61`.
  - **Swept, MEASURED** (`./labkit sweep --os android --scenarios webview-freeze-android --timeout 600`). One WO-017 sweep per device. Plugins: React Native `bcdcd15`, Flutter `1d2543f`, Cordova `a03eae0` (`669c963` plus its README).
    - **WO-017, Lab1 `20261215-134251` and Lab2 `20261215-135612`: PASS on all four.**
      - The host's run came 75.3-75.5 s after HOME's mark. The SDK's receipt came 0.42-0.48 s after it, 15.6-15.7 s into the freeze.
      - `pageFreezeMs` 59 998-60 002. The driver had the fetch 2-7 ms after the receipt; on Cordova and Capacitor its page was frozen.
      - The SDK ended each run 65 015-65 072 ms after its receipt, 5 s after the timeout (`graceFinishes` 1). JobScheduler recorded `app_called_jobFinished`. Flutter's driver finished in 1 012 ms.
    - **FIX, `20261215-140923`: red where this work order says.** The cells shared both devices. Capacitor was detached at `7075d57` and Cordova at `669c963`, then switched back to the branch.
      - Capacitor: the SDK received the fetch on a frozen page; the driver never did (`driverLatencyMs` held, `driverEvents` -). The run was still open at the window's end, 112 s after its receipt.
      - React Native and Cordova: delivered (2-6 ms); the run was open the same way.
      - Flutter: PASS, as with the fix.
  - **Reversal: the host runs the job.** The first form left the run to a 77 s delay, so that the one-shot would fall due by itself.
    - Sweeps `20261215-125540`, `-130147` and `-131812`: seven of nine cells ran 134.75-137.30 s after `scheduleTask`, at or just after their delay alarm's window end (1.75 × 77 s). Lab2's Flutter cell ran at 191.06 s. Lab2's React Native cell had not run in its 236 s (FAIL, `fetchReceived` 0).
    - That cell's dump: `TIMING_DELAY` still unsatisfied 158.9 s after the delay ended. TimeController reads `Next delay alarm in -3m23s966ms` and `Last delay alarm fired @ +13m1s591ms`.
    - TimeController keeps one delay alarm for the whole device. It re-arms it only for an earlier delay (`maybeUpdateDelayAlarmLocked`, `if (delayExpiredElapsed < mNextDelayExpiredElapsedMillis)`; AOSP `android16-release`, read 2026-12-15). The alarm is `ELAPSED_REALTIME` with `WINDOW_HEURISTIC` (WO-015's Log).
    - That alarm was due 45 s before the one-shot's delay, and the previous one fired 9 min 38 s before it was due. Armed then, its window ends about 465 s after `scheduleTask`. NOT CHECKED: which job it was for (the dump lists only the lab app's jobs).
    - The Test plan's "falls due about 75 s after HOME" now holds through the host's run. Inside the app nothing differs: `onStartJob`, the SDK's receipt, the plugin, the driver.
    - WO-016's "Observed, not explained" fits this alarm: early started 54.8 and 54.9 s after the mark on Capacitor and Cordova, against 31.4-32.4 s elsewhere. NOT CHECKED on its captures. `restricted-settle-android` leaves its one-shots to their delays, so it depends on the alarm too.
  - **A pin widened:** `jobStops` also reads configure's periodic job, `999:onStartJob_returned_false=1`, as every capture does. The first Capacitor run (`20261215-125540`) failed on that alone; `./labkit summarize` re-scored it PASS.
  - **The timeout quota:** no run reached JobScheduler's 10 minutes. With the fix, the SDK ended each run in 65.1 s or less; FIX's open runs ended at the step's force-stop.
    - Run 6's count on Lab1's Capacitor app ("created", above) is gone. The sweep uninstalls each app after its cells (`sweep.py`, `uninstall`), and after the sweeps neither device lists a fetch lab app in the quota.

  Status stays `verify`: the docs' publication and the iOS decision remain (Verification).
- 2026-12-15 — **D2 (a) meets WO-016's design: WO-019** (draft). On native master `712b14c`, the grace's `finish(taskId)` ends a stopped one-shot's config. JobScheduler's retry of it is then cancelled as it starts, and the app gets a timeout for a run it never received: `restricted-settle-android`, red on all four bridges in WO-015's FIX sweep `20261215-155316`. WO-019 carries the diagnosis and the proposed fix, which keeps the grace. The re-pin of `restricted-settle-withheld` that this Log foresaw ("Where D2 meets WO-016's lab proof") waits for it: FIX's values there are the defect's. This work order's status and decisions do not change.
- 2026-12-16 — **Before Capacitor's next release, its iOS cells.** `src/index.ts`, which iOS runs too, changed in `4740e61` (this order) after Capacitor's 8 iOS cells last ran, on `3fa169a` (7) and `4d431c1` (1); no iOS capture is newer than 2026-11-17. The iOS branch still calls `NativeModule.addListener(EVENT_FETCH, …)` with the same handler body, so iOS should behave as before: INFERRED from the diff, not run. Re-run those cells on the release commit.
  - Since each plugin's published version (React Native 4.5.1, Capacitor 8.2.0, Cordova 7.4.0, Flutter 2.0.1), nothing else changes code that runs on iOS (diffs checked 2026-12-16). React Native adds its Expo config plugin, which runs at prebuild (WO-001's).
- 2026-12-16 — **D2's release text, written ahead of 4.1.2** (the Log's "At D2's release" and "reconcile the two at the release"). Chris: "Yes, draft all"; committed at his "Commit the working tree changes".
  - **"Its task stays open"** now reads: "From tsbackgroundfetch 4.1.2, if the task is still open 5 seconds after its timeout, the SDK finishes it and logs a warning in Logcat (tag `TSBackgroundFetch`). Before 4.1.2 the task stayed open: …". It changed in three places:
    - docforge's partial, fetch-forge `9d5129a`;
    - Cordova's README, `81c8900`, merged in `cebf171`;
    - Capacitor's README, `fe9215b`, merged in `a4f49a9`.
  - **docforge's `db/BackgroundFetch.finish.yaml`** (`9d5129a`): the Android bullet no longer says the job "will not be considered complete". From 4.1.2, except in a headless task, the SDK finishes a job still open 5 s after its timeout.
  - **`CHANGELOG-Android.md`** (native `5df3449`, merged in `3aa1d21`): this order's entry no longer compares with WO-016's.
    - A frozen page cannot finish if its finish waits for a timer or a network response, or at all on Capacitor's default bridge up to plugin 8.2.0 (Diagnosis 1 to 3).
    - A late `finish(taskId)` ends a newer open run of the taskId, or a one-shot the app scheduled again under it, and otherwise nothing.
  - **`./forge docs site` builds:** the sentence is on both Setup pages, and the bullet on all six API pages (MEASURED).
  - **Still open:** publishing the docs (Chris's), so that Verification box stays open; and at Capacitor's next release, D1 (a)'s docs change (the Log's "At D1 (a)'s release").
- 2026-12-17 — **Capacitor's iOS cells pass on its release candidate** (Chris: "run the capacitor iOS cells"). This clears the 2026-12-16 entry's gate on Capacitor 8.2.1.
  - **Plugin:** Capacitor master `969ed28`, which carries this order's `4740e61` and the types 1.0.2 lockfile.
  - **FIX (CocoaPods), sweep `20261217-135709`:** 8 of 8 PASS (`api-constants`, `ios-fetch-sim`, `ios-timeout-sim`, `ios-task-sim`, `ios-registration`, `api-smoke-ios`, `ios-stop-start`, `stop-scope-ios`). FIX pins label `4.1.1-master-ff3757b`, built for this sweep from `ff3757b`. Its `ios/`, `versioning/`, podspec and `Package.swift` are the same as 4.1.2's release commit `5514b98`.
  - **FIX-SPM (SwiftPM), sweep `20261217-140246`:** the same 8 of 8 PASS, on label `4.1.1-master-712b14c`. Its Simulator slice is byte-identical to `ff3757b`'s (`sha256_sim` `149e24ad…`, `swift_api` `e22762a5…`, in both labels' provenance).
  - **The devices:** the iOS 27.2 Simulators `B1070F11` and `DA789A0B`, passed to the sweep by UDID. These are the Simulators fetch's earlier iOS cells ran on, since renamed `Lab1-ios27.2` and `Lab2-ios27.2`: the names `Lab1` and `Lab2` now belong to bg-forge's iOS 26.5 Simulators, which `lab_devices.py` refuses (it wants iOS 27.2). They were booted for the sweeps and shut down after; bg-forge's were not touched.
  - **Load:** the FIX sweep's first cells ran while macOS's Shortcuts and Spotlight work pushed the load to 234 (3 of 8 runs ended above 40). All passed. The FIX-SPM sweep's load stayed at 6.6 or under.
  - **D1 (a)'s docs change, at its release:** Capacitor's README now says to set `useLegacyBridge` up to 8.2.0, and from 8.2.1 only if the callbacks await plugin calls. It also lists plugin results among what a frozen page holds on the default bridge. docforge's Capacitor Setup and Examples pages still say "set it": they change after 8.2.1 is on npm, as the site serves every version.
  - Status stays `verify`: the docs' publication and the iOS decision remain (Verification).
- 2026-12-17 — **docforge carries D1 (a)'s docs change** (Chris: "Yes, draft it"), now that Capacitor 8.2.1 is on npm (provenance, `58d6cc8`).
  - Capacitor's Setup page: the warning reads "Up to 8.2.0: required", and from 8.2.1 only for callbacks that await plugin calls. The `useLegacyBridge` section gains the README's two bullets, and "The page is frozen in the background" assumes 8.2.1 or the legacy bridge.
  - Capacitor's Examples page: its warning says the same in one sentence.
  - The shared partial `android-webview-freeze.md` is unchanged: Cordova uses it too, and Cordova sends every plugin result with `evaluateJavascript` (Diagnosis 2).
  - `./forge docs site` builds, and both pages carry the new text; the Examples link to `setup/#uselegacybridge` still resolves (MEASURED). Publishing is Chris's, so that Verification box stays open.

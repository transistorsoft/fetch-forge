---
id: WO-017
title: On Android, a WebView page frozen 60 s after HOME (Chromium 143 and later) holds a Capacitor app's fetch and timeout until the app comes back, and the SDK never ends the run itself, so the job keeps a wake lock and, once past 10 minutes, counts against the app's JobScheduler timeout quota
status: approved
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
- [ ] D1 (a)'s two preconditions MEASURED on a frozen Capacitor page
- [ ] The D2 unit test passes
- [ ] `webview-freeze-android` PASS on all four bridges, on Lab1 and Lab2
- [ ] Docs published (Change 3)
- [ ] iOS: WKWebView in a background launch looked at, or left out by decision
- [ ] `capacitor-background-fetch#28` and `#32` are closed; replying there is Chris's call

## Log

- 2026-12-15 — created as a draft from the WebView-freeze investigation (WO-002 Log, 2026-12-15). Nothing implemented.
  - Run 6 left Lab1's Capacitor lab app with one JobScheduler timeout counted (`timeout-reg` 1 of 3, `timeout-total` 1 of 10). It falls out of the 24 h window at about 11:17 on 2026-12-16.
- 2026-12-15 — **Approved by Chris** ("Approve as recommended"), with the recommended decisions:
  - D1 (c): document `useLegacyBridge` now; deliver through `evaluateJavascript` (D1 a) once its two preconditions are MEASURED;
  - D2 (a): the SDK ends an unfinished run 5 s after its timeout, on WO-016's change or after it;
  - Change 3: the docs.

  Status `approved`. No branch yet.

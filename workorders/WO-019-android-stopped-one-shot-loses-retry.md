---
id: WO-019
title: On Android, a finish of a one-shot run that JobScheduler stopped ends the task's config, so Android's retry of it is cancelled as it starts and the app gets a timeout for a run it never received; WO-017's grace finish now does this to every stopped one-shot outside headless mode
status: done
created: 2026-12-15
platforms: [android]
submodules: [native/background-fetch]
branch: fix/WO-019-android-stopped-one-shot-loses-retry
issues: []
supersedes: []
---

> **Found by** WO-015's FIX sweep at native master `712b14c`, `20261215-155316`: `restricted-settle-android` FAIL on all four bridges (WO-015 Log, 2026-12-15, "FIX moves to `712b14c`"; that entry was uncommitted, in the `triage-issue-583-bed664` worktree, when this was drafted).
> - The route is WO-016's Diagnosis item 3, traced there from source. This is the work order WO-016's D2 (a) asked for ("the stopped one-shot's retry gets its own work order").
> - WO-017's D2 (a), the SDK's finish 5 s after a timeout (`668cd09`, merged in `712b14c`), made it the path every stopped one-shot takes.
> - No customer report, so `issues:` is empty.
>
> **Evidence markers:** **MEASURED** = seen in a log or capture; **PROVEN** = read in source (the SDK's, a bridge's, AOSP's) or in git history; **INFERRED** = reasoning, not run; **NOT CHECKED** = not looked at. Nothing was run for this work order: its measurements are two sweeps' captures.
>
> **Citations:**
> - **Native:** `712b14c`, native master: the lab's `4.1.1-master-712b14c`, which carries WO-015, WO-016 and WO-017. Android paths are under `android/tsbackgroundfetch/src/main/java/com/transistorsoft/tsbackgroundfetch/`. `ios/` is unchanged since `399765c` (`git diff --stat 399765c 712b14c -- ios/`: empty).
> - **Bridges:** fetch-forge `8463ef2`'s pins, the FIX sweep's: React Native `bcdcd15`, Capacitor `5bef295`, Cordova `390fb2e`, Flutter `1d2543f`.
> - **AOSP:** not re-read. JobScheduler's reschedule after onStopJob's `true`, and its stop of a job cancelled inside `onStartJob`, are WO-016's (PROVEN there at `android16-release`); both sweeps MEASURED them. Stop reasons from `android.jar` API 36: 1 is `STOP_REASON_CANCELLED_BY_APP`, 11 `STOP_REASON_BACKGROUND_RESTRICTION`.
> - **The captures** are raw and gitignored, so the lines this rests on are quoted below. Session worktrees are not kept (`gallant-williamson-a66920` was deleted on 2026-12-16), so copies are in the main checkout's gitignored `labs/baselines/2026-12-15-WO-015-test-gaps/`, with a `MANIFEST.sha256` and a `README.txt` naming the sources:
>   - FIX, sweep `20261215-155316`: `labs/baselines/2026-12-15-WO-015-test-gaps/labs/captures/<bridge>/restricted-settle-android/FIX/<step>/`.
>   - WO-016, sweep `20261215-115855`: `labs/baselines/2026-12-15-WO-015-test-gaps/wo016-gallant-williamson-a66920/labs/captures/<bridge>/restricted-settle-android/WO-016/<step>/`.

## Diagnosis

### What the sweep measured (MEASURED, all four bridges)

`restricted-settle-android` schedules two one-shots with the app on screen, early (20 s) and late (75 s), and presses HOME. It leaves the restricted app's uid to idle on Android's clock, and lifts the restriction 133 s after its `background` mark (`restricted-settle-android.yaml:12-29`). In its second step, `restricted-settle-withheld`, the driver finishes nothing (`:154`).

The chain, in each bridge's withheld cell (device clock, `logcat.txt`):

| Bridge | early delivered | stopped (11), timeout n=1 | the SDK's grace finish | retry received, job cancelled | stopped (1), timeout n=2 | grace finish again |
|---|---|---|---|---|---|---|
| React Native | 16:21:30.805 | 16:21:58.984 | 16:22:03.997 | 16:23:12.702 | 16:23:12.703 | 16:23:17.706 |
| Capacitor | 16:37:38.003 | 16:38:06.282 | 16:38:11.284 | 16:39:20.108 | 16:39:20.109 | 16:39:25.119 |
| Cordova | 16:54:02.471 | 16:54:30.672 | 16:54:35.676 | 16:55:44.489 | 16:55:44.491 | 16:55:49.495 |
| Flutter | 16:05:05.810 | 16:05:34.224 | 16:05:39.228 | 16:06:47.832 | 16:06:47.837 | 16:06:52.840 |

1. When the uid idles, JobScheduler stops early's run (stop reason 11), and the driver gets the stop's timeout.
2. 5.0 s later, the SDK's grace finishes the run: its warning, `- finish:`, `- jobFinished`.
3. At the lift, Android runs early's job again. The SDK logs the run received, and cancels its job in the same millisecond.
4. JobScheduler stops the cancelled run (stop reason 1). The driver gets a second timeout 1 to 4 ms after that stop, for a run it never received. The grace finishes that run 5 s on.

**What the driver saw,** its `app=event=` lines by task:

| | FIX, `4.1.1-master-712b14c` | WO-016, `4.1.1-WO-016-511dbb1` |
|---|---|---|
| React Native, Cordova, Flutter | fetch early 1, fetch late 1, timeout early 2 | fetch early 2, fetch late 1, timeout early 1 |
| Capacitor | fetch early 1, fetch late 1, timeout early 2 | fetch early 1, timeout early 1 |

Capacitor's plugin in WO-016's sweep was `7075d57`, before WO-017's D1 (a), so its frozen page got neither the retry nor late. At FIX (`5bef295`) its frozen page gets events.

**The rows.**
- **The withheld step, all four:** fetchFinished 2 (pinned 0), jobFinished 2 (1), fetchTimeouts 2 (1), jobStopped 2 (1), from `summary.txt`. The pins are `restricted-settle-android.yaml:185-190`. `jobStops` reads `-606182790:canceled=1,-606182790:constraints=1`.
- **React Native's first step,** `restricted-settle`, whose driver's finishes wait on paused timers: the same chain. Stop 16:19:16.335, grace 16:19:21.344, retry and cancel 16:20:29.911, timeout n=2 16:20:29.919. fetchTimeouts 2 and jobStopped 2, pinned 1 each (`:141-142`). Capacitor, Cordova and Flutter finish early before the uid idles, so nothing is stopped there, and pass.
  - The same fetchTimeouts 2 at `399765c` was the SDK's 60 s timer, which WO-016 cancels at the stop (`:36-40`). At FIX the second timeout is the cancel's stop's. jobStopped tells them apart: 1 then, 2 now.
- **Why the delivery rows still pass:** fetchReceived, fetchTally and its two halves count the SDK's `- Background Fetch event received:` (`:42-43`; `fetch_pack.py:1075`), and `deliveredAfterLiftMs` times the first delivery line after the lift (`fetch_pack.py:1818-1825`). The cancelled retry logs that line. The driver's view, `driverTally` (`fetch_pack.py:1617-1623`), and `jobsCancelled` (`:1594-1599`) are not pinned in this scenario.

The raw lines, quoted because the files are gitignored. A selection: each line starts with its line number in the file.

```text
FIX 20261215-155316, React Native, restricted-settle-withheld, logcat.txt
 432  12-15 16:21:30.805 D/TSBackgroundFetch(27325): - Background Fetch event received: com.transistorsoft.fetchlab.early
 447  12-15 16:21:58.984 D/TSBackgroundFetch(27325): - onStopJob: com.transistorsoft.fetchlab.early (stopReason: 11)
 448  12-15 16:21:58.984 D/TSBackgroundFetch(27325): [BGTask] timeout: com.transistorsoft.fetchlab.early
 449  12-15 16:21:58.986 I/ReactNativeJS(27325): LAB app=event=timeout n=1 taskId=com.transistorsoft.fetchlab.early
 454  12-15 16:22:03.997 W/TSBackgroundFetch(27325): [BGTask] com.transistorsoft.fetchlab.early not finished 5000 ms after its timeout: the SDK finishes it. Call finish(taskId) in your onTimeout callback.
 455  12-15 16:22:03.997 D/TSBackgroundFetch(27325): - finish: com.transistorsoft.fetchlab.early
 456  12-15 16:22:03.997 D/TSBackgroundFetch(27325): - jobFinished
 599  12-15 16:23:12.702 D/TSBackgroundFetch(27325): - Background Fetch event received: com.transistorsoft.fetchlab.early
 600  12-15 16:23:12.702 I/TSBackgroundFetch(27325): - cancel taskId=com.transistorsoft.fetchlab.early, jobId=-606182790
 602  12-15 16:23:12.703 D/TSBackgroundFetch(27325): - onStopJob: com.transistorsoft.fetchlab.early (stopReason: 1)
 603  12-15 16:23:12.703 D/TSBackgroundFetch(27325): [BGTask] timeout: com.transistorsoft.fetchlab.early
 606  12-15 16:23:12.704 W/JobScheduler(  668): Job didn't exist in JobStore: 84c2c41 #u0a233/-606182790 com.transistorsoft.fetchlab.react/com.transistorsoft.tsbackgroundfetch.FetchJobService
 608  12-15 16:23:12.705 I/ReactNativeJS(27325): LAB app=event=timeout n=2 taskId=com.transistorsoft.fetchlab.early
 613  12-15 16:23:17.706 D/TSBackgroundFetch(27325): - finish: com.transistorsoft.fetchlab.early

FIX, the same cell, jobscheduler.txt (the step's end read; early's job is no longer registered)
1571       -2m05s923ms   START: #u0a233/-606182790 com.transistorsoft.fetchlab.react/com.transistorsoft.tsbackgroundfetch.FetchJobService
1572       -1m37s740ms    STOP: #u0a233/-606182790 com.transistorsoft.fetchlab.react/com.transistorsoft.tsbackgroundfetch.FetchJobService constraints
1574         -24s026ms   START: #u0a233/-606182790 com.transistorsoft.fetchlab.react/com.transistorsoft.tsbackgroundfetch.FetchJobService
1575         -24s022ms    STOP: #u0a233/-606182790 com.transistorsoft.fetchlab.react/com.transistorsoft.tsbackgroundfetch.FetchJobService canceled

WO-016 20261215-115855, React Native, restricted-settle-withheld, logcat.txt
 559  12-15 12:03:01.422 D/TSBackgroundFetch( 9708): - onStopJob: com.transistorsoft.fetchlab.early (stopReason: 11)
 561  12-15 12:03:01.423 I/ReactNativeJS( 9708): LAB app=event=timeout n=1 taskId=com.transistorsoft.fetchlab.early
 616  12-15 12:04:15.093 D/TSBackgroundFetch( 9708): - Releasing the previous run, never finished: com.transistorsoft.fetchlab.early
 617  12-15 12:04:15.093 D/TSBackgroundFetch( 9708): - jobFinished
 618  12-15 12:04:15.093 D/TSBackgroundFetch( 9708): - Background Fetch event received: com.transistorsoft.fetchlab.early
 620  12-15 12:04:15.095 I/ReactNativeJS( 9708): LAB app=event=fetch n=2 taskId=com.transistorsoft.fetchlab.early
```

### The code path (PROVEN at `712b14c`)

1. **The stop.** `FetchJobService.onStopJob` (`FetchJobService.java:64-86`):
   - it finds the listed BGTask (`:76`), cancels its timer (`:81`) and hands the timeout (`:82` → `BGTask.onTimeout`, `BGTask.java:237-268`);
   - outside headless mode with a fetch callback, `onTimeout` calls the bridge's `onTimeout` (`:248`) and starts WO-017's grace (`:249`);
   - onStopJob returns `true` (`FetchJobService.java:85`), so JobScheduler keeps the job to run it again.
2. **The grace's finish ends the one-shot.** 5 s later, if the run is still unfinished and still the listed one, the grace calls `BackgroundFetch.finish(taskId)` (`BGTask.java:140-149`, the call at `:147`).
   - That finishes the BGTask (`BackgroundFetch.java:202-205`; `BGTask.finish()`, `BGTask.java:109-122`). JobScheduler drops its `jobFinished` as stale (WO-016).
   - Then, for a config that is not periodic, it destroys the persisted config and removes it from `mConfig` (`BackgroundFetch.java:207-214`; `BackgroundFetchConfig.destroy`, `BackgroundFetchConfig.java:246-263`).
   - Nothing there asks whether JobScheduler holds a retry.
3. **The retry is received, then cancelled.**
   - `onStartJob` (`FetchJobService.java:22-62`) makes a BGTask, whose constructor arms its 60 s timer (`BGTask.java:88`), and calls `onFetch` (`FetchJobService.java:59`).
   - `onFetch` finds no older run to release (`BackgroundFetch.java:239-243`), lists the new one (`:244`), logs it received (`:245`) and calls `doFetch` (`:263`). The lab app's `mConfig` still holds other configs, so nothing is reloaded (`:246-261`).
   - `doFetch` finds no config (`:285`) and cancels the job (`:287-290` → `BGTask.cancel`, `BGTask.java:306-319`). It neither delivers the run nor ends the BGTask it was handed, which stays listed with its timer armed.
4. **The cancel's stop hands the app a timeout.** JobScheduler stops the cancelled run (stop reason 1; WO-016 traced this in AOSP). onStopJob finds the BGTask that step 3 left listed (`FetchJobService.java:76`) and times it out (`:82`). Its `jobFinished` meets a job already gone (JobScheduler's "Job didn't exist in JobStore", line 606 above). The grace finishes the run 5 s later; that `finish(taskId)` finds no config to end.

**The design this breaks.**
- WO-016's release ends an older run with `BGTask.finish()`, "not finish(taskId), which would end a one-shot's config" (`BackgroundFetch.java:236-238`).
- WO-017's grace ends a run as the app would, with `finish(taskId)`. Its D2 (a) knew a one-shot's config goes with it ("a one-shot's config is gone", WO-017 `:96`), not that JobScheduler may still hold a retry that needs it. It foresaw only this step's finish and `jobFinished` counts changing (WO-017 `:275`).

**Why WO-016's label delivered the retry (MEASURED, sweep `20261215-115855`).** With no grace, the stopped run stayed listed and unfinished, so its config stayed. At the lift, `onFetch` released it with `BGTask.finish()` (`- Releasing the previous run`), `doFetch` found the config, and React Native's, Cordova's and Flutter's drivers got the retry (above).

### Point (b): `doFetch`'s cancel hands out a timeout (PROVEN; MEASURED on this route)

Whatever ended the config, the no-config branch (`BackgroundFetch.java:287-290`) cancels the job of a run that `onFetch` has already listed, and leaves the run listed with its timer armed.
- **On the JobScheduler path,** the cancel's stop times it out (step 4; MEASURED).
- **On the alarm path** (`forceAlarmManager`) no stop comes, so its own timer times it out 60 s after the delivery (`BGTask.java:88`, `:237-250`). INFERRED from source; NOT RUN.

Other routes into the branch:
- **A run that `stop(taskId)` overtakes** while it starts. INFERRED, a narrow race.
- **WO-013's route:** a task that an earlier process scheduled runs in a process whose `configure()`, or another `scheduleTask()`, filled `mConfig` first.
  - `onFetch` reloads persisted configs only into an empty map (`:246-261`), and `getConfig` reads only the map (`:314-318`).
  - No bridge reloads them: the four bridges' Android sources at the pins have no `BackgroundFetchConfig.load` and no `onBoot`.
  - WO-013 recorded it (`WO-013-stop-no-arg-scope.md:75`, INFERRED there). PROVEN here as a path; NOT RUN. See Out of scope.

**History:** `onFetch` has listed a run before `doFetch` looks at its config since `16030b7` (2020-02-06). `786b557` (2020-02-21) made the cancel go by jobId, as a silent fallback (WO-002 `:48`).

### Point (c): an app that finishes in onTimeout goes the same way without WO-017 (PROVEN in source; not run)

- **Every bridge's default onTimeout calls `finish(taskId)` at once:** React Native `index.js:39-45` (the call at `:43`), Capacitor `src/index.ts:186-192` (`:190`), Cordova `src/typescript/index.ts:83-89` (`:87`), Flutter `lib/background_fetch.dart:449-455` (`:453`).
- **And they tell the app to do the same.** The JS bridges' warning, when no onTimeout is given, says to "immediately call BackgroundFetch.finish(taskId)" (React Native `index.js:40`, Capacitor `src/index.ts:187`, Cordova `src/typescript/index.ts:84`). Flutter's doc examples say the same (`lib/background_fetch.dart:441`).
- **Each bridge's native `finish` is `BackgroundFetch.finish(taskId)`,** the method the grace calls: React Native `RNBackgroundFetchModule.java:87-90`, Capacitor `BackgroundFetchPlugin.java:137-142`, Cordova `CDVBackgroundFetch.java:103-107`, Flutter `BackgroundFetchModule.java:227-233`.
- **So an app's finish between the stop and the retry runs step 2's code, and steps 3 and 4 follow.** Only the caller differs from the measured chain, and the timing: at once, not 5 s on. WO-016's Diagnosis item 3 says the same for `399765c`.
- **A late finish does it too.** The destroy runs whether or not `finish(taskId)` found a listed BGTask (`:207-214` after `:202-205`). So does a finish that waits until the app is next opened: a React Native app's paused timer, or a frozen WebView page's held timers (WO-017).
- **Headless mode** has no grace: `onTimeout` starts it only outside headless mode (`BGTask.java:245-250`).
  - A headless task's own `finish(taskId)` ends the config the same way.
  - At the cancel's stop, `onTimeout`'s headless branch finds no config, logs `[BGTask] failed to load config for taskId`, and finishes the run (`:263-266`). So the retry is lost, and the app gets no event for it.
  - PROVEN in source; NOT RUN.
- **Not run in the lab.** No step finishes a stopped run before its retry:
  - the withheld step finishes nothing;
  - React Native's and the WebView drivers' finishes go through `setTimeout`, even at 0 ms (`labs/platforms/react-native/app/index.js:48-68`), and those timers are held in the background;
  - in the first step, Flutter's driver finishes before the stop.

  A Flutter cell that withholds only the fetch's finish would take this route: its Dart timer runs (`labs/platforms/flutter/app/lib/main.dart:92`; WO-017 `:293` keeps Flutter as a control for that reason). That is INFERRED; see the Test plan.

### How long it has been so (PROVEN in git)

- **Before `fbae69c` (2021-02-08)**, `doFetch` destroyed a one-shot's config as it delivered the run (`fbae69c^:…/BackgroundFetch.java:254-259`). Every retry of a stopped one-shot was cancelled, silently: onStopJob handed no timeout then.
- **`fbae69c`** moved the destroy into `finish(taskId)` and had onStopJob hand a timeout. Since then the retry is delivered only when nothing finished the stopped run before it; otherwise its cancel hands the app a timeout. So point (c) is in the released 4.1.1 (`399765c`).
- **`668cd09`** (WO-017, merged in `712b14c`): outside headless mode, with a fetch callback, the SDK itself finishes every stopped run 5 s after its timeout. **That is the regression.** Apps that never finished a stopped run got its retry at 4.1.1 and on WO-016's label, and lose it at `712b14c`. MEASURED by the two sweeps.

### Who is affected (INFERRED from the above)

- **Apps with one-shot tasks** (`scheduleTask`, `periodic: false`) on JobScheduler, not `forceAlarmManager`, whose run JobScheduler stops. The stop can come from:
  - the background restriction, when the uid idles (this scenario);
  - a constraint the task asked for, lost mid-run (`BGTask.java:180-184`, `:201-204`);
  - quota, standby or preemption.

  How often JobScheduler stops a one-shot in the field is NOT CHECKED.
- **At `712b14c`, outside headless mode,** every such app loses Android's retry and gets a timeout with no fetch before it.
- **At 4.1.1,** only the apps that finished the stopped run before the retry did, which the bridges' default onTimeout does.
- **Not affected:**
  - the fetch task and periodic tasks, whose config a finish keeps (`BackgroundFetch.java:209`; the fetch task is always periodic, `BackgroundFetchConfig.java:294-296`);
  - the alarm path, which has no stop and so no retry.

## Proposed fix

**Change 1 (point a): a one-shot keeps its config while JobScheduler holds a retry of it.**
- **Mark the retry.** `FetchJobService.onStopJob` asks for the retry (`:85`). When it finds the run listed, it marks that taskId "retry pending", before it hands the timeout (`:82`): an app may call `finish(taskId)` inside its onTimeout callback.
- **Keep the config while marked.** `BackgroundFetch.finish(taskId)` keeps a one-shot's config while its taskId is marked (`:207-214`), and logs that it does. It finishes the BGTask as today.
- **Clear the mark:**
  - when `doFetch` delivers the next run of that taskId. That run's own finish then ends the one-shot as today, unless it too was stopped;
  - on `stop(taskId)`, `stop()` and `scheduleTask()` of the taskId, which cancel the job.
- **The mark is per taskId, not on the BGTask.** A late `finish(taskId)`, after the grace or WO-016's release has unlisted the run, finds no BGTask, and must still keep the config.
- **In memory only.** If the process dies before the retry, the mark goes with it. The config is still persisted, though, so a fresh process reloads it into its empty map (`:246-261`) and delivers the retry, unless the app's `configure()` filled the map first (WO-013's route, Out of scope). INFERRED.
- **Its cost.** If Android never runs the retry, for instance after a force stop, which removes the app's jobs (INFERRED; AOSP NOT CHECKED), the config stays persisted, unused, until the app's next `stop(taskId)`, `stop()` or `scheduleTask()` of that taskId.
- **The grace does not change** (`BGTask.java:147`). With Change 1, its `finish(taskId)` and the app's do the same right thing. So do the SDK's own finishes in the headless branch (`BGTask.java:261`, `:265`) and in `doFetch` (`BackgroundFetch.java:309`).
- **The docs:** a CHANGELOG line and, if wanted, one line for `scheduleTask`. On Android, a one-shot that the OS stops before it finishes runs again later, so its `onTimeout` may not be its last event. The docs say nothing on this today (grep of `docforge/db/BackgroundFetch.scheduleTask.yaml`, `TaskConfig.periodic.yaml` and `BackgroundFetch.finish.yaml`).

**Change 2 (point b): `doFetch`'s no-config branch ends the run it was handed.**
- **Finish, then cancel.** Before it cancels the job (`BackgroundFetch.java:287-290`), it finishes the BGTask with `BGTask.finish()`: timer and grace cancelled, completion handler run, unlisted.
- **A warning** names the taskId: a run arrived that has no config, so its job is cancelled.
- **What the app sees:** JobScheduler's stop for that cancel then finds nothing listed (`FetchJobService.java:76`), and on the alarm path no timer is left. The app gets no timeout for a run it never got.
- **The cancel stays.** It is what stops an orphaned periodic job or repeating alarm from coming back.
- **The "event received" line stays where it is** (`:245`). It is the SDK's receipt, which support logs and the lab read. The warning says the run went no further.

**Decisions:**

| | Decision | Options | Recommendation |
|---|---|---|---|
| D1 | What a finish does to a stopped one-shot (point a, and so point c) | (a) Change 1: every finish keeps the config until the retry is delivered. This is WO-016's D2 (c), widened to every finish. (b) A stopped one-shot is final: onStopJob returns `false` for a one-shot, so no retry comes and the finish's destroy is right. This is WO-016's D2 (b). (c) Only the SDK's grace keeps the config; the app's own finish still ends the one-shot, as at 4.1.1 | (a). onStopJob's `true` asks Android for the retry, so the SDK must not end what the retry needs. One rule covers the grace and the app, and the docs' "finish in onTimeout" no longer costs the retry. (b) drops the work of every stopped one-shot, including what 4.1.1 delivered. (c) restores 4.1.1 exactly, point (c) included, and it still needs Change 1's mark: without it, the grace after a timer's timeout, where no retry is coming, would leave the config behind |
| D2 | `doFetch`'s no-config branch (point b) | (a) Change 2. (b) No change: with D1 (a) or (b), this route no longer reaches it | (a). The branch has other routes (Diagnosis, point b), and a timeout for a run never delivered misleads every app that gets one |
| D3 | The release | (a) Hold 4.1.2 until this lands; then 4.1.2 is that master plus WO-015's tests, swept again. (b) 4.1.2 from `712b14c` as planned (WO-015's D7); this in 4.1.3. (c) 4.1.2 from `ab954a5`, on a release branch, without WO-017; WO-017 and this in 4.1.3 | Your call (below) |

**D3, plainly: 4.1.2 as planned ships this defect.**
- WO-015's D7 now makes 4.1.2 native master `712b14c` plus WO-015's tests (WO-015 Log, 2026-12-15, "FIX moves to `712b14c`").
- Under WO-015's D4 (a), 4.1.2 reaches every app on a `4.1.+` pin the next time it resolves its dependencies, with no plugin release: React Native 4.4.1+, Capacitor 8.1.1+, Flutter 1.6.1+ and Cordova 7.3.0+ (WO-015 `:130`, `:137`).
- **(a) costs time.** WO-015's fix for transistorsoft/react-native-background-fetch#583 waits for this one and for a re-sweep. This change is two methods in `BackgroundFetch.java` and one in `FetchJobService.java`, with their tests.
- **(b) ships a known regression** to those apps until 4.1.3. A one-shot stopped and left unfinished for 5 s loses the retry that 4.1.1 delivered. Every stopped one-shot's cancelled retry hands its app a timeout with no fetch, as at 4.1.1.
- **(c) takes a release branch** cut from `ab954a5` (native master with WO-016, before WO-017), as WO-015's D7 foresaw when WO-017 merged. `ab954a5`'s AAR equals WO-016's label's, which WO-016's sweep measured, but WO-015's FIX sweep now covers `712b14c` (WO-015 Log, "FIX moves to `712b14c`"). (c) also holds back WO-017: the SDK's end to a run that a frozen page holds open, with JobScheduler's wake lock (`BGTask.java:133-137`).

**Decided** by Chris, 2026-12-16 ("Approve as recommended", to "Approve WO-019 as recommended, holding 4.1.2 for it?"):
- D1 (a): every finish keeps a stopped one-shot's config until its retry is delivered (Change 1).
- D2 (a): `doFetch`'s no-config branch finishes the run it was handed, then cancels the job (Change 2).
- D3 (a): 4.1.2 waits for this. It then ships from native master with this change and WO-015's tests, after the Android board is swept again on it (Verification). D3 had no recommendation here; the question put to Chris named (a).

**The anchor `WO-019`:**
- `// (WO-019)` at each change;
- tests named `testWO019…`;
- a `CHANGELOG-Android.md` entry carrying `(WO-019)`;
- the lab variant `WO-019`.

## Scope check

- **`BackgroundFetch.finish(taskId)`'s callers** all go through Change 1. For a periodic config, a run that was not stopped, or the alarm path, nothing changes. The callers:
  - the bridges: React Native `RNBackgroundFetchModule.java:87-90`, Capacitor `BackgroundFetchPlugin.java:137-142`, Cordova `CDVBackgroundFetch.java:103-107`, Flutter `BackgroundFetchModule.java:227-233`, and Flutter's headless error paths (`HeadlessTask.java:105`, `:146`, `:156`, `:193`);
  - the SDK: the grace (`BGTask.java:147`), the headless `onTimeout` (`:261`, `:265`), and `doFetch`'s headless branch with no job service (`BackgroundFetch.java:309`).
- **`onStopJob`** gains the mark. Its timeout and its `true` stay, so WO-016's Change 1 and D2 stand.
- **`doFetch`:** only the no-config branch changes. The branches after it (`:292-311`) do not.
- **`stop(taskId)` and `stop()`** cancel only the jobs of configs in the map (`BackgroundFetch.java:151-177`). Today, once a finish has ended a stopped one-shot's config, the app's `stop(taskId)` leaves its retry with JobScheduler, which `doFetch` then cancels. With Change 1 the config is still there, so `stop(taskId)` cancels the retry. PROVEN in source.
- **WO-016's release** (`:236-243`) and **WO-017's grace** (`BGTask.java:133-158`) are unchanged.
- **Threads.** onStopJob runs on the main looper, and a bridge's `finish(taskId)` on the bridge's thread (NOT CHECKED per bridge; WO-016). The mark must be safe across them, for instance under `mConfig`'s lock.
- **Tests.** `TSBackgroundFetchTest`'s WO-016 and WO-017 sections use a periodic task, "so a finish leaves its config" (`:679`). `testWO017TimeoutEndsUnfinishedRun` asserts that a periodic task keeps its config (`:849`). No test runs a one-shot through a stop.
- **Bridges** and **iOS:** no change.

## Platform parity

- **Android:** affected, as in the Diagnosis.
- **iOS: not affected in this way.** PROVEN in source at `712b14c`.
  - **There is no retry for the SDK to lose.** An expired processing task gets its timeout from the expiration handler (`TSBGTask.m:208-213` → `onTimeout`, `:239-248`). The SDK submits again only a periodic task (`execute`, `:221-226`). Whether iOS itself launches an expired request again is NOT CHECKED.
  - **A one-shot's `finish:` destroys it,** Android's rule (`:250-260`; `destroy`, `:277-294`). It is consistent there, because nothing asked for a retry.
  - **There is no stray timeout.** A launch that finds no task completes the OS task with NO and hands the app nothing (`TSBGTask.m:34-40`).
  - **There is no grace.** WO-017's D2 is Android-only (WO-017, Platform parity).

## Test plan

**Robolectric: the red/green proof.** The tests go in `TSBackgroundFetchTest`, in a section marked `(WO-019)` after WO-017's.
- **Fixture:**
  - a foreground app, as `wo016Configure` (`:680-698`), with a one-shot from `scheduleTask` (`periodic: false`, not a fetch task);
  - a callback that counts fetches and timeouts;
  - runs through `onFetch`, with the config's job id (`getJobId()`, the taskId's hash: `BackgroundFetchConfig.java:302-307`);
  - the stop through `FetchJobService.onStopJob`, as `wo016Stop` (`:705-712`).
- **Red at `712b14c`:**
  - `testWO019GraceFinishKeepsStoppedOneShot`: run, stop, then past the grace.
    - Expected: the SDK's finish ran, and the config is still there. A retry through `onFetch` reaches the callback (fetches 2, timeouts 1), and the job is still pending (`getPendingJob`, as `:656-658`).
    - Today: the config is gone, fetches 1, the job cancelled.
  - `testWO019AppFinishOnTimeoutKeepsStoppedOneShot` (point c): the callback calls `finish(taskId)` in onTimeout. The same expectations.
  - `testWO019LateFinishKeepsStoppedOneShot`: the grace, then the app's `finish(taskId)` with nothing listed. The config stays.
  - `testWO019NoConfigRunHandsNoTimeout` (point b): a run for a taskId that has no config.
    - Expected: it is not listed after `onFetch`, and its completion handler ran once. Neither the stop that follows nor `MAX_TIME` hands a timeout.
    - Today: it stays listed, and the stop hands one.
- **Guards that pass today:**
  - `testWO019RetryFinishEndsOneShot`: the retry, not stopped, is finished, and the config is destroyed.
  - `testWO019TimerTimeoutEndsOneShot`: no stop. The timer's timeout, then the grace, and the config is destroyed.
  - WO-016's and WO-017's tests, unchanged.
- **Order:** run the reds at `712b14c` first and record which fail (MEASURED). Then run them green on the fix, with the whole class and `./forge verify android`.
- Whether Robolectric's JobScheduler keeps the job through the simulated stop, for the `getPendingJob` assertion, is NOT CHECKED.

**Lab: designed, not run.**
- **Offline first.** Add `driverTally` and `jobsCancelled` pins to both steps of `restricted-settle-android`, and re-score the existing captures with `./labkit summarize`. FIX's (`20261215-155316`) must read red on them, and WO-016's (`20261215-115855`) green, Capacitor's frozen page aside.
- **The fix's label** (`4.1.1-WO-019-<sha>`, variant `WO-019`), all four bridges, Lab1 and Lab2. PREDICTED for the withheld step:
  - fetchTimeouts 1 and jobStopped 1;
  - fetchFinished 1 and jobFinished 1, from the grace's finish of the stopped run. The pin moves from 0 to 1, as WO-017 `:275` said the finish rows would;
  - graceFinishes 1;
  - driverTally `fetch:early=2`, `fetch:late=1`, `timeout:early=1`, and jobsCancelled `-`.
- **React Native's first step:** fetchTimeouts 1 and jobStopped 1, as pinned, and its driver gets early's retry.
- **Point (c) in the lab:** a third step, the withheld step with the timeout's finish left on (`withholdFinish: true`, `finishOnTimeout` at its default).
  - Flutter's driver would finish the stop's timeout at once. So FIX would read driverTally `timeout:early=2`, jobsCancelled `-606182790` and graceFinishes 0, and the fix `fetch:early=2`.
  - The other bridges' finishes wait on held timers, so they take the grace's route.
  - All INFERRED. The scenario is outside the default suite (`fetch_pack.py:98-104`), so only a named sweep runs it.
- **WO-018** (draft): this scenario leaves early to its own delay, which the device's one delay alarm can push past the uid's idle. Check a red cell's timing against WO-018 before reading it as the SDK's. If WO-018 lands first, these predictions hold for forced runs (INFERRED).

## Out of scope

Each of these is its own work order, if wanted:
- **WO-013's route into the no-config branch** (Diagnosis, point b). A task from an earlier process, run where `configure()` filled the map first, is cancelled: a periodic one for good. Change 2 makes it say so in a warning instead of a timeout. The lost run is the other work order's, for instance through a lookup of the taskId's persisted config before deciding there is none.
- **`finish(taskId)` cannot name a run** (WO-016, item 1). A late finish for a stopped run that comes after its retry was delivered ends the retry. Unchanged.
- **The duplicate filter** (`FetchJobService.java:36-52`) drops a run that starts within 5 s of the last run of its taskId (WO-016, Out of scope). A retry dropped that way would leave Change 1's kept config behind.
- **What iOS does with an expired one-shot request** (Platform parity).
- **WO-018's lab timing.**

## Not an acceptable shortcut

- **Re-pinning `restricted-settle-android` to the red values:** fetchFinished 2, jobFinished 2, fetchTimeouts 2 and jobStopped 2 in the withheld step, or fetchTimeouts 2 and jobStopped 2 in React Native's first step. Those values are a lost retry and a timeout for a run never delivered, written down as expected. Only the fix's values go in (Test plan).
- **Leaving the delivery rows on the SDK's line alone.** fetchTally counts `- Background Fetch event received:`, which the cancelled retry logs, and that is how FIX's lost retry passed those rows. Pin the driver's view (`driverTally`) and `jobsCancelled` as well.
- **Switching only the grace to `BGTask.finish()`,** as WO-016's release does:
  - after a timer's timeout, with no stop and no retry coming, it would leave a finished one-shot's config behind for good;
  - a late `finish(taskId)` from the app, after the grace, would still end the config before the retry;
  - point (c) would stay.
- **Marking only the BGTask as stopped.** Once the grace or the release has unlisted it, `finish(taskId)` finds no BGTask to ask, and ends the config.
- **Listing a run only once its config is found** (moving `addTask` past the check). The BGTask's timer, armed by its constructor (`BGTask.java:88`), still times it out 60 s later, because `onTimeout` checks only `mFinished` and `mTimedout` (`:239`). And nothing runs its completion handler, so an alarm run's wake lock is held to its own timeout (`FetchAlarmReceiver.java:19-22`).
- **Dropping the timeout in onStopJob for stop reason 1.** `getStopReason()` is API 31+, and the run that `doFetch` left listed would still need ending. Change 2 ends it where it is made.
- **Delivering a run that has no config.** The config is how `stop(taskId)` and a finished one-shot say "no more", and the headless branches need it (`BackgroundFetch.java:296-311`).
- **Reverting WO-017's grace.** That brings back the run a frozen page holds open, with JobScheduler's wake lock and, past 10 minutes, the app's timeout quota (`BGTask.java:133-137`). Point (c) would stay.
- **Returning `false` from onStopJob for every run** (WO-016's list). It changes the periodic fetch too. For one-shots only, it is D1 (b).
- **Fixing it in the bridges,** for instance by dropping a timeout that has no fetch before it. That makes four copies, covers no native consumer, and loses the retry all the same.

## Verification

- [x] D1, D2 and D3 decided (Log, 2026-12-16)
- [x] `testWO019…` red at `712b14c` where expected and green on the fix; `TSBackgroundFetchTest` passes whole; `./forge verify android` (red at `4520549`, whose main sources are `712b14c`'s: five red, two guards green; then 58 of 58, and 59 of 59; six mutants each killed: Log, 2026-12-16)
- [x] Offline: the new pins read FIX's `20261215-155316` captures red and WO-016's `20261215-115855` captures green (Capacitor's frozen page aside, as predicted: Log, 2026-12-16)
- [x] Lab: `restricted-settle-android` PASS on all four bridges on variant `WO-019`, on Lab1 and Lab2; FIX (`712b14c`) red where predicted (sweeps `20261216-112434` and `20261216-110700`: Log, 2026-12-16)
- [x] Lab: point (c)'s step on Flutter, red at FIX and green on the fix (and on Capacitor and Cordova, whose drivers' finishes ran before the page froze: Log, 2026-12-16)
- [x] D3 (a), before 4.1.2 ships: the Android board (18 scenarios on four bridges, as FIX's on 2026-12-15) swept on the release candidate's label, green or each red explained in a work order (FIX at `ff3757b`, `4.1.1-master-ff3757b`: sweep `20261216-114433`, PASS 72 of 72: Log, 2026-12-16)
- [x] `CHANGELOG-Android.md` entry carries `(WO-019)` (`2341777`)
- [x] Platform parity: iOS not affected, as cited (`ios/` unchanged at `4520549`, the cited lines re-read: Log, 2026-12-16)

## Log

- 2026-12-15 — **Created (draft)** at the request of the WO-015 session, from its FIX sweep `20261215-155316`.
  - **Checked by hand while writing:**
    - every native line at `712b14c`, and that `ios/` is unchanged since `399765c`;
    - the bridges' lines at fetch-forge `8463ef2`'s pins;
    - FIX's `logcat.txt` and `summary.txt` on all four bridges, both steps, and React Native's withheld end read (`jobscheduler.txt`);
    - WO-016's withheld `logcat.txt` on all four bridges, and React Native's first step;
    - the git history behind `fbae69c`, `786b557` and `16030b7`;
    - the stop reasons in `android.jar` API 36.
  - **Not re-read:** AOSP. WO-016's citations stand, and both sweeps measured what they say.
  - **Not done:** nothing run on a device; no branch, no code, no scenario changed.
- 2026-12-16 — **The captures' paths point at their copies** in `labs/baselines/2026-12-15-WO-015-test-gaps/` (Citations), after `gallant-williamson-a66920` was deleted. The quoted lines are unchanged.
- 2026-12-16 — **Approved by Chris** ("Approve as recommended", to "Approve WO-019 as recommended, holding 4.1.2 for it?"), with the recommended decisions:
  - D1 (a): Change 1, every finish keeps a stopped one-shot's config until its retry is delivered;
  - D2 (a): Change 2, `doFetch`'s no-config branch finishes the run before it cancels the job;
  - D3 (a): 4.1.2 waits for this, then ships from native master with it and WO-015's tests, after the Android board is swept again on it (Verification, a new box). D3 had no recommendation here; the WO-015 session recommended (a), and the question named it.

  WO-015's D7, 4.1.2 from `712b14c`, no longer holds, and WO-015's Log says so. Status `approved`. No branch yet.
- 2026-12-16 — **Re-verified at native master `4520549`, then implemented** (worktree `agitated-knuth-4fca31`). Status `in-progress`.
  - **The diagnosis holds.** `712b14c..4520549` changes only `TSBackgroundFetchTest.java` (+35 lines, WO-015's tests), and every native line cited above reads the same. The test file's lines after `:656` moved by 35: `wo016Configure` is now `:715-733`, `wo016Stop` `:740-747`, and WO-016's "so a finish leaves its config" `:714`. `ios/` is unchanged since `399765c` (`git diff --stat 399765c 4520549 -- ios/`: empty), and the iOS lines in Platform parity read as cited.
  - **The points this order left open,** walked through with Chris, who answered "Yes, as recommended":
    - the mark is a set of taskIds in `BackgroundFetch`, under `mConfig`'s lock. `onStopJob` sets it, when it finds the run listed, before the timeout. It is cleared when `doFetch` finds the config of a run of that taskId (every branch, headless too), and by `stop(taskId)`, `stop()` and `scheduleTask()`. A periodic task is marked too, which changes nothing for it.
    - `finish(taskId)` of a marked one-shot logs `- Keeping the config of <taskId>: JobScheduler stopped its run and will run it again`. The line does not start `- finish:`, so the lab's `fetchFinished` does not count it.
    - Left as is: an app's `finish(taskId)` that crosses JobScheduler's stop in the same instant can still end the config before the mark is set. The retry then meets Change 2, so the app gets no timeout, and the app had finished that run. INFERRED.
    - One test beyond the Test plan: `testWO019StopCancelsHeldRetry`, the Scope check's `stop(taskId)` that now cancels the held retry.
    - The docs line: yes, in `docforge/db/BackgroundFetch.scheduleTask.yaml`'s Android section.
    - D3 (a)'s board: native master's merge of this fix is the release candidate. FIX moves to it, and the board is swept on FIX. The point (c) step runs red on FIX at `712b14c` first.
  - **Branch** `fix/WO-019-android-stopped-one-shot-loses-retry` in `native/background-fetch`, from `4520549`.
  - **Red at `4520549`** (MEASURED; its main sources are `712b14c`'s). The seven tests, before the fix: five fail, as predicted, and the two guards pass.
    - `testWO019GraceFinishKeepsStoppedOneShot`: after the grace `config=no persisted=no job=pending fetches=1 timeouts=1`, after the retry `config=no persisted=no job=none fetches=1`: the config gone, the retry not delivered, its job cancelled.
    - `testWO019AppFinishOnTimeoutKeepsStoppedOneShot` (point c) and `testWO019LateFinishKeepsStoppedOneShot`: the same.
    - `testWO019NoConfigRunHandsNoTimeout` (point b): after the run `listed=yes finishes=0`, then `timeouts=1`, from the stop.
    - `testWO019StopCancelsHeldRetry`: `job=pending` after `stop(taskId)`.
    - `testWO019RetryFinishEndsOneShot` and `testWO019TimerTimeoutEndsOneShot`: pass.
    - Robolectric's JobScheduler keeps the job through the simulated stop (`job=pending` after the grace), which the Test plan left NOT CHECKED. So the `getPendingJob` assertions read the SDK's cancel.
  - **Green on the fix:** `TSBackgroundFetchTest` 58 of 58 (51 before, and these 7); `./forge verify android --offline` 59 of 59.
  - **Mutants** (each the fix minus one piece, in a fresh copy of `android/`): all six fail the class.

    | Mutant | Failing tests |
    |---|---|
    | No mark in `onStopJob` | Grace, AppFinishOnTimeout, LateFinish, StopCancelsHeldRetry |
    | The mark kept at the retry's delivery | RetryFinishEndsOneShot |
    | The mark set at every timeout, not at the stop | TimerTimeoutEndsOneShot |
    | No `task.finish()` in the no-config branch | NoConfigRunHandsNoTimeout |
    | No cancel in the no-config branch | NoConfigRunHandsNoTimeout |
    | The config kept only while the run is listed ("Marking only the BGTask") | LateFinishKeepsStoppedOneShot |
  - **The lab, offline.** `restricted-settle-android` pins `driverTally` and `jobsCancelled` in both steps. The withheld step's `fetchFinished` moves 0 → 1, and it pins `graceFinishes` 1. A third step, `restricted-settle-finish-on-timeout`, is point (c). Its Flutter row pins `graceFinishes` 0 and `driverFinishes` `fetch:withheld=3,timeout:ok=1`. On the WebView bridges the page freezes about 60 s after HOME and the stop comes about a second later, so which finish comes first there is not pinned.
    - Re-scored with `./labkit summarize`, read-only, from `labs/baselines/2026-12-15-WO-015-test-gaps/`.
    - **FIX `20261215-155316`:** red on the new pins in the withheld step on all four bridges, and in React Native's first step: `driverTally` `fetch:early=1,fetch:late=1,timeout:early=2`, `jobsCancelled` `-606182790`. The other three bridges' first step passes.
    - **WO-016 `20261215-115855`:** green on the new pins but Capacitor, whose plugin then got no event on the frozen page. The withheld step reads red on `fetchFinished` 1 and `graceFinishes` 1, WO-017's rows, which WO-016's label predates.
    - `./labkit selftest`: PASS (282 checks, the slots selftest, the vendor check).
  - **The docs line,** checked on a site built offline (`UV_OFFLINE=1 ./forge docs site`): all six platforms' `BackgroundFetch` pages render it.
  - **Not done yet:** the commits (Chris sees each diff first), the `WO-019` label and variant, the sweeps, the merges.
- 2026-12-16 — **Committed, swept, merged.** Chris approved the diffs: "Yes, commit all three, then merge after the sweep".
  - **Commits:** native `2341777` on `fix/WO-019-android-stopped-one-shot-loses-retry` (the fix, the seven tests, the CHANGELOG entry); fetch-forge `4499c6c` (the pins, point (c)'s step, the `WO-019` variant, the Log above) and `fd280e3` (the docs line).
  - **FIX at `712b14c`, sweep `20261216-110700`** (MEASURED; RN and Capacitor on Lab2, Flutter and Cordova on Lab1). Red on all four bridges, each mismatch one this order predicted:
    - First step: React Native red on `fetchTimeouts` 2, `jobStopped` 2, `driverTally` `fetch:early=1,fetch:late=1,timeout:early=2` and `jobsCancelled` `-606182790`. The other three pass.
    - Withheld step: all four red on those rows, and on `fetchFinished`, `jobFinished` and `graceFinishes` 2.
    - **Point (c)'s step:** all four red. On Flutter, Capacitor and Cordova the driver's own `finish(taskId)` of the stop's timeout ended early's config, 2-5 ms after the timeout (`app=finish … timeout=true after_ms=0 outcome=ok`). Flutter's `graceFinishes` reads 0 and its `driverFinishes` `fetch:withheld=2,timeout:ok=2`. On the WebView bridges the stop's timeout reached the page before it froze; the cancelled retry's stray timeout came after, and the grace finished it (`graceFinishes` 1). React Native holds its timers, so the grace ended its config.
    - So point (c) is not Flutter's alone: on three bridges the app's own finish, not the grace, ends the config at `712b14c`.
    - The timing rows passed in every step (`fetchTallyBeforeLift`, `deliveredAfterLiftMs`, `historyBetweenMarks`, `jobsAtLift`): not WO-018's delay.
    - The scenario's description said a WebView page freezes before the stop, about a second earlier. This sweep reads the other order, and the description now says so; `graceFinishes` stays unpinned there, a race.
  - **The fix: label `4.1.1-WO-019-2341777`** (AAR sha256 `b0541c7e…`), **sweep `20261216-112434`** (MEASURED; the same devices): **PASS on all four bridges**, in all three steps.
    - Each driver gets early's retry, one timeout, and nothing is cancelled.
    - Every step that stops early logs `- Keeping the config of` once (React Native's first step and every withheld and point (c) step), and no step logs `- No config for`. Each run.json reads native `2341777`, dirty no.
    - Point (c)'s step: the driver's finish kept the config on Flutter, Capacitor and Cordova, 3-6 ms after the timeout (`graceFinishes` 0); the grace kept it on React Native, 5.006 s after (`graceFinishes` 1).
  - **Merged, locally; nothing pushed.**
    - Native master `ff3757b` merges `2341777` (`--no-ff`; its tree is `2341777`'s).
    - fetch-forge master `f06132a` merges this branch, and `ac69e56` bumps the native pointer, `4520549` to `ff3757b`.
  - **FIX moves to `ff3757b`** (`4.1.1-master-ff3757b`, FIX.yaml's note).
    - Its AAR is byte-identical to `4.1.1-WO-019-2341777`'s (`b0541c7e…`).
    - Its Simulator slice is byte-identical to `712b14c`'s (`sha256_sim` `149e24ad…`; beyond `android/`, `712b14c..ff3757b` changes only `CHANGELOG-Android.md`), so FIX's iOS captures stand.
    - `712b14c`'s AAR rebuilt here reads `c9dc93a6…`, FIX.yaml's figure from another worktree: the build is reproducible.
  - **D3 (a)'s board on FIX at `ff3757b`: sweep `20261216-114433`, PASS 72 of 72** (MEASURED; Lab1 and Lab2, `--build all`, 72 min).
    - It ran the 18 Android scenarios on four bridges, as FIX's `20261215-155316` did, with `restricted-settle-android` at its new pins and point (c)'s step. The other 28 cells are iOS scenarios, n/a.
    - Every run.json it wrote (136 steps) reads native `ff3757b`, dirty no. The bridges ran at this branch's pins, each clean: React Native `1085f46`, Capacitor `5bef295`, Cordova `ecfe0e7`, Flutter `1d2543f`.
    - `restricted-settle-android` reads as on WO-019's label. `- Keeping the config of` appears once in each of the nine steps that stop early, and `- No config for` in no step of the board. Point (c)'s step: the driver's finish kept the config on Flutter (5 ms after the stop), Capacitor and Cordova (3 ms); the grace kept it on React Native (5.003 s).
    - Elsewhere the tracked summaries changed only in measured timings, each inside its bound, and in `bootBroadcasts`, which is not pinned.
    - Capacitor master is now `01c0be2`, and fetch-forge master pins it; this branch pins `5bef295`. `01c0be2` changes one line of `src/index.ts`, inside `scheduleTask()`'s branch for a delay that is not a number (`delay === NaN` becomes `Number.isNaN(delay)`). The lab's 25 `scheduleTask` hooks all pass an integer, so no step here reaches it (PROVEN from the diff and the scenarios; not swept at `01c0be2`).
  - **Status `done`:** every Verification box is ticked. 4.1.2's release is Chris's (WO-015's "After 4.1.2" box); its swept label is `4.1.1-master-ff3757b` (AAR sha256 `b0541c7e…`).
  - Raw evidence: `labs/baselines/2026-12-16-WO-019/` (gitignored; README and manifest): both sweeps' full captures, their logs, the JUnit XML, the mutant runs and the offline re-scores. The board's 136 steps and its logs are in `board-20261216-114433/` and `sweeps/sweep-20261216-114433/` there.
- 2026-12-16 — **The types carry this order's docs line.** They lacked it when checked for types 1.0.2; docforge has had it since `fd280e3`.
  - Types `e961f9e`, merged in `7130ba7`, adds it to `scheduleTask()`, `configure()`'s `onTimeout`, `TaskConfig.periodic` and `HeadlessEvent.timeout`.
  - `scheduleTask()` also says when a terminated app's rerun reaches its headless task: only when the task was scheduled with `stopOnTerminate: false` and `enableHeadless: true`.
  - Native `5df3449`, merged in `3aa1d21`, rewords this order's CHANGELOG entry: 4.1.1's case names the app's finish only, since the SDK's 5 s finish is new in 4.1.2.

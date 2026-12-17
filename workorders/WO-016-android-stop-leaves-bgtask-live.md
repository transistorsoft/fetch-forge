---
id: WO-016
title: On Android, JobScheduler's stop does not end the run's BGTask, so its own 60 s timer hands the app a second timeout for the same run, and the stopped BGTask stays listed ahead of the job's next run
status: done
created: 2026-12-15
platforms: [android]
submodules: [native/background-fetch]
branch: fix/WO-016-android-stop-leaves-bgtask-live
issues: []
supersedes: []
---

> **Found by** WO-002's lab step `restricted-settle-android` (WO-002 Log, 2026-12-15: "Adjacent defect, not folded in"), built for WO-015 (react-native-background-fetch#583). It is not what #583 reports, so `issues:` is empty. It was kept out of WO-015 on purpose.
>
> **Evidence markers:** **MEASURED** = seen in a log or capture; **PROVEN** = read in source (the SDK's, a bridge's or AOSP's); **INFERRED** = reasoning, not run; **NOT CHECKED** = not looked at. Only React Native has measured it.
>
> **Citations:**
> - **Native:** `399765c` (Android `tsbackgroundfetch` 4.1.1). Its `android/` and `ios/` are unchanged at native master `916231c`; the four commits since touch only iOS publishing. WO-015's unmerged native fix (`3638115`) adds lines to `BackgroundFetch.java` at `:2`, `:31` and `:210`, so the `BackgroundFetch.java` lines below move when it merges.
> - **Bridges:** fetch-forge `5fd4483`'s pointers: React Native `83ee524`, Capacitor `1e1ebbd`, Cordova `6394125`, Flutter `25d045b`.
> - **AOSP:** `platform/frameworks/base` at `android16-release`; the lab device runs Android 16 (SDK 36).
> - **The capture:** `labs/captures/react-native/restricted-settle-android/FIX/restricted-settle/`, the React Native cell of sweep `20261215-102127` (Lab1, native `399765c`, React Native `82dbc77`).
>   - Its `summary.txt` and `run.json` are in fetch-forge `a1537b6`, along with the WO-002 Log entry.
>   - Its raw `logcat.txt` and `lift-jobscheduler.txt` are gitignored (`labs/.gitignore:9`, `:14`). The lines this work order rests on are quoted below the table in the Diagnosis.
>   - The raw files stay in the `triage-issue-583-bed664` worktree until that worktree is removed. Re-running the scenario regenerates them.

## Diagnosis

**PROVEN in source.** `FetchJobService.onStopJob` (`FetchJobService.java:63-76`):
1. finds the run's BGTask by taskId (`:70`);
2. calls its `onTimeout` (`:72`);
3. calls `jobFinished(params, false)` (`:74`);
4. returns `true` (`:75`).

It never calls the BGTask's `finish()`, so the BGTask outlives the run in two ways:

- **Its timer still runs.** The constructor posts `mTimeoutTask` on the main looper for `MAX_TIME`, 60000 ms (`BGTask.java:28`, `:80-85`). Only `finish()` removes it (`:110-113`). `onTimeout` returns early only for a finished task (`:201`). It sets `mTimedout` (`:202`) but never reads it. So 60 s after the delivery, the timer times the run out a second time.
- **Its entry stays listed.** Only two things take a BGTask out of `mTasks`: `finish()` (`:120`), and `clear()` (`:62-66`), which `stop()` calls when given no taskId (`BackgroundFetch.java:158`).

**MEASURED.** The capture's driver never finished anything (`summary.txt`: fetchFinished 0, jobFinished 0).

| Time | Lines | What happened |
|---|---|---|
| 10:22:20.146 | `logcat.txt:531-532` | early (a 20 s one-shot, job -606182790) delivered: BGTask A, its timer due at 10:23:20 |
| 10:22:48.510 | `:540-542` | `- onStopJob`, `[BGTask] timeout`, the driver's timeout n=1. The uid had idled, 61.1 s after HOME (WO-002 Log). JobScheduler's reason is `constraints` (`lift-jobscheduler.txt:1641`, `:1650`). |
| 10:23:20.165 | `:651-652` | A's own timer: `[BGTask] timeout`, the driver's timeout n=2, 60.0 s after the delivery |
| 10:24:02.103 | `:707`, `:710` | early's retry delivered after the lift: BGTask B, added after A |

- `summary.txt` reads fetchTimeouts 2 and jobStopped 1. The scenario's React Native row pins those values.
- The driver finishes from a `setTimeout` (`labs/platforms/react-native/app/index.js:48-68`), even for a timeout. React Native pauses those timers in the background (WO-002 Log, 2026-12-14), so nothing finished A or cancelled its timer.

The raw lines, quoted here because their files are gitignored. Each line starts with its line number in the file:

```text
logcat.txt
 531  12-15 10:22:20.146 D/TSBackgroundFetch( 6965): - Background Fetch event received: com.transistorsoft.fetchlab.early
 540  12-15 10:22:48.510 D/TSBackgroundFetch( 6965): - onStopJob
 541  12-15 10:22:48.510 D/TSBackgroundFetch( 6965): [BGTask] timeout: com.transistorsoft.fetchlab.early
 542  12-15 10:22:48.512 I/ReactNativeJS( 6965): LAB app=event=timeout n=1 taskId=com.transistorsoft.fetchlab.early
 651  12-15 10:23:20.165 D/TSBackgroundFetch( 6965): [BGTask] timeout: com.transistorsoft.fetchlab.early
 652  12-15 10:23:20.167 I/ReactNativeJS( 6965): LAB app=event=timeout n=2 taskId=com.transistorsoft.fetchlab.early
 707  12-15 10:24:02.103 D/TSBackgroundFetch( 6965): - Background Fetch event received: com.transistorsoft.fetchlab.early

lift-jobscheduler.txt
 484    JOB #u0a215/-606182790: 36a285c com.transistorsoft.fetchlab.react/com.transistorsoft.tsbackgroundfetch.FetchJobService
 510      Enqueue time: -1m13s531ms
 511      Run time: earliest=none, latest=none, original latest=none
 512      Cumulative execution time=+28s367ms
 513      Num system stops: 1
 514      Last failed run: 2026-12-15 10:22:48
1641          -1m13s535ms    STOP: #u0a215/-606182790 com.transistorsoft.fetchlab.react/com.transistorsoft.tsbackgroundfetch.FetchJobService constraints
1650    ID=4483817: inactive since -1m13s535ms, stopped because: cancelled due to unsatisfied constraints
1669        416e399 #u0a215/-606182790 com.transistorsoft.fetchlab.react/com.transistorsoft.tsbackgroundfetch.FetchJobService
```

**The reschedule: MEASURED, and PROVEN in AOSP.** JobScheduler acts on onStopJob's `true`. The `jobFinished(params, false)` sent before it does nothing.
- The engine sends the `true` as soon as onStopJob returns (`JobServiceEngine.java:180-189`). `jobFinished` only posts a message to the same main-looper handler (`:379`, `:406-413`), which is handled after.
- The `true` closes the run, asks for a reschedule (`JobServiceContext.java:855-857`, `:1221-1236`, `:1352-1356`) and clears the run's callback (`:1728`). The posted `jobFinished` then arrives as a stale callback and is dropped (`:782-797`, `:1124-1131`).
- The capture shows the result:
  - a new JobStatus for -606182790, enqueued at the stop, with `earliest=none` and `Num system stops: 1` (`lift-jobscheduler.txt:484`, `:510-514`);
  - the stopped run listed among the recently completed (`:1669`).
- WO-002's review reached the same conclusion (WO-002 Log, 2026-12-15).

**The mirror order: PROVEN in source, NOT MEASURED.**
- An app that has not finished 60 s after the delivery gets the timer's timeout first (`BGTask.java:82`).
- If JobScheduler then stops the job (a constraint, or its execution limit), onStopJob times the run out again, because `mFinished` is still false.
- WO-002's suspected defect 3 noted this order from source ("again only on onStopJob").

**What the stale entry does.** The brief for this work order carried two INFERRED consequences. Both were checked against the code, along with what the first one depends on:

1. **The stopped BGTask captures the next run's finish.** PROVEN in source. The state was MEASURED; the misdirected finish is INFERRED.
   - `addTask` appends (`BGTask.java:41-45`; its only caller is `onFetch`, `BackgroundFetch.java:224`). `getTask` returns the first match (`BGTask.java:32-39`).
   - So when a run starts while a stopped run of the same taskId is still listed, these all reach the stopped one first:
     - `finish(taskId)` (`BackgroundFetch.java:198-201`);
     - `stop(taskId)` (`:162-165`);
     - onStopJob (`FetchJobService.java:70`).
   - A finish meant for the new run therefore finishes the stopped one, whose `jobFinished` (`FetchJobService.java:53-56`) is dropped as stale. The new run's job keeps running and its BGTask stays listed until its own timer hands the app another timeout and the app finishes again.
   - The capture reached that state, but no finish followed, so the misdirected finish was not measured:
     - its log has no `- finish:` line (`BackgroundFetch.java:196` logs every call) and no `- stop`;
     - so A was still listed when B was added at 10:24:02.103.
   - WO-002's suspected defect 3 describes the same shadowing, for a BGTask stranded by a headless class that cannot load.
2. **"A finish that answers the second timeout finishes a stale BGTask": not in the measured order.**
   - There, the second timeout (10:23:20) came before the retry (10:24:02).
   - A finish answering it would have found A, the only entry for early. That is the stopped run's own BGTask, whose `jobFinished` is dropped as stale: the right entry to clean up.
   - It goes wrong only in item 1's order.
3. **"It might cancel the rescheduled one-shot": PROVEN in source and AOSP, but by another route, and without the second timeout. NOT MEASURED.**
   - A `finish(taskId)` for a one-shot ends it: `config.destroy` and `mConfig.remove` (`BackgroundFetch.java:203-210`). `destroy` only clears SharedPreferences (`BackgroundFetchConfig.java:246-263`) and cancels no job.
   - JobScheduler still holds the retry that onStopJob's `true` asked for.
   - When the retry starts, `doFetch` finds no config and cancels the job (`BackgroundFetch.java:264-270` → `BGTask.java:267-273`). It neither delivers the run to the app nor finishes its BGTask.
   - The cancel lands during `onStartJob`, so JobScheduler marks the run cancelled and stops it once `onStartJob` returns `true` (`JobServiceContext.java:1381-1385`, `:1321-1326`, `:1386-1387`, `:1545-1547`; `JobScheduler.java:405-408`).
   - onStopJob then hands the app a timeout for a run it never saw. That BGTask's own timer adds another 60 s later, unless the app finishes it first.
   - Any finish before the retry starts does this, including the one every bridge's default onTimeout sends at once (below). So this reaches more apps than the second timeout does: it is the default path for a stopped one-shot.
   - Whether that retry should run at all is a behaviour decision (D2).

**Who gets the second timeout: INFERRED, from PROVEN source.**
- **The default answer prevents it.** Every bridge's default onTimeout calls `finish(taskId)` at once:
  - React Native `index.js:39-45`;
  - Capacitor `src/index.ts:176-181`;
  - Cordova `src/typescript/index.ts:83-88`;
  - Flutter `lib/background_fetch.dart:444-449`.

  That finish cancels the timer (`BGTask.java:110-113`). An app on the default, or on the documented "immediately call BackgroundFetch.finish(taskId)", gets one timeout.
- **The second timeout reaches an app that has not finished 60 s after the delivery:**
  - an onTimeout that finishes behind a timer or an awaited promise, where timers pause in the background: React Native on Android (WO-002 Log, 2026-12-14), or a WebView about a minute after HOME (WO-002 Log, 2026-12-15; cause NOT CHECKED);
  - an onTimeout that never finishes.

  Those apps also leave the stale entry of item 1.
- **Headless:** each timeout fires a headless event (`BGTask.java:212-220`). So the second timeout starts a second headless task for the same run. React Native's `HeadlessTask` starts a headless JS task for each event (`HeadlessTask.java:35-46`). NOT MEASURED.
- **In the field:** JobScheduler does stop fetch jobs. WO-015's reporter posted a `STOP-P … FetchJobService constraints` for job 999 (WO-015, "Found by"). Whether that app saw a second timeout, and how often stops happen, is NOT CHECKED.

**Not a regression: PROVEN.**
- `fbae69c` (2021-02-08) added both the timer and onStopJob's `onTimeout`.
- `23c92b6` (2026-04-15, Android 4.1.0) added the `mFinished` guard (`BGTask.java:201`), so a timeout after a finish is dropped. Neither commit guards a timeout after a timeout.
- Neither file has changed since `23c92b6`.

## Proposed fix

**Change 1: one timeout per run.**
- **Cancel the timer at the stop.** Before the stop delivers its timeout, it cancels the BGTask's timer. Split the timer's removal out of `finish()` (`BGTask.java:110-113`), so the stop can cancel the timer without finishing the task.
- **Deliver at most one timeout per BGTask.** `onTimeout` returns early when the run has already timed out (`mTimedout`, `:72`). This covers the mirror order.
- **Keep the stopped BGTask listed and unfinished.** The app is still handling the timeout it was just handed. Its `finish(taskId)` must find this BGTask and run the completion handlers added to it after the stop. React Native's headless task adds its end handler later: from a posted runnable, or once React has started (`HeadlessTask.java:55-89`).
- **Leave onStopJob's `true` as it is** (`FetchJobService.java:75`). What JobScheduler should do with a stopped run is D2.
- **Optional: say more at the stop.** Log the taskId, and on API 31+ `params.getStopReason()`. Today's `- onStopJob` (`:65`) names neither, so the capture's stop reason had to come from the JobScheduler dump.

**Change 2: a new run of a taskId releases any older BGTask still listed for it.**
- **Where:** in `onFetch`, before `addTask` (`BackgroundFetch.java:224`), finish any BGTask already listed under the new run's taskId, and log a line.
  - `BGTask.finish()` runs the older task's completion handlers and removes it (`BGTask.java:106-121`).
  - It leaves the config alone, so it does not end a one-shot.
- **Why it is safe:** an older entry belongs to a run that is already over.
  - On the JobScheduler path, JobScheduler never runs two instances of one job at once (INFERRED; not read in AOSP for this work order). The older run's `jobFinished` is dropped as stale.
  - On the alarm path, its wake lock lapsed at `MAX_TIME` + 4 s (`FetchAlarmReceiver.java:21-22`).
- **The cost:** `finish(taskId)` cannot name a run. If the new run starts before the app has finished the stopped one:
  - the stopped run's handlers run then, which ends a headless task still handling its timeout;
  - the app's late finish ends the new run.

  Today the new run's finish ends the stopped one instead (item 1). An app that finishes a timeout at once, as every bridge's default does, meets neither case.

**Decisions:**

| | Decision | Options | Recommendation |
|---|---|---|---|
| D1 | Change 2's reach | (a) any older BGTask for the taskId; (b) only one the stop timed out | (a): one rule. It also covers the alarm path, and ends the shadowing in WO-002's suspected defect 3. |
| D2 | The stopped one-shot's retry (Diagnosis item 3) | (a) its own work order; (b) fold it in: onStopJob returns `false` for a one-shot, so its timeout is final, as a finish already makes it; (c) fold it in: a finish that answers a stop's timeout keeps the one-shot's config, so the retry is delivered | (a). Changes 1 and 2 only remove duplicate timeouts and a stale entry; (b) and (c) change what an app sees for a stopped one-shot. With Change 1, item 3's stray timeout comes once, never twice. |
| D3 | Where it ships | the Android release that carries WO-015, or the patch after it | Your call |
| D4 | The stop used by the all-bridges lab check | `restricted-settle-android`'s uid-idle stop (MEASURED to stop; about 160 s a cell), or `cmd jobscheduler timeout` (NOT CHECKED on the lab image) | The uid-idle stop: it is known to work |

**Decided** by Chris, 2026-12-15 ("Approve as recommended"):
- D1 (a): a new run releases any older BGTask for its taskId.
- D2 (a): the stopped one-shot's retry gets its own work order.
- D4: the uid-idle stop.
- D3 had no recommendation, so it is still open. Decide it at release.

**D3 decided** by Chris, 2026-12-16 ("Yes, record it", to "Record WO-016's D3 as shipping in 4.1.2?"): the fix ships in tsbackgroundfetch 4.1.2, the Android release that carries WO-015 (Log, 2026-12-16).

The anchor id `WO-016` goes in four places:
- `// (WO-016)` at each change;
- tests named `testWO016…`, beside WO-015's `testWO015…`;
- a `CHANGELOG-Android.md` entry carrying `(WO-016)`;
- the lab variant `WO-016`.

## Scope check

- **`onTimeout`** has two callers: the timer (`BGTask.java:82`) and onStopJob (`FetchJobService.java:72`). Change 1 alters only a second call.
  - **One case loses an event.** A run times out in the foreground, the app goes headless, and the job is then stopped. Today that run gets a headless timeout event; after Change 1 it gets none. Its job is over by then, and Change 2 releases its BGTask at the next run. INFERRED rare.
- **`mTimedout`** is read through `getTimedOut()`, `toMap()` and `toJson()` (`BGTask.java:88-90`, `:292-308`):
  - React Native's headless event (`HeadlessTask.java:39`);
  - Cordova's default headless task (`BackgroundFetchHeadlessTask.java:16`);
  - Capacitor's example headless class (`example/android/.../BackgroundFetchHeadlessTask.java:37`);
  - Flutter's dispatch (`HeadlessTask.java:153`).

  Change 1 sets it at the same moment as today.
- **`addTask`**'s only caller is `onFetch` (`BackgroundFetch.java:224`). So Change 2 covers both delivery paths: JobScheduler (`FetchJobService.java:57-58`) and alarms (`FetchAlarmReceiver.java:36-38`).
- **`getTask`**'s callers then see at most one BGTask per taskId:
  - onStopJob (`FetchJobService.java:70`);
  - `start` (`BackgroundFetch.java:131`);
  - `stop` (`:151`, `:162`);
  - `scheduleTask` (`:182`);
  - `finish` (`:198`);
  - `BGTask.reschedule` (`BGTask.java:124`).
- **`BGTask.finish()`**'s callers keep their meaning: `BackgroundFetch.java:153`, `:164`, `:184`, `:200`, and `BGTask.java:126`.
- **Threads.**
  - onStartJob, onStopJob and the timer all run on the main looper (`JobServiceEngine.java:379`; `BackgroundFetch.java:43-48`).
  - `finish(taskId)` runs on whichever thread a bridge calls it from (NOT CHECKED per bridge).
  - `mTimedout` and `mFinished` are plain fields (`BGTask.java:72-73`).

  Whatever state the fix adds must not race a bridge's finish.
- **Bridges:** no change. All four reach the SDK only through `finish(taskId)` and the BGTask that a headless class is handed.
- **iOS:** untouched.

## Platform parity

- **Android:** affected, as above (`FetchJobService.java:63-76`; `BGTask.java:32-45`, `:80-85`, `:106-121`, `:200-203`).
- **iOS: not affected in this way.** The SDK keeps no timer of its own.
  - At `399765c`, `ios/TSBackgroundFetch/TSBackgroundFetch/` and `SwiftInterface/` contain no `NSTimer`, `dispatch_after`, `performSelector:afterDelay` or `MAX_TIME`. The only `asyncAfter` is in the DemoApp (`FetchModel.swift:40`).
  - Each timeout comes from one OS expiration handler per task:
    - BGAppRefreshTask (`TSBackgroundFetch.m:167-171`);
    - the legacy fetch's UIBackgroundTask (`:201-203` → `_expireLegacyFetch`, `:209-232`);
    - BGProcessingTask (`TSBGTask.m:208-213` → `onTimeout`, `:239-248`).
  - Whether iOS ever calls one task's expiration handler twice is NOT CHECKED.
- **The nearest iOS cousin** is WO-005's stale task: state left live after the OS ends a run. The refresh expiry never clears `bgAppRefreshTask` (`TSBackgroundFetch.m:170`). On the processing path, a new launch replaces `_task` (`TSBGTask.m:206`), so there is no list in which a stale run could shadow a later one.

## Test plan

**Robolectric: the red/green proof.** The tests go in `TSBackgroundFetchTest`, in a section marked `(WO-016)` like WO-015's. The class runs under `@Config(sdk = 33)`, with JUnit 4.13.2, Robolectric 4.14.1 and Mockito 5.14.2 (`android/tsbackgroundfetch/build.gradle:221-223`).
- **Setup:**
  - `LifecycleManager.setHeadless(false)` for the foreground path; it defaults to headless (`LifecycleManager.java:40`).
  - A `BackgroundFetch.Callback` that counts `onTimeout`.
  - The main looper advanced past `MAX_TIME` to fire the timer.
  - **The stop:** `onStopJob` with a mocked `JobParameters`.
    - Its `jobFinished` goes through the engine the service creates when it is bound. Whether Robolectric binds `FetchJobService` that way is NOT CHECKED.
    - If it does not, move the stop's steps into a package-private BGTask method that onStopJob calls, and have the tests call that.
- **Red at `399765c`:**
  - `testWO016StopThenTimerDeliversOneTimeout`: the measured order. Today it delivers 2.
  - `testWO016TimerThenStopDeliversOneTimeout`: the mirror order. Today it delivers 2.
  - `testWO016NewRunReleasesOlderTask`: A is stopped and never finished, then B (same taskId) arrives through `onFetch`.
    - Expected: A's handler runs when B arrives, and `finish(taskId)` runs B's.
    - Today, `finish(taskId)` runs A's.
- **Guards that pass today:**
  - `testWO016FinishAfterStopRunsLateHandler`: a completion handler added after the stop, as React Native's headless task adds one, runs on the app's finish.
  - `testWO016TimerOnlyDeliversOneTimeout`: with no stop, one timeout at 60 s, and a later finish completes the run.
  - The existing BGTask tests (`TSBackgroundFetchTest.java:52-126`), unchanged. `testDoubleTimeoutIsNoOp` (`:110-126`) puts a finish between its two timeouts, so it never covered this.
- **Order:** run the reds at `399765c` first and record which fail (MEASURED). Then run them green on the fix, with the whole class.

**Lab: designed, not run.**
- **The measured row.** `restricted-settle-android` gets a `WO-016` variant on the fix's label (`4.1.1-WO-016-<sha>`, as WO-015's is `4.1.1-WO-015-3638115`).
  - React Native should read `fetchTimeouts 1` there. The base row pins 2 (`restricted-settle-android.yaml:117-125`).
  - The other bridges finish early, before the stop, so they read fetchTimeouts 0 either way and guard the shared path.
- **All four bridges.** The same step with every finish withheld, using the drivers' `withholdFinish` and `finishOnTimeout` knobs (`events-timeout-sdk.yaml:8-10`, `:35`).
  - PREDICTED: fetchTimeouts 2 at `399765c` on every bridge, and 1 on the fix.
  - Whether every driver accepts `finishOnTimeout: false` is NOT CHECKED. The React Native and Cordova lab apps do.
- **The mirror order** needs the stop to come after the timer. There are two candidates, both NOT CHECKED:
  - a task delivered just before HOME, so its timer (delivery + 60 s) fires before the uid idles (HOME + about 61 s), a margin of a few seconds;
  - `events-timeout-sdk` with `finishOnTimeout: false`, followed by `cmd jobscheduler timeout <pkg> <jobId>` (API 28+; WO-002:89).
- **Change 2 is for the unit tests.** In the lab, React Native's finish never runs in the background, so no finish reaches either run.

## Out of scope

Each of these is its own work order if wanted:
- **Diagnosis item 3,** the stopped one-shot's retry. It gets its own work order (D2 a), not yet written.
  - With it goes `doFetch`'s cancel of a run that has no config, which leaves that run's BGTask listed with its timer armed (`BackgroundFetch.java:267-270`).
  - Changes 1 and 2 already soften that: the cancel's stop cancels the timer, and the next run releases the entry.
- **WO-002's suspected defect 3:** a headless class that cannot load strands its BGTask (`BackgroundFetch.java:280-284`, `BGTask.java:215-219`). Under D1 (a), Change 2 ends its shadowing, not the stranding itself.
- **What JobScheduler does with a stopped periodic fetch:** job 999, and onStopJob's `true` for it.
- **The duplicate filter** (`FetchJobService.java:35-51`) drops a run that starts within 5 s of the last run of its taskId, so a retry that fast would be lost. INFERRED from source; whether a retry can come that fast is NOT CHECKED.
- **The WebView timer pause** (WO-002 Log, 2026-12-15, offered there as its own follow-up).
- **BGTask's thread safety,** beyond the state this fix adds.

## Not an acceptable shortcut

- **Only cancelling the timer, in `onTimeout` or in onStopJob.** That stops the measured duplicate and nothing else:
  - the mirror order still delivers two timeouts, unless `onTimeout` also checks `mTimedout`;
  - the stopped BGTask stays listed with no deadline left. An app that never finishes then shadows its next run silently. Today the second timeout at least makes that visible.
- **Finishing or removing the BGTask in onStopJob.** The app is still handling the timeout it was just handed:
  - its `finish(taskId)` would find nothing, or would find the retry if that had already started, and end it;
  - handlers added after the stop would never run. React Native's headless task adds its end handler after `onTimeout` returns (`HeadlessTask.java:55-89`), so its headless JS task would be left to its own 30 s timeout (`:40`).
- **Making `getTask` return the newest match.** The new run's finish would then find the new run, but the stopped BGTask would stay listed for good, and its handlers would never run. An app's late finish for the stopped run would also end the new one.
- **Treating `jobFinished(params, false)` (`FetchJobService.java:74`) as the cause, or changing it.** JobScheduler drops it as a stale callback, whatever its argument (PROVEN in AOSP; WO-002's review refuted the opposite). Removing it is harmless and fixes nothing.
- **Returning `false` from onStopJob for every run.** The timer still fires. It also changes what JobScheduler does with every stopped run, the periodic fetch included. For one-shots only, it is D2 (b).
- **Relying on apps to finish at once.** The bridges' defaults do. But the second timeout and the stale entry fall on exactly the apps whose finish is late, as the lab driver's was. The timer is the SDK's to cancel.
- **Shortening or removing `MAX_TIME`.** The 60 s timer is the only timeout on the alarm path, which has no onStopJob (`FetchAlarmReceiver.java:21-38`). It is also the only one for a job that JobScheduler never stops. It is not the defect.
- **Fixing it in the bridges,** for instance by dropping a second timeout for a taskId in JavaScript. That makes four copies, covers no native consumer, and leaves the stale entry in place.

## Verification

- [x] D1, D2 and D4 decided: as recommended (Chris, 2026-12-15)
- [x] D3 decided: the fix ships in 4.1.2, with WO-015 (Chris, 2026-12-16; Log)
- [x] `testWO016…` red at `399765c` where expected and green on the fix; the whole of `TSBackgroundFetchTest` passes (three red and both guards green at `399765c` and `8ed5369`; 44/44 at `511dbb1`: Log, 2026-12-15)
- [x] Lab: `restricted-settle-android`, React Native, `WO-016` variant reads fetchTimeouts 1 (base: 2); Capacitor, Cordova and Flutter unchanged (sweeps `20261215-114741`, FIX, and `20261215-115855`, WO-016: Log, 2026-12-15)
- [x] Lab: the withheld-finish step on all four bridges reads fetchTimeouts 2 at `399765c` and 1 on the fix (`restricted-settle-withheld`, the same two sweeps; jobFinished 0 and 1)
- [x] `CHANGELOG-Android.md` entry carries `(WO-016)` (`511dbb1`)
- [x] Platform parity: iOS not affected, as cited; nothing to change there (`ios/` unchanged at `511dbb1`, and the cited greps find nothing there)

## Log

- 2026-12-15 — **Created (draft)** from WO-002's Log entry of the same day ("Adjacent defect, not folded in"), at the request of the session working on WO-015.
  - **Checked by hand while writing:**
    - every native line at `399765c`, and that `android/` and `ios/` are unchanged at master `916231c`;
    - the bridges' lines at fetch-forge `5fd4483`'s pointers;
    - AOSP's `JobServiceEngine`, `JobServiceContext` and `JobScheduler` at `android16-release`;
    - the capture's `logcat.txt`, `summary.txt` and `lift-jobscheduler.txt`.
  - **The brief's two INFERRED consequences** are Diagnosis items 2 and 3.
    - Item 2 does not happen in the measured order.
    - Item 3 does happen, but by another route, and it does not need the second timeout.
  - **Evidence:**
    - First read in the `triage-issue-583-bed664` worktree, before it was committed.
    - That branch was then merged here at `a1537b6`, a fast-forward.
    - `summary.txt`, `run.json`, the WO-002 entry and the scenario lines cited here were checked against what had been read: identical.
    - The raw `logcat.txt` and `lift-jobscheduler.txt` are gitignored, so the Diagnosis quotes their key lines.
  - **Committed as a draft** at Chris's word ("Yes, after the merge").
  - **Not done:** nothing measured beyond that one capture; no branch, no code.
- 2026-12-15 — **Approved by Chris** ("Approve as recommended"), with the recommended decisions:
  - D1 (a): a new run releases any older BGTask for its taskId;
  - D2 (a): Diagnosis item 3 gets its own work order, not yet written;
  - D4: the uid-idle stop for the all-bridges lab check.

  D3 had no recommendation and stays open: decide it at release. Status `approved`. No branch yet.
- 2026-12-15 — **In progress,** at Chris's word ("Approve as planned"): native `fix/WO-016-android-stop-leaves-bgtask-live`, from native master `8ed5369`; lab pins (a).
  - **Re-verified before code,** at `8ed5369`, which now merges WO-015's `3638115`:
    - `BGTask.java`, `FetchJobService.java`, `FetchAlarmReceiver.java`, `LifecycleManager.java`, `BackgroundFetchConfig.java`, `build.gradle` and `ios/` are unchanged since `399765c`. Every cited line matches.
    - `BackgroundFetch.java`'s lines moved, its code did not: +1 below `:4`, +4 below `:33`, +12 below `:215`. So `onFetch`'s `addTask` is `:236`, `finish(taskId)` `:202-205`, the one-shot's destroy `:207-214`, `doFetch`'s cancel `:276-282`, `stop` `:155`, `:162` and `:166-169`, `start` `:135`.
    - `TSBackgroundFetchTest`'s BGTask tests are at `:55-129`, after WO-015's imports.
    - Bridges at fetch-forge `0dc20b7`'s pointers (the WO-015 merges): React Native and Cordova unchanged. Capacitor's default onTimeout is `src/index.ts:181-186`, Flutter's `lib/background_fetch.dart:449-454`: doc lines added above, the same code.
    - The lab drivers: all four honour `finishOnTimeout: false`. Capacitor `labs/platforms/capacitor/app/www/index.html:81` and Flutter `labs/platforms/flutter/app/lib/main.dart:75` were NOT CHECKED here before.
  - **Red, MEASURED** (Robolectric; `testDebugUnitTest --tests '*TSBackgroundFetchTest.testWO016*'`). The same at `399765c` (a detached checkout with only the WO-016 section grafted in) and at `8ed5369` (the branch's base, tests only):
    - `testWO016StopThenTimerDeliversOneTimeout`: expected 1, was 2.
    - `testWO016TimerThenStopDeliversOneTimeout`: expected 1, was 2.
    - `testWO016NewRunReleasesOlderTask`: was `A at B=0 A=1 B=0 listed=A`, expected `A at B=1 A=1 B=1 listed=B`. A was still listed when B arrived, and the app's finish ran A's handler, not B's.
    - The guards passed: `testWO016FinishAfterStopRunsLateHandler`, `testWO016TimerOnlyDeliversOneTimeout`.
  - **Green on the fix:** the five, and the module's unit tests: `TSBackgroundFetchTest` 44/44, `ExampleUnitTest` 1/1. Lint: 0 errors, no new warning.
  - **How the tests stop a run:** with `FetchJobService.onStopJob` itself, on a service from `Robolectric.setupService`. Robolectric's `ShadowJobService` takes `jobFinished`, so the Test plan's fallback (a BGTask method) was not needed. A mocked `JobParameters` carries the taskId.
    - The tests remove the LifecycleManager runnable that `BackgroundFetch`'s constructor posts (`:83`) before advancing the looper. Run, it would register with ProcessLifecycleOwner, whose `onCreate` sets headless (`LifecycleManager.java:138`) and would send a timeout down the headless path. Whether Robolectric dispatches that `onCreate` is NOT CHECKED; each test asserts it is still in the foreground.
  - **As built:**
    - `BGTask.cancelTimeout()` is `finish()`'s timer removal, split out. `onStopJob` calls it before `onTimeout`, and `onTimeout` also returns early on `mTimedout`.
    - `onStopJob` logs `- onStopJob: <taskId>`, with `(stopReason: <n>)` on API 31+. The lab's `jobStopped` (`%- onStopJob%`) still counts it.
    - `onFetch` releases a previous run with `BGTask.finish()` and logs `- Releasing the previous run, never finished: <taskId>`. The released run's completion handler logs `- jobFinished`, a call JobScheduler drops as stale, so the lab's `jobFinished` counts a release.
  - **Adjacent, not folded in:** `finish()` unlists the first entry with its taskId (`removeTask(mTaskId)`), not itself.
    - Change 2 calls `finish()` on the main thread, for a run the app may be finishing late from its bridge's thread.
    - If both calls pass the `mFinished` check, the handlers still run once: they run under the handler list's lock, and the list is cleared. But the second removal can unlist the new run.
    - BGTask's thread safety is Out of scope: its own work order, if wanted.
- 2026-12-15 — **Committed and swept: `verify`.**
  - **Native:** `511dbb1` on `fix/WO-016-android-stop-leaves-bgtask-live`, at Chris's word ("Yes, commit"): the fix, the five tests and the changelog entry. Pushed to origin at his word ("push the native branch to origin").
    - Chris merged it into native master: `ab954a5`, "Merge branch 'fix/WO-016-android-stop-leaves-bgtask-live'", a merge commit with parents `8ed5369` and `511dbb1`. Its tree is `511dbb1`'s, so the lab's label below is native master's code.
    - No release (D3 open).
  - **Lab setup:**
    - Label `4.1.1-WO-016-511dbb1`, published to `labs/m2` from the detached checkout `labs/checkouts/native-511dbb168` (`.provenance`: commit `511dbb1`, dirty no).
    - Variant `WO-016`: that label, `plugin: worktree`, Android only. It sits on `8ed5369`, so it carries WO-015's fix too: `configureStatus` reads 1, and Cordova's `configure()` rejects (`event-arm=rejected`). This scenario asserts neither.
    - `restricted-settle-android`: React Native's step-1 pin `fetchTimeouts` 2 → 1. A second step, `restricted-settle-withheld` (`withholdFinish: true, finishOnTimeout: false`), runs the first step's chain and window and pins the fix's values on all four bridges: fetchTimeouts 1, jobFinished 1, fetchFinished 0, jobStopped 1, fetchReceived 3 (early 2, late 1), both jobs held at the lift.
    - A cell now takes about 327 s, past the sweep's default `--timeout` of 300 s, so both sweeps ran with `--timeout 900`.
  - **Swept, MEASURED** (`./labkit sweep --os android --scenarios restricted-settle-android --timeout 900`; React Native and Capacitor on Lab2, Flutter and Cordova on Lab1; plugins at fetch-forge's pins: React Native `bcdcd15`, Capacitor `7075d57`, Cordova `669c963`, Flutter `1d2543f`). Times are from the `background` mark, which comes about 1.2 s after the uid goes background (`bg_ms`):
    - **FIX, `20261215-114741`: red exactly where predicted, green everywhere else.**
      - The withheld step, all four: fetchTimeouts 2, jobFinished 0. Early was delivered 31.5 to 32.4 s after the mark. JobScheduler stopped it 59.8 to 59.9 s after the mark (the uid idling; history `constraints`), 27.5 to 28.3 s after its delivery. Its own timer timed it out again 60.000 to 60.017 s after the delivery.
      - The first step: React Native's fetchTimeouts 2. Capacitor, Cordova and Flutter green, as in sweeps `20261215-100431` and `-102127`.
    - **WO-016, `20261215-115855`: PASS on all four, both steps.**
      - The withheld step, all four: fetchTimeouts 1, jobFinished 1, fetchFinished 0, jobStopped 1. The stop came 59.8 s after the mark and logs `- onStopJob: com.transistorsoft.fetchlab.early (stopReason: 11)`, `STOP_REASON_BACKGROUND_RESTRICTION` (`android.jar`, API 36). No timeout followed 60 s after the delivery.
      - At the lift, early's retry logs `- Releasing the previous run, never finished: com.transistorsoft.fetchlab.early`, then `- jobFinished` (the stopped run's handler, `FetchJobService.java:55`), in the millisecond of its delivery.
      - The first step: React Native reads fetchTimeouts 1 and jobFinished 1 (the release). Capacitor, Cordova and Flutter read as at FIX: fetchTimeouts 0, jobStopped 0, late alone held at the lift, and the same finishes.
    - **Why the missing second timeout is the fix's, not a frozen app's:** the would-be timer (delivery + 60 s) came before each app was frozen (`freezing <pid>`, 70.0 s after the stop). The margin was 38.4 s for React Native and Flutter, and 15.0 s for Capacitor and Cordova.
  - **Observed, not explained:** in WO-016's sweep, JobScheduler started early on Capacitor and Cordova 54.8 and 54.9 s after the mark. In the other six cells it started at 31.4 to 32.4 s.
    - The SDK logs the delivery as JobScheduler starts the job (`FetchJobService.java:59` → `BackgroundFetch.java:245`), and the logcat holds no system line about the wait. Why it waited is NOT CHECKED. The two cells ran at the same time, one on each device.
    - The stop still came at 59.8 s, so those runs lasted 5 s before it, and the readings above stand.
    - It does show that the step's premise, early delivered before the uid idles, held by only 5 s there. That is a lab margin for WO-002, not WO-016's.
  - **Left:**
    - D3, at release.
    - fetch-forge: this branch into master, and the native pointer bump to `ab954a5`.
    - D2 (a)'s work order, not yet written.
    - WO-017's D2 (a) lands on this change: the SDK finishes a run nobody finished 5 s after its timeout. On a native label that carries it, `restricted-settle-withheld`'s finish rows change (WO-017).
- 2026-12-15 — **D2 (a)'s work order: WO-019** (draft). Since WO-017's grace (native master `712b14c`), Diagnosis item 3 is the path every stopped one-shot takes outside headless mode: `restricted-settle-android`, red on all four bridges in WO-015's FIX sweep `20261215-155316`. WO-019's D1 takes up this work order's D2 options (b) and (c).
- 2026-12-16 — **D3 decided by Chris** ("Yes, record it", to "Record WO-016's D3 as shipping in 4.1.2?"): the fix ships in tsbackgroundfetch 4.1.2, the Android release that carries WO-015, D3's first option.
  - **Where it stands:** `511dbb1`, merged in `ab954a5`, is under native master `ff3757b`, WO-019's merge and 4.1.2's release candidate. `CHANGELOG-Android.md`'s `## Unreleased` carries its entry (WO-016).
  - **It still holds there, MEASURED:** on `ff3757b`'s label (FIX; sweep `20261216-114433`, as `FIX.yaml` records), the Android board passed, 72 of 72 cells, and `restricted-settle-withheld` reads fetchTimeouts 1 on all four bridges, as this order's lab boxes pinned on `511dbb1`.
  - **4.1.2 is not published yet:** Central's latest is 4.1.1 (checked 2026-12-16). Publishing it is Chris's; WO-015's "After 4.1.2" box checks Central.

  Every Verification box is ticked: status `done`.
- 2026-12-16 — **Its CHANGELOG entry reconciled for 4.1.2** (WO-017's Log: "reconcile the two at the release"): native `5df3449`, merged in `3aa1d21`.
  - Outside headless mode, the stopped run stays open for the app's `finish(taskId)` until 5 s after the SDK hands the app its timeout (WO-017's grace).
  - A run still open when the next run of its taskId starts is released then.
  - WO-017's entry no longer compares with this one.

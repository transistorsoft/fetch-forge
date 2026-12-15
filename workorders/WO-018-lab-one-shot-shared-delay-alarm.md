---
id: WO-018
title: A lab step that leaves a JobScheduler one-shot to its own delay runs it when the device's one delay alarm comes, so another job's earlier delay can push the run past the step's timing
status: draft
created: 2026-12-15
platforms: [tooling]
submodules: []
branch: fix/WO-018-lab-one-shot-shared-delay-alarm
issues: []
supersedes: []
---

> **Found by** WO-017's `webview-freeze-android`. Its first form left a 77 s one-shot to its delay, and on Lab2 the run had not come 236 s after `scheduleTask` (WO-017 Log, "Reversal: the host runs the job"). That entry suspected the same alarm behind WO-016's "Observed, not explained", and left it NOT CHECKED. This work order checks it, and sizes the hazard for the steps that still leave a one-shot to its delay. It is a defect in WO-002's lab, not in the SDK, so `issues:` is empty.
>
> **Evidence markers:**
> - **MEASURED** = read in a capture.
> - **PROVEN** = read in source (AOSP's or the lab's).
> - **INFERRED** = reasoning, not run.
> - **NOT CHECKED** = not looked at.
>
> Nothing was run on a device for this work order.
>
> **Citations:**
> - **AOSP:** `platform/frameworks/base` at `android16-release`; the Lab emulators run Android 16 (SDK 36).
>   - The files are under `apex/jobscheduler/service/java/com/android/server/`: `job/controllers/TimeController.java`, `job/JobSchedulerService.java`, `job/controllers/JobStatus.java`, `alarm/AlarmManagerService.java` and `alarm/LazyAlarmStore.java`.
> - **Lab:** fetch-forge master `8faf901`.
> - **Native:** `native/background-fetch` at `712b14c`, master's pin.
> - **Captures:** raw and gitignored. They stay in the places named until those are removed.
>   - WO-016's sweeps `20261215-114741` (FIX) and `20261215-115855` (WO-016): `restricted-settle-android`, four bridges, Lab1 and Lab2.
>     - Path: `.claude/worktrees/gallant-williamson-a66920/labs/captures/<bridge>/restricted-settle-android/{FIX,WO-016}/<step>/`.
>     - Files: `logcat.txt`, `jobscheduler.txt` (the end read), `lift-jobscheduler.txt` and `run.json`.
>   - WO-015's sweeps `20261214-161415` (FIX) and `20261214-192743` (WO-015): `restricted-android`.
>     - Path: `.claude/worktrees/triage-issue-583-bed664/labs/captures/<bridge>/restricted-android/{FIX,WO-015}/`.
>   - WO-017's sweeps `20261215-125540`, `-130147` and `-131812`.
>     - The deciding cell is copied to `~/Library/Application Support/Claude/side-session-notes/local_fd6b77ba-0c3c-4227-b848-5904bdbbc33c/wo017-lab/20261215-131812-lab2-react-native-77s/`.
> - **Times:** the device's clock, as logcat prints it. A dump's relative times are placed on that clock through the read's `host_ms`, with the device-to-host offset read at the marks (0.446-0.452 s in WO-016's cells).

## Diagnosis

### The device's one delay alarm (PROVEN, AOSP)

1. **One alarm for every job's delay.** TimeController keeps one delay alarm for the whole device, `mNextDelayExpiredElapsedMillis` (`TimeController.java:62`).
   - A job scheduled with a delay re-arms it only if its delay is earlier than the armed one (`maybeUpdateDelayAlarmLocked`, `:331-335`).
   - It re-arms only if the delay is all that would keep the job from running (`:119-124`). A held job, a restricted one for example, arms nothing.
2. **It is not exact.**
   - The alarm is `ELAPSED_REALTIME` with `WINDOW_HEURISTIC` (`:388-392`).
   - AlarmManager gives it a window 75% as long as the time from arming to the trigger: none under 10 s, at most an hour (`AlarmManagerService.java:1352-1371`).
   - On a quiet device, an alarm is delivered at its window's end. The kernel alarm is set for the earliest window end of all alarms (`LazyAlarmStore.java:139-155`), and a delivery takes every alarm whose trigger has passed (`:158-180`).
3. **Its fire marks every due delay.**
   - The fire marks every tracked job whose delay has passed, and re-arms for the earliest delay still ahead, skipping held jobs (`:278-317`, `:409-416`).
   - The re-armed alarm is never sooner than 30 s after this fire (`DELAY_COALESCE_TIME_MS`, `:54`, applied in `setDelayExpiredAlarmLocked`, `:348-360`).
   - Re-arming for the time already armed returns early and keeps the old window (`:348-360`).
4. **Three other paths mark a delay.**
   - **A tracked job's removal**, anywhere on the device, re-runs item 3's check without a fire, so without the 30 s floor (`maybeStopTrackingJobLocked`, `:137-144`).
     - run.py's force-stop is one when the app still holds a tracked job: a force-stop cancels the app's jobs (`JobSchedulerService.java:1561-1576` → `:2914-2945`), and job 999, which has a deadline, is always tracked.
   - **A readiness check of the job** (`JobSchedulerService.java:4063`, `:4143-4149`) marks its delay only if the delay is not later than the armed alarm (`TimeController.java:170-184`).
     - The lift is one such check. A held job whose delay is later than an armed, earlier alarm is not marked by it, and the lift does not release it.
   - **PACKAGE_CHANGED** re-runs item 3 (`TimeController.java:187-191`, `JobSchedulerService.java:1464-1468`).
5. **No alarm brings a run before its delay.** A delay is marked only once it has passed (`TimeController.java:322-329`). Another job's alarm can only make a one-shot later.

**When a one-shot runs.** Take a one-shot of delay D, scheduled at t0, so its delay ends at E = t0 + D. It runs at the latest:

| The device's delay alarm at `scheduleTask` | The one-shot runs |
|---|---|
| None, or armed for E or later | At its own alarm's window end, t0 + 1.75 D: 35.0 s for 20 s, 134.75 s for 77 s. Up to t0 + 52.5 s for a 20 s delay if the alarm fired in the 10 s before t0 (the floor). |
| Armed for another job's W < E, delivered at M ≥ E | At M = W + 0.75 × (W − the time it was armed), at most W + 1 h. Set by when the other job's alarm was armed, not by this job. |
| Armed for W < E, delivered at M < E | Up to M + 52.5 s: the floor, then a 22.5 s window. Up to t0 + 72.5 s for a 20 s delay. |

- In rows 1 and 3, a readiness check after E can start it sooner (item 4).
- In row 2, only W's delivery, a tracked job's removal or PACKAGE_CHANGED can.
- Row 3 is INFERRED: no capture shows it.

### What it did in the lab (MEASURED)

**WO-016's "Observed, not explained", explained.**
- WO-016 Log `:355-358`: in sweep `20261215-115855`, step `restricted-settle-withheld`, JobScheduler started early (20 s) 54.8 and 54.9 s after the `background` mark on Capacitor (Lab2) and Cordova (Lab1).
- The other six cells started it at 31.4-32.4 s after the mark.
- `restricted-settle-android.yaml:66-71` says "why is NOT CHECKED". The dumps of those two cells give the alarm's history:

| | Capacitor, Lab2 | Cordova, Lab1 |
|---|---|---|
| `scheduleTask` (t0) | 12:07:24.374 | 12:07:25.705 |
| The previous step's end read: `Last delay alarm fired @` | 12:06:26.684 | 12:06:27.928 |
| The same read: `Next delay alarm in` (W, another job's delay) | 12:07:32.950 = t0 + 8.58 s | 12:07:34.226 = t0 + 8.52 s |
| W − that fire | 66.266 s | 66.298 s |
| W's window end if armed at that fire: W + 0.75 × that | t0 + 58.28 s | t0 + 58.24 s |
| early's receipt (logcat) | t0 + 58.26 s (54.81 s after the mark) | t0 + 58.23 s (54.88 s after the mark) |
| The lift read: `Last delay alarm fired @` | t0 + 110.78 s | t0 + 110.75 s |

- **The previous fire set the window.** The previous step's last fire re-armed the device's alarm for another job's delay, due 66.3 s later, which gave it a 49.7 s window.
- **So early waited for that alarm.** Early's delay (t0 + 20 s) came after that alarm, so its `scheduleTask` re-armed nothing (item 1). Early ran at that alarm's window end, within 20 ms of the computed time.
- **The next fire came 52.5 s later.** W's fire, at t0 + 58.3 s, re-armed for late no sooner than 30 s on (the floor), with a 22.5 s window. The lift read's `Last delay alarm fired @` is that next fire, 52.5 s after W's.
- **Marking.** Each number is MEASURED. That the previous step's own fire armed W is INFERRED from the timing and the source.
- **The same job on both devices, INFERRED.** W fell at elapsed 9,607,475 ms on Lab2 and 9,608,754 ms on Lab1, and the two emulators booted at the same host time (09:27:25.026). So it is likely one job that the image schedules relative to boot. It was not identified: NOT CHECKED.
- **The other 14 cells of the two sweeps** started early 35.00-35.03 s after `scheduleTask`:
  - in 11, the previous end read's W was later than E (by 156.5 to 736.8 s);
  - 2 were the first step on their device, with no previous read;
  - in React Native's WO-016 withheld cell (Lab2), the previous step's end read (12:01:55.876 on the host) found W overdue: t0 − 6.20 s, its window end t0 + 32.39 s. Early still ran at t0 + 35.00 s.
    - INFERRED: run.py's force-stop right after that read cancelled job 999, a tracked job. That re-ran the check without a fire (item 4) and cleared W, so `scheduleTask` found no earlier alarm.

**WO-017's deciding cell.** Sweep `20261215-131812`, React Native, Lab2: a 77 s one-shot.
- It failed with fetchReceived 0 (`eventAssertions configure@0=never-fired`).
- Its `jobscheduler.txt`, read 235.9 s after `scheduleTask`, held only the delay unmet, 158.9 s after the delay ended:

```
      Minimum latency: +1m17s0ms
    Satisfied constraints: FLEXIBILITY DEVICE_NOT_DOZING BACKGROUND_NOT_RESTRICTED WITHIN_QUOTA [0x3600000]
    Unsatisfied constraints: TIMING_DELAY [0x80000000]
    Enqueue time: -3m55s908ms
    Run time: earliest=-2m38s908ms, latest=none, original latest=none
  …
  Elapsed clock: 14101163
  Next delay alarm in -3m23s966ms
  Last delay alarm fired @ +13m1s591ms
  …
  ##u0a220/-1567544727 from u0a220: Delay=-2m38s910ms, Deadline=N/A
```

- **The alarm was another job's.** It was armed for W = t0 + 31.94 s, 45.06 s before the one-shot's delay, and was 204 s overdue at the read.
- **Its window ran past the step.**
  - The previous fire was 577.6 s before W. If armed then, its window ends at t0 + 465.2 s.
  - It was not delivered by the read, so it was armed at least 272 s before W. Its window therefore ends between t0 + 236 s and t0 + 465 s.
  - The step's window ended at 236 s.
  - INFERRED from the dump and the source.
- **The other eight cells.**
  - Seven ran 134.75-137.30 s after `scheduleTask`, at or just after their own alarm's window end.
  - Lab2's Flutter cell ran at 191.06 s. That fits row 2; its dump is NOT CHECKED.
  - Source: WO-017 Log.

**WO-015's `restricted-android`** (sweeps `20261214-161415` and `-192743`, 24 cells):
- The 16 cells of control and restricted-foreground ran the one-shot 35.00-35.02 s after `scheduleTask`.
- restricted-task's eight lifts came 42.07-42.63 s after it, and each delivered the held one-shot within about 20-30 ms.
- None was hit.

**Incidence.**
- 20 s one-shots: 2 of 40 cells. Both fell in the same minute, one on each device.
- 77 s one-shots: 2 of 9 cells, both on Lab2.

### The steps that leave a one-shot to its delay (PROVEN, master `8faf901`)

**The SUITE is clear.**
- Every one-shot the SUITE schedules has a 10-minute delay, longer than its step, and is run by `job:` or not at all (`events-task-android.yaml:11`, `:39`; `stop-scope.yaml:52`, `:71`, `:97`, `:102`; `events-duplicate.yaml:46`; `api-smoke.yaml:112`).
- `webview-freeze-android` has done the same since WO-017 (`:63`, `:73`).
- iOS runs are fired by the host (`fire:`), as Platform parity says.

**Five steps, in two scenarios outside the SUITE, leave a 20 s one-shot to its delay.** Two of them leave a 75 s one-shot to its delay too:

| Step | What it assumes of the one-shot | Its deadline (INFERRED, approximate) |
|---|---|---|
| `restricted-android` control (`:76`; hooks `:82-83`; actions `:92-93`) | It runs at 35.0 s (`:26-30`). `job: 999` comes 3 s after it (`event: configure@0`), and both are delivered before the capture at t0 + 60.5-61.3 s: `fetchReceived: 2`. | ≈ t0 + 57 s |
| restricted-foreground (`:333`; `:340-341`; `:350`) | The same, on screen. | ≈ t0 + 57 s |
| restricted-task (`:175`; `:182-183`; `:192`, `:194`) | Its delay is marked by the lift at the latest, 38 s after the mark (t0 + 42.1-42.6 s), so the lift releases it (README `:192-194`): `deliveredAfterLiftMs: "<2000"`, `fetchReceived: 1`. | the lift |
| `restricted-settle-android` restricted-settle (`:86`; `:94-98`; `:106-107`) | early (20 s) runs and finishes before the uid idles, about t0 + 63 s. late (75 s) is held, its delay marked by the lift at the latest (133 s after the mark), so the lift releases it (`:13-24`). | early ≈ t0 + 61 s |
| restricted-settle-withheld (`:148`; `:156-160`; `:168-169`) | early is delivered before the uid-idle stop (t0 + 63.25 s on Capacitor); late as above. | early ≈ t0 + 63.2 s |

The other steps of `restricted-android` do not depend on the alarm:
- `control-alarm` (`:116-132`) and `restricted-alarm` (`:220-239`) schedule with `forceAlarmManager`, not through TimeController.
- `restricted-periodic` (`:261-274`) and `restricted-headless` (`:296-308`) run job 999 with `job:`.

### Can another job's earlier alarm break them? (INFERRED, from the table above)

Yes. W is the other job's delay, and M is the delivery of its alarm.

- **M after E (row 2).**
  - Control and restricted-foreground break for M > t0 + 57 s, restricted-settle for M > t0 + 61 s, and withheld for M > t0 + 63.2 s.
  - restricted-task breaks for M after its lift. The lift's check does not mark a delay later than the armed alarm (item 4), so the one-shot is delivered at M, not at the lift, and `deliveredAfterLiftMs` fails.
  - Take WO-016's W (t0 + 8.55 s) and arming gap g, so M = W + 0.75 g. Then restricted-task breaks for g > 44.7 s, control and restricted-foreground for g > 64.6 s, restricted-settle for g > 70.0 s, and withheld for g > 72.9 s.
  - The g measured there, 66.3 s, would break three of the five steps: control, restricted-foreground and restricted-task. The two `restricted-settle-android` steps survive it, which is why WO-016's readings stood (WO-016 Log `:357`).
- **M before E (row 3).**
  - The floor puts the run up to M + 52.5 s. Control and restricted-foreground break for M > t0 + 4.5 s, restricted-settle for M > t0 + 8.5 s, and withheld for M > t0 + 10.7 s.
  - restricted-task does not break: after M the armed alarm is later than E, so the lift marks the delay.
- **late (75 s)** breaks only if an alarm earlier than t0 + 75 s is still armed and undelivered at the lift. The lift then does not mark late, and late is delivered after the lift, if at all.
- **The floor alone** moves early to at most t0 + 52.5 s, which breaks no step. That is an alarm fired in the 10 s before `scheduleTask` (row 1). It uses most of control's margin.

**What breaks is the verdict, not the SDK.** Each break is a FAIL, or a delivery that never comes, for a cause the SDK cannot see. The captures already hold the TimeController lines, but no metric reads them. So a hit reads like an SDK defect.

## Proposed fix

### The options

**A. The host runs every one-shot with `job:`, scheduled with a 10-minute delay,** as `webview-freeze-android` does (`:63`, `:73`; README `:251-255`).
- **How it works.**
  - `job:` is `cmd jobscheduler run -f` (`fetch_pack.py:308-349`). `-f` sets OVERRIDE_FULL (`JobSchedulerService.java:5449-5450`), which counts every constraint satisfied, the delay included (`JobStatus.java:225`, `:2511-2519`).
  - The restriction still holds the job until the lift (WO-015).
  - The lift's read counts a forced job as due (`held_jobs`, `fetch_pack.py:1210-1216`).
- **For.**
  - The host sets the run's time, to within about half a second.
  - The lift no longer goes through TimeController.
  - It is the form every SUITE one-shot already has.
  - The windows can shrink back to what the steps measure.
- **Against.**
  - No lab step would run a one-shot on its own delay. The SDK's `setMinimumLatency(interval)` (`BGTask.java:193`) would be exercised end to end nowhere (D2).
  - restricted-task becomes a forced job held and released, as `restricted-periodic` already is.
  - Two scenario descriptions, README `:192-194` and the committed captures need redoing.
- **Per step** (INFERRED, to calibrate):
  - **control and restricted-foreground:** `job:` the task about 33 s after `scheduleTask#1`, where it ran on its own; then `job: 999` 3 s after its delivery, as now.
  - **restricted-task:** `job:` the task after the idle read-back. The lift can stay where it is.
  - **restricted-settle, both steps:**
    - early is forced about 30 s after the mark, while the uid is active, so it runs at once.
    - late is forced after the uid idles, about 70 s after the mark, so it is held.
    - The lift stays at 133 s.
    - After withheld's uid-idle stop, early's retry is rescheduled with no delay: `earliest=none` in React Native's lift reads, MEASURED at FIX and at WO-016. INFERRED: the same when the first run was forced.

**B. Read TimeController at `scheduleTask`, and refuse a step whose alarm is not its own.**
- **How it works.**
  - The pack's `to_background` (`fetch_pack.py:440-490`) already refuses a step, leaving it unscored, when its read-back fails. It would also read `dumpsys jobscheduler <pkg>`.
  - The step would go on only if the one-shot's `Delay=` is not later than `Next delay alarm in`. Both are printed against one clock (`TimeController.java:425-447`).
  - restricted-foreground presses no HOME, so it needs a read of its own.
  - At the lift, the same test on `lift-jobscheduler.txt` (already read, `:513-549`) would name a held job that the lift will not release.
- **For.**
  - It keeps the one-shot's own delay in the lab.
  - It puts the alarm in front of whoever reads the capture.
- **Against.**
  - It detects a hit but does not prevent it, and a refused step must be run again.
  - Such delays recur: on Lab2 two fell 5 min 41 s apart (12:01:51 and 12:07:32), and the one measured on both devices fell within 1.3 s on each.
  - It misses an alarm armed after the read (row 3), and the floor.
  - It adds one more parse to keep, with its selftests.

**C. Widen the margins. Rejected.**
- Row 2 has no bound short of an hour past W. The alarm in WO-017's cell had a window ending between t0 + 236 s and t0 + 465 s.
- The uid's idle (60 s after HOME) and the WebView's freeze (WO-017) are Android's clocks, not the lab's.
- restricted-task's break is not a margin: the lift does not release the job.
- Every run of the suite would pay the time, to absorb a rare hit.

### Decisions

**D1: How the five steps run their one-shots.**
- **(a) A everywhere:** every run forced by `job:`, every one-shot scheduled with a 10-minute delay.
- **(b) B everywhere:** the natural runs stay, and the pack refuses a step whose alarm is not its own.
- **(c) A, except one step kept natural behind B** (D2 (c)).
- **Recommended: (a).** It removes the cause from all five steps at once, and it matches the SUITE. B only names the bad runs, and C cannot bound them.

**D2: What stands in for the natural delivery (only with D1 (a)).**
- **(a) Nothing.** Honouring the delay is JobScheduler's job. The SDK's part is the `setMinimumLatency` call.
- **(b) Pin the request.**
  - One way is a lab metric that reads the JobInfo's `Minimum latency:` from a read taken before the force.
  - The other is a native unit test of the built JobInfo's `getMinLatencyMillis()`. No native test reads it today (`android/tsbackgroundfetch/src/test`, grep empty). This one touches the native submodule.
- **(c) Keep `restricted-android`'s control natural, behind B's check.**
- **Recommended: (a).** This work order shows that timing JobScheduler's delay measures the device, not the SDK. (b) is cheap if Chris wants the request pinned.

**D3: Keep a new step from leaving a one-shot to its delay.**
- **(a) A load-time check in `fetch_pack.py`'s `_validate_hooks` (`:754`).** It refuses a step that schedules a JobScheduler one-shot (no `periodic: true`, no `forceAlarmManager: true`) when two things hold:
  - the one-shot's delay ends inside the step's window (`after:`);
  - no `job:` in the step runs that taskId.
  - A dated waiver on the hook lets a step through (`natural: "YYYY-MM-DD <why>"`, modelled on `unspaced:`, README `:115-120`). Only D2 (c) would need one.
- **(b) No check:** a README note only.
- **Recommended: (a).** A hit came in 4 of 49 cells, and nothing in the cell names it. A check at load costs no device time.

### The change, with D1 (a), D2 (a) and D3 (a)

1. **`restricted-android.yaml`.** control, restricted-task and restricted-foreground schedule with `delay: 600000`, and each gains a `job:` of the task. The description's 35.0 s reasoning (`:26-30`) gives way to why the host runs the job, citing WO-018.
2. **`restricted-settle-android.yaml`.** Both steps schedule early and late with `delay: 600000`. early's `job:` comes about 30 s after the mark, and late's after the uid idles. The alarm reasoning at `:13-24` and `:66-71` goes.
3. **`fetch_pack.py`.** D3's check goes in `_validate_hooks`, marked `(WO-018)`. Its selftest goes in `fetch_selftest.py` (`test_scenarios`, `:367`).
4. **`labs/README.md`.**
   - The lift's 35 s reasoning (`:192-194`) changes.
   - The "Why the host runs the job" bullet (`:251-255`) becomes the lab's rule, not WO-017's.
   - The `job:` bullet (`:112-114`) says that a one-shot's run is the host's.
5. **Re-recording.** The committed `summary.txt` and `run.json` of both scenarios are recorded again.
6. **Log pointers** in WO-016, WO-017 and WO-002 (`:338`).

## Scope check

- **Nothing else runs these scenarios.** Neither is in the SUITE (`fetch_pack.py:98-104`).
- **`held_jobs` needs no change.** It already counts a forced job as due (`:1210-1216`), so `jobsAtLift` reads the same with A. This is MEASURED for job 999 in WO-015.
- **The step metrics should hold.** These metrics read the run against the marks: `jobsAtLift`, `deliveredBeforeLift`, `deliveredAfterLiftMs`, `historyBetweenMarks`, `fetchTallyBeforeLift` and `fetchTallyAfterLift`. With A they see the same order of events, so their expected values hold. INFERRED; the sweeps in the Test plan check it.
- **D3 refuses nothing that ships today.**
  - It runs at load for every scenario.
  - Every SUITE one-shot's 10-minute delay is longer than its step.
  - `webview-freeze-android` forces its own.
  - So D3 refuses only the five steps above, which the change fixes. The selftest shows it by loading every scenario.
- **The committed captures are replaced.** Those under `labs/captures/*/restricted-android/` and `labs/captures/*/restricted-settle-android/` are recorded again. The pins they carry stay what they assert: WO-015's FIX reds, and WO-016's `fetchTimeouts` and `jobFinished`.
- **The vendored files are not touched** (`labs/VENDORED.md:3-5`).

## Platform parity

- **Android:** affected.
  - The five steps above, in `restricted-android.yaml` and `restricted-settle-android.yaml`.
  - Any future step that leaves a JobScheduler one-shot to its delay (`TimeController.java:331-335`).
- **iOS:** N/A, because no iOS step waits on the OS for a run. The host fires every run with `fire:` (`fetch_pack.py:594`; `ios-task-sim.yaml:48-49`, `:81-82`; `ios-fetch-sim.yaml:66`, `:96`, `:137`).
- **The SDK:** N/A, because nothing here is an SDK defect. The SDK asks for the delay (`BGTask.java:193`), and Android treats it as a minimum (item 5).

## Test plan

- **Offline: D3's selftest.**
  - A synthetic step that leaves a 20 s one-shot to its delay is refused.
  - The same step with a `job:` of its taskId loads, and so does the same step with a dated waiver.
  - Every shipped scenario loads.
  - It is mutation-checked: with the check removed, or with its taskId match removed, the selftest fails.
- **Calibrate** the new action times on Lab1 with React Native, as WO-016 and WO-017 did.
- **Sweep** both scenarios on four bridges, Lab1 and Lab2, at FIX and at their variants: `WO-015` for `restricted-android`, `WO-016` for `restricted-settle-android`.
  - Expect each cell's verdict as in its earlier sweep: `20261214-161415` (FIX) and `-192743` (WO-015) for `restricted-android`; `20261215-114741` (FIX) and `-115855` (WO-016) for `restricted-settle-android`.
  - Expect each one-shot's delivery within about 1 s of its `job:` mark, or of the lift for a held job.
- **On-device reproduction of the hazard:** not yet designed.
  - It would need another app's job with an earlier delay, armed minutes before the step.
  - That app's package must be one the harness never force-stops. Force-stopping an app cancels its jobs, and the harness force-stops the lab's apps.

## Out of scope

- **The SDK.** It requests the delay (`BGTask.java:193`, PROVEN). Whether the public docs call the delay a minimum is NOT CHECKED and is not this order's.
- **`restricted-soak-android`.**
  - It leaves job 999 to its own periodic schedule over 35-minute windows (`:31` `after: 2110`, `:53` `after: 4220`).
  - The deadline alarm is one per device in the same way (`TimeController.java:371-375`).
  - NOT CHECKED. It gets its own order if it matters.
- **The AlarmManager steps (`control-alarm`, `restricted-alarm`).**
  - Their alarm is the app's own.
  - A lazy delivery can only come at or before its own window's end (`LazyAlarmStore.java:139-180`).
  - INFERRED.
- **Naming the other job.** An unfiltered `dumpsys jobscheduler` would name it; it was not run, because this order takes no device reads.
- **The vendored harness files** (`labkit.py`, `backends.py`, `run.py`, `sweep.py`, `summarize.py`).

## Not an acceptable shortcut

- **Widening the windows or margins.**
  - Row 2 has no bound short of an hour past the other job's delay, and the one measured ran past 236 s.
  - The uid's 60 s idle and the WebView's freeze do not move.
- **Re-running a red cell until it goes green.** The red is a true reading of a false premise. Such delays recur (two on Lab2 in six minutes, at 12:01:51 and 12:07:32) and line up on both devices, so a re-run hides the cause without removing it.
- **Poking TimeController.** That means `pm disable`/`enable` for a PACKAGE_CHANGED re-check (`TimeController.java:187-191`), or scheduling and cancelling a dummy job to re-check without a fire (`:137-144`).
  - It changes the device's state for every app.
  - It rests on AOSP internals.
  - It still leaves row 3's floor.
- **A shorter delay, to come before the other job's.**
  - An overdue alarm is earlier than any new delay.
  - A delivery just before the one-shot's delay adds the 30 s floor (row 3).
- **A short delay plus `job:`.** The two race: the one-shot may run on its own alarm first, and then the `job:` finds no job (a scored miss) or runs it a second time.
- **Forcing late before the uid idles.** An active uid is not restricted, so late runs at once and the step no longer shows a held job.
- **`cmd jobscheduler run -s`, to run a one-shot "once it is due".** `-s` sets OVERRIDE_SORTING (`JobSchedulerService.java:5449-5450`), so the constraints must already be satisfied. An unmarked delay is not satisfied, even after it has passed, so it refuses.
- **Reading `Run time: earliest=` as when the job ran.** It is when its delay ends. WO-017's cell read `earliest=-2m38s908ms` and had not run.
- **Reading `Next delay alarm in` as the one-shot's own** without comparing it with the job's `Delay=` line.
- **Counting a forced run as a natural delivery,** in a metric, a description or D2.
- **Editing the vendored files** (`labs/VENDORED.md:3-5`).

## Verification

- [ ] D3's selftest passes, and fails with the check removed
- [ ] Every scenario loads
- [ ] `restricted-android` swept on four bridges, Lab1 and Lab2, FIX and `WO-015`: verdicts as in `20261214-161415` and `-192743`, each delivery at its `job:` mark or at the lift
- [ ] `restricted-settle-android` swept on four bridges, Lab1 and Lab2, FIX and `WO-016`: verdicts as in `20261215-114741` and `-115855`, likewise
- [ ] iOS N/A re-confirmed: no iOS step waits on the OS for a run

## Log

- 2026-12-15 — **Created (draft).** Built from the captures of WO-015's, WO-016's and WO-017's sweeps, and from AOSP `android16-release`. Nothing was run on a device, and no scenario or harness file was changed.

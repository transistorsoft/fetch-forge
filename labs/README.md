# Background-fetch device lab (WO-002)

A lab is a minimal app plus a harness. The harness drives the app on a device and scores the run itself.
This lab is bg-forge's LabKit, pointed at TSBackgroundFetch.

**The protocol is bg-forge's** and is not repeated here: launch payloads, the `LAB app=` / `LAB point=`
log vocabulary, api hooks, event assertions, host moves and actions, steps that end on evidence,
devices and sweeps. Read it in bg-forge's `labs/README.md`. That protocol and the `./labkit` device,
run, sweep and board commands work here unchanged. bg-forge's native publish scripts
(`publish_native.sh`, `publish_native_ios.sh`, `build_native_ios.sh`), its platforms and its Pinning
section do not: see [Pinning](#pinning) below. This file covers only where fetch differs.

## What is vendored

`labs/harness/{labkit,backends,run,sweep,summarize,devices,lab_devices,lab_setup,inventory}.py`,
`slots_selftest.js`, `avd/`, `lab-publish.init.gradle`, and `labs/platforms/_shared/{labapi,labevents,logo}.js`.
They are copied **byte-identical** from bg-forge commit `76f6536ac` (decision D1; bg-forge WO-191 grew the
seams this lab had worked around, and WO-192 a variant's `channel:`). They are never edited here. A change goes
into bg-forge first, and the file is then re-vendored.
[`VENDORED.md`](VENDORED.md) lists every file with its sha256, and `./labkit vendor-check` re-extracts
each one from bg-forge to compare.

bg-geo's data is not vendored:
- its vocabulary, scenarios and variants;
- the typed-config, member and roundtrip/invalid tables;
- the native publish scripts and `labstate.js`.

bg-forge's 727-check `_selftest` is vendored inside `labkit.py` but never run here: its checks are
bg-geo data. `./labkit selftest` runs fetch's own instead.

## The pack

`labs/harness/fetch_pack.py` is the one fetch-owned module that holds every difference. It never edits
a vendored file. Each override names the vendored line it stands in for; `./labkit pack` prints the table.

**labkit's seams are hooks (bg-forge WO-191).** The vendored `labkit.py` loads
[`harness/lab_product.py`](harness/lab_product.py) itself, at the end of its own definitions, and that calls
`fetch_pack.register(labkit)`. It sets labkit's hooks: `SDK_LOG`, `EVIDENCE`, `CAPTURE_EXTRAS` (jobscheduler.txt),
`HEADLESS_NAMES`, `NATIVE`, the implicit expectations, `job:`, `force_stop:` and (WO-015) `backgroundRestricted:` as
`ACTION_HANDLERS` kinds, the `backgroundRestricted` step key, and fetch's metrics. labkit.py gets no post-import patch at all. `lab_product.py` is fetch's own, at a path bg-forge does not have.

**The other vendored modules are patched (until Phase B).** `backends`, `run`, `sweep` and `lab_setup` have no
such hook yet, so the pack still rebinds names in them after they are imported. `./labkit` exports two
variables:
- `PYTHONPATH=labs/harness/pack`, whose `sitecustomize.py` first chains the interpreter's own
  sitecustomize, then loads the pack;
- `FETCH_LABKIT_PACK=1`.

From there:
- Each vendored module is patched as soon as its import finishes.
- A vendored script run as `__main__` (`run.py` started by `sweep.py:647`, `lab_setup.py`'s re-exec) has
  its globals patched when its `main()` is entered. `lab_devices.py` has no patch of its own; it sees the
  pack through the modules it imports.
- Children inherit the environment, so the pack is active in every process the harness starts.
  `./labkit selftest` proves this through `sweep.capped` (sweep's own launcher) and one level deeper.
- A process that asked for the pack and cannot load or apply it exits 2 ("could not be judged").
- A process WITHOUT the flag and the activation is refused too: `register()` runs while `backends.py` is still
  loading (bg-forge WO-191 Part 3), so `lab_product.py` will not give fetch's labkit seams to a process whose
  backends, run and sweep would be bg-geo's. labkit says "lab_product.py did not load" and exits 2.
- To run a harness script by hand, first run `eval "$(./labkit env)"`.

**Drift guard.** `vendor_check` pins the vendored files' bytes. The pack also refuses to run on a
re-vendor that moved what it depends on:
- Every rebind of a vendored name goes through `_rebind`, which refuses a name the vendored module no
  longer has; every name the pack adds goes through `_extend`, which refuses one the vendored module
  already has. Any other failure while patching (a wrapper reading a renamed name) also exits 2.
- `PINNED` holds the source sha256 of every vendored function the pack copies or re-implements rather
  than wraps (`Simctl.native_resolved`, `Simctl.permissions`, the two `sdk_db`, `lab_setup`'s
  `swift_api_published` and Capacitor pair). If a re-vendor changes one, the pack refuses until its copy has
  been reviewed against the new source and the hash updated. WO-191's hooks deleted four copies: the
  `run_host` companion runner, `Capture.sdk`, `lab_setup.published` and `ensure_native`.
- Wraps are not pinned. A wrapper that leans on vendored internals (`to_logcat`'s line shape, the text
  `assert_native` and `Report.line` rewrite, `_validate_hooks`' stand-in `$`) still needs the
  manual seam re-check in [`VENDORED.md`](VENDORED.md) at every re-vendor; the selftest catches most of
  it.

What it changes:

| Area | Fetch |
|---|---|
| SDK log | Android: the logcat tag `TSBackgroundFetch`. iOS: `NSLog` lines starting `[TSB…` (no os_log subsystem), retagged to that tag. `SDK_LOG` (what `Capture.sdk()` reads) reads the log on both OSes, never a database, and only lines from the app under test's own processes |
| Native | `tsbackgroundfetch` in `labs/m2`; `TSBackgroundFetch.xcframework` and `PROJECT:TSBackgroundFetch-<build>` on iOS |
| Permissions | None granted or revoked; there are no SDK dialogs |
| Vocabulary | [`harness/vocabulary.yaml`](harness/vocabulary.yaml) is seeded from `types/background-fetch` and has no State tree. `configure(config, onEvent, onTimeout?)` is an `events:` declaration (`subscribe: configure`, `args:` the config, `errors: true` for onTimeout); it can never be an `api:` hook. The `STATUS_*` and `NETWORK_TYPE_*` constants are probed: `{api: STATUS_AVAILABLE, probe: true, returns: {$: {equals: 2}}}` |
| Headless names | `fetch` and `timeout` (`fetch_pack.HEADLESS_NAMES`, labkit's `HEADLESS_NAMES` hook). A lab driver logs `LAB point=headless event=fetch` for a HeadlessEvent with `timeout: false`, and `event=timeout` otherwise: fetch's HeadlessEvent has no name |
| Implicit expectations | Every step that expects anything also expects `configureOutcome: ok` and `foreignLines: 0` (below). Both are early metrics, so a step can still end on its evidence |
| Platforms | `labs/platforms/<name>/`: a `lab.yaml`, a `build.sh <label> <plugin>` and an `app/` (bg-forge's shape). `react-native`: Android, and iOS on CocoaPods and SwiftPM. `capacitor` (2026-11-12): Android, Tier 1 (every Android scenario; the shared ones are bridge-neutral, conformance stays in `api-smoke`). (2026-11-13) and iOS on CocoaPods and SwiftPM, on the Simulator: every iOS scenario (a host generated from @capacitor/cli's template; its driver pauses its native polling while hidden on iOS, or the app is never suspended). Flutter and Cordova follow (WO-002) |
| Suite | `sweep.SUITE`: the first slice (`termination-calibration`, `api-smoke`, `events-fetch-android`), then Tier 1 on react-native Android (`api-constants`, `events-initial-ignored`, `events-duplicate`, `events-task-android`, `events-timeout-sdk`, `stop-on-terminate`, `headless-kill`, `headless-activity-destroyed`) and the measurement `recreate-foreground-android` (WO-002, suspected defect 10), then WO-007's lab guard `restart-foreground-android` (an app that restarts itself); then iOS's (`ios-fetch-sim`, `ios-timeout-sim`, `ios-task-sim`, `ios-registration`, `api-smoke-ios`, and Tier 2's `ios-stop-start`); then WO-013's lab guard `stop-scope` (Android) and `stop-scope-ios` (Simulator), each n/a on the other OS; then WO-015's lab guard `restricted-status-android` (Android, n/a on iOS) |
| Setup / doctor | The fetch submodules, `capacitor/background-fetch`, the `tsbackgroundfetch` pin through `publish_native_fetch.sh`. The iOS pin is not built yet, so `./labkit setup` without `--os android` stops at the iOS native step even when doctor counts it as a to-do |

**What a fetch lab driver logs, beyond bg-forge's protocol.** `LAB app=config json=<config>` before
each `configure()` call, and `LAB app=configure source=<boot|event-arm|…> outcome=<ok|rejected|skipped>`
when it settles (or the boot decision not to make one). `configureOutcome` and the evidence end both read
them. The app's `Application` logs `LAB point=appCreate pid=<pid> process=<process>` in every process,
headless ones included, which ties a process to the app (below).

## Host actions (Android)

These sit beside bg-forge's `kill: true` (`run-as <pkg> kill -9`), with the same `after:` / `delay_s`
grammar and the same `host i=<i> action=…` marks, scored by `actionsDone`:

```yaml
actions:
  - {after: {armed: configure@0}, delay_s: 2, job: 999}             # cmd jobscheduler run -f <pkg> 999 (the fetch job)
  - {after: {api: "scheduleTask#0"}, delay_s: 2, job: com.foo.task}  # a custom task: its jobId is the taskId's String.hashCode
  - {after: {point: host}, force_stop: true}                          # am force-stop <pkg>, then waits until no process is left
  - {after: {point: host}, delay_s: 3, job: 999, expect: absent}      # JobScheduler must answer "Could not find job"
  - {after: {event: configure@0}, delay_s: 3, job: 999,
     unspaced: "2026-11-09 inside the SDK's 5 s window: dropped"}      # a repeat fired inside the duplicate guard, on purpose
```

- **`job:`** must wait `delay_s: 1.5` or more after its conditions, because FetchJobService ignores a
  run less than 1 s after scheduling. A repeat of the same job on one device waits out the SDK's 5 s
  duplicate guard, and the step's window is budgeted for that wait.
- **`unspaced:`** (WO-002 Tier 1) fires a repeat without that wait, inside the SDK's duplicate guard, on
  purpose: firing inside the guards to get a delivery is a shortcut WO-002 rejects (the drop reads as an SDK
  defect), so it is a measurement only. It is a dated reason (`"YYYY-MM-DD <why>"`), only on a repeat of a
  job fired earlier in the step, never with `expect: absent`, and only in a step whose expect states
  `duplicateJobs` as a number. Its mark carries `unspaced since_ms=<ms since the same job last ran>`.
  `events-duplicate` is the one user.
- **`expect:`** says what the step expects of the job: `present` (the default: it runs) or `absent`
  (JobScheduler holds no such job). The other answer is a scored miss, `actionsDone:
  action<i>=missed(no-job)` or `missed(present)`; the step still runs. JobScheduler's answer rides in
  the mark as `said=` (non-word runs as `_`, 60 characters).
- **`force_stop:`** first reads `dumpsys jobscheduler <pkg>`; its mark carries the jobs JobScheduler held
  just before (`held=999`), which `jobsAtForceStop` reads.
- **`force_stop` versus `kill`.** Measured by `termination-calibration` on 2026-11-05, on both Lab
  emulators (Android 16): `am force-stop` cancels the app's fetch job (job 999), `run-as kill -9` keeps
  it. A headless scenario terminates with `kill: true`. run.py itself force-stops the app before and
  after every step, so each step configures again, and no job carries across a step boundary except
  through a `process: live` step.
- **`jobscheduler.txt`.** At the end of every Android step, before run.py's own end-of-step force-stop,
  the host reads `dumpsys jobscheduler <pkg>` into the capture, its header carrying the host's clock
  (`host_ms=`). The `jobIds` metric lists the job ids registered there; `jobStops` reads its `Job history:`.
- **How it is wired.** `job` and `force_stop` are two of labkit's own action kinds (`ACTION_HANDLERS`, bg-forge
  WO-191), registered by the pack: the vendored `_validate_moves` checks them (fetch's rules in the kind's
  `validate`) and the vendored `run_host` runs them. One loop runs every action and move of a step, so a slow
  `job:` (a repeat waiting out the duplicate guard, up to 5.5 s) or `force_stop:` (up to 2 s) delays an action or
  move due at the same time, and one that fails stops the step's remaining actions (unscored). Until WO-191 they
  ran on a companion thread; no shipped scenario has a step where the difference shows.

**Fetch metrics.** The Android SDK's own lines, counted in the window: `fetchReceived`, `fetchFinished`,
`fetchTimeouts`, `jobFinished`, `jobStopped`, `duplicateJobs`, `stoppingOnTerminate`,
`headlessTaskErrors`, `graceFinishes` (WO-017, below), `fetchTally`, and `jobsRegistered` (the jobIds of the SDK's `- registerTask:`
lines: what the SDK asked JobScheduler for, logged before the call, whose result it discards). From
JobScheduler itself: `jobIds` (step end) and `jobsAtForceStop` (the `force_stop` mark). Over the whole
log: `configureOutcome` (`ok`, `-` when no configure() was made, else `<source>=<outcome>` or
`unsettled=<n>`), `bootBroadcasts` (the SDK BootReceiver's broadcasts: on Android 16 every launch after an
`am force-stop` delivers BOOT_COMPLETED, and run.py force-stops before every step), and `foreignLines`.
bg-forge's generic metrics (`crashes`, `apiAssertions`, `eventAssertions`, `actionsDone`, …) apply as
they are.

Added for Tier 1 (WO-002, react-native Android), each from the app's own processes in the window:

| Metric | Reads |
|---|---|
| `jobStops` | JobScheduler's `Job history:` STOP rows for the app, `<jobId>:<reason>=n` (`999:onStartJob_returned_false=1`: a run the SDK ignored, which it logs nothing about; `app_called_jobFinished`: a delivered one). Kept from the step's `measure_from` mark (launch or trigger) on; `no-epoch` where a capture cannot place them |
| `jobsCancelled` | the jobIds of the SDK's `- cancel taskId=…, jobId=N` (stop(), stopOnTerminate's lazy stop, a reschedule) |
| `rnHeadlessInit`, `rnHeadlessStarts`, `rnHeadlessEnds`, `rnHeadlessErrors` | React Native's HeadlessTask: a ReactContext built (the cold path), each JS task started and ended, and its error lines |
| `headlessNoTask` | React Native's `No task registered for key BackgroundFetch` (the 4.4.2 cold-start race) |
| `headlessLatencyMs` | the slowest hand-over, ms from the SDK's receipt to the headless task's `point=headless event=fetch` (a headless timeout is not one) |
| `driverEvents`, `driverFinishes` | the foreground driver's own deliveries (`fetch=1,timeout=1`) and how it finished them (`fetch:withheld=1,timeout:ok=1`) |
| `appProcesses` | the app's processes started in the window (`point=appCreate`) |
| `fetchTimeoutSkewMs` | how far `[BGTask] timeout:` landed from 60 s after its receipt |
| `lifecycleTally` | the SDK's LifecycleManager lines, sorted (`headless:true=2,onStart=1`) |

**Which process is the app's.** Logcat is device-wide, and bg-forge's lab apps link TSBackgroundFetch
too. An SDK line counts only from a process tied to the capture's package: a `point=appCreate
process=<pkg>` line or an ActivityManager `Start proc <pid>:<pkg>/`. On a `process: live` step (its
process started before the step's log) the driver's `app=boot` process also counts. `foreignLines`
counts the SDK, `point=headless` and `point=task-` lines of every other process; it is implicit 0,
because bg-forge's headless metrics read those lines from every process and its contamination check
does not see them.

## The background restriction (Android, WO-015)

A user can restrict an app's background activity (Settings' "Restricted" battery use). Android keeps that as the
app-op `RUN_ANY_IN_BACKGROUND` (`ignore`), which `ActivityManager.isBackgroundRestricted()` reads, and holds the
app's jobs and alarms while its uid is idle. `restricted-android` proves no fetch event fires then, and what
`status()` answers; `restricted-soak-android` is its 106-minute soak on the natural schedule, recorded once;
`restricted-settle-android` (WO-002) watches the first minute after HOME, before the uid idles. None of these three
is in the SUITE. A `restricted-android` cell takes about 480 s and a `restricted-settle-android` cell about 327 s,
more than sweep's default `--timeout 300` per run, so sweep them with `--timeout 1500` and `--timeout 900`.
WO-015's guard in the SUITE is `restricted-status-android`: what `status()`, `start()` and `configure()` answer for
a restricted app on screen, and what `status()` and `start()` answer once the restriction is lifted. A cell takes
about a minute.

```yaml
steps:
  - name: restricted-task
    backgroundRestricted: true                                       # the app-op `ignore` before the launch
    actions:
      - {after: {api: "scheduleTask#1"}, delay_s: 2, background: true}   # HOME, then the uid idled and read back
      - {after: {point: host}, delay_s: 38, backgroundRestricted: false} # the lift, mid-step
```

The lift comes 38 s after the `background` mark: past the 35 s at which JobScheduler would run the 20 s one-shot
unrestricted (its delay alarm's window end, WO-015's Log). A lift before that would show "nothing before the lift"
for a job that was not due yet.

- **`backgroundRestricted: true`** (a step key, Android; the scenario excuses ios). Before every Android launch the
  pack sets `RUN_ANY_IN_BACKGROUND` (a wrap of `run.set_accuracy`): `ignore` for this key, `allow` for every other
  step, so a restriction an aborted run left is repaired by the next launch. Each set is read back with `cmd appops
  get` (`RUN_ANY_IN_BACKGROUND: ignore`, `…: allow`, or the pruned `No operations.` / `Default mode: allow`), and a
  set that does not take refuses the step. Before `ignore` it reads the preconditions: both `activity_manager` flags
  (`bg_auto_restricted_bucket_on_bg_restricted`, `kill_bg_restricted_cached_idle`) `false` or `null`, and the app off
  `dumpsys deviceidle whitelist`; otherwise nothing is held, and the step is refused. The app-op is set `allow`
  again after the step's capture and at the run's end (a wrap of `Adb.close`).
- **`background: true`** on Android presses HOME, waits until the app's uid reads background (` bg:` in `dumpsys
  activity processes`' `UID states:`), sends `am make-uid-idle <pkg>`, and waits until it reads ` idle`. The
  restriction holds only while the uid is idle. A read-back that fails refuses the step; the mark carries it
  (`via=home uid=u0a297 procstate=LAST bg_ms=… idle=yes`).
- **`forceIdle: false`** beside `background: true` (WO-002, Android; the scenario excuses ios) sends no
  `make-uid-idle`: the uid is read back background and not idle (`idle=no` in the mark), and Android idles it on
  its own clock, 60 s after it went background. Until then the restriction spares it, so a restricted app's job
  that comes due runs (`restricted-settle-android`). A uid that already reads idle refuses the step. It budgets
  the 5 s background read beyond its `delay_s`, for its own span only: the load check starts an action that waits
  on `{point: host}` at the first batch, not at this action's end, so the step's window has to leave room for the
  chain itself (`restricted-settle-android`'s does, to the second).
- **`kill: true`** now reads the uid back gone from `UID states:` (a killed app's uid is gone, not idle, and
  `make-uid-idle` is never sent after it). A uid still listed 2 s later refuses the step.
- **`backgroundRestricted: false`** is the lift, in a step that sets the key, once. It reads `dumpsys jobscheduler
  <pkg>` and `dumpsys alarm` (kept as `lift-jobscheduler.txt` and `lift-alarm.txt`), writes `point=lift-begin`, then
  sets `allow`, read back. Its mark carries what Android held: `held=` the app's jobs held while due (`Run time:
  earliest=` not in the future, or forced by the step's own `job:`), `alarms=` the count of its `Pending user blocked
  background alarms:`.
- **Read on the lab image** (Android 16, 2026-12-14): `cmd jobscheduler run -f` of a restricted, idle app's job
  answers `Running job [FORCED]` and the job does not run (`readyNotRestrictedInBg: false`); at the lift it runs at
  once. FlexibilityController applies no constraints there (`fc_applied_constraints=0`).

| Metric | Reads |
|---|---|
| `configureStatus` | the `status=` each configure() resolved, from the driver's `app=configure … outcome=ok status=<n>` (`2`; `-` when it rejected). Early, as `configureOutcome` |
| `configureRejection` | what each configure() that rejected rejected with, `<source>=<message>` from the driver's `app=configure … outcome=rejected … message=<m>` (Cordova's on a restricted app: `boot=1`, `event-arm=1`); `-` when none rejected. Early, as `configureOutcome` |
| `appOpAtLaunch` | `RUN_ANY_IN_BACKGROUND` as set and read back before the launch: `ignore` or `allow` (`restriction.txt`) |
| `restrictionGate` | the preconditions read before a restricted launch, `<flag>=<value>,…,allowlisted=no`; `-` on an unrestricted step |
| `jobsAtLift`, `alarmsAtLift` | the lift mark's `held=` and `alarms=`; `no-lift` without one |
| `historyBetweenMarks` | JobScheduler's `Job history:` rows of the app's from the lift's read, later than the `background` (or `kill`) mark: `<jobId>:<START\|STOP>=n`; `-` for none, but only when the read still holds an older row of the app's (the history is a 100-event ring for the whole device), else `unread` |
| `deliveredBeforeLift`, `deliveredAfterLiftMs` | the app's delivery lines (the SDK's `event received:`, the driver's `app=event=`, `point=headless`) before the `lift-begin` mark, and ms from it to the first after |
| `fetchTallyBeforeLift`, `fetchTallyAfterLift` | `fetchTally`'s `taskId=n` counts, from the SDK's `event received:` lines only, before the `lift-begin` mark and at or after it; `no-lift` without one. The SDK writes its line even when the driver's JS is frozen (WO-002) |

`restriction.txt`, `lift-jobscheduler.txt` and `lift-alarm.txt` are raw, like `jobscheduler.txt`, and not committed.

## A page the WebView froze (Android, WO-017)

From WebView 143, Blink freezes a hidden page 60 s after it is hidden (5 minutes before). A frozen page runs no timer
and gets no network response and no postMessage, but code that native runs there with `evaluateJavascript` still runs.
`webview-freeze-android` runs a one-shot's job (`job:`) 75 s after HOME, on such a page, and times its run. It is not
in the SUITE.

- **The drivers' page lines.** On Android, Cordova's and Capacitor's drivers log `LAB app=page
  lifecycle=<hidden|visible|freeze|resume>`: `visibilitychange`, and the Page Lifecycle API's `freeze` and `resume`,
  which Chromium fires as it freezes and resumes the page. The beat, a timer, goes silent at the freeze. On iOS the
  drivers log their visibility as before (`PAUSE_HIDDEN`), and WebKit fires neither `freeze` nor `resume`.
- **The variant.** `WO-017` is FIX with native at WO-017's D2 (`668cd09`) and Capacitor's checkout at its D1 (a)
  (`4740e61`).
- **Why the host runs the job.** A one-shot left to its delay runs when JobScheduler's delay alarm comes, and that
  alarm is one for the whole device (TimeController): armed for the earliest delay of any app's job, re-armed only for
  an earlier one, and not exact (a window 75% as long as the time from arming to the delay). On Lab2 a 77 s one-shot
  had not run 236 s after `scheduleTask`: the alarm was armed for another job's earlier delay, 9.6 minutes before that
  delay, and its window ran past the step (WO-017 Log). A scenario that leaves a one-shot to its delay, such as `restricted-settle-android`, depends on that alarm too.

| Metric | Reads |
|---|---|
| `pageLifecycle` | the driver's page lines in the window, tallied: `freeze=1,hidden=1`; `-` with no page (React Native, Flutter) |
| `pageFreezeMs` | ms from the page's `hidden` to the first `freeze` after it (MEASURED 59 998-60 004 on Lab1's and Lab2's WebView 153); `-` for no freeze, `no-hidden` for a freeze with no `hidden` before it |
| `pageAtDelivery` | the page's state at each of the SDK's receipts, from the last page line before it: `frozen=1`; `visible` before any page line; `-` with no page |
| `driverLatencyMs` | the slowest hand-over: ms from the SDK's receipt to the driver's `app=event=fetch` for its taskId. `held` when one never came in the window, as on Capacitor's default bridge before WO-017. A receipt handed to a headless task reads `held` too |
| `runMs` | the longest run: ms from the SDK's receipt to the next `- jobFinished`. That line names no task, so each receipt takes the first free one after it. `open` when a receipt has none in the window |
| `graceFinishes` | the SDK's `[BGTask] <taskId> not finished 5000 ms after its timeout` warnings: the SDK ending a run that the app left open (native `668cd09`, WO-017's D2); none before it |

## Host actions and metrics (iOS)

(WO-002 phase 2a, D3) The Simulator has no JobScheduler and no usable BGTaskScheduler.  A fetch is fired the way
SpringBoard sends one: `xcrun simctl push <udid> <bundle>` with `{"aps":{"content-available":1}}` makes it deliver
UIKit's legacy background fetch, which the app's AppDelegate forwards to the SDK.  It works in the foreground,
suspended, and not running.  Three action kinds: `fire` and `terminate` are iOS only, so a scenario using one excuses
android; `background` runs on Android too since WO-015 (below), with Android's own read-back:

```yaml
actions:
  - {after: {api: "status#0"}, delay_s: 3, fire: fetch}          # simctl push: exit 0, or 121 "no user visible content"
  - {after: {api: "status#0"}, delay_s: 2, background: true}     # Settings launched over the app (suspended within 1 s)
  - {after: {api: "status#0"}, delay_s: 2, terminate: true}      # simctl terminate: the next `fire` launches it
```

- **Relaunches:** a boot that follows the step's own `terminate` is the app relaunched in the background, not
  another lab's app.  The pack's wrap of `devices.contamination` excuses one boot per terminate, and every other
  finding stands.
- **Counts:** `fetchReceived` and `fetchFinished` count the iOS SDK's own lines on iOS
  (`[TSBackgroundFetch performFetchWithCompletionHandler]`, `[TSBackgroundFetch finish] … (n of m)`).  The Android-only
  counts read `-` there.
- **New metrics, iOS only:**
  - `legacyFetchStates`: the app state at each delivery, e.g. `background=1`.
  - `legacyResults`: what UIKit's completion handler was given, e.g. `newData=1`.
  - `springboardResults`: SpringBoard's own record of the result, e.g. `RetrievedNewData=1`. The log filter keeps
    SpringBoard's `SBBackgroundFetchTask` lines for this.
  - `legacyTimeoutAfterMs`: ms from delivery to the driver's `event=timeout`.
- **Custom tasks (`ios-task-sim`):** BGTaskScheduler can't launch one on the Simulator, so the lab app has a hook.
  `scheduleTask` rejects there, but the SDK has already listed the task with its callback.
  `fire: task` / `fire: task-timeout` with a `taskId:` posts a Darwin notification, `<bundle>/<kind>/<taskId>`
  (`simctl spawn <udid> notifyutil -p`). LabModule observes one for each task identifier the app's Info.plist
  permits, and calls that task's `execute` or `onTimeout`, as BGTaskScheduler and the expiration handler do on a
  device. A suspended app gets the notification only when it next resumes, so these steps keep the app in front.

  ```yaml
  - {after: {api: "scheduleTask#1"}, delay_s: 3, fire: task, taskId: com.transistorsoft.fetchlab.task}
  - {after: {event: configure@0}, delay_s: 5, fire: task-timeout, taskId: com.transistorsoft.fetchlab.task}
  ```

  - `taskFires`: what the hook did with each fire, e.g. `task:ran=1,task:missing=1` (`missing`: no such task, e.g.
    its finish destroyed it; `noCallback`: listed with no callback).
  - `taskSubmitErrors`: why the SDK couldn't submit, e.g. `BGTaskSchedulerErrorDomain:1=1` (the Simulator's
    Unavailable). `TSBackgroundFetch:0=1` would mean an identifier the Info.plist doesn't permit.
  - `sdkTasks`: the task identifiers the SDK lists at the step's end (the last tick's probe), `-` for none.
  - `driverTally` (both OSes): the driver's deliveries by kind and taskId, e.g.
    `fetch:com.transistorsoft.fetchlab.task=1`.
- **Launch-handler registration (`ios-registration`):** BGTaskScheduler logs each registration in the app's own
  process, under the `com.apple.BackgroundTasks` subsystem, which the log filter keeps. It logs
  `registerForTaskWithIdentifier: <id>`, then `Application finished launching` and `Handling app launch` for the
  launch. A step's `extras: {sdkLaunchCall: delegate|scene|none}` tells the host where to call the SDK's
  `didFinishLaunching()`:
  - `delegate` (the default, and what an OS launch with no arguments gets): in the app delegate, as the install
    docs say;
  - `scene`: in SceneDelegate, after the launch;
  - `none`: not at all, leaving only the SDK's `+load` path.

  The host logs `LAB point=didFinishLaunching … sdkLaunchCall=<value>` at each launch.
  - `bgRegistrations`: each registration in the app's processes, placed against those two lines, e.g.
    `com.transistorsoft.fetch:launching=1`. The places are:
    - `launching`: before `Application finished launching`, so from the app delegate;
    - `finished`: after it, before `Handling app launch` (the SDK's `+load` path);
    - `late`: after `Handling app launch`;
    - `unplaced`: a line the placing needs is missing;
    - `rejected`: the identifier isn't in the Info.plist.

    A second registration of one identifier crashes the app (BGTaskScheduler raises), so `crashes` catches it.
  - `sdkLaunchCalls`: where the host made its call, e.g. `scene=1`; `-` for none.
- **API smoke (`api-smoke-ios`):** `api-smoke`'s hooks on iOS, in a scenario of its own, as bg-forge splits an API
  scenario per OS. On the Simulator `scheduleTask` rejects (`outcome: rejected`, with the task identifier the iOS
  host permits), and BGTaskScheduler's own lines replace JobScheduler's reads:
  - `bgSubmits`: the requests the SDK handed BGTaskScheduler, by kind, e.g.
    `com.transistorsoft.fetch:appRefresh=1,com.transistorsoft.fetchlab.task:processing=1`. It is the counterpart of
    `jobsRegistered`, and like it, shows the SDK asked, not that the OS took the request.
  - `bgCancels`: the requests the SDK asked it to cancel, e.g. `com.transistorsoft.fetch=1`.
  - `sdkSubscribers`: the fetch listeners the SDK holds at the step's end (the last tick's probe), `-` for none.
    With `sdkTasks`, it is the counterpart of `jobIds`.

## Pinning

The native SDK a variant tests is a label in `labs/m2` (Android) and `labs/xcframeworks` (iOS), built from a recorded commit:

```
labs/harness/publish_native_fetch.sh 4.1.1-master-5de5242 labs/checkouts/native-5de52423e
```

- The checkout is a detached worktree of `native/background-fetch`
  (`git -C native/background-fetch worktree add --detach "$PWD/labs/checkouts/native-<sha>" <sha>`,
  with an absolute path). `labs/checkouts/` and `labs/m2/` are gitignored.
- The script publishes `com.transistorsoft:tsbackgroundfetch:<label>` with bg-forge's
  `lab-publish.init.gradle`, checks the POM and AAR carry the label, and writes
  `labs/m2/.provenance/<label>.txt` (native commit, dirty flag), which every capture's `run.json` records.
- A variant names the label (`native:`) and its commit (`native_source.android:` / `.ios:`); `./labkit setup`
  rebuilds a missing label from that commit.
- The React Native app resolves `tsbackgroundfetch` only from `labs/m2` and fails its build unless the
  resolved version is the label and the AAR's sha256 equals the one in `labs/m2`.
- **iOS** (WO-002 phase 2) is a label in `labs/xcframeworks`, built from the same worktree:

  ```
  labs/harness/publish_native_fetch_ios.sh 4.1.1-master-5de5242 labs/checkouts/native-5de52423e
  ```

  The script archives the Simulator slice alone, with the release build's Simulator flags, then signs it
  ad hoc. It never uses the checkout's committed `TSBackgroundFetch.xcframework`, which is the last
  release's binary. It checks that the slice's version and build match `versioning/TSBackgroundFetch.properties`,
  that the slice carries `PROJECT:TSBackgroundFetch-<build>`, and that its three headers are public. Then it
  publishes, beside the xcframework:
  - the checkout's podspec, stamped with the iOS version, which a Podfile pins by `:path`;
  - the checkout's `Package.swift`, its binary target pointed at the label's xcframework, with the Swift
    overlay's sources at the path that manifest names;
  - `labs/xcframeworks/.provenance/<label>.txt`: commit, dirty, marketing, build and `sha256_sim`.
- **One label, one native commit, two versions** (D6). The label is named after Android's version, and each
  OS's provenance records its own. At `5de5242` that is iOS 4.2.0 (4200) and Android 4.1.1, so a plugin
  podspec's `~> 4.2` resolves.

## Commands

```
./labkit doctor | setup [--os …]     tools, then the repo; doctor changes nothing
./labkit status | up | down          the Lab devices, shared with bg-forge's lab (same names, same claims dir)
./labkit sweep | run [switches]      the suite / one scenario
./labkit board | summarize           results
./labkit selftest                    fetch_selftest.py, the vendored slots selftest, vendor_check.sh — offline
./labkit vendor-check | pack | env   the vendored bytes; the pack's seams; the pack for a hand-run shell
```

## Devices

The four Lab devices are bg-forge's:
- the Android emulators Lab1 and Lab2, on emulator-5580 and emulator-5582;
- the iOS Simulators Lab1 and Lab2.

Both labs use the same machine-wide claims directory and sweep lock
(`~/Library/Caches/transistorsoft-lab/claims`). A fetch sweep and a bg-forge sweep therefore queue; they
never run side by side. Never set `LAB_CLAIMS_DIR` and never use a separate device.

Since bg-forge WO-191 each lab's first step evicts every other lab app on the device by package prefix
(`com.transistorsoft.labs.*`, `com.transistorsoft.fetchlab.*`), and on Android force-stops every other
Transistor app too (`labkit.evictions`, run.py:719-725): verified on both OSes and by back-to-back sweeps
(WO-002 Log, 2026-11-09).

A capture's path has no device in it (`captures/<platform>/<scenario>/<variant>/<step>`, bg-forge's
layout), so the last run of a cell overwrites the one before it. To keep a run, copy its step
directories under `labs/baselines/<date>-<what>/` (gitignored) before running the cell again.

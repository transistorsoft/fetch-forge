---
id: WO-014
title: On Flutter Android, an `initialized` from the headless engine that destroyBackgroundIsolate() just destroyed still reaches HeadlessTask and re-arms the registered flag with no engine or channel, so the next headless task crashes the app with an NPE in dispatch()
status: verify
created: 2026-12-10
platforms: [android]
submodules: [flutter/background_fetch]
branch: fix/WO-014-flutter-headless-stale-initialized
issues: [transistorsoft/flutter_background_fetch#418]
supersedes: []
---

> **Found by** a customer report, transistorsoft/flutter_background_fetch#418 (2026-12-10; the reporter has no
> support subscription). Their diagnosis of the race is correct. Triage on 2026-12-10 confirmed it in source and
> corrected which call is the fatal one (Diagnosis, "Two stages"). They ship their own patch in a local copy of 2.0.1
> and offered a PR. Chris chose to fix it in-house.

## Diagnosis

**Refs read** (2026-12-10):
- the plugin at `2.0.1` (`5bfde11`, which is also `origin/master`);
- native tsbackgroundfetch 4.1.1 (`351ba84`), which the plugin's `4.1.+` resolves to on Maven Central;
- the Flutter 3.50.0 engine Java in the local SDK (the reporter runs 3.50.2).

Paths are under `android/src/main/java/com/transistorsoft/flutter/backgroundfetch/` unless stated. A second read
(Sonnet, read-only) re-checked all 21 citations and the conclusion: all confirmed, with one line range corrected.

**The race (PROVEN from source; not run here):**
1. A fetch arrives while the app is headless. Native `doFetch` → `fireHeadlessEvent` (native `BackgroundFetch.java:279-281`,
   `BGTask.java:237-253`) → `new HeadlessTask(context, task)` (`HeadlessTask.java:78-83`). `TaskRunner` posts `run()`
   to the main looper (`:212`). `dispatch()` → `startBackgroundIsolate()` creates `sBackgroundFlutterEngine` and
   `sDispatchChannel`, sets this task as the channel's handler (`:148-152`), and starts the Dart callback (`:161-162`).
   The flag is false, so the task logs "waiting for client to initialize" and returns (`:119-123`).
2. Dart's `_headlessCallbackDispatcher` sets its handler and sends `initialized` (`lib/background_fetch.dart:672`, `:693`).
3. Flutter's `DartMessenger` looks up the handler **when the message arrives** (`DartMessenger.java:340`), captures it in a
   Runnable (`:308-323`) and posts that to the main looper (`PlatformTaskQueue.java:16-20`). `setMessageHandler(channel,
   null)` only removes the map entry (`DartMessenger.java:202-207`), so a call already posted still runs.
4. The user opens the app. `onAttachedToActivity` → `HeadlessTask.destroyBackgroundIsolate()` (`BackgroundFetchModule.java:113`)
   destroys the engine, nulls the channel and sets `sHeadlessTaskRegistered` to false (`HeadlessTask.java:65-76`).
5. The `initialized` posted before step 4 runs now: `onMethodCall` (`:89`) → `initialize()`, which:
   - calls the `onInitialized` listeners with a null engine (`:96-103`);
   - sets the flag to true (`:104`), the only `set(true)` in the plugin;
   - calls `dispatch()` (`:105`). The engine is null, so it calls `startBackgroundIsolate()`, which creates nothing
     because the flag is true (`:147`). `invokeMethod` on the null channel then throws (`:129`). The only catch is
     `JSONException` (`:130`).

**Two stages, and which one is fatal:**
- **Stage 1 is caught and logged, not fatal (PROVEN from 3.50.0 source).**
  - `MethodChannel.IncomingMethodCallHandler.onMessage` wraps `onMethodCall` in `catch (RuntimeException)` and logs
    `E/MethodChannel#com.transistorsoft/flutter_background_fetch/headless: Failed to handle method call`
    (`MethodChannel.java:285-290`).
  - Its reply to the detached engine only warns (`FlutterJNI.java:1217-1232`, `:1238-1258`).
  - `DartMessenger.invokeHandler` catches `Exception` again (`:287`).
  - The stale task is never finished on this path.
- **Stage 2 is the `FATAL EXCEPTION: main` (INFERRED from code; not run).**
  - The flag stays true, with no engine and no channel, until the next `destroyBackgroundIsolate()` (an Activity
    attach) or process death.
  - The next `HeadlessTask` goes through `run()` → `dispatch()` (`:109-111`). It is posted with `getUiHandler()`, which
    is the main looper (native `BackgroundFetch.java:43-48`), and nothing wraps it in a try/catch.
  - `startBackgroundIsolate()` declines (`:147`), and the same NPE at `:129` is uncaught.
  - That needs the Activity to be destroyed while the process lives (`BackgroundFetchModule.java:138-143` →
    `setHeadless(true)`), followed by a headless task. That is either the next fetch, or the stale task's own 60 s BGTask
    timeout (`BGTask.java:28`, `:85`, `:212-217`), which builds a new `HeadlessTask`. If the app is still in the
    foreground at 60 s, the timeout goes to the main isolate's `onTimeout` instead (`BGTask.java:207-211`).

**The reporter's trace and repro:**
- Their trace pairs `FATAL EXCEPTION: main` with frames `dispatch:129 ← initialize:105 ← onMethodCall:89`. On stock 3.50,
  that chain is the stage-1 *log*.
- Their repro (`postDelayed(this::initialize, 3000)` in `onMethodCall`) moves `initialize()` outside `MethodChannel`'s
  catch, which makes stage 1 fatal.
- **UNVERIFIED:** which path their production Crashlytics events take. The reply asks for the full frames, foreground or
  background, time since app open, Android versions, and whether those builds had their patch.

**Since when:**
- 1.6.2 (2026-04-20, CHANGELOG `## 1.6.2`; commit `7933027`) added `destroyBackgroundIsolate()` on attach. Before that
  nothing destroyed the headless engine, so no `initialized` could arrive after a destroy.
- The repo has no 1.6.x or 1.7.0 tags (the dating is from the CHANGELOG and the commit).

**The window (INFERRED):**
- `initialized` must be queued on the main looper before the attach that runs the destroy, and run after it. Slow
  devices and debug builds widen it.
- The reporter hit it opening the app 4.5–9 s after forcing the fetch, on a debug build on an Oukitel WP12 (Android 11).
  The lab measured Flutter's cold headless hand-over at 165–187 ms on the AVDs (`labs/harness/scenarios/headless-kill.yaml`).

**The reporter's two related gaps (both confirmed in source):**
- **Gap A.** A task that arrives while the engine is booting logs "waiting" and returns. Nothing is queued, despite the
  comment at `:120`. Only the handler task (`:152`) receives `initialized`, and `initialize()` dispatches only that task.
  The stranded task is ended only by its 60 s timeout, which redelivers it as a timeout event, so its fetch work never
  runs. Out of scope here.
- **Gap B.** `startBackgroundIsolate()` assigns the engine and channel (`:148-152`) before it looks up `callbackInfo`
  (`:154`). On null it logs, finishes and returns (`:156-160`). That leaves an engine that never sends `initialized`, so
  every later task "waits" until the next destroy or process death.
  - Reachable when the stored registration id is missing (default `-1`, `:209`): for example, `enableHeadless: true`
    without `registerHeadlessTask`, since `enableHeadless` sets the job service either way (`BackgroundFetchModule.java:261-265`).
  - INFERRED: that `lookupCallbackInformation(-1)` returns null.
  - Fixed here as change 3.

## Proposed fix

All in `HeadlessTask.java`. No native change, so a `background_fetch` patch release ships it and the `4.1.+` pin does not
matter.

1. **Ignore a stale `initialized` (the root cause).**
   - Each task records the engine it creates in `startBackgroundIsolate()`, in a new instance field `mEngine`.
   - `initialize()` begins by checking that `mEngine` is non-null and is `sBackgroundFlutterEngine`. If not, the message
     came from an engine `destroyBackgroundIsolate()` already destroyed. It logs a warning, applies D1 to its task, and
     returns.
   - The check comes before the `sOnInitializedListeners` loop, so listeners are never handed a null engine and stay
     queued for the next live one. It does not touch the flag.
2. **`dispatch()` recovers instead of throwing (the backstop).**
   - When `sBackgroundFlutterEngine` is null, clear `sHeadlessTaskRegistered` before calling `startBackgroundIsolate()`:
     a missing engine cannot be registered. A task arriving after any inconsistent state then boots a fresh engine
     instead of being refused at `:147`.
   - Read `sDispatchChannel` once into a local. If it is null, log, finish the task, and return.
   - With change 1 in place neither branch should fire. They are what turns any future inconsistency into a recovered
     task rather than a fatal crash.
3. **When `callbackInfo` is null, `startBackgroundIsolate()` tears down what it just created (gap B).** It keeps today's
   order: engine, channel, then the lookup. On null it clears the channel's handler, destroys the engine, nulls both,
   logs "Fatal: failed to find callback", and finishes. `dispatch()` then returns instead of logging "waiting" for a
   task that is already finished. Every later task builds an engine, fails the same lookup, tears it down and finishes
   at once, instead of waiting 60 s.
   - *Revised 2026-12-10 (Log): the approved wording, "look up `callbackInfo` before creating anything", is unsafe.*

**D1 — what change 1 does with the stale task. DECIDED 2026-12-10: (a), Chris.**
- (a) **Finish it now.** The fetch is dropped, the foreground app never sees it, and the job ends at once. This matches
  the reporter's patch and today's `callbackInfo == null` path (`:158`).
- (b) **Leave it unfinished.** The SDK's 60 s timeout hands it to the foreground `onTimeout` (`BGTask.java:207-211`), or,
  if the app has closed, re-dispatches it headless. After change 2 that boots a fresh engine. This holds the job for
  about a minute for no work.
- **Chosen: (a).**

A CHANGELOG `## Unreleased` `[Android]` entry, carrying `(WO-014)`, says what customers see: no more crash after
opening the app while a headless fetch was starting. It also says that this one fetch is not run (under D1 (a)).

## Scope check

**Callers** (all confirmed by the second read; nothing else in the plugin touches these):
- `initialize()` is called only from `onMethodCall` (`:89`).
- `dispatch()` is called only from `:105` (`initialize`) and `:110` (`run`).
- `startBackgroundIsolate()` is called only from `:116`.
- The flag is set true only at `:104` and false only at `:75`.
- `destroyBackgroundIsolate()` is called only from `BackgroundFetchModule.java:113`. That runs on every attach,
  including a config-change reattach (`BackgroundFetchPlugin.java:63`, `:76`). The fix behaves the same for both.

**Unchanged contracts:**
- The `(Context, BGTask)` constructor and `@Keep`. The SDK finds the constructor by reflection (`BGTask.java:241-246`).
- `destroyBackgroundIsolate()` itself.

**Behaviour change:** the public static `HeadlessTask.onInitialized()` listeners are no longer called with a null engine
on a stale `initialized`. They wait for the next live engine. That is strictly safer for any app code that registers one.

**Threading:**
- Everything involved already runs on the main looper: `TaskRunner` → `getUiHandler()`, `DartMessenger` →
  `PlatformTaskQueue`, and attach.
- No new locking. `destroyBackgroundIsolate()` stays `synchronized`, which gives no real protection here (second read's
  note), and this order does not change it.

**Flows without the race are unchanged:** the handler task's `mEngine` is always the live engine. The lab's headless
scenarios cover those flows (Test plan).

**Change 3** changes behaviour only for an app whose registration id does not resolve. Today its first task finishes and
every later one hangs until its 60 s timeout. Afterwards every task finishes immediately with the existing Fatal log line.

## Platform parity

- **iOS: N/A.** The plugin's iOS side starts no FlutterEngine. `registerHeadlessTask` appears there only as a method
  name (`ios/background_fetch/Sources/background_fetch/BackgroundFetchPlugin.m:19`, `:84`, at 2.0.1). The lab records
  that iOS has no headless mode (`headless-kill.yaml` `not_applicable`, citing `TSBackgroundFetch.m:388-393`; not
  re-read for this order).
- **Android: this order.** `HeadlessTask.java` as cited above.
- **Other Android bridges in fetch-forge: N/A, NOT CHECKED in source this session.** Per `headless-kill.yaml`'s
  description, React Native's headless task runs in React's own runtime, and Cordova's and Capacitor's are Java classes
  the SDK reflects (`BGTask.java:237-253`). None starts a FlutterEngine, so none has this channel race.
- **Sibling product, flutter_background_geolocation (bg-forge): affected, with a different symptom. INFERRED from
  bg-forge's working tree (not a tag), not run.**
  - `flutter/background_geolocation/android/.../HeadlessTask.java:84-86` sets the flag on any `initialized`, the same
    re-arm.
  - `510bbbf` (2026-07-10) snapshots the channel (`:122-129`), so it does not crash.
  - Its `startBackgroundIsolate()` then declines while the flag is true (`:204-207`), so headless events stay queued in
    `mEvents` until the next `destroyBackgroundIsolate()`, that is, until the app is opened again.
  - Out of scope: its own order in bg-forge.

## Test plan

**Automated:**
- The plugin has no Android unit tests. `flutter test` (`test/`) must still pass; it is unaffected.

**On-device repro, on the real path.** Do not use the reporter's `postDelayed`, which moves `initialize()` outside
`MethodChannel`'s catch. Use the Flutter example app, debug build. Run 2026-12-10; deterministic on both runs.
- **The hook, temporary and never committed:** in the plugin's `_headlessCallbackDispatcher`
  (`lib/background_fetch.dart`), just before `_headlessChannel.invokeMethod('initialized')`, block for 3 s with
  `io.sleep(const Duration(seconds: 3))` (`import 'dart:io' as io;`). Add a `print` either side, to time it in logcat.
  - **Why it works:** the headless isolate runs on the Android main thread (Flutter's merged platform/UI threads; its
    `print` logs with the main thread's tid). The sleep holds the main thread, so the launch transaction queues
    first, and `initialized`'s handler Runnable is posted behind it.
  - **Not `SystemClock.sleep` in `MainActivity.onCreate`,** the protocol first written here. That sleep blocks the
    headless isolate too, so the engine is destroyed before `initialized` is ever sent. Also, the example's manifest
    launches `io.flutter.embedding.android.FlutterActivity`, so `MainActivity` is never instantiated.
- Configure (`stopOnTerminate: false`, `enableHeadless: true`, headless task registered), then kill the process
  (`run-as <pkg> kill -9`; never `force-stop`, which cancels job 999).
- **Stage 1:** force job 999. When logcat shows the dispatcher's first `print`, open the app
  (`am start -n <pkg>/io.flutter.embedding.android.FlutterActivity`).
- **Stage 2:** press Back, which destroys the Activity and sets headless mode (Home only stops it, and the fetch then
  goes to the foreground client). Force job 999 again.

**Expected results:**

| Build | Stage 1, at launch | Then |
|---|---|---|
| Before, 2.0.1 | `Failed to handle method call` with the NPE, and the app stays up | Back, then force job 999: `FATAL EXCEPTION: main` from `HeadlessTask.run` |
| After | The stale-engine warning, then `- finish: flutter_background_fetch`, and no 60 s timeout | Back, then force job 999: `$ initialized`, the fetch is delivered and finished |

The expected results match what was observed on 2026-12-10 (see the Log).

**Per-change checks:**
- **Change 2:** temporarily disable change 1's return, and rerun. Stage 2 must boot a fresh engine and deliver the task
  instead of crashing.
- **Change 3:** on a fresh install, configure `enableHeadless: true` without `registerHeadlessTask`, kill, and force job
  999 twice (more than 5 s apart). Each run logs "Fatal: failed to find callback" and `- finish`, with no "waiting".

**Lab regression, Flutter Android:** `headless-kill`, `headless-activity-destroyed`, `restart-foreground-android`,
`recreate-foreground-android`, `events-timeout-sdk`, `stop-on-terminate`. All green with their current values.

**A lab guard for the race itself: not yet designed.** It would need:
- a host action that launches the app mid-step (none found in the pack, which has `job`, `kill` and `force_stop`);
- a condition on an SDK log line;
- a way to block the headless isolate before `initialized` in the lab app: the Test plan's hook lives in the plugin's
  Dart, so the lab would need a build-time switch for it.

If built, it is `labs/harness/scenarios/headless-open-during-boot.yaml` and carries WO-014. Chris's call whether it is
worth it.

## Out of scope

- **Gap A:** queueing tasks that arrive while the engine boots. That needs its own design: what happens to queued tasks
  when the engine is destroyed? Today the 60 s timeout ends them. It gets its own order.
- **flutter_background_geolocation's** same re-arm. That is a bg-forge order.
- **Whether `destroyBackgroundIsolate()` should run on a config-change reattach.** Unchanged.
- **`initialize()` never replying** to the `initialized` call, so Dart's future never completes. Harmless; leave it.
- **A headless engine started after an attach**, when a task posted before the attach runs after it. That is existing
  behaviour (WO-012 Diagnosis) and unchanged.
- **Any native change.**

## Not an acceptable shortcut

- **Catching the NPE** (a try/catch around `invokeMethod`, or around `run()`). It hides the crash and leaves the flag
  stuck. `startBackgroundIsolate()` then refuses every later task (`:147`), so every headless fetch is silently lost
  until the app is opened again, and each one is held until its 60 s timeout.
- **The null-channel check alone,** which is bg-geo's `510bbbf` shape and the reporter's second safety net without their
  first. It stops the crash, but the flag stays true with no engine. That is exactly bg-geo's stuck-queue symptom
  (Platform parity). The re-arm (change 1) is the fix; the null check is only the backstop.
- **Clearing the channel's handler before destroying the engine** (reordering `destroyBackgroundIsolate()`). It changes
  nothing: `DartMessenger` captured the handler when the message arrived (`DartMessenger.java:340`, `:308-323`), and the
  posted call runs regardless.
- **Testing `sBackgroundFlutterEngine == null` in `initialize()` instead of engine identity.** It misses the case where
  another task booted a new engine after the destroy and before the stale `initialized` ran. The stale task would then
  set the flag and dispatch onto the new engine's channel before that isolate is listening. INFERRED; the identity
  check covers it.
- **Removing `destroyBackgroundIsolate()` on attach** (reverting 1.6.2). That brings back the `MissingPluginException` and
  stuck splash that 1.6.2 fixed (CHANGELOG `## 1.6.2`).
- **Proving the fix with the reporter's `postDelayed` repro.** It makes stage 1 fatal and does not exercise stage 2 on
  the real path. Use the `MainActivity` sleep.
- **Telling the reporter to upgrade the native SDK.** The defect and the fix are in the plugin's Java.
- **Looking up `callbackInfo` before `new FlutterEngine`.** That was change 3's first wording, rejected 2026-12-10.
  `lookupCallbackInformation` is a static native call (`FlutterJNI.java:356`), and the Dart callback cache it reads is
  loaded by native init (`flutter_main.cc:151-157`). In a cold headless process, the first `FlutterEngine` constructor
  is what loads the library and runs that init (`FlutterEngine.java:388-389`; `FlutterLoader.java:205`, `:603`). So a
  lookup before it would throw `UnsatisfiedLinkError` or return null, and every cold headless fetch would fail.

## Verification

- [x] D1 decided: (a), finish the stale task immediately
- [x] On-device, before and after, stage 1 and stage 2, as in the Test plan table (Lab1, API 36, 2026-12-10)
- [x] Change 2 (change 1 disabled) and change 3 checks (Lab1 and Lab2, API 36, 2026-12-10)
- [x] `flutter test` passes (3/3, 2026-12-10)
- [x] Flutter Android lab regression green: `headless-kill`, `headless-activity-destroyed`, `restart-foreground-android`,
      `recreate-foreground-android`, `events-timeout-sdk`, `stop-on-terminate` (sweep 20261210-172531, FIX, plugin
      `25d045b`, Lab1 and Lab2)
- [x] Anchors: `// (WO-014)` at `initialize()`, `dispatch()` and `startBackgroundIsolate()`, and the CHANGELOG
      `## Unreleased` `[Android]` entry with `(WO-014)` (committed in `c9935b9`)
- [ ] Platform parity as cited: iOS N/A; the other bridges N/A; bg-geo's re-arm handed to a bg-forge order
- [ ] Customer issue replied to: the triage reply now, and a release note on #418 when it ships

## Log

- 2026-12-10 — **Created (draft) from the triage of flutter_background_fetch#418.**
  - **Read:** plugin `2.0.1` (`5bfde11`), native `351ba84` (4.1.1), and Flutter 3.50.0's embedding in the local SDK.
  - **Second read:** Sonnet, read-only. 21 of 21 citations and the conclusion confirmed; one line range corrected
    ("waiting" is `:119-123`).
  - **Reply drafted, not posted.** It says:
    - the race is confirmed;
    - stage 1 is logged and stage 2 is fatal;
    - both gaps check out;
    - the fix is in-house, and the issue gets a post when it ships;
    - the fix needs no native update;
    - their patch is a reasonable stopgap.
    It asks for the full Crashlytics frames, foreground or background, time since open, Android versions, and whether
    the build had their patch. The draft is in the session scratchpad only, so it is not durable.
  - **Not done yet:** no branch, no code, nothing run on a device.
- 2026-12-10 — **Approved by Chris, with D1 (a):** the stale task is finished at once and its fetch is not run.
  Changes 1–3 as written. Next: `/workorder-execute WO-014`.
- 2026-12-10 — **Execution started.**
  - Branch `fix/WO-014-flutter-headless-stale-initialized` in this worktree's own `flutter/background_fetch` clone, cut
    from `5bfde11`. `origin/master` was re-checked and had not moved; the source matched the Diagnosis line for line.
  - **Reversal, change 3.** "Look up `callbackInfo` before creating the engine" is unsafe in a cold process (Not an
    acceptable shortcut, last entry), read in Flutter 3.50.0's source and not run.
  - **Chris chose tear-down instead:** keep the order, and on a null lookup destroy the engine and channel just created,
    then finish. `dispatch()` returns when no engine could be started, so a finished task no longer logs "waiting".
  - **Implemented, not committed:** changes 1–3 in `HeadlessTask.java`, each carrying `// (WO-014)`, plus the CHANGELOG
    `## Unreleased` `[Android]` entry `(#418) (WO-014)`.
  - **Checks run:**
    - `flutter test`: 3/3 passed.
    - `flutter analyze lib test`: clean. The whole-package run shows 15 issues, all in `example/test_driver`, whose
      dependencies were not fetched in this fresh clone.
    - The example's debug APK builds (arm64), with `HeadlessTask.class` recompiled.
  - **Not run:** the on-device protocol, the per-change checks, and the lab regression.
- 2026-12-10 — **Committed `c9935b9`** on `fix/WO-014-flutter-headless-stale-initialized`, in this worktree's
  `flutter/background_fetch` clone only. It is not pushed, not merged, and not in the main checkout's submodule.
  - **Status `verify`:** the device and lab boxes are open.
  - Before this worktree is archived, bring the branch over: from the main checkout,
    `git -C flutter/background_fetch fetch "$PWD/.claude/worktrees/triage-issue-418-2322fd/flutter/background_fetch" fix/WO-014-flutter-headless-stale-initialized:fix/WO-014-flutter-headless-stale-initialized`,
    or push it from here.
  - The parent's submodule pointer is not bumped. That is a separate commit, after the submodule merge is pushed.
- 2026-12-10 — **On-device protocol run.** Flutter example, debug arm64, on the Lab1 and Lab2 AVDs (API 36).
  - **Builds:** "before" is `5bfde11`'s `HeadlessTask.java`, "after" is `c9935b9`. Both share the temporary Dart hook.
  - **Reversal, the repro protocol.** The planned `SystemClock.sleep` in `MainActivity.onCreate` did not reproduce
    the race. The headless isolate runs on the main thread (its Dart `print` carries the main tid), so the sleep froze
    Dart as well, and the engine was destroyed before `initialized` was sent. Nor is `MainActivity` launched: the
    example's manifest names `io.flutter.embedding.android.FlutterActivity`.
    - Replaced with a 3 s `dart:io` sleep in `_headlessCallbackDispatcher` before `initialized`. With it, the race
      reproduces on every run. The Test plan has the new protocol.
    - Stage 2 needs Back: Home leaves the Activity alive, and the fetch goes to the foreground client.
  - **Before, 2.0.1:**
    - Stage 1: `$ initialized` 359 ms after "destroying background isolate (main engine attaching)", then
      `E MethodChannel#…/headless: Failed to handle method call`, with the NPE at `HeadlessTask.dispatch(HeadlessTask.java:129)`
      ← `initialize(:105)` ← `onMethodCall(:89)` ← `DartMessenger.invokeHandler` ← `Handler.handleCallback`. The app
      stays up.
    - Stage 2: Back, force job 999, then `FATAL EXCEPTION: main`, the NPE at `HeadlessTask.dispatch(:129)` ←
      `HeadlessTask.run(:110)` ← `Handler.handleCallback`. The process dies. This is #418's crash.
  - **After, `c9935b9`:**
    - Stage 1: `$ initialized`, then `[HeadlessTask] ignoring initialized from a destroyed background isolate:
      flutter_background_fetch` and `- finish: flutter_background_fetch`. No NPE, and no `[BGTask] timeout` in the next
      75 s.
    - Stage 2: a fresh engine ("waiting for client to initialize"), `$ initialized`, then `Headless event received`,
      then `- finish`. The same pid throughout.
  - **Change 2 check (change 1's return disabled):** the stale `initialized` sets the flag, and its own `dispatch()`
    finds no engine. It clears the flag and boots a fresh engine at once, which delivers the stale task. Stage 2 then
    reaches that live engine. There is no crash and the pid is unchanged.
    - The fresh engine starts in stage 1, not stage 2 as predicted, because the stale `initialize()` calls `dispatch()`
      itself.
    - It also shows why change 1 stays: without it, a second headless engine runs next to the UI engine and
      re-delivers a task the open app's configure had already finished.
  - **Change 3 check (no `registerHeadlessTask`, id `-1`; force job 999 twice, 8 s apart):**
    - Before: the first job logs "Fatal: failed to find callback: -1" and `- finish`, then still logs "waiting for
      client to initialize". The second job logs only "waiting", because the leftover engine holds it.
    - After: each job logs "Fatal: failed to find callback: -1", then `- finish`, and never "waiting". No `[BGTask]
      timeout` in the 70 s after.
  - **All temporary hooks reverted.** The submodule is clean at `c9935b9`.
  - **Still open:** the lab regression, parity follow-up, and the customer reply.
- 2026-12-10 — **Merged; lab regression green.**
  - Chris merged the branch into `flutter_background_fetch` `master` (`25d045b`, pushed). The parent's pointer is
    bumped to it (`5d90ea5`). The remote fix branch was deleted.
  - **Sweep 20261210-172531:** variant FIX, native `4.1.1-master-399765c` (built in this worktree from `399765c`,
    clean), plugin `25d045b` (clean), on Lab1 and Lab2. All six PASS: `headless-kill`, `headless-activity-destroyed`,
    `restart-foreground-android`, `recreate-foreground-android`, `events-timeout-sdk`, `stop-on-terminate`.
    - The measured values match the previous captures: `headlessLatencyMs` 174 on `headless-kill` (172 before).
      `bootBroadcasts` moved between `-` and `BOOT_COMPLETED=1` on three scenarios; it expects any.
    - Both headless scenarios take the plugin's `HeadlessTask` path ("waiting for client to initialize", then
      `$ initialized`). None of the six logcats contains the fix's new lines ("ignoring initialized", "no dispatch
      channel") or "failed to find callback": the change is silent when there is no race.
    - None of these scenarios opens the app while the headless engine boots, so the race itself is covered only by
      the on-device protocol above (the lab guard is not built, Test plan).
  - **Reversal, the lab build.** The first sweep (20261210-172429) failed to build the Flutter lab app: Flutter 3.50
    refuses AGP below 9.1.1 and Kotlin below 2.4.10, and the app had 9.1.0 and 2.4.0. It now has bg-forge's lab app
    versions from `bb8aea070`: AGP 9.3.1, Kotlin 2.4.20 and Gradle 9.6.0. The change is in
    `labs/platforms/flutter/app/android/`, outside this order's scope, and is not committed.
  - **Still open:** the parity follow-up and the customer reply.

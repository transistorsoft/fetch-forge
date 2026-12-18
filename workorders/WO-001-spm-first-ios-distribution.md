---
id: WO-001
title: iOS distribution moves to SwiftPM-first. CocoaPods Trunk freezes on 2026-12-02, and every CocoaPods consumer is pinned below TSBackgroundFetch 4.2.0
status: in-progress
created: 2026-11-05
platforms: [ios, tooling]
submodules: [native/background-fetch, react-native/background-fetch, cordova/background-fetch, capacitor/background-fetch, flutter/background_fetch]
branch: per phase (see "Proposed fix"); e.g. feat/WO-001-rn-spm, feat/WO-001-cordova-spm
issues: []
supersedes: []
---

> **Cross-repo.** The TSLocationManager parts live in
> `/Users/chris/workspace/background-geolocation/bg-forge` and need their own work order
> there (see Out of scope). They are listed here because the release order depends on them.

**Evidence markers used below:**
- **PROVEN:** observed on this machine: a real build or run, a command's output, or a source file read.
- **DOCS:** taken from upstream documentation or release notes, not observed here.
- **INFERRED:** reasoning, not observed.

All experiments ran on 2026-11-05 with Xcode 27.2 (27B52), the iOS 27.2 simulator (iPhone 17), CocoaPods 1.16.2 and Node 24.2.0.

## Diagnosis

### 1. CocoaPods Trunk stops accepting new versions on 2026-12-02

- **PROVEN:** `pod trunk push` of TSBackgroundFetch 4.2.0 was rejected on 2026-11-05 with "CocoaPods Trunk is in its read-only test week, so new Podspecs are not being accepted until Friday November 6 at 12:00pm ET… ahead of Trunk permanently becoming read-only on December 2nd 2026".
- **DOCS:** <https://blog.cocoapods.org/CocoaPods-Specs-Repo/> says existing specs and the CDN keep working after the freeze, and that teams with their own spec repos or vendored dependencies are unaffected. The dates are "not set in stone".
- **Consequence (INFERRED):** the last chance to put anything on Trunk runs from **Fri 2026-11-06 12:00pm ET through 2026-12-01**. After that, CocoaPods users are frozen at whatever versions are on Trunk.

### 2. State of the TSBackgroundFetch 4.2.0 release (PROVEN)

| Channel | State |
|---|---|
| GitHub Release `ios/4.2.0` | Published with `TSBackgroundFetch.xcframework.zip`. `publish-ios.sh` downloaded the uploaded zip again and confirmed its checksum. |
| Tags | `ios/4.2.0` and bare `4.2.0`, both at `5de5242` |
| SwiftPM | A fresh `from: "4.1.0"` resolves 4.2.0 and builds, using both the `TSBackgroundFetch` (Objective-C) and `BackgroundFetch` (Swift API) products |
| CocoaPods Trunk | Newest version is 4.1.1; the 4.2.0 spec on the CDN returns 404 |
| `native/background-fetch` `master` | 3 release commits ahead of `origin/master` and not pushed (as of 2026-11-05) |

4.2.0 raised the minimum iOS from 12.0 to 15.0: `TSBackgroundFetch.podspec:21` and `Package.swift:7` at the tag.

### 3. Every CocoaPods consumer pins `TSBackgroundFetch ~> 4.1.0`, which excludes 4.2.0 (PROVEN, file reads)

**Fetch plugins (this repo):**

| Consumer | Pin | iOS minimum | SwiftPM manifest |
|---|---|---|---|
| React Native: `RNBackgroundFetch.podspec:23` | `~> 4.1.0` | `:19` → 13.4 | none |
| Cordova: `plugin.xml:46-54` (`<pod name="TSBackgroundFetch" spec="~> 4.1.0"/>` at `:52`) | `~> 4.1.0` | cordova-ios writes Podfiles at 13.0 by default | none |
| Capacitor: `TransistorsoftCapacitorBackgroundFetch.podspec:16` | `~> 4.1.0` | `:14` → 15.0 | `Package.swift:18`, `from: "4.1.0"`, iOS 15 |
| Flutter: `ios/background_fetch.podspec:20` | `~> 4.1.0` | `:21` → 13.0 | `ios/background_fetch/Package.swift`, `from: "4.1.0"`, `.iOS("13.0")` |

**TSLocationManager (bg-forge):**
- **Published 4.8.3** (`native/background-geolocation` `origin/master`): `TSLocationManager.podspec:29` pins `~> 4.1.0` with minimum iOS 13.0 (`:22`). `Package.swift:20-23` uses `upToNextMinor(from: "4.1.0")` with `.iOS(.v13)`.
- **It is the only consumer that is itself published on Trunk.** Every geolocation plugin gets TSBackgroundFetch through it. The plugin pods themselves are local `:path` pods from `node_modules` or the pub cache, not Trunk pods.
- **Templates:** `native/ios/Package.swift.erb:12` already says `.v15`, and the podspec template takes its minimum from `DEPLOYMENT_TARGET_IOS` (default 15.0). But the TSBackgroundFetch range is **hardcoded** at `TSLocationManager.podspec.erb:29` and `Package.swift.erb:20-23`. The `COCOAPODS_DEP_RANGE_TSBF` and SPM version variables that `scripts/publish-ios.sh:569-571` and `:586-588` pass are never read.

**Geolocation plugins (bg-forge):** they pull TSBackgroundFetch indirectly through TSLocationManager. This was cited by the audit agent and not re-read by me.
- `RNBackgroundGeolocation.podspec:29-30`
- cordova `plugin.xml:46-49`
- Capacitor: podspec `:16-17`; `Package.swift:15-16` (iOS 14)
- Flutter: podspec `:21-22`; `Package.swift:19-20` (iOS 13)

**So pushing 4.2.0 to Trunk reaches no one by itself.** Every consumer needs a release that widens its pin.

### 4. On Xcode 27, Trunk 4.1.1 already breaks CocoaPods builds unless the host raises pod deployment targets (PROVEN)

- **The floor:** Xcode 27 refuses any deployment target below iOS 15.0. The Trunk TSBackgroundFetch 4.1.1 pod declares 12.0, and TSLocationManager 4.8.3 declares 13.0.
- **Experiment D (bare app):** the app built only with a `post_install` hook forcing `IPHONEOS_DEPLOYMENT_TARGET = '15.0'`.
- **Experiment C (Cordova):** a bare cordova-ios 8.1.1 app fails on Xcode 27.2 unless `<preference name="deployment-target" value="15.0"/>` is set.
- **Experiment B (React Native):** not affected, because `react_native_post_install` rewrites pod deployment targets.
- **Flutter and Capacitor:** whether their CocoaPods hooks raise targets: **NOT CHECKED**.
- **What fixes it (INFERRED):** this is a second reason the Trunk window matters. Getting 4.2.0 (iOS 15) onto Trunk *and* widening the pins removes the need for a manual hook for fetch users. TSLocationManager needs its own 15.0 release on Trunk for the same reason.

### 5. SwiftPM readiness by host framework

**Flutter**
- **Default (PROVEN, source):** SwiftPM has been on by default on stable since Flutter 3.44 (`flutter_tools/lib/src/features.dart:233-240`; commit `429eea7a114`, "Enable SPM by default on Stable").
- **Plugin selection (PROVEN, source):** a plugin that has `ios/<name>/Package.swift` goes into the SwiftPM package, and its podspec is ignored. Flutter falls back to CocoaPods per plugin, with a warning that this "will become an error in a future version of Flutter".
- **iOS minimum (PROVEN):** the iOS 15.0 template floor arrived in 3.47.
- **Plugin manifest (PROVEN):** it needs `FlutterFramework` (since 3.44). This repo's manifest already has it.
- **Future (DOCS):** CocoaPods is in "maintenance mode" (flutter.dev blog, 2026-04-30).

**Capacitor**
- **Defaults (PROVEN by reading the CLI 8.3.0 source, not by running it):** Capacitor 8 creates SwiftPM apps by default (`ios/App/CapApp-SPM`), and `--packagemanager CocoaPods` is still supported. A plugin ships both a podspec and a root `Package.swift`. In an SPM app, plugins without a `Package.swift` are skipped with only a warning; there is no CocoaPods fallback.
- **Requirements (DOCS):** Capacitor 8 requires iOS 15 and Xcode 26+. Capacitor 9 (beta; GA forecast end of November 2026) requires iOS 16 and Xcode 27, needs `capacitor-swift-pm` 9, and drops the `Cordova` product.

**React Native**
- **Status (DOCS):** SwiftPM app mode is **experimental and opt-in** in 0.87 and 0.88. The 0.87 release post says "Do not use it in production yet", and CocoaPods is the default and fully supported path. The 0.89 plan is SwiftPM as the default, with an opt-out to CocoaPods.
- **Tooling (PROVEN, source):** 0.88.1 ships `npx react-native spm` (`scripts/setup-apple-spm.js`, with the actions add/update/deinit/scaffold/sync). Autolinking honours a library's own `ios/Package.swift`, which it reports as "Self-managed".
- **Older route:** since 0.75, a podspec can call `spm_dependency` (`scripts/cocoapods/spm.rb`).

**Cordova**
- **Swift-package plugins (PROVEN, source and docs):** cordova-ios 8.x (latest 8.1.1) supports them with `<platform name="ios" package="swift">` plus a `Package.swift` (`lib/SwiftPackage.js`). A `<pod … nospm="true">` is skipped in SPM mode (`lib/Api.js:394-397`; documented by apache/cordova-docs#1482, merged 2026-03-07).
- **cordova-ios 7 (PROVEN):** it cannot produce a working app on Xcode 27. Its apps crash at launch with "UIScene life cycle is required for apps built with this SDK".

### 6. Mixing CocoaPods and SwiftPM copies of TSBackgroundFetch in one app

This is the transition hazard. Picture an app that combines a fetch plugin on SwiftPM with a geolocation plugin whose TSLocationManager pod pulls TSBackgroundFetch 4.1.1 from Trunk.

**Both copies end up in the same binary image** (static pods, or `use_frameworks!` with `static_framework = true` pods, as every geolocation podspec sets): **PROVEN, experiment D.**
- **No diagnostics:** it builds and runs with no error, warning or duplicate classes.
- **SwiftPM wins by search-path order, not by version:** `-F$BUILT_PRODUCTS_DIR` comes first. The link map and the embedded version string `PROJECT:TSBackgroundFetch-4200` confirm the 4.2.0 copy ran.
- **The lockfile misreports:** `Podfile.lock` still says 4.1.1, and TSLocationManager's `~> 4.1.0` is never enforced.
- **Header skew:** pod-side code compiles against the 4.1.1 headers but runs 4.2.0. That's harmless today only because the 4.1.1 and 4.2.0 headers are byte-identical.

**A dynamic pod framework statically absorbs the SwiftPM copy, so a second image contains it:** **PROVEN, experiment B.** The setup was React Native with `USE_FRAMEWORKS=dynamic` and `spm_dependency`, plus a Trunk TSBackgroundFetch pod.
- **Result:** a **launch crash**. objc reports "Class TSBackgroundFetch is implemented in both RNBackgroundFetch.framework and RNPodsApp.debug.dylib", then `NSInternalInconsistencyException: Launch handler for task with identifier com.transistorsoft.fetch has already been registered`.
- **Two pods each declaring `spm_dependency`** under dynamic linkage crash the same way.

**Rule (INFERRED from both):** an app must get TSBackgroundFetch from **one channel**. During the transition, every Transistor plugin in an app must switch channel together.

## Proposed fix

**SwiftPM-first, with CocoaPods frozen rather than cut off.** Chris decided this on 2026-11-05: abandon CocoaPods eventually, but not immediately.

| Channel | Plan |
|---|---|
| SwiftPM | Carries every future version |
| CocoaPods | Gets a last, consistent set of versions before 2026-12-02, then stays frozen |

### Phase 0: now (before the Trunk window opens)

- [ ] Push the 3 release commits on `native/background-fetch` `master` (Chris's call; it's an outward-facing action).
- [ ] Do **not** re-run `./forge publish native ios` for 4.2.0 (see "Not an acceptable shortcut").

### Phase 1: last CocoaPods window (2026-11-06 12:00pm ET to 2026-12-01)

1. **Push TSBackgroundFetch 4.2.0 to Trunk** from the tagged commit, pod only:
   `cd native/background-fetch && git checkout 5de5242 && pod trunk push TSBackgroundFetch.podspec --skip-import-validation --allow-warnings`.
   Run `pod spec lint` first as a rehearsal.
2. **Release TSLocationManager to Trunk (bg-forge WO).** Changes:
   - TSBackgroundFetch range widened to accept 4.2: `~> 4.1` on CocoaPods and `from: "4.1.0"` on SwiftPM.
   - Minimum iOS 15.0 in both manifests.
   - The templates read the range from the variables `publish-ios.sh` already passes.

   This is the only Trunk push that unblocks apps combining geolocation with fetch. It has to land before 2026-12-01.
3. **Bridge releases** (npm and pub; no Trunk deadline, but they need steps 1 and 2 first for their CocoaPods users):
   - **Recommended pin: `~> 4.2`.** It guarantees the iOS 15 podspec, which fixes Diagnosis §4 for fetch.
   - **Minimum iOS 15.0** in every podspec and manifest: RN 13.4 → 15.0, Flutter 13.0 → 15.0. Cordova docs must require the deployment-target 15 preference.
   - **DECISION D1:** `~> 4.2` (recommended) or `~> 4.1`. `~> 4.1` would let pre-15 apps keep resolving 4.1.1, but 4.1.1 needs a manual Xcode 27 hook.

### Phase 2: SwiftPM support in each plugin (can start now; no Trunk dependency)

**Flutter background_fetch.** Its manifest already exists.
- Raise `ios/background_fetch/Package.swift` to `.iOS("15.0")`.
- Keep the podspec for CocoaPods-mode apps, with the Phase 1 pin.
- *Verify end to end* (see Verification).

**Capacitor background-fetch.** Already SwiftPM-ready (iOS 15, `from: "4.1.0"`). Only the podspec pin changes. Capacitor 9 changes are a separate work order.

**React Native background-fetch.** Both modes are needed through 0.88, because SwiftPM mode is experimental there and 0.89 is planned to make it the default.
- **SwiftPM app mode: ship `ios/Package.swift` (PROVEN in experiment A).** Debug and Release built, the app launched, and `configure()` resolved to 2. Use the manifest in Appendix A. Required with it:
  - **Delete the vendored `ios/RNBackgroundFetch/TSBackgroundFetch.xcframework`.** It is tracked in git and ships in the npm 4.4.2 tarball. While it is present, SwiftPM fails with "invalid header layout", and `exclude:` doesn't help. The podspec stopped using it in 4.4.0 (`cd4fc41`, the TurboModule rewrite, which switched to the TSBackgroundFetch pod); before that it was `s.vendored_frameworks`.
  - **Add `"swiftpmConfig": { "name": "RNBackgroundFetch" }`** to `package.json`.
  - **Keep the `RCT_NEW_ARCH_ENABLED` defines.** Without them the module falls back to the legacy interop path.
- **CocoaPods mode: keep the Trunk dependency, `s.dependency 'TSBackgroundFetch', '~> 4.2'` (DECISION D2, recommended).**
  - **Why (PROVEN in experiment B):** `spm_dependency` as written fails to link under React Native's **default** static linkage (`Undefined symbols … _OBJC_CLASS_$_TSBackgroundFetch`) even though `pod install` exits 0. It works only with an extra `user_target_xcconfig` line gated on `ENV['USE_FRAMEWORKS']`. That gate is unreliable when `use_frameworks!` is hard-coded or set through Expo, which is untested. Under dynamic linkage, any second copy crashes at launch (Diagnosis §6).
  - **Trade-off:** React Native CocoaPods-mode users are frozen at 4.2.x after 2026-12-02 until they move to SwiftPM mode.
- **Never do the following:** `npx react-native spm scaffold` cannot generate the manifest. It drops the TSBackgroundFetch dependency, and its output fails "invalid header layout".

**Cordova background-fetch.** Convert it to a Swift-package plugin (PROVEN in experiment C on cordova-ios 8.1.1: built, launched, and `configure` returned 2).
- **Changes:**
  - `<platform name="ios" package="swift">`
  - a root `Package.swift` (Appendix B)
  - `publicHeadersPath: "."`
  - the library product named after the plugin id
  - `.product(name: "Cordova", package: "cordova-ios")`, with the `.package(url: …cordova-ios…)` call on its own line, because cordova-ios rewrites it with a greedy regex
- **Objective-C change required:** `#import "AppDelegate.h"` is not visible from a Swift Package target. Replace `@implementation AppDelegate(AppDelegate)` with a category on `CDVAppDelegate`.
  - This changes behaviour. It was verified only by compiling. The `application:performFetchWithCompletionHandler:` path never ran, and an app delegate that implements that method would shadow the category.
- **Keep `<pod name="TSBackgroundFetch" spec="~> 4.2" nospm="true"/>` for now (DECISION D3).**
  - **Cost (PROVEN):** while any `<podspec>` block exists, cordova-ios 8 still writes a Podfile and runs `pod install`, so SPM mode is not CocoaPods-free.
  - **Benefit:** the fallback still serves cordova-ios 7 on Xcode 26.
  - **INFERRED:** that window lasts until Apple requires the iOS 27 SDK for App Store submissions. After that, cordova-ios 7 apps can't run (Diagnosis §5), so drop the `<podspec>` block in the following major release.
- **Plugin `engines`:** document `deployment-target` ≥ 15.0.

**Geolocation plugins (bg-forge).** They need the same per-platform work. Coordinate so that fetch and geolocation switch channel **together** on each platform (Diagnosis §6). That gets its own bg-forge work order.

**Mac Catalyst (DECISION D4).**
- **The problem (PROVEN):** the 4.2.0 XCFramework has no Catalyst slice, and the cordova-ios 8 template sets `SUPPORTS_MACCATALYST = YES`, so Catalyst builds fail.
- **The fix:** rebuild with `build-ios.sh --catalyst` for the next 4.2.x, or document turning Catalyst off.

### Phase 3: publish tooling (after Phase 1 completes)

**`native/background-fetch/scripts/publish-ios.sh`:**
- ~~**Turn off CocoaPods by default:** after 2026-12-02, make `PUSH_COCOAPODS=0` the default (`:113`).~~
  **REPLACED 2026-12-15:** the push stays on and goes to `transistorsoft/Specs` (see Log).
- **Fix the startup check:** stop `require_cocoapods_trunk` (`:179`) from running unconditionally, or it will fail fast for no reason.
- **Fix the stale comment** "iOS 13 required by the Swift overlay" in the `Package.swift` template (`:736`).
- **DECISION D5:** keep rewriting `TSBackgroundFetch.podspec` in git after the freeze, which costs nothing and serves `:git` / `:podspec =>` users, or retire it.
  **Settled 2026-12-15 by the specs repo:** keep it; `pod repo push` publishes that file.

**`forge`:**
- Update the "Publish XCFramework to CocoaPods + SPM" text (`:155`, `:166`).
- Teach `link-ios`/`unlink-ios` (`:320-363`) about the new React Native `ios/Package.swift` and the Cordova `Package.swift`. Today it rewrites only the native and Capacitor manifests (`:115-116`, `:358`).

**bg-forge:** the same changes in `native/ios/scripts/publish-ios.sh` (`:120`, `:789`) and its templates. Covered by the bg-forge work order.

### Phase 4: communication

- **Install docs (docforge and each plugin README):** SwiftPM first, with CocoaPods described as "frozen at 4.2.x after Dec 2, 2026".
- **One-channel rule:** never mix SwiftPM and CocoaPods copies of TSBackgroundFetch in one app; all Transistor plugins move together.
- **Upgrade notes:**
  - Cordova needs the `deployment-target` 15 preference.
  - CocoaPods users on 4.1.1 with Xcode 27 need a `post_install` deployment-target hook until they upgrade.
  - Existing CocoaPods apps whose `Podfile.lock` pins 4.1.1 need `pod update TSBackgroundFetch`; a plain `pod install` won't move.
- **Support tip:** in a mixed app, read the real version from `TSBackgroundFetchVersionString` (it reads `PROJECT:TSBackgroundFetch-4200` for 4.2.0), not from `Podfile.lock`.

### Release order

1. ✅ TSBackgroundFetch 4.2.0 on GitHub and SwiftPM (done 2026-11-05).
2. TSBackgroundFetch 4.2.0 to Trunk (from 2026-11-06 12:00pm ET).
3. TSLocationManager release to Trunk: widened range and iOS 15 (bg-forge; before 2026-12-01).
4. Fetch-plugin releases (Phase 1 pins plus Phase 2 manifests), then geolocation-plugin releases, both channels per platform together.
   - ✅ **Fetch plugins released 2026-11-17** (React Native 4.5.0, Capacitor 8.2.0, Cordova 7.4.0, Flutter 2.0.0), ahead of step 3 and of both gates below, by Chris's decision, with a warning to geolocation users instead (see Log, 2026-11-17). The geolocation-plugin releases remain.
   - **Pre-publish gate for every fetch plugin:** `pod trunk info TSBackgroundFetch` lists 4.2.0, *and* the TSLocationManager release with a widened range is out. Until both are true, `~> 4.2` cannot resolve for CocoaPods apps, and apps that also use geolocation cannot resolve at all.
   - **Cordova fetch release is also gated on `cordova-background-geolocation-lt` gaining SwiftPM support.**
     - cordova-ios 8 builds a `package="swift"` plugin through SwiftPM automatically; there's no opt-in.
     - So an app with both plugins would get TSBackgroundFetch from SwiftPM (fetch) *and* CocoaPods (geolocation, through TSLocationManager), which is the Diagnosis §6 hazard.
5. After 2026-12-02: Phase 3 tooling switch-off.

## Scope check

**Everything that consumes TSBackgroundFetch on iOS** is listed in Diagnosis §3. That includes the published TSLocationManager manifests in bg-forge and four geolocation plugins.

**Example apps** pin through their lockfiles; every one of them is locked at 4.1.1 today:
- `react-native/background-fetch/example/react-native/ios/Podfile.lock`
- `cordova/background-fetch/example/app/platforms/ios/Podfile.lock`
- `capacitor/background-fetch/example/…/Package.resolved`

**The two internal demo apps don't depend on any channel:**
- `native/background-fetch/example/ios/BackgroundFetchExample` uses a local package path to this repo's `Package.swift`.
- The DemoApp builds from source.

**Not affected:** the `forge link-ios`/`unlink-ios` local-dev flow keeps working for the native and Capacitor manifests. It does not yet know about the new React Native and Cordova manifests (Phase 3).

**Docs site:** `docforge/` install pages mention CocoaPods. Exact pages are **NOT CHECKED**.

## Platform parity

**iOS:** everything above.

**Android: N/A.** Android distribution doesn't touch CocoaPods or SwiftPM.
- **TSBackgroundFetch** publishes to Maven Central through the Sonatype Central Portal (`scripts/publish-android.sh`, tag `android/${VERSION}` at `:349`).
- **Every bridge** depends on `com.transistorsoft:tsbackgroundfetch` through Gradle:
  - `react-native/background-fetch/android/build.gradle:49`
  - `cordova/background-fetch/src/android/build.gradle:6`
  - `capacitor/background-fetch/android/build.gradle:59`
  - `flutter/background_fetch/android/build.gradle:42`
- **Android was not built in any experiment**, and the converted Cordova plugin copy's Android side was untouched.

## Test plan

**Already run (2026-11-05, scratch only; scratch evidence is temporary).** Appendices A and B keep the manifests.

| # | Experiment | Result |
|---|---|---|
| A | RN 0.88.1 SwiftPM app mode, plugin shipping its own `ios/Package.swift` | **works**: Debug and Release built; launched; `[TSBackgroundFetch load]`; `configure` → 2 |
| B | RN 0.88.1 CocoaPods mode with `spm_dependency` | **partial**: default static link fails; works with a `user_target_xcconfig` workaround or `USE_FRAMEWORKS=dynamic`; dynamic plus a second copy crashes at launch |
| C | cordova-ios 8.1.1 with the plugin converted to a Swift package | **works**, with the Objective-C delegate-category change and the deployment-target 15 preference; Catalyst fails; cordova-ios 7.1.1 crashes on Xcode 27 |
| D | One app with CocoaPods 4.1.1 (via TSLocationManager 4.8.3) and SwiftPM 4.2.0 | **builds and runs silently**; SwiftPM copy wins by search path; `Podfile.lock` is wrong |
| — | iOS 13-declared package against 4.2.0 on Xcode 27.2 | builds; Xcode raises it to `ios15.0` |
| — | SwiftPM consumer `from: "4.1.0"` resolves 4.2.0 from GitHub and builds both products | works |

**Still to do.** The critic's list, in priority order. Each carries `WO-001` in its scratch-app or test name.

1. **Cold-cache SwiftPM resolution** of 4.2.0: a fresh `-clonedSourcePackagesDirPath` and an empty `~/Library/Caches/org.swift.swiftpm`. Every experiment had the zip cached already.
2. **The exact React Native deliverable**: `ios/Package.swift`, plus the podspec with the `~> 4.2` pin and platform 15.0, with the vendored XCFramework removed, installed from `npm pack`. Test it in both SwiftPM mode and CocoaPods mode, under default static linkage, `USE_FRAMEWORKS=static`, `USE_FRAMEWORKS=dynamic` (env) and a hard-coded `use_frameworks! :linkage => :dynamic`.
3. **Real coexistence:** react-native-background-geolocation (pod) with SwiftPM RNBackgroundFetch, under static and dynamic linkage. Then cordova-background-geolocation (pod) with the SwiftPM Cordova fetch plugin.
4. **Flutter 3.47.5 end to end, without changing global config** (use the pubspec `enable-swift-package-manager` setting or the `FLUTTER_SWIFT_PACKAGE_MANAGER` env var):
   - background_fetch via SwiftPM;
   - plus flutter_background_geolocation via SwiftPM, to check version unification;
   - plus a geolocation plugin forced onto CocoaPods (the mixed-images case).
5. **Capacitor 8.6 end to end:** `npx cap sync`, build and run in a SwiftPM app and in a `--packagemanager CocoaPods` app.
6. **Archive and local export** (no upload) for SwiftPM mode, React Native CocoaPods static, Cordova 8 SwiftPM, and the mixed app. Inspect the IPA for duplicate classes, the privacy manifest and the stub framework. In experiment B's dynamic mode, `PrivacyInfo.xcprivacy` was **not** copied into the app (PROVEN); React Native's aggregated manifest covered it, but non-RN hosts would not get that.
7. **Physical device:** real BGAppRefresh delivery through the React Native and Cordova bridges built against SwiftPM 4.2.0, using LLDB `_simulateLaunchForTaskWithIdentifier:@"com.transistorsoft.fetch"`. This especially covers the Cordova `CDVAppDelegate` category.
8. **`pod spec lint` of the 4.2.0 podspec,** and a local install against a TSLocationManager podspec edited to `~> 4.1` and iOS 15, to rehearse the Trunk pushes.
9. **Xcode 26 regression check** (needs Xcode 26 installed; only 27.2 is here): do `from: "4.1.0"` consumers that declare iOS 13 or 14 (Flutter's manifest, Capacitor geolocation at 14) fail to resolve now that 4.2.0 is iOS 15? **Unknown whether 4.2.0 already broke existing Xcode 26 users.**

## Out of scope

- **TSLocationManager and the geolocation plugins:** a separate work order in bg-forge. Only the release-order dependency is recorded here.
- **The Capacitor 9 migration:** iOS 16, `capacitor-swift-pm` 9, dropping the `Cordova` product. Separate work order.
- **A self-hosted CocoaPods spec repo or `:podspec =>` distribution after the freeze.** Verified to work, but not chosen (see the next section).
- **Android.**
- **Rewriting TSBackgroundFetch's legacy background-fetch fallback.** That's the cause of the `setMinimumBackgroundFetchInterval` deprecation warnings.

## Not an acceptable shortcut

- **Re-running `./forge publish native ios --version 4.2.0` to retry Trunk.**
  - It rebuilds the XCFramework, so the new zip's checksum won't match the uploaded asset, and the script stops ("Remote asset differs").
  - With `--retag` it **replaces the uploaded zip**. That breaks the `Package.swift` checksum for everyone who has already resolved 4.2.0.
  - Push the existing podspec from the tagged commit instead.
- **Vendoring the XCFramework inside the plugin packages** (npm or pub).
  - It fails fatally next to any Trunk TSBackgroundFetch pod: `[!] The 'Pods-App' target has frameworks with conflicting names: tsbackgroundfetch.xcframework`. That includes the one TSLocationManager pulls in.
  - React Native SwiftPM mode rejects the vendored copy outright ("invalid header layout").
  - The existing vendored copy in the React Native repo must be **removed**, not reused.
- **Downloading the framework from a `:path` pod's `prepare_command`.**
  - It runs only when the pod is added or changed.
  - When it doesn't run, the framework silently drops out of the link flags (PROVEN).
  - `s.source :http` is ignored for `:path` pods.
- **Pointing a podspec's `s.dependency` at a non-Trunk source.**
  - CocoaPods rejects `:source`/`:podspec` ("Unsupported version requirements") and `:git`/`:path` ("Podspecs cannot specify the source of dependencies").
  - The hack of injecting sources into `Pod::Config` from the podspec's Ruby works for a plain `pod install` but fails under `pod update` and `--repo-update`.
- **`npx react-native spm scaffold` for RNBackgroundFetch.** It drops the TSBackgroundFetch dependency ("Unknown dependency … not wired"), and its manifest fails to resolve. Hand-write the manifest (Appendix A).
- **`spm_dependency` as the React Native CocoaPods-mode default.**
  - It fails to link under React Native's default static linkage.
  - The fix depends on a fragile env-var gate.
  - Under dynamic linkage it **crashes at launch** next to any other copy.
  - Because `defined?(spm_dependency)` is true for every React Native ≥ 0.75, it would move all modern React Native CocoaPods users onto the mixing hazard by default.
- **Widening only the fetch plugins' pins.** Apps that also use geolocation fail CocoaPods resolution against TSLocationManager's `~> 4.1.0`. TSLocationManager must widen first, on Trunk, before 2026-12-01.
- **Treating "mixing builds and runs" (experiment D) as safe.**
  - Which copy runs is decided by search-path order.
  - `Podfile.lock` is wrong, and version ranges go unenforced.
  - Header skew becomes a runtime-only failure with no diagnostics as soon as the headers diverge.
  - The two-image variant crashes.
  - Design for one channel per app.
- **Leaving manifests at iOS 13 or 14 because "Xcode 27 raises them".** That only works on Xcode 27, and older Xcode is untested. Declare 15.0 everywhere that depends on 4.2.
- **Counting on cordova-ios 7 as a supported path.** It can't produce a working app on Xcode 27 (UIScene crash), whatever the plugin does.
- **Trusting the dry-run framework version.** `--dry-run` builds with the old properties version (4.1.1) because it skips the version-file update. That isn't a bug; the real run bumps first.
- **A self-hosted spec repo or `pod … :podspec =>` as the strategy.** Both are PROVEN to work, but they need an edit in every app's Podfile (except Cordova, which can inject sources). Chris chose SwiftPM-first. Revisit only if a post-freeze fix must reach CocoaPods users.
  **REVERSED 2026-12-15** for the spec repo (see Log): bg-forge WO-217 put one up for TSLocationManager, so
  CocoaPods apps on 4.10 already carry its source line. SwiftPM-first stands; `:podspec =>` stays out.
- **Cutting CocoaPods off immediately.** Chris rejected this on 2026-11-05. CocoaPods gets a last consistent set and then freezes.

## Verification

- [ ] Phase 0: `native/background-fetch` `master` pushed
- [x] Phase 1: TSBackgroundFetch 4.2.0 on Trunk (the CDN index `all_pods_versions_c_4_1.txt` lists 4.2.0; 2026-11-07 16:57Z)
- [ ] Phase 1: TSLocationManager on Trunk with the widened range and iOS 15 (bg-forge work order)
- [ ] Decisions D1–D5 recorded in the Log
- [ ] Test-plan items 1–9 done, or explicitly waived in the Log
- [ ] Each plugin release built and run in SwiftPM mode and in CocoaPods mode on the simulator, and on a device for the BGTask path
- [ ] Phase 3 tooling switched after 2026-12-02
- [ ] Docs and changelogs carry the one-channel rule and the CocoaPods freeze notice

## Log

- 2026-11-05 — created.
  - TSBackgroundFetch 4.2.0 published to GitHub and SwiftPM; the bare-tag fix (`5b8e0ea`) was confirmed working in production.
  - Trunk push rejected because of the test week.
  - Chris: "abandon cocoapods and go all-in on SPM", then "we don't need to abandon cocoapods immediately", so the plan is SPM-first with CocoaPods frozen.
  - Experiments A–D and the Flutter/Capacitor/React Native status research ran in scratch; a critic review produced the remaining test list.
- 2026-11-05 — **approved** by Chris ("let's start the WO") and moved to in-progress.
  - **D1:** plugin pin `~> 4.2`.
  - **D2:** React Native CocoaPods mode keeps the Trunk pod; no `spm_dependency`.
  - **D3:** Cordova keeps the `<pod nospm="true">` fallback.
  - **D4** (Catalyst) and **D5** (podspec after the freeze) are deferred; they don't block Phase 2.
  - Phase 2 started for all four fetch plugins, each on branch `fix/WO-001-spm-first` cut from `origin/master` in its own submodule.
- 2026-11-05 — Phase 2 implemented on all four branches (uncommitted).
  - **Verified in real apps** (scratch copies, simulator):
    - **Flutter:** SwiftPM and CocoaPods modes; `configure` → 2.
    - **Capacitor:** SwiftPM (the example, and a fresh 8.6.0 app) and CocoaPods; launched.
    - **React Native 0.88.1:** SwiftPM app mode (Release; `configure` → 2) and CocoaPods default static linkage.
    - **Cordova:** cordova-ios 8.1.1 SwiftPM mode. The `CDVAppDelegate` category was exercised at runtime through LLDB → TSBackgroundFetch → JS callback → completion handler. Plugin rm/re-add works.
    - CocoaPods-mode checks used the 4.2.0 podspec from the `ios/4.2.0` tag, standing in for Trunk.
  - **Independent review found two blockers that I had introduced. Both fixed:**
    - **(a) SwiftPM lower bounds of `from: "4.2.0"`**, which the work order never asked for, made every SwiftPM app that also uses geolocation unresolvable. TSLocationManager 4.8.x is `upToNextMinor(4.1.0)`. Proven: "Dependencies could not be resolved because root depends on 'native-background-geolocation' 4.8.0..<4.9.0 and root depends on 'transistor-background-fetch' 4.2.0..<5.0.0".
      - **Decision:** all four SwiftPM manifests keep `from: "4.1.0"` (standalone apps still resolve 4.2.x). The `~> 4.2` pin stays CocoaPods-only, per D1.
    - **(b) The unguarded `#import <Cordova/CDVAppDelegate.h>`** would break the Cordova plugin inside Capacitor apps, whose Cordova layer has no `CDVAppDelegate`. It is now wrapped in `__has_include`. Under Capacitor the old category was on a stub `NSObject` `AppDelegate` and never ran.
  - **Also from the review:**
    - all four changelogs corrected (history, upgrade steps for older hosts, the one-channel rule and freeze notice);
    - Cordova README requirement note;
    - `deployment-target` 15 added to both Cordova example `config.xml`s;
    - Flutter example `IPHONEOS_DEPLOYMENT_TARGET` raised from 13.0 to 15.0;
    - pre-publish and Cordova release gates added to "Release order".
  - **Re-verified after the review fixes:**
    - **cordova-ios 8.1.1 SwiftPM:** resolves 4.2.0 from `from: "4.1.0"`. The category is compiled in and fires through to the JS callback.
    - **Capacitor 8.6.0 hosting the Cordova plugin:** the guarded build succeeds in both SwiftPM and CocoaPods modes; the unguarded one fails both with "'Cordova/CDVAppDelegate.h' file not found".
    - **Capacitor fetch (`from: "4.1.0"`) + capacitor-background-geolocation 9.7.2 in one SwiftPM app:** resolves to TSLocationManager 4.8.3 + TSBackgroundFetch 4.1.1, and builds.
    - **Not rebuilt this round:** the React Native and Flutter manifests; only their floor changed.
  - **Committed** on `fix/WO-001-spm-first`, not pushed and not released (release gates in "Release order"):
    - flutter/background_fetch `5e60d70`
    - capacitor/background-fetch `154fe10`
    - react-native/background-fetch `2acdc21`
    - cordova/background-fetch `9a12bea`
  - **Adjacent pre-existing defects found during verification**, not folded into this change (offer separate work orders):
    - **Flutter example:** `Runner.xcodeproj` local-package wrapper refs (`78DABEA22ED26510000E7860`, `784666492D4C4C64000A1A5F`, from `932131b`) make CocoaPods mode unbuildable. The generated Podfile also expects a missing `RunnerTests` target.
    - **Capacitor and React Native (0.85) examples** crash at launch on the iOS 27 SDK (no UIScene adoption). The React Native example also needs the AsyncStorage resource-bundle pod target raised from 13.0, and it lives behind a gitlink with no `.gitmodules` entry.
    - **Capacitor:** neither the plugin's `PrivacyInfo.xcprivacy` nor the CocoaPods TSBackgroundFetch pod's is bundled.
    - **Cordova:** `.npmignore` still names `example-ionic`, so `example/` ships in the tarball, and cordova-ios 8 copies it into `platforms/ios/packages/`.
    - **React Native:** `docs/INSTALL-MANUAL-IOS.md` is stale (it points at the removed framework; broken since 4.4.0), and `xcuserdata` ships in the npm tarball.
- 2026-11-07 — **Phase 1 step 1 done: TSBackgroundFetch 4.2.0 is on Trunk.**
  - **Pushed by Chris** with the Phase 1 command, from the main checkout's `native/background-fetch` (`master` = `5de5242` = tag `4.2.0`). Not from the worktree's submodule copy, whose podspec still says 4.1.1.
  - **PROVEN published:**
    - Specs commit `daafe6b19c` at 16:47:46Z, "[Add] TSBackgroundFetch 4.2.0", author Transistor Software, committer CocoaPodsBot.
    - `trunk.cocoapods.org/api/v1/pods/TSBackgroundFetch/versions/4.2.0` returns 200.
    - The published JSON has version 4.2.0, the `ios/4.2.0` release zip and iOS 15.0.
    - The CDN index `all_pods_versions_c_4_1.txt` listed 4.2.0 at 16:57:46Z, 10 minutes after the commit. Verification box ticked.
  - **Every push printed "Calling the GitHub commit API timed out", including the one that landed.** Trunk's push log for 4.2.0, public once the version is published:
    - 2026-11-06 18:41:36Z: timeout (14.02 s).
    - 2026-11-06 18:43:14Z: timeout (14.03 s).
    - 2026-11-07 16:47:46Z: timeout (14.03 s), but the commit landed in that same second, and GitHub's post-receive hook published it.
  - **What the 14 s means (INFERRED from source):** two 7 s read timeouts, because Ruby's Net::HTTP retries the PUT once. So GitHub received the write every time and stalled.
  - **Not pod-specific (PROVEN from trunk source, master `4750251a`):**
    - An Add push makes exactly one GitHub call, a Contents API PUT with a 3 s open and 7 s read timeout (`app/models/github.rb:101-112`).
    - The 504 comes from `app/controllers/api/pods_controller.rb:41-43`.
    - On 2026-11-06, 7 of 12 sampled pods needed a re-push after their first attempt failed at the GitHub step.
  - **For the next Trunk push (TSLocationManager, bg-forge, before 2026-12-01), expect this error:**
    - Before each retry, check the Specs path (`Specs/<shard>/<Pod>/<version>/`), not `pod trunk info`: it lists only published versions, and a timed-out push can land late.
    - A re-push after a late landing returns 409 (trunk recorded it) or 500 (it landed in Specs but trunk never recorded it). Both mean stop pushing.
    - Space retries at least 5 minutes apart. Escalate to info@cocoapods.org.
  - **Correction to the 2026-11-05 entry:** that rejection did not prove the server-side checks passed, because the test-week check (`pods_controller.rb:184`) runs before the server lint. The 2026-11-06 timeouts did prove it, since the GitHub step (`:232`) runs only after all of the checks.
- 2026-11-09 — **SwiftPM floor raised to 4.2.0 in all four fetch plugins**, reversing the 2026-11-05 decision to keep `from: "4.1.0"`.
  - Chris: "update all the plugins to use 4.2.0 (and all minor bumps)", "the podspec and package.swift".
  - **Changed:** `from: "4.1.0"` → `from: "4.2.0"` (4.2.0..<5.0.0) in react-native `ios/Package.swift`, capacitor `Package.swift`, cordova `Package.swift` and flutter `ios/background_fetch/Package.swift`. Each plugin's Unreleased CHANGELOG entry now names both requirements. Branch `chore/tsbackgroundfetch-4.2.0` in each submodule.
  - **Unchanged:** the podspecs and Cordova's `<pod>` were already `~> 4.2` (D1), which also accepts every later 4.x. Android is untouched; `com.transistorsoft:tsbackgroundfetch` is still 4.1.1.
  - **PROVEN (`swift package resolve`, cold cache, Xcode 27.2):**
    - All four manifests resolve TSBackgroundFetch 4.2.0. Capacitor (with capacitor-swift-pm 8.6.0) and Cordova (with cordova-ios) resolved as they are. React Native's and Flutter's local path dependencies were replaced by stub packages.
    - The `ios/4.2.0` zip downloads and passes its checksum.
    - An app root needing `native-background-geolocation` `from: "4.8.0"` together with fetch `from: "4.2.0"` is still unresolvable: every TSLocationManager 4.8.0–4.8.3 requires 4.1.0..<4.2.0.
  - **So the pre-publish gate in "Release order" now covers SwiftPM as well as CocoaPods.** Releasing a fetch plugin before a TSLocationManager that accepts 4.2 makes an app that also uses geolocation fail to resolve its packages, on both channels. The planned widening (`~> 4.1` / `from: "4.1.0"`) is compatible with the 4.2.0 floor.
  - The Appendix A/B manifests are the 2026-11-05 experiment snapshots and still show `from: "4.1.0"`.
- 2026-11-12 — **TSBackgroundFetch 4.2.1 released** (WO-004's fix; native `399765c`, tags `ios/4.2.1` and `4.2.1`), with no Catalyst slice. Chris chose "No Catalyst; defer D4", so D4 is deferred again.
  - **Trunk, pushed by hand** (`--no-cocoapods`, then `pod trunk push` from the tag): both pushes, at 13:55:58Z and 14:01:52Z, printed "Calling the GitHub commit API timed out". 4.2.1 was in `Specs/c/4/1/TSBackgroundFetch/` and in Trunk's API (created 13:55:59 UTC) by 14:02:31Z: the same pattern as 4.2.0, above. The CDN index (`all_pods_versions_c_4_1.txt`) did not list it at 14:09:51Z and did at 14:30:22Z.
  - The unreleased bridge branches' `~> 4.2` and `from: "4.2.0"` accept 4.2.1 unchanged.
- 2026-11-17 — **Release order step 4, fetch half: all four fetch plugins released with the Phase 1 pins and Phase 2 manifests, ahead of the pre-publish gate by Chris's decision.**
  - **How:** each was released from its submodule's `master`, tagged on a `--no-ff` merge of its release branch, and pushed on Chris's word ("Push all three", "Push and publish"). The three npm packages were published by their release workflows (Trusted Publishing, with provenance). Every tag contains both WO-001 merges, `fix/WO-001-spm-first` and `chore/tsbackgroundfetch-4.2.0`.
  - **PROVEN published (registries, today):**
    - **React Native 4.5.0** (was 4.4.2): merge and tag `07ce9e2`; WO-001 merges `c6dff5f` and `1532161`. Run 44126043940 first failed at `npm publish` with ENEEDAUTH: no Trusted Publisher matched, because of a typo in Chris's npmjs.com registration. He fixed it and re-ran the workflow, which published at 16:32Z. npm `latest` 4.5.0, gitHead `07ce9e2`, SLSA provenance (Sigstore logIndex 3949177049).
    - **Capacitor 8.2.0** (was 8.1.4): merge and tag `1e1ebbd`; WO-001 merges `afefa27` and `9dd204a`. Run 44126049789. npm `latest` 8.2.0, gitHead `1e1ebbd`, provenance (3949122188).
    - **Cordova 7.4.0** (was 7.3.1): merge and tag `6394125`; WO-001 merges `88ec66c` and `3e77e80`. Run 44126056780. npm `latest` 7.4.0, gitHead `6394125`, provenance (3949124793).
    - **Flutter 2.0.0** (was 1.7.0): `4f55be8` ("[RELEASE] 2.0.0") on `release-2.0.0`; merge and lightweight tag `2.0.0` = `ac9f41b`; WO-001 merges `0712e28` and `11d53b8`. `dart pub publish` ran at 16:35:07Z; pub.dev latest 2.0.0.
  - **Versions:** for the three npm packages, Chris said "Minors as listed", although strict semver would make them majors. For Flutter he said "2.0.0 from master" (WO-011's breaking `stop()`), so Flutter's WO-001 changes ship in 2.0.0, not in a 1.x.
  - **What shipped (read from the tags):**
    - podspecs pin `~> 4.2`, with iOS 15.0;
    - SwiftPM manifests use `from: "4.2.0"`, with iOS 15;
    - React Native ships `ios/Package.swift` and `swiftpmConfig`, without the vendored XCFramework;
    - Cordova ships `package="swift"`, `Package.swift`, the guarded `CDVAppDelegate` category and the `<pod nospm="true">` fallback (D3).
    - No native release was needed: the pins accept 4.2.1, on Trunk and SwiftPM since 2026-11-12.
  - **The gate, reversed by Chris:** "After we get TSBackgroundFetch, with all latest plugins, we're going to cut a release for TSLocationManager pinning TSBackgroundFetch ~4.2". So step 4's fetch half went before step 3. The gate's Trunk half was met. Its TSLocationManager half was not: TSLocationManager 4.8.3, the newest on Trunk, still declares TSBackgroundFetch `'~> 4.1.0'` (cdn.cocoapods.org, today).
  - **A warning instead of the gate.** Every CHANGELOG, and Cordova's README, tells apps that also use the geolocation plugin to stay on the previous version, pinned exactly: 4.4.2, 8.1.4 or 7.3.1 (Flutter's `^1.x` constraint already keeps them on 1.7.0). They upgrade once a TSLocationManager that accepts TSBackgroundFetch 4.2 is out and their geolocation plugin accepts it, then run `pod update TSLocationManager TSBackgroundFetch`.
  - **Cordova's extra gate** (`cordova-background-geolocation-lt` gaining SwiftPM): Chris said "Release, add a warning". The warning treats the two cordova-ios versions separately:
    - cordova-ios 7: CocoaPods cannot resolve both plugins.
    - cordova-ios 8: the app would carry two copies (the Diagnosis §6 hazard), so wait for SwiftPM in `cordova-background-geolocation-lt`.
  - **Verification: no box ticked.**
    - **Docs and changelogs box:** the changelog half is done; all four CHANGELOGs carry the one-channel rule and the freeze notice. The docs half is not: the React Native, Capacitor and Flutter READMEs and the docforge install pages carry neither, and Cordova's README carries the one-channel rule only.
    - **Built-and-run box:** the lab's green board (236/236, fetch-forge `b6ac6e7`) ran code identical to the released plugins; the release branches add only CHANGELOG, README and package metadata. It ran on the Simulator, on CocoaPods and SwiftPM (Cordova on SwiftPM only). The device BGTask path has not run.
  - **Adjacent defects from the 2026-11-05 list:**
    - React Native 4.5.0 stops tracking the `xcuserstate` that 4.4.2 shipped, and its `.npmignore` ignores `xcuserdata/` (`a489fd7`).
    - Cordova 7.4.0's `.npmignore` excludes `example/` (`89cc071`).
    - React Native's `docs/INSTALL-MANUAL-IOS.md` is still stale.
  - **Remains:**
    - TSLocationManager on Trunk accepting TSBackgroundFetch 4.2 (bg-forge), by 2026-12-01. Then the geolocation-plugin releases, step 4's other half. After those, each fetch plugin's warning can come out.
    - Cordova: SwiftPM support in `cordova-background-geolocation-lt`.
    - The other unticked boxes: TSLocationManager, D4 and D5, test-plan items 1–9, the device runs, Phase 3 and the docs.
    - Phase 0's box looks met already: GitHub's `master` is `916231c`, which contains `5de5242` (`git ls-remote`, today). No release today did that, so the box is left for Chris to tick.

- 2026-12-15 — **Phase 3, reversed in part: `publish-ios.sh` pushes to Transistor Software's specs repo.**
  - **Decision (Chris).** bg-forge WO-217 chose route A for TSLocationManager on 2026-12-15 ("Specs repo"):
    `https://github.com/transistorsoft/Specs.git`, live with TSLocationManager 4.9.2–4.10.0, and the setup docs at
    docs.transistorsoft.com now give every CocoaPods app its two `source` lines. Asked whether to port bg-forge's
    `publish-ios.sh` change here, Chris answered "Yes, port it". That reverses this WO's "self-hosted spec repo"
    shortcut for TSBackgroundFetch and replaces Phase 3's "turn off CocoaPods by default". D5 follows: keep the
    podspec.
  - **Change**, `native/background-fetch` branch `chore/WO-001-specs-repo-publish` from `916231c`, mirroring bg-forge
    native/ios `be179fd`: `require_cocoapods_trunk` → `require_specs_repo` (the repo is added under
    `SPECS_REPO_URL`, `pod repo update`, `git push --dry-run` to prove the HTTPS credentials); the trunk lint + push →
    `pod repo push transistorsoft … --no-overwrite`; header, usage, dry-run text, confirmation line, the
    `--no-cocoapods` reminder and the closing install hint (now with both `source` lines) follow. fetch-forge
    `CLAUDE.md` and `forge publish --help` describe the new push. Committed: native `cc87bb7`, unmerged, unpushed.
  - **Tests** (bash 3.2, scratch `CP_HOME_DIR`s, GitHub `Specs` untouched at `b000cc9`):
    - The guard, run per case: `--no-cocoapods` exit 0; not added, exit 1 with the `pod repo add` line; another URL,
      exit 1; a local copy, OK; the real repo over HTTPS, OK; credential helpers off, exit 1 ("could not read
      Username").
    - `pod repo push` of the 4.2.1 podspec to a local copy of `Specs`: exit 0, "[Add] TSBackgroundFetch (4.2.1)"
      beside the TSLocationManager versions; pushed again, exit 1, "already exists and overwriting has been disabled".
    - An app with both sources then takes TSBackgroundFetch 4.2.1 from the specs repo, not trunk: for one version in
      two sources, the first source listed wins.
    - With a stand-in 4.2.2 only in a copy of the repo (trunk has 4.2.1): an Expo-style Podfile (`:source` on
      TSLocationManager only) and a two-source Podfile both resolve TSBackgroundFetch 4.2.2 from it. So geolocation
      apps on the new setup get later TSBackgroundFetch releases with nothing more. PROVEN, `pod install` 1.16.2.
    - The whole script: `--version 4.2.2 --dry-run --yes --no-build --xcframework-dir <4.2.1 release framework>`,
      exit 0, guard OK, prints the `pod repo push` line, no commit.
  - **Still to do:** the next TSBackgroundFetch release is the first push (an `[Add]`). Apps that use only a fetch
    plugin through CocoaPods stay on trunk's 4.2.1 until they add the source lines, so that release's CHANGELOG and
    fetch.transistorsoft.com's setup pages need them. The rest of Phase 3 (`Package.swift` template comment, `forge`
    `link-ios`) is untouched.

- 2026-12-15 — **React Native's Expo config plugin adds the specs repo for TSBackgroundFetch** (Chris: "Yes, port it",
  after bg-forge WO-217's decision 3, `react-native-background-geolocation` `7def6cc`, merged).
  - **Change**, `react-native/background-fetch` branch `fix/WO-001-expo-specs-source` from `bcdcd15`, commit `26116eb`,
    unmerged:
    - `expo/plugin/src/index.ts`, until now a no-op stub, adds `{ "name": "TSBackgroundFetch", "source":
      "https://github.com/transistorsoft/Specs.git" }` to `apple.extraPods` in `ios/Podfile.properties.json`. It is
      skipped when the app has a TSBackgroundFetch entry of its own.
    - It runs as a finalized mod, for the reason WO-217 recorded: expo-build-properties replaces the whole key, so an
      entry written through `withPodfileProperties` was lost when that plugin was listed before this one with an
      `extraPods` list of the app's own.
    - With no `withFinalizedMod` (`@expo/config-plugins` before 7.8.4) it does nothing. Expo SDK 50 reads
      `extraPods` from the app config, not the file, so its apps add the entry themselves.
    - A `## Unreleased` CHANGELOG entry. `@types/node` `^18.11.5` joins devDependencies, for `fs` and `path`, as in
      the geolocation plugin.
  - **RELEASE GATE: the specs repo must hold a TSBackgroundFetch before this ships.** A per-pod `:source` takes that
    pod from that repo alone. GitHub's `Specs` (`b000cc9`) has none, and an SDK 54 app with this entry failed
    `pod install`: "Unable to find a specification for `TSBackgroundFetch`" (PROVEN 2026-12-15). Either backfill 4.2.1
    (`pod repo push transistorsoft` of its podspec, rehearsed in the entry above), or push the next TSBackgroundFetch
    release first. This plugin's podspec asks `~> 4.2`, so either one satisfies it.
  - **Tests**, all with the packed plugin (`npm pack`) in copies of an Expo SDK 54 app (expo 54.0.38):
    - `npm run build:expo` exit 0 (TypeScript 4.9.5, `@types/node` 18.19.130); `scripts/preflight.sh` passed (version,
      build, tarball, a consumer compiling against it). The package has no unit tests.
    - prebuild with expo-build-properties and an `extraPods` list of its own listed BEFORE this plugin: both entries
      kept.
    - The `pod install` runs used a `CP_HOME_DIR` whose `transistorsoft` repo has GitHub's URL as `origin` but this
      entry's local `[Add] TSBackgroundFetch (4.2.1)` commit (`3b24c61`), so the plugin's real URL was tested without
      a push.
    - This plugin alone: `pod install` exit 0, TSBackgroundFetch 4.2.1 from the specs repo.
    - With `react-native-background-geolocation` (its `7def6cc` plugin) too: both entries written; `pod install` exit
      0, TSBackgroundFetch 4.2.1 and TSLocationManager 4.10.0 both from the specs repo.
    - Not run: a Simulator build, SDK 58, SDK 50, a device.
  - **Still to do:** the release gate above; fetch.transistorsoft.com's Expo setup then needs no `extraPods` entry
    for SDK 51 and later.

- 2026-12-16 — **The plugin docs, CHANGELOGs and docforge give CocoaPods apps the specs repo's two `source` lines**
  (the first 2026-12-15 entry's "Still to do"). Chris approved the plan "as recommended".
  - **Decisions (Chris):**
    - **D-1 (B), Cordova docs only.** `plugin.xml` keeps its one CDN source: cordova-ios 7 apps stay on 4.2.1, and the
      docs tell them to move to cordova-ios 8. A `<config><source>` would also clone the specs repo in every
      cordova-ios 8 app, which writes those sources whatever `nospm` says (8.1.0 `lib/Api.js:377-391`, read), and
      Capacitor's CLI never reads them (8.3.0 `dist/ios/update.js:156-158`, `:268-270`, read).
    - **D-2 (a):** wording that is true before and after the first push. No doc names a per-pod `:source` or an Expo
      `extraPods` entry while `Specs` holds no TSBackgroundFetch.
    - **D-3:** docforge's native Swift setup page and the native hub get the step too.
    - **D-4:** React Native's pre-0.60 install docs and Flutter's README (no install section) are unchanged.
  - **Change**, on branch `docs/WO-001-specs-source` in each plugin, each merged `--no-ff` into its local master,
    unpushed:
    - react-native `47e72e3`, merge `1493178`: README `### iOS: CocoaPods`, `docs/INSTALL-AUTO-IOS.md`, CHANGELOG.
    - capacitor `c7367ab`, merge `9528c40`: README `### iOS: CocoaPods`, `help/INSTALL-IOS.md`, CHANGELOG.
    - cordova `acb6535`, merge `605041b`: the README's cordova-ios 7 bullet (stays on 4.2.1) and Capacitor line,
      `docs/INSTALL_CAPACITOR.md`, CHANGELOG.
    - flutter `5d12053`, merge `2eb97a8`: `help/INSTALL-IOS.md`, CHANGELOG.
    - fetch-forge `13989e2`: the docforge partial `ios-podfile-specs-source.md`, bg-forge's name and shape with
      TSBackgroundFetch's facts, on the React Native (its React Native tab), Capacitor, Cordova, Flutter, native Swift
      setup and native hub pages.
    - Each `## Unreleased` entry corrects the released "CocoaPods apps stay on TSBackgroundFetch 4.2.x" (4.5.0, 8.2.0,
      7.4.0, 2.0.0).
    - The Android frozen-page sections of the Capacitor and Cordova READMEs were left alone. `docs/4.1.2-notes`
      (triage-issue-583) was merged there first (`a4f49a9`, `cebf171`); these merges auto-merged with it.
  - **Tests:**
    - `./forge docs site` exit 0. The built HTML of all six pages has both lines, the paragraph and
      `pod update TSBackgroundFetch`, with no `{{>` left; on the React Native page the block is in the React Native
      tab.
    - CocoaPods 1.16.2, a Podfile with `pod 'TSBackgroundFetch', '~> 4.2'` only, scratch `CP_HOME_DIR`s, a local copy
      of `Specs` for the stand-in 4.2.2 (the 4.2.1 podspec, version changed); nothing pushed:
      - Both lines, GitHub's `Specs` (`b000cc9`): exit 0, 4.2.1 from trunk. PROVEN safe today.
      - The specs line alone: exit 1, "Unable to find a specification for `TSBackgroundFetch (~> 4.2)`".
      - A 4.2.1 lock from trunk, the lines added, then 4.2.2 in the copy: `pod install` keeps 4.2.1;
        `pod update TSBackgroundFetch` takes 4.2.2, "source changed … from `trunk`". A fresh install takes 4.2.2.
      - No lines while the copy holds 4.2.2: exit 0 on 4.2.1, no warning, and `pod outdated` says "No pod updates are
        available". PROVEN silent.
  - **Compared with bg-forge (WO-217):** the same partial in the same places (fetch-forge has no demo-prompt
    partial), plus the Cordova page (Capacitor-hosted) and the native Swift setup page. Without the specs line, a
    geolocation app's `pod install` fails (its plugins ask `~> 4.10.0`); a fetch app stays on 4.2.1 with no message,
    which is why every page says so. bg-forge's READMEs and CHANGELOGs don't carry the lines yet.
  - **`publish-ios.sh` needs no change for the first push** (`cc87bb7`, now on GitHub's `master`). This Mac's
    `pod repo list` shows `trunk` only, so its guard stops the script, before any commit, until
    `pod repo add transistorsoft https://github.com/transistorsoft/Specs.git` is run once.
  - **Verification: the docs box stays unticked.** The RN, Capacitor and Cordova READMEs, Flutter's install doc and
    docforge now carry the freeze notice; the one-channel rule is still in Cordova's README only.
  - **Still to do:**
    - Push the four plugin masters (Chris); then bump fetch-forge's submodule pointers, and `./forge publish docs`.
    - The first TSBackgroundFetch in `Specs` (Chris): the next release, or the 4.2.1 backfill. A backfill puts 4.2.1
      in both sources, so apps with both lines print "Found multiple specifications" (WO-217 mechanic 3). Either one
      opens the Expo plugin's release gate; then the Expo docs (`docs/INSTALL-EXPO.md`, docforge's Expo tab) get the
      SDK 50 `extraPods` note.
    - The geolocation warnings ("stay on 4.4.2 / 8.1.4 / 7.3.1 / 1.7.0"): Cordova's README (`:68`) is live.
      TSLocationManager 4.9.0 and later accept TSBackgroundFetch `>= 4.2.1, < 5.0`; each geolocation plugin's
      released range needs its own check.
    - React Native's pre-0.60 install docs: delete them, or mark them obsolete.
    - The one-channel rule in the RN, Capacitor and Flutter READMEs and in docforge.

- 2026-12-17 — **The one-package-manager rule reaches the React Native and Capacitor READMEs, all four CHANGELOGs and
  docforge; the geolocation "stay on 4.4.2 / 8.1.4 / 7.3.1 / 1.7.0" warnings are corrected** (the last two "Still to
  do" items of the 2026-12-16 entry). Chris approved the plan "as recommended".
  - **Decisions (Chris):**
    - **D-1 (a): correct the stale geolocation statements in this change:** Cordova's README (`:66` and `:68`) and the
      released CHANGELOG entries (4.5.0, 8.2.0, 7.4.0, 2.0.0). `react-native-background-geolocation` 5.9.0,
      `@transistorsoft/capacitor-background-geolocation` 9.8.0, `cordova-background-geolocation-lt` 5.6.0 (all
      2026-11-19) and `flutter_background_geolocation` 5.10.0 (2026-11-23) require TSLocationManager 4.9, whose podspec
      takes TSBackgroundFetch `>= 4.2.1, < 5.0` and whose `Package.swift` takes `from: "4.2.1"`. TSLocationManager's
      podspecs 4.5.2–4.8.3 take `~> 4.1.0`, and its 4.8.3 `Package.swift` `.upToNextMinor(from: "4.1.0")`. Read in
      the bg-forge tags.
    - **D-2 (a): four install docs stay without the rule:** React Native's `docs/INSTALL-AUTO-IOS.md`, Capacitor's and
      Flutter's `help/INSTALL-IOS.md`, and Cordova's `docs/INSTALL_CAPACITOR.md`. Nothing links to the first three,
      Cordova's README carries the rule just above its link to the fourth, and all four give CocoaPods-only steps.
  - **Change**, on branch `docs/WO-001-one-package-manager` in each plugin, each merged `--no-ff` into its local master:
    - react-native `f8c4c55`, merge `0b93710`: README `### iOS: one package manager`; CHANGELOG.
    - capacitor `207aa97`, merge `58a1994`: README `### iOS: one package manager`, above the WO-017 comment and the
      Android section, which are untouched; CHANGELOG.
    - cordova `5b2885c`, merge `a574d56`: README `:66` and `:68` rewritten as the rule and
      `cordova-background-geolocation-lt` 5.6.0 or later; CHANGELOG.
    - flutter `0f44e5e`, merge `2620274`: CHANGELOG only (the README has no install section).
    - fetch-forge `ae20fea`, merge `70fd20c`: the docforge partial `ios-one-package-manager.md`, under a "One package
      manager" heading after the CocoaPods step of the React Native (its React Native tab), Capacitor, Cordova, Flutter
      and native Swift setup pages, and with no heading on the native hub. Each plugin page names its geolocation
      version; the two native pages say TSLocationManager 4.9 or later, through the same package manager.
    - Each `## Unreleased` entry names the geolocation version that works with the plugin's 4.5.0 / 8.2.0 / 7.4.0 /
      2.0.0 and later, keeps the released entry's `pod update TSLocationManager TSBackgroundFetch` step (Cordova's
      had none), and corrects the "stay on" line. React Native's also corrects 4.5.0's "don't use Swift Package Manager
      app mode with `react-native-background-geolocation`": that plugin has shipped `ios/Package.swift` since 5.9.0.
  - **Tests:**
    - `./forge docs site` from master `70fd20c`, exported: exit 0, no warnings, the same three INFO anchor lines as
      before.
    - The page checker, on all six pages: the rule and the page's own sentence once each, no `{{>` left, after the
      specs-repo step and before Background Modes; `####` in the React Native tab on that page, `###` on the others, no
      heading on the hub. Against the build from before this change, it fails every page.
    - Versions re-read 2026-12-17 on npm and pub.dev: the latest are 5.10.0, 9.10.0, 5.7.0 and 5.11.0. Manifests read
      at the bg-forge tags 5.8.2/5.9.0, 9.7.2/9.8.0, 5.5.1/5.6.0/5.7.0 and 5.9.2/5.10.0. Trunk has TSLocationManager
      4.9.1 and TSBackgroundFetch 4.2.1, so a cordova-ios 7 app with `cordova-background-geolocation-lt` 5.6.x
      resolves both there.
    - One TSBackgroundFetch with each geolocation plugin, PROVEN by bg-forge on 2026-11-18, on the branches that became
      those releases, with no duplicate-class warning: WO-189 (React Native, Swift Package Manager app mode), WO-194
      (Capacitor and Flutter, each package manager), WO-195 (cordova-ios 8). The later releases, on TSLocationManager
      4.10.0, weren't built again: INFERRED the same, from the same dependency declarations.
  - **Pushed** 2026-12-17 08:39, from this Mac: the Capacitor, Cordova and fetch-forge masters, with these merges. The
    React Native and Flutter masters are unpushed.
  - **Verification: the docs box stays unticked** until the React Native and Flutter masters are pushed and
    `./forge publish docs` has run. Then the READMEs with an install section, the four CHANGELOGs and docforge carry
    both the one-channel rule and the freeze notice.
  - **Still to do:**
    - Push the React Native and Flutter masters (Chris), run `./forge publish docs`, and tick the docs box.
    - Bump fetch-forge's submodule pointers: React Native, Capacitor, Cordova and Flutter are behind their masters.
    - From the 2026-12-16 entry: the first TSBackgroundFetch in `Specs` (still `b000cc9`, none) and the Expo docs
      that follow it; React Native's pre-0.60 install docs.
- 2026-12-17 — **The Expo plugin's release gate is open: `Specs` holds TSBackgroundFetch 4.2.1** (Chris: "Backfill
  4.2.1", then "pushed").
  - **The backfill.** Chris pushed 4.2.1's podspec, from tag `4.2.1` (`399765c`), to `transistorsoft/Specs` with
    `pod repo push transistorsoft … --no-overwrite`: `a043bfc` "[Add] TSBackgroundFetch (4.2.1)". The 2026-12-16
    entry's other route, releasing the next TSBackgroundFetch first, would have shipped no iOS change: nothing under
    `ios/`, `versioning/`, the podspec or `Package.swift` has changed since `4.2.1`.
  - **Before the push (MEASURED):**
    - The tag's podspec, as `pod ipc spec` JSON, equals trunk's 4.2.1 key for key.
    - The release asset `ios/4.2.1/TSBackgroundFetch.xcframework.zip` hashes to `93e8b3ac…844e`: 4.2.1's
      `Package.swift` checksum, and GitHub's digest for the asset. It holds the `LICENSE` the podspec names.
    - `pod spec lint --skip-import-validation --allow-warnings` passed.
  - **The gate, re-run (MEASURED):** a copy of the 2026-12-15 entry's SDK 54 fetch-only app (expo 54.0.36,
    React Native 0.81.5), with the plugin packed from React Native master `0b93710` after `npm run build`. (A bare
    `npm pack` leaves `expo/plugin/build/` out: the release workflow builds it in `prepublishOnly`.)
    - `expo prebuild --clean` wrote the TSBackgroundFetch entry to `apple.extraPods`.
    - `pod install` with an empty `CP_HOME_DIR`, so CocoaPods cloned `Specs` from GitHub at `a043bfc`: exit 0,
      TSBackgroundFetch 4.2.1 under `https://github.com/transistorsoft/Specs.git` in SPEC REPOS. No "Unable to find
      a specification", and no "Found multiple specifications": a per-pod `:source` reads that repo alone.
    - Not run, as before: a Simulator build, SDK 50, SDK 58, a device.
  - **The 4.2.1 backfill's cost.** An app whose Podfile lists both sources (Specs first, then trunk) now gets
    CocoaPods' "Found multiple specifications" for 4.2.1 (WO-217 mechanic 3). It resolves to the same podspec.
  - **The Expo docs:** SDK 50 ignores the plugin's entry (bg-forge WO-217: its autolinking reads `extraPods` from
    `expo-build-properties`' entry in the app config). docforge's Expo tab and React Native's `docs/INSTALL-EXPO.md`
    say so, with the entry to add by hand; the CHANGELOG entry already did. SDK 51 and later need no entry.
    `INSTALL-EXPO.md` ships with 4.5.2, on its release branch.
  - **Still to do:** release React Native 4.5.2; `./forge publish docs` and the docs box; React Native's pre-0.60
    install docs.
- 2026-12-18 — **Customers get the specs repo's CDN, `https://specs.transistorsoft.com/`** (bg-forge WO-217: a
  workflow in `transistorsoft/Specs` rebuilds it on every push to master; live and smoke-tested today).
  - **Changed:** the `source` line in docforge's Podfile partial, the plugin READMEs and install docs (React Native,
    Cordova's Capacitor page, Capacitor, Flutter), the Expo SDK 50 `extraPods` entry (docforge, `INSTALL-EXPO.md`),
    and the Expo config plugin's `SPECS_REPO` (React Native `fix/WO-001-specs-cdn`, an Unreleased CHANGELOG line).
    Each gains a note: the git URL keeps working; to move, swap the line and run `pod update TSBackgroundFetch`
    once. Released CHANGELOG entries keep the git URL. Publishing is unchanged: `pod repo push transistorsoft`.
  - **`native/specs`:** `transistorsoft/Specs` is now a submodule, as in bg-forge.
  - **Measured** (CocoaPods 1.16.2, a scratch copy of the Capacitor example's `App.xcodeproj`):
    - CDN + trunk: exit 0, TSBackgroundFetch 4.2.1 under `https://specs.transistorsoft.com/` in SPEC REPOS, and
      "Found multiple specifications for `TSBackgroundFetch (4.2.1)`" (trunk holds the same 4.2.1; the docs now say
      it is harmless).
    - git URL → CDN in the Podfile: `pod install` keeps SPEC REPOS on the git URL; `pod update TSBackgroundFetch`
      moves it ("source changed to `https://specs.transistorsoft.com/`").
    - A per-pod `:source` (Expo's `extraPods`) changed from the git URL to the CDN: a plain `pod install` moves it,
      and prints no "Found multiple specifications". The Expo notes say so; they need no `pod update`.
  - **Measured, Expo:** a scratch copy of React Native's `example/expo` (expo 54.0.38, React Native 0.81.5), with
    the plugin built from the branch (`npm run build:expo`) and linked as `file:`. `expo prebuild --platform ios`
    wrote `{"name":"TSBackgroundFetch","source":"https://specs.transistorsoft.com/"}` to `apple.extraPods`;
    `pod install` completed (78 pods), TSBackgroundFetch 4.2.1 under `https://specs.transistorsoft.com/` in SPEC
    REPOS, no "Found multiple specifications". Not run: a Simulator build, SDK 50, a device.
  - **The migration note is dropped** (Chris, the same day): the git URL was in the docs for only a few days before
    the CDN. The "Already using `source 'https://github.com/transistorsoft/Specs.git'`?" paragraph and the Expo
    notes' equivalent are gone from docforge and the plugin docs. Released CHANGELOG entries and React Native's
    Unreleased line (the plugin's own 4.5.2 entry) still name the git URL.

## Appendix A: React Native `ios/Package.swift` (PROVEN in experiment A on RN 0.88.1)

The React Native paths are relative to the autolinking symlink `<app>/ios/build/generated/autolinking/libs/RNBackgroundFetch`, not to the file's real location; react-native-safe-area-context 5.11.1 uses the same pattern. The package name and product name must equal the SwiftName (`swiftpmConfig.name`). React Native's remote SwiftPM mode (`RN_SPM_REMOTE_URL`) is expected to break these paths: **NOT TESTED**.

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "RNBackgroundFetch",
    platforms: [.iOS(.v15)],
    products: [
        .library(name: "RNBackgroundFetch", targets: ["RNBackgroundFetch"]),
    ],
    dependencies: [
        .package(name: "ReactNative", path: "../../../../xcframeworks"),
        .package(name: "React-GeneratedCode", path: "../../../ios"),
        // 4.1.0, not 4.2.0: TSLocationManager 4.8.x allows only 4.1.x (see Log, 2026-11-05)
        .package(url: "https://github.com/transistorsoft/transistor-background-fetch.git", from: "4.1.0"),
    ],
    targets: [
        .target(
            name: "RNBackgroundFetch",
            dependencies: [
                .product(name: "ReactHeaders", package: "ReactNative"),
                .product(name: "ReactNativeHeaders", package: "ReactNative"),
                .product(name: "ReactNativeDependenciesHeaders", package: "ReactNative"),
                .product(name: "ReactAppHeaders", package: "React-GeneratedCode"),
                .product(name: "TSBackgroundFetch", package: "transistor-background-fetch"),
            ],
            path: "RNBackgroundFetch",
            exclude: ["RNBackgroundFetch+AppDelegate.m"],
            sources: ["RNBackgroundFetch.mm"],
            publicHeadersPath: ".",
            cSettings: [.define("RCT_NEW_ARCH_ENABLED", to: "1")],
            cxxSettings: [
                .define("RCT_NEW_ARCH_ENABLED", to: "1"),
                .define("DEBUG", .when(configuration: .debug)),
                .define("NDEBUG", .when(configuration: .release)),
            ],
            linkerSettings: [.linkedFramework("UIKit"), .linkedFramework("Foundation"), .linkedFramework("BackgroundTasks")]
        ),
    ],
    cxxLanguageStandard: .cxx20
)
```

**Other gotchas from experiment A:**
- **`spm add --deintegrate` breaks hybrid Podfiles.** It strips only the `use_native_modules!` and `use_react_native!` lines, leaving orphaned arguments, so `ruby -c ios/Podfile` reports a syntax error. That matters for hybrid apps.
- **The zero-arg `npx react-native spm`** refuses to run unless the template's `pbxproj` and Podfile are tracked in git and unmodified.
- **The npm package has no `files` allowlist,** so `ios/Package.swift` ships. Keep it that way, or add the file to the allowlist if one is introduced later.

## Appendix B: Cordova Swift-package plugin (PROVEN in experiment C on cordova-ios 8.1.1)

```swift
// swift-tools-version:5.9
import PackageDescription

let package = Package(
    name: "cordova-plugin-background-fetch",
    platforms: [.iOS(.v15)],
    products: [
        .library(name: "cordova-plugin-background-fetch", targets: ["CDVBackgroundFetch"])
    ],
    dependencies: [
        // cordova-ios rewrites this line to a local path at `cordova plugin add` time; keep it on its own line.
        .package(url: "https://github.com/apache/cordova-ios.git", from: "8.0.0"),
        // 4.1.0, not 4.2.0: TSLocationManager 4.8.x allows only 4.1.x (see Log, 2026-11-05)
        .package(url: "https://github.com/transistorsoft/transistor-background-fetch.git", from: "4.1.0")
    ],
    targets: [
        .target(
            name: "CDVBackgroundFetch",
            dependencies: [
                .product(name: "Cordova", package: "cordova-ios"),
                .product(name: "TSBackgroundFetch", package: "transistor-background-fetch")
            ],
            path: "src/ios",
            publicHeadersPath: "."
        )
    ]
)
```

`plugin.xml`: change the iOS element to `<platform name="ios" package="swift">` and add `nospm="true"` to the `<pod>`.

Source changes in `src/ios`:

```diff
--- CDVBackgroundFetch.h
 #import <Cordova/CDVPlugin.h>
-#import "AppDelegate.h"
--- CDVBackgroundFetch.m
-#import "AppDelegate.h"
...
-@implementation AppDelegate(AppDelegate)
+#if __has_include(<Cordova/CDVAppDelegate.h>)   // Capacitor's Cordova layer has none
+#import <Cordova/CDVAppDelegate.h>
+@implementation CDVAppDelegate(CDVBackgroundFetch)
 ...
+#endif
```

**What's proven about the category:**
- The unguarded sources compiled on cordova-ios 7.1.1 (experiment C).
- At runtime on cordova-ios 8.1.1, LLDB-driven: category → TSBackgroundFetch → JS callback → completion handler (Phase 2 verification).
- **Not run:** the real BGTask path, which needs a device.

# Capacitor — Setup

[![](https://img.shields.io/npm/v/@transistorsoft/capacitor-background-fetch?style=flat-square)](https://www.npmjs.com/package/@transistorsoft/capacitor-background-fetch)

## Installation

=== "npm"

    ```bash
    npm install @transistorsoft/capacitor-background-fetch
    npx cap sync
    ```

=== "yarn"

    ```bash
    yarn add @transistorsoft/capacitor-background-fetch
    npx cap sync
    ```


## iOS Setup

### Package manager

Since Capacitor 8, new apps use Swift Package Manager: `npx cap add ios` creates `ios/App/CapApp-SPM/` and no
`Podfile`. An app created with Capacitor 7 or earlier keeps CocoaPods after the upgrade: it has an `ios/App/Podfile`.

=== "Swift Package Manager (SPM)"

    Nothing to add. The plugin ships a `Package.swift`: `npx cap sync ios` adds it to
    `ios/App/CapApp-SPM/Package.swift`, and Xcode resolves TSBackgroundFetch from
    [`transistorsoft/transistor-background-fetch`](https://github.com/transistorsoft/transistor-background-fetch)
    (4.2.0 or any later 4.x). No `Podfile`, no `pod install`, no specs repo.

    ```bash
    npx cap sync ios
    ```

=== "CocoaPods"

    At the top of `ios/App/Podfile`, add Transistor Software's specs repo and CocoaPods trunk:

    {{> ios-podfile-specs-source.md}}

    Then run `npx cap sync ios`, which runs `pod install`.

### One package manager

{{> ios-one-package-manager.md}}

`@transistorsoft/capacitor-background-geolocation` gets TSBackgroundFetch too: use its 9.8.0 or later. Like this
plugin, it supports both Swift Package Manager and CocoaPods, so your iOS project installs the two plugins the same
way. Its earlier versions require TSBackgroundFetch 4.1 or earlier, which this plugin no longer accepts.

### Background Modes

{{> ios-background-modes.md}}

### Info.plist

{{> ios-info-plist.md}}

## Android Setup

### `useLegacyBridge`

<!-- (WO-017) Capacitor 8 sends plugin events and call results through addWebMessageListener's postMessage, which a frozen page holds; the legacy bridge sends them with evaluateJavascript. From 8.2.1 the plugin sends its own events with evaluateJavascript (D1 a). -->
!!! warning "Up to 8.2.0: required for fetch events in the background"
    Up to plugin 8.2.0, set `android.useLegacyBridge` to `true` in your Capacitor config. Without it, a fetch or timeout event that comes more than a minute after your app leaves the screen waits until the user opens your app again.

    From 8.2.1, set it only if your fetch or timeout callbacks await plugin calls.

=== "capacitor.config.ts"

    ```typescript
    import type { CapacitorConfig } from '@capacitor/cli';

    const config: CapacitorConfig = {
      // ...
      android: {
        useLegacyBridge: true,
      },
    };

    export default config;
    ```

=== "capacitor.config.json"

    ```json
    {
      "android": {
        "useLegacyBridge": true
      }
    }
    ```

Then run `npx cap sync android`.

Android's WebView freezes your page a minute after your app leaves the screen (below). Capacitor's default bridge sends plugin events and the results of plugin calls with `addWebMessageListener`, and a frozen page receives none of them until it is shown again. The legacy bridge sends them with `evaluateJavascript`, which reaches a frozen page.

- **From 8.2.1,** this plugin sends its fetch and timeout events with `evaluateJavascript` itself, so they reach a frozen page on either bridge, and `finish(taskId)` reaches the native SDK at once. On the default bridge, the result of any plugin call your callbacks await (Preferences, Filesystem, CapacitorHttp, `finish()`'s own promise) still waits until the user opens your app. Set `useLegacyBridge` if your callbacks await plugin calls.
- **Up to 8.2.0,** set `useLegacyBridge` in any case: on the default bridge, your fetch and timeout callbacks wait for the user to open your app.

The setting changes the bridge for every plugin in your app. Capacitor describes it as using the legacy `addJavascriptInterface` "instead of the new and more secure `addWebMessageListener`" ([Capacitor configuration](https://capacitorjs.com/docs/config)).

### The page is frozen in the background

This section assumes plugin 8.2.1 or later, or `useLegacyBridge` set: up to 8.2.0 without it, neither of your callbacks runs in a frozen page. On Capacitor's default bridge, the results of plugin calls your callbacks await wait for the user too, as timers and network responses do.

{{> android-webview-freeze.md }}


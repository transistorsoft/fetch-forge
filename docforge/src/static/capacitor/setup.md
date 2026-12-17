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

### CocoaPods

Skip this step if your iOS project uses Swift Package Manager, the default for new apps since Capacitor 8. If it
uses CocoaPods (it has an `ios/App/Podfile`), add Transistor Software's specs repo and CocoaPods trunk at the top
of `ios/App/Podfile`:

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

<!-- (WO-017) Capacitor 8 sends plugin events through addWebMessageListener's postMessage, which a frozen page holds; the legacy bridge sends them with evaluateJavascript. -->
!!! warning "Required for fetch events in the background"
    Set `android.useLegacyBridge` to `true` in your Capacitor config. Without it, a fetch or timeout event that comes more than a minute after your app leaves the screen waits until the user opens your app again.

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

Android's WebView freezes your page a minute after your app leaves the screen (below). Capacitor's default bridge sends plugin events with `addWebMessageListener`, and a frozen page receives none of them until it is shown again. The legacy bridge sends them with `evaluateJavascript`, which reaches a frozen page.

The setting changes the bridge for every plugin in your app. Capacitor describes it as using the legacy `addJavascriptInterface` "instead of the new and more secure `addWebMessageListener`" ([Capacitor configuration](https://capacitorjs.com/docs/config)).

### The page is frozen in the background

This section assumes `useLegacyBridge` is set: without it, neither of your callbacks runs in a frozen page.

{{> android-webview-freeze.md }}


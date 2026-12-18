# Cordova — Setup

[![](https://img.shields.io/npm/v/cordova-plugin-background-fetch?style=flat-square)](https://www.npmjs.com/package/cordova-plugin-background-fetch)

## Installation

=== "Ionic"

    ```bash
    ionic cordova plugin add cordova-plugin-background-fetch
    ```

=== "Cordova"

    ```bash
    cordova plugin add cordova-plugin-background-fetch
    ```


## iOS Setup

### Package manager

Your cordova-ios version picks the package manager: there is nothing to choose. `cordova platform ls` shows the
version.

=== "cordova-ios 8 (SPM)"

    Nothing to add. cordova-ios 8 builds the plugin as a Swift package, from its `Package.swift`, and Xcode resolves
    TSBackgroundFetch from
    [`transistorsoft/transistor-background-fetch`](https://github.com/transistorsoft/transistor-background-fetch)
    (4.2.0 or any later 4.x), so you get every release.

    cordova-ios 8 still writes an `ios/Podfile` and runs `pod install` while any plugin declares pods, this one
    included: it skips this plugin's TSBackgroundFetch pod. Leave the Podfile as it is.

=== "cordova-ios 7 (CocoaPods)"

    cordova-ios 7 and older build the plugin with CocoaPods, which stays on TSBackgroundFetch 4.2.1, the last version
    on CocoaPods trunk. Move to cordova-ios 8 for later versions: cordova-ios 7 apps built with Xcode 27 also crash at
    launch (*UIScene life cycle is required for apps built with this SDK*).

    ```bash
    cordova platform remove ios
    cordova platform add ios@8
    ```

### In a Capacitor app

This plugin also runs in a Capacitor app, though Capacitor apps have their own plugin,
[`@transistorsoft/capacitor-background-fetch`](../capacitor/setup.md). Capacitor builds it with your app's package
manager:

=== "Swift Package Manager (SPM)"

    Nothing to add: Swift Package Manager is the default for new apps since Capacitor 8 (`ios/App/CapApp-SPM/`, no
    `Podfile`).

=== "CocoaPods"

    If your app uses CocoaPods (it has an `ios/App/Podfile`), add Transistor Software's specs repo and CocoaPods
    trunk at the top of `ios/App/Podfile`:

    {{> ios-podfile-specs-source.md}}

    Then run `npx cap sync ios`.

### One package manager

{{> ios-one-package-manager.md}}

`cordova-background-geolocation-lt` gets TSBackgroundFetch too: use its 5.6.0 or later. From 5.6.0 it builds as a
Swift package on cordova-ios 8, like this plugin, so the app gets one TSBackgroundFetch. Its earlier versions require
TSBackgroundFetch 4.1 or earlier, which this plugin no longer accepts.

### Background Modes

{{> ios-background-modes.md}}

### Info.plist

If you intend to execute custom tasks via `BackgroundFetch.scheduleTask`, you must register their identifiers in your **`config.xml`** within the `<platform name="ios">` block:

```xml
<platform name="ios">
    <config-file parent="BGTaskSchedulerPermittedIdentifiers"
                 target="*-Info.plist">
        <array>
            <string>com.transistorsoft.customtask</string>
        </array>
    </config-file>
</platform>
```

!!! warning
    A task identifier can be any string you wish, but it **must** be prefixed with `com.transistorsoft.`.

!!! note
    The base identifier `com.transistorsoft.fetch` is registered automatically by the plugin — you do **not** need to add it to `config.xml`.

## Android Setup

No additional Android setup is required.

### The page is frozen in the background

{{> android-webview-freeze.md }}



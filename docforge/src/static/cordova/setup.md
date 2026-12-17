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

### CocoaPods

cordova-ios 8 builds the plugin with Swift Package Manager, which gets every TSBackgroundFetch release from GitHub:
skip this step. On cordova-ios 7 and older, CocoaPods stays on TSBackgroundFetch 4.2.1, the last version on
CocoaPods trunk: move to cordova-ios 8 for later versions.

In a Capacitor app that uses CocoaPods (it has an `ios/App/Podfile`), add Transistor Software's specs repo and
CocoaPods trunk at the top of `ios/App/Podfile`:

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



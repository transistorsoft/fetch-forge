# Setup

=== "React Native"

    [![](https://img.shields.io/npm/v/react-native-background-fetch?style=flat-square)](https://www.npmjs.com/package/react-native-background-fetch)

    ### Installation

    === "npm"

        ```bash
        npm install react-native-background-fetch
        ```

    === "yarn"

        ```bash
        yarn add react-native-background-fetch
        ```

    ### iOS Setup

    #### Package manager

    CocoaPods is React Native's default. Its Swift Package Manager app mode (`npx react-native spm`) is experimental
    and opt-in in React Native 0.87 and 0.88; this plugin supports it from 4.5.0.

    === "Swift Package Manager (SPM)"

        Nothing to add. The plugin ships `ios/Package.swift`, which autolinking uses as it is, and Xcode resolves
        TSBackgroundFetch from
        [`transistorsoft/transistor-background-fetch`](https://github.com/transistorsoft/transistor-background-fetch)
        (4.2.0 or any later 4.x). Your `ios/Podfile` needs neither `source` line. Verified on React Native 0.88.1.

    ===+ "CocoaPods"

        At the top of `ios/Podfile`, add Transistor Software's specs repo and CocoaPods trunk:

        {{> ios-podfile-specs-source.md}}

        Then install the pods:

        ```bash
        cd ios && pod install
        ```

    #### One package manager

    {{> ios-one-package-manager.md}}

    `react-native-background-geolocation` gets TSBackgroundFetch too: use its 5.9.0 or later. From 5.9.0 it ships
    `ios/Package.swift`, so in React Native's Swift Package Manager app mode both plugins share one TSBackgroundFetch.
    Its earlier versions require TSBackgroundFetch 4.1 or earlier, which this plugin no longer accepts.

    #### Background Modes

    {{> ios-background-modes.md}}

    #### Info.plist

    {{> ios-info-plist.md}}

    ### Android Setup

    !!! success "No Gradle configuration required"
        The native `tsbackgroundfetch` library is hosted on **Maven Central** and is resolved automatically.  No custom `maven` URL or local `libs` repository is needed.

=== "Expo"

    [![](https://img.shields.io/npm/v/react-native-background-fetch?style=flat-square)](https://www.npmjs.com/package/react-native-background-fetch)

    ### Installation

    ```bash
    npx expo install react-native-background-fetch
    ```

    The plugin ships with an [Expo Config Plugin](https://docs.expo.dev/guides/config-plugins/) — it handles all native configuration automatically during `expo prebuild`.  No manual edits to `Info.plist`, `AppDelegate`, or Background Modes are required.

    ### `app.json`

    Add the plugin to **`plugins`** and configure **`ios.infoPlist`** with the required background modes and task identifiers:

    ```json hl_lines="4 7-14"
    {
      "expo": {
        "plugins": [
          "react-native-background-fetch"
        ],
        "ios": {
          "infoPlist": {
            "UIBackgroundModes": [
              "fetch",
              "processing"
            ],
            "BGTaskSchedulerPermittedIdentifiers": [
              "com.transistorsoft.fetch"
            ]
          }
        }
      }
    }
    ```

    If you intend to execute your own custom tasks via **`BackgroundFetch.scheduleTask`**, you must add those custom identifiers as well to **`BGTaskSchedulerPermittedIdentifiers`**.  For example, if you intend to execute a custom **`taskId: 'com.transistorsoft.customtask'`**, add the identifier **`com.transistorsoft.customtask`**:

    ```json hl_lines="3"
    "BGTaskSchedulerPermittedIdentifiers": [
      "com.transistorsoft.fetch",
      "com.transistorsoft.customtask"
    ]
    ```

    !!! warning
        A task identifier can be any string you wish, but it **must** be prefixed with `com.transistorsoft.`.

    <!-- (WO-001) SDK 50's expo-modules-autolinking 1.10.x reads extraPods from expo-build-properties' entry in the app config, not from ios/Podfile.properties.json, where the config plugin writes it (bg-forge WO-217). -->
    ### Expo SDK 50: the specs repo

    CocoaPods trunk has taken no new versions since December 2, 2026, so TSBackgroundFetch releases after 4.2.1 are published to Transistor Software's specs repo. From plugin 4.5.2, the config plugin adds that repo for TSBackgroundFetch during `expo prebuild`: Expo SDK 51 and later need nothing more.

    Expo SDK 50 ignores the plugin's entry and stays on TSBackgroundFetch 4.2.1. To take a later release, add the entry yourself, to [`expo-build-properties`](https://docs.expo.dev/versions/latest/sdk/build-properties/)' `ios.extraPods`:

    ```json hl_lines="5-17"
    {
      "expo": {
        "plugins": [
          "react-native-background-fetch",
          [
            "expo-build-properties",
            {
              "ios": {
                "extraPods": [
                  {
                    "name": "TSBackgroundFetch",
                    "source": "https://specs.transistorsoft.com/"
                  }
                ]
              }
            }
          ]
        ]
      }
    }
    ```

    `https://specs.transistorsoft.com/` is the specs repo's CocoaPods CDN. An entry that names its git URL, `https://github.com/transistorsoft/Specs.git`, serves the same podspecs and keeps working. To move it to the CDN, change its `source` to the one above and run `npx expo prebuild` again: for a pod with its own source, `pod install` moves the pod to the new one.

    ### Prebuild

    You must rebuild for the added plugins to be evaluated.

    If you're developing locally:

    ```bash
    npx expo prebuild
    ```

    If you're using **Expo EAS**:

    ```bash
    eas build --profile development --platform android
    ```


# Setup

## Installation

### Swift Package Manager (recommended)

In Xcode, choose **File ▸ Add Package Dependencies…** and add:

```
https://github.com/transistorsoft/transistor-background-fetch
```

Add the **BackgroundFetch** library product to your target. A single `import BackgroundFetch`
then exposes the `BackgroundFetch.shared` Swift API used throughout these docs.

### CocoaPods

```ruby
pod 'TSBackgroundFetch'
```

At the top of the same `Podfile`, add Transistor Software's specs repo and CocoaPods trunk:

{{> ios-podfile-specs-source.md}}

!!! note
    The CocoaPods spec currently vendors the Objective-C `TSBackgroundFetch` framework only.
    To use the `BackgroundFetch.shared` Swift API shown in these docs, install via **Swift
    Package Manager**.

### One package manager

{{> ios-one-package-manager.md}}

TSLocationManager, the background-geolocation SDK, gets TSBackgroundFetch too, through either package manager: add
the two through the same one. Use TSLocationManager 4.9 or later: its earlier versions require TSBackgroundFetch 4.1
or earlier.

## Background Modes

{{> ios-background-modes.md}}

## Info.plist

{{> ios-info-plist.md}}

# Native

Use **TSBackgroundFetch** directly in your native iOS (Swift) and Android (Kotlin) apps —
no React Native, Flutter, Capacitor, or Cordova required.

<div class="fetch-platform-cards" markdown>
<a class="fetch-platform-card" href="../ios/">
  <img src="../assets/images/transistor-logo-panel-swift.svg" alt="Swift">
  <span class="fetch-platform-card__label">Swift / iOS</span>
</a>
<a class="fetch-platform-card" href="../android/">
  <img src="../assets/images/transistor-logo-panel-kotlin.svg" alt="Kotlin">
  <span class="fetch-platform-card__label">Kotlin / Android</span>
</a>
</div>

## Installation

| Platform | Manager | Coordinate |
|---|---|---|
| iOS (Swift) | **Swift Package Manager** | [`transistorsoft/transistor-background-fetch`](https://github.com/transistorsoft/transistor-background-fetch) → `BackgroundFetch` |
| iOS (Swift) | **CocoaPods** | `pod 'TSBackgroundFetch'` |
| Android (Kotlin) | **Gradle / Maven Central** | `com.transistorsoft:tsbackgroundfetch` |

With CocoaPods, add Transistor Software's specs repo and CocoaPods trunk at the top of your `Podfile`:

{{> ios-podfile-specs-source.md}}

{{> ios-one-package-manager.md}}

TSLocationManager, the background-geolocation SDK, gets TSBackgroundFetch too, through either package manager: add
the two through the same one. Use TSLocationManager 4.9 or later: its earlier versions require TSBackgroundFetch 4.1
or earlier.

Detailed setup lives in each language section — see [Swift Setup](../ios/setup.md) or
[Kotlin Setup](../android/setup.md).

```ruby
source 'https://github.com/transistorsoft/Specs.git'
source 'https://cdn.cocoapods.org/'
```

CocoaPods trunk has accepted no new versions since December 2, 2026, so TSBackgroundFetch versions after 4.2.1 are
published to Transistor Software's own specs repo. Without the first line, CocoaPods stays on TSBackgroundFetch 4.2.1,
with no error or warning. Keep the second line too: once a Podfile names a source, CocoaPods stops adding trunk by
itself, and the pods your app gets from trunk would go missing. Transistor Software's background-geolocation setup
adds the same two lines: a Podfile that has them already needs nothing more.

**Upgrading from an earlier version:** `pod install` keeps the TSBackgroundFetch version in your `Podfile.lock`. To
take the latest, run this once, in the folder that holds the Podfile:

```bash
pod update TSBackgroundFetch
```

```ruby
source 'https://specs.transistorsoft.com/'
source 'https://cdn.cocoapods.org/'
```

CocoaPods trunk has accepted no new versions since December 2, 2026, so TSBackgroundFetch versions after 4.2.1 are
published to Transistor Software's own specs repo. Without the first line, CocoaPods stays on TSBackgroundFetch 4.2.1,
with no error or warning. Keep the second line too: once a Podfile names a source, CocoaPods stops adding trunk by
itself, and the pods your app gets from trunk would go missing. Transistor Software's background-geolocation setup
adds the same two lines: a Podfile that has them already needs nothing more.

`https://specs.transistorsoft.com/` is a CocoaPods CDN, like trunk's: `pod` downloads only the index files and podspecs
it needs instead of cloning a git repo. `pod install` may warn *Found multiple specifications for
`TSBackgroundFetch (4.2.1)`*: trunk and the CDN hold identical copies of 4.2.1, so the warning is harmless.

**Already using `source 'https://github.com/transistorsoft/Specs.git'`?** It serves the same podspecs and keeps
working. To move to the CDN, replace that line with the one above and run `pod update TSBackgroundFetch` once: until
then, `pod install` keeps your `Podfile.lock` on the git URL.

**Upgrading from an earlier version:** `pod install` keeps the TSBackgroundFetch version in your `Podfile.lock`. To
take the latest, run this once, in the folder that holds the Podfile:

```bash
pod update TSBackgroundFetch
```

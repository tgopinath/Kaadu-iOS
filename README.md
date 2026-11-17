# Kaadu for iPhone

A native SwiftUI shell (WKWebView, iOS 17+) around the live web app at https://kaadu-plants.vercel.app, generated from the
[Kolam iOS shell template](https://github.com/tgopinath/kolam-design-system/tree/main/ios/shell-template).
Inside this app the page switches to Apple's Human Interface Guidelines look (Kolam iOS kit: large titles,
Liquid Glass tab bar, back + centred title, sheets, haptics); in Safari or any other browser it keeps its Kolam look.
Web app source: https://github.com/tgopinath/kaadu

<img src="screenshots/discover.jpg" width="200" alt="Discover"> <img src="screenshots/explore.jpg" width="200" alt="Explore"> <img src="screenshots/games.jpg" width="200" alt="Games"> <img src="screenshots/my-list.jpg" width="200" alt="My list"> <img src="screenshots/plant.jpg" width="200" alt="Plant"> 

## Run it

```sh
xcodebuild -project *.xcodeproj -scheme $(basename *.xcodeproj .xcodeproj) \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
```

Then install `build/Build/Products/Debug-iphonesimulator/*.app` with `xcrun simctl install booted …`.
Debug builds accept `-KolamStartURL "<url>"` on `simctl launch` to open another route.
Installing on other people's iPhones needs TestFlight or the App Store (Apple Developer Program).

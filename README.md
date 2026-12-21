**English** | [Italiano](README.it.md)

<p align="center"><img src="Trainly/Assets.xcassets/AppIcon.appiconset/Unknown-2.png" width="110" alt="Trainly"></p>

# Trainly

<p align="center">
  <img src="https://img.shields.io/badge/iOS-17.6%2B-black?logo=apple" alt="iOS 17.6+">
  <img src="https://img.shields.io/badge/Swift-5-F05138?logo=swift&logoColor=white" alt="Swift 5">
  <img src="https://img.shields.io/badge/UI-SwiftUI%20%2B%20Combine-0A84FF" alt="SwiftUI">
  <img src="https://img.shields.io/badge/dependencies-none-success" alt="No dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20Strict%201.0.0-lightgrey" alt="License"></a>
</p>

<p align="center">
  <img src="Screens/IMG_1584.jpeg" width="13.5%" alt="Trainly screenshot">
  <img src="Screens/IMG_1591.jpeg" width="13.5%" alt="Trainly screenshot">
  <img src="Screens/IMG_1594.jpeg" width="13.5%" alt="Trainly screenshot">
  <img src="Screens/IMG_1596.jpeg" width="13.5%" alt="Trainly screenshot">
  <img src="Screens/IMG_1587.jpeg" width="13.5%" alt="Trainly screenshot">
  <img src="Screens/IMG_1593.jpeg" width="13.5%" alt="Trainly screenshot">
  <img src="Screens/IMG_1595.jpeg" width="13.5%" alt="Trainly screenshot">
</p>

Trainly is a native iOS app for Italian rail travel. It brings Trenitalia, Italo and
Trenord together in one interface: live train tracking, station departure and arrival
boards, timetable and fare search, seat maps, service notices and strike information.

The app has no backend and no account: it reads public travel information directly
from the device.

## Highlights

- **One model, three carriers.** Each carrier's data is normalized into a single
  journey model, so tracking, favorites and search work the same way everywhere.
- **Seat maps.** For Trenitalia long‑distance trains and Italo, the full train
  composition with free and occupied seats, between any two stops of the journey.
- **Fare search.** Trenitalia and Italo side by side, with filters for changes and
  sorting by price, duration or departure; a dedicated Trenord search for regional trains.
- **Designed for the platform.** Adapts to iPhone Duo (two‑column layouts clear of the
  fold, side toolbars), supports Dynamic Type, VoiceOver and dark mode.
- **No dependencies.** Only Apple frameworks, Swift concurrency, local caching.

## Requirements

- iOS 17.6+, built with the iOS 27 SDK
- Xcode with Swift 5, SwiftUI lifecycle
- No third‑party dependencies (SwiftUI, Foundation, Combine)

## Architecture

- **`MainTabView`** – five tabs (Board, Search, Utility, Favorites, Settings) coordinated
  by **`AppRouter`**, which also handles cross‑tab navigation (e.g. from a service
  notice to the train it concerns).
- **Models** – tolerant `Codable` types per carrier and a normalized
  `TrainJourney`/`TrainStop` model rendered by a single train view, whatever the source.
- **NetworkRequests** – one async service per data source, with typed errors so the UI
  can tell "offline" from "not found".
- **Views** – SwiftUI screens; shared layout helpers for iPhone Duo in `DuoAdaptive.swift`.

### The normalized journey model

`TrainJourney` is built from each carrier through `init(trenitalia:)`, `init?(italo:)`
and `init?(trenord:)`. Every `TrainStop` carries scheduled, estimated and actual times,
platform (scheduled or confirmed), and flags for passed, extraordinary and cancelled
stops. Estimated times follow one rule for all carriers (*scheduled + current delay*),
and all times are shown in Italian time regardless of the device time zone.

## Features

### Train tracking
- Search by train number and carrier, with a silent check on the other carriers when
  the number is not found.
- Runs with the same number on different days or from different origins are told apart;
  favorites and recents reopen the exact run.
- Detail page with live position, delay, platforms, cancelled and extraordinary stops,
  a link to the related service notice, automatic refresh and last update time.

### Station board
- Departures and arrivals for about 2,400 stations, with accent‑ and abbreviation‑
  tolerant search, recent and favorite stations, and refresh every minute.

### Fare search and seat maps
- Lookup only: purchases happen on the carriers' official channels.
- Per‑carrier results and errors, so a failure on one carrier never hides the others.
- Seat maps drawn natively, carriage by carriage, with zoom and per‑seat VoiceOver.

### Service notices and strikes
- Trenitalia service notices with search, highlighted notices first and links that open
  the train in the app.
- Rail strikes from the Ministry of Transport, grouped into today, next 7 days and later.

### Favorites and settings
- Favorite trains grouped by carrier; default carrier and app theme; issue reports
  shared through the system share sheet.

## Project layout

```
Trainly/
  TrainlyApp.swift          App entry point
  MainTabView.swift         Tab bar and Utility navigation stack
  Models/                   Codable models, normalized journey, stores
  NetworkRequests/          One service per data source
  Views/                    SwiftUI screens and shared UI helpers
  Assets.xcassets/          App icon and carrier logos
```

## Disclaimer

Trainly is an independent project and is not affiliated with Trenitalia, Italo, Trenord,
RFI or the Ministry of Transport. Information is shown as provided by public sources and
may be inaccurate or unavailable. Fare search is for lookup only.

## License

Source-available under the [PolyForm Strict License 1.0.0](LICENSE): you may read the code and run it for
non-commercial purposes; you may not modify, redistribute or publish it without written permission. The name
"Trainly" and its icon are reserved. Carrier names and logos belong to their respective owners.

---

<sub>© 2026 [Mattia Meligeni](https://mattiameligeni.com)</sub>

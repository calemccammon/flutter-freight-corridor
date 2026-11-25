# Flutter Freight Corridor

A Flutter app for Android and the web that shows live Finnish freight traffic. It reads cargo
trains from the Digitraffic railway GraphQL API and vessels and port calls from the Digitraffic
marine REST API, then pairs each rail terminus with the nearest seaport to show where freight
moves from rail to sea.

[Live demo](https://calemccammon.github.io/flutter-freight-corridor/) (the web build, deployed to
GitHub Pages on every push to `main`). The data is open and needs no API key or account.

What is worth a look:

- **The domain logic is a pure Dart package** (`packages/freight_core`) with no Flutter import,
  tested with plain `dart test`. The app's data layer converts everything into its models, so
  widgets never see ferry or `package:http` types.
- **Rail and sea are joined by distance**, because the two APIs share no identifier.
- **Upstream quirks are handled in one place each**: a gzip header browsers forbid,
  `[longitude, latitude]` order, an AIS `timestamp` that is really the second of the minute.
- **The marine feeds fall back to the last good response** when the network fails, with an
  "Offline" banner saying when it was cached.
- **Pinned trains can be sent to [`freight-alerts`](https://github.com/calemccammon/freight-alerts)**,
  a separate Go service that keeps watching them while the app is closed.

## Screens

| Overview | Cargo rail |
|---|---|
| ![National totals, on-time share and the trains currently running late](docs/screenshot-overview.jpg) | ![Live cargo trains with speeds, destinations and delay chips](docs/screenshot-rail.jpg) |

| Corridors | Map |
|---|---|
| ![Rail termini paired with the seaports they feed, ranked by how much freight is moving through each](docs/screenshot-corridors.jpg) | ![Live train and vessel positions on a dark CARTO basemap](docs/screenshot-map.jpg) |

| Train detail |
|---|
| ![Route, schedule adherence and full timetable for a single cargo train](docs/screenshot-train-detail.jpg) |

The same app on Android in the light theme (the web screenshots use the dark theme; both come from
one `ColorScheme.fromSeed`):

<p align="center">
  <img src="docs/android-overview.png" alt="Overview screen on Android showing live cargo train and vessel counts" width="270" />
  <img src="docs/android-map.png" alt="Map screen on Android showing live train and vessel positions over southern Finland" width="270" />
  <img src="docs/android-watchlist-undo.png" alt="Watchlist on Android after swiping a pinned train away, showing the undo snackbar" width="270" />
</p>

| Screen | Route | Content |
|---|---|---|
| Overview | `/` | Running cargo trains, freight vessels and port calls, the on-time share, and the trains running late |
| Rail | `/rail` | Cargo trains sorted by worst delay, filterable by train number, operator and terminus |
| Train detail | `/rail/:trainNumber/:departureDate` | Route, schedule adherence and timetable for one train |
| Corridors | `/corridors` | Rail termini paired with seaports, ordered by activity |
| Map | `/map` | Train and vessel positions around a chosen home port |
| Watchlist | `/watchlist` | Pinned trains and vessels, with a delay threshold |
| Settings | `/settings` | Home port, search radius, refresh interval, theme, alerts service connection, data licence |

The web build uses Flutter's default hash URLs, so a deep link looks like
`https://calemccammon.github.io/flutter-freight-corridor/#/corridors`.

## Running it

The project is pinned to Flutter 3.47 and Dart 3.13 (CI uses Flutter 3.47.0).

```bash
# 1. Install Flutter 3.47 (https://docs.flutter.dev/get-started/install)
flutter --version

# 2. From the repository root. One pub get resolves both workspace packages.
flutter pub get

# 3. Generate the GraphQL types. They are not committed (see Design decisions).
cd app
dart run build_runner build

# 4. Run. There is no API key and no .env file.
flutter run -d chrome      # or: flutter run -d <android-device>
```

Tests:

```bash
# Domain logic only. Plain Dart, no Flutter and no network.
cd packages/freight_core && dart test

# App tests. Run the code generation step first. All external calls are mocked.
cd app && flutter test

# Optional: call the live APIs through the data layer and print what came back.
cd app && dart run tool/smoke.dart
```

If the Android build fails with `Unresolved reference 'plugins'` in `settings.gradle.kts`, check
whether `GRADLE_USER_HOME` sits behind a symlink or junction. This happened with a
Scoop-installed Gradle on Windows, whose default is `scoop\apps\gradle\current\.gradle` with
`current` a junction; pointing `GRADLE_USER_HOME` at a real directory fixed it. The web build and
the tests do not use Gradle.

## Architecture

```
   rata.digitraffic.fi/api/v2/graphql        meri.digitraffic.fi/api/...
              (GraphQL)                               (REST)
                  │                                     │
          RailDataSource                        MarineDataSource
       ferry + generated types              package:http + SnapshotStore
                  │                                     │
                  └──────────────┬──────────────────────┘
                                 │
                       FreightRepository
              returns only freight_core models
                     one exception type
                                 │
                  ┌──────────────┴──────────────┐
                  │                             │
        Riverpod providers            packages/freight_core
     Future / Stream / Notifier       pure Dart, no Flutter
                  │                  models · geo · AIS codes
                  │                  schedule · corridor_linker
             AsyncValue<T>                       ▲
                  │                              │
            AsyncValueView ───── widgets ────────┘
                  │
        go_router shell · 5 tabs · Android + Web
```

The repository is a pub workspace with two packages and one lockfile.

`packages/freight_core` holds the models and the domain rules: geometry (haversine, bearings),
AIS code tables and the bit-packed ETA, delay buckets and schedule adherence, GeoJSON parsing, and
the rail-to-sea join. It depends only on `meta` and `collection`.

`app` holds the data layer, the Riverpod providers and the screens. `RailDataSource` maps ferry's
generated types to `freight_core` models and `MarineDataSource` does the same for the REST
payloads. `FreightRepository` wraps both, returns only `freight_core` types, and turns every
failure into a single `FreightException`. Each screen renders its loading, error, empty and data
states through one widget, `AsyncValueView`, which keeps the previous data on screen while a
refresh is in flight. Screens are `ConsumerWidget`s, except the two forms (the watchlist threshold
and the alerts service settings), which own text controllers and so are stateful widgets; their
validation rules are static functions with their own unit tests.

| Layer | Tool |
|---|---|
| Framework | Flutter 3.47, Dart 3.13 |
| State | flutter_riverpod 3.4 (`FutureProvider`, `StreamProvider`, `Notifier`) |
| Routing | go_router 17, `StatefulShellRoute` |
| GraphQL | ferry 0.16 with `ferry_generator`, schema committed |
| REST | `package:http` |
| Maps | flutter_map 8 with CARTO basemaps |
| Persistence | `shared_preferences` behind a `SnapshotStore` interface |
| Tests | `dart test`, `flutter_test`, `mocktail`, `MockClient`, a fake ferry `Link` |
| CI | GitHub Actions: format, codegen, analyze, test, web build, debug APK, deploy to Pages |

## Data sources

All data comes from [Fintraffic Digitraffic](https://www.digitraffic.fi/en/).

| Feed | Endpoint |
|---|---|
| Cargo trains (GraphQL) | `rata.digitraffic.fi/api/v2/graphql/graphql`, query `currentlyRunningTrains` filtered to train category `Cargo` |
| Train detail and wagon composition | same endpoint, query `train(trainNumber, departureDate)` with `compositions { journeySections { wagons locomotives } }` |
| Vessel positions (AIS) | `meri.digitraffic.fi/api/ais/v1/locations` |
| Vessel details | `meri.digitraffic.fi/api/ais/v1/vessels` |
| Port calls | `meri.digitraffic.fi/api/port-call/v1/port-calls` |
| Port directory | `meri.digitraffic.fi/api/port-call/v1/ports` |

Every request sends a `Digitraffic-User` header identifying the client, as Digitraffic asks.

### What the upstream API turned out to do

These were found by querying the API.

**`Accept-Encoding: gzip` is required.** Digitraffic answers `406 Not Acceptable` without it. The
Dart VM sets it explicitly; in a browser it is a forbidden header that the browser sets itself, so
the web build leaves it out. A conditional import (`digitraffic_headers.dart`) picks the right
header set at compile time.

**Coordinates are `[longitude, latitude]`** in both APIs. `GeoPoint.fromLonLat` is the only place
that reads a coordinate pair, and it returns null for a malformed or out-of-range pair.

**The AIS `timestamp` property is the second of the minute** (0 to 59). The report time is
`timestampExternal`, in epoch milliseconds. `parseVesselPositions` in `geojson.dart` reads
`timestampExternal`, and a test covers the difference.

**Cargo intent has to be derived.** The port-call feed has `arrivalWithCargo`, `notLoading` and
`discharge` but no field saying what the vessel is there to do. `CargoIntent.from` turns them into
loading, discharging, both, in ballast or unknown.

**The port directory is the worldwide UN/LOCODE list**, about 18,600 places, of which about 170
are Finnish entries with coordinates, many of them inland. The app trims the response to Finnish
entries with coordinates before caching it, and the corridor view narrows further to LOCODEs that
appear in the port-call feed.

**Wagon composition is empty for cargo trains.** The schema has `compositions` on every `Train`.
When checked in August 2026, 0 of 18 running cargo trains returned one, while sampled passenger
services returned 5 to 12 wagons each. The mapping code and its tests stay because other train
categories do fill the field; the train detail screen shows "No composition published" for cargo
trains.

## Design decisions

### Joining rail and sea by distance

The rail and marine APIs share no identifier, so `linkCorridors` in `freight_core` joins them
geographically. It takes the last station on each cargo train's timetable, finds the nearest
Finnish seaport within 60 km, and attaches the vessels within 60 km of that port and the port
calls expected there in the next 24 hours. Corridors are ordered by a weighted count of trains,
port calls and vessels (weights 3, 2 and 1); the weights are a judgement call used only for
ordering. The function takes plain lists and a `now` argument, so its tests need no network and no
clock.

### Generated code is not committed

`ferry_generator` emits built_value types and serializers for the whole Digitraffic schema
whatever the queries select. When measured, two queries produced about 49,000 lines (1.4 MB),
roughly ten times the hand-written source. The output is gitignored and regenerated in CI from the
committed `schema.graphql`, so codegen never needs the live endpoint.

This fixes the CI step order: formatting is checked before code generation, while only
hand-written files exist, and analysis runs after it, because the data source imports generated
types.

### Riverpod providers are written by hand

`riverpod_generator` 4.0.6 and later requires `analyzer ^13.0.0`, and every published
`ferry_generator` caps `analyzer` below 13, so the two cannot resolve together. The project keeps
ferry's generator for typed GraphQL and declares providers explicitly. `riverpod_lint` and
`custom_lint` are left out for a similar version conflict.

### GraphQL scalars are mapped to strings

`build.yaml` maps the schema's `Date` and `DateTime` scalars to `String`. The data source parses
them, so the generated layer needs no custom serializers and a malformed timestamp becomes null
instead of failing the whole response.

### Snapshot fallback for the marine feeds

`MarineDataSource` writes each successful REST response to a `SnapshotStore`. When a later request
with the same query fails, it returns the stored payload with its capture time, and the screen
shows an "Offline" banner with that time. The store is an interface so the data layer does not import
`shared_preferences`, which was chosen over a database because the payloads are replaced on every
refresh and never queried, and on the web it needs no extra assets.

### Polling instead of MQTT

Digitraffic also offers MQTT over WebSocket. The map polls instead, every 20 seconds by default
(10, 20 or 60 in Settings), which avoids reconnect and backoff handling and separate server and
browser MQTT clients. Each poll makes two requests, one for positions and one for vessel details.

### CARTO basemap

The map uses CARTO tiles instead of OpenStreetMap's tile servers. OSM's usage policy requires an
identifying User-Agent, which a browser does not let the app set. CARTO also has a dark variant
that follows the app theme.

## Watchlist and the alerts service

Trains are pinned with the bookmark button on the Rail list and the train detail screen. The
watchlist stores ids in `shared_preferences` and resolves them against the live feed, so a train
that has finished its run drops out. The watchlist model and screen also handle vessels, but no
screen has a control for pinning one yet. A banner appears when a watched train's worst delay
reaches the threshold (15 minutes by default, 1 to 240 allowed). Swiping a row removes the pin and
offers an undo.

The watchlist lives on the device and is only checked while the app is open.
[`freight-alerts`](https://github.com/calemccammon/freight-alerts) is a separate Go service that
holds watch rules on the server and polls Digitraffic on a schedule. Under Settings, "Alerts
service" takes the service URL and a device token, checks them with `GET /api/me`, and can then
register every watched train as a rule with `POST /api/rules`.

- The app authenticates with a bearer token issued by the service, stored in
  `shared_preferences` rather than a platform keystore.
- A local pin is `trainNumber/departureDate`, but a server rule is keyed on the train number alone,
  so two pins for the same train on different dates become one rule.
- The service handles trains only; watched vessels are counted and reported as skipped.
- `AlertsClient` can also read the service's alerts and rules, but no screen shows them yet.

## Testing

No test uses the network.

- **`freight_core`** tests the domain rules directly: distances and bearings (including a circular
  mean across north), AIS ship-type bands and ETA decoding with its sentinels and year rollover,
  delay buckets at their boundaries, GeoJSON parsing that reads `timestampExternal` and skips
  malformed features, and the corridor join.
- **The rail data source** is tested through a real ferry client over a fake `Link`, so the
  generated deserializers, the query and the mapping are checked together.
- **The marine data source** is tested with `MockClient`: headers and query parameters, UTF-8
  decoding of Finnish names, the snapshot fallback (and that a snapshot taken for a different query
  is not used), port directory trimming, and non-200 responses.
- **The repository, widgets, watchlist and alerts client** are tested with mocks, from
  `AsyncValueView`'s four states and the rail list's sorting to pins resolving against the live
  feed, alerts firing at the threshold, and the alerts client's handling of 401s and transport
  failures.

CI runs formatting, code generation, `flutter analyze`, both test suites, a release web build and
a debug Android APK build on every push. The Pages deployment runs the app tests first.

## Limitations

- Only the vessel positions on the map are polled. Trains, port calls and corridors refresh on
  pull-to-refresh, the refresh button or a retry.
- The rail side has no offline fallback; only the marine REST responses are stored.
- One snapshot is kept per endpoint and served only to a request with the same query, so after the
  home port or radius changes there is no offline fallback for vessel positions until the next
  successful fetch.
- The corridor pairing is a distance heuristic. It does not know whether a train's cargo is bound
  for the port it is paired with.
- The map draws at most 150 vessel markers.
- The watchlist does not send notifications; alerts appear as a banner while the app is open.
- Vessels cannot be pinned from the UI, and alerts recorded by the alerts service are not shown.
- CI builds a debug APK only. The Android release build type has no signing configuration of its
  own and signs with the debug key.

## Data attribution

The data is from [Fintraffic Digitraffic](https://www.digitraffic.fi/en/) and is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The app modifies it: delays are
classified into bands, and corridors are derived by linking a train's terminus to a nearby port.
The licence, the source and this note are shown in the app under Settings and in the map
attribution. Map tiles are from CARTO, based on OpenStreetMap data.

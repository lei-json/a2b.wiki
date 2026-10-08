# Getting Started

> **Status:** Build and run instructions will be added as the first vertical slice lands. For now, this section lists every third-party tool, library, SDK, and API that A2B relies on **directly**. Transitive dependencies (anything installed automatically by the items below) are not listed.
>
> Exact versions (iOS deployment target, Swift, Xcode, Python, QGIS, GDAL) are pinned in the repository's build configuration, not here (see E-I §4.32.26).

Items are tagged by delivery band from E-I §4.32.1:
**Core** = Skeletal Product / MVP · **Experimental** = PDR & localization · **Stretch** = SG1/SG2 (NLP, ranking, weather, transit, multimodal) · **TBD** = choice not yet frozen by the team.

---

## Front End — iOS Application

### Toolchain

| Tool | Purpose | Band | Link |
|---|---|---|---|
| Xcode | IDE, iOS SDK, simulator, build system | Core | https://developer.apple.com/xcode/ |
| Swift | Application language | Core | https://www.swift.org/ |
| Swift Package Manager | Package/dependency management | Core | https://www.swift.org/documentation/package-manager/ |
| Apple Developer Program | On-device testing; required for WeatherKit and App Attest entitlements | Core | https://developer.apple.com/programs/ |

### Apple SDKs / Frameworks

| Framework | Used for | Band | Link |
|---|---|---|---|
| SwiftUI | All app screens (Destination Search, Route Preview, Active Navigation, Start-Point Selection, Error/Degraded states), VoiceOver accessibility labels | Core | https://developer.apple.com/documentation/swiftui |
| MapKit | Optional geographic basemap context under the bundled indoor/outdoor geometry (progressive enhancement; not required offline) | Core | https://developer.apple.com/documentation/mapkit |
| Foundation | `Codable`/`JSONDecoder` for the JSON map package, `TimeZone`/`Calendar` for America/New_York lock and "today" semantics | Core | https://developer.apple.com/documentation/foundation |
| CryptoKit | SHA-256 for deterministic route IDs | Core | https://developer.apple.com/documentation/cryptokit |
| CoreLocation | Outdoor GPS fix used to anchor PDR at public entrances; indoor/outdoor mode switching | Experimental | https://developer.apple.com/documentation/corelocation |
| CoreMotion | Accelerometer, gyroscope, magnetometer, and `CMAltimeter` relative altitude for PDR and floor detection | Experimental | https://developer.apple.com/documentation/coremotion |
| UIKit (`UIFeedbackGenerator`) | Haptic cues for key navigation events | Core (optional) | https://developer.apple.com/documentation/uikit/uifeedbackgenerator |
| WeatherKit | Weather context for route ranking (fixed campus coordinate, 15-min cache) | Stretch (SG1) | https://developer.apple.com/weatherkit/ |
| DeviceCheck / App Attest | Short-lived client authentication to the NLP proxy (no long-lived secret in the app) | Stretch (SG1) · TBD | https://developer.apple.com/documentation/devicecheck |

### Testing

| Tool | Purpose | Band | Link |
|---|---|---|---|
| XCTest | Unit, integration, fixture, and performance tests (incl. the < 200 ms routing budget) | Core | https://developer.apple.com/documentation/xctest |
| Swift Testing | Parameterized/generated tests over mapped coverage and randomized graphs | Core | https://developer.apple.com/documentation/testing |

---

## Back End

A2B has no routing server — graph search and canonical route generation run on-device. The back end consists of (1) the **offline map-building pipeline** and (2) a **thin, stateless NLP proxy**.

### Offline Map-Building Pipeline

| Tool / Library | Used for | Band | Link |
|---|---|---|---|
| QGIS | Authoritative human-edited source: tracing floorplans into the `buildings`, `floors`, `rooms`, `doors`, `corridors`, `stairs`, `elevators`, `entrances` layers | Core | https://qgis.org/ |
| GDAL / OGR | Reading QGIS layers (GeoPackage) into the converter | Core | https://gdal.org/ |
| Python | Graph builder, map validator, and package emitter | Core | https://www.python.org/ |
| Shapely | Geometry checks: corridor intersections/endpoints, self-intersection, edges crossing walls or rooms | Core | https://shapely.readthedocs.io/ |
| pyproj | Building-local metric frame ↔ campus WGS84 transforms | Core | https://pyproj4.github.io/pyproj/ |
| JSON Schema | Specification for the repository-checked map-package schema | Core | https://json-schema.org/ |
| jsonschema (Python) | Build-time validation of the emitted map package | Core | https://python-jsonschema.readthedocs.io/ |
| pytest | Converter/validator tests and fault-injection tests | Core | https://docs.pytest.org/ |

### NLP Preference Proxy

| Tool / Library | Used for | Band | Link |
|---|---|---|---|
| FastAPI | Single typed HTTP endpoint for preference interpretation | Stretch (SG1) · TBD | https://fastapi.tiangolo.com/ |
| Pydantic | Request/response schema validation; rejects unknown provider fields | Stretch (SG1) · TBD | https://docs.pydantic.dev/ |
| Language model provider | Interprets typed preference requests (`avoidStairs`, `preferElevator`, `minimizeOutdoor`, …) | Stretch (SG1) · **TBD — provider not yet selected** | _Add link once chosen_ |
| Proxy hosting | Deployment of the stateless proxy | Stretch (SG1) · **TBD** | _Add link once chosen_ |

### External APIs

| API | Used for | Band | Link |
|---|---|---|---|
| U-M Magic Bus API | Routes, stops, vehicle positions, and arrival predictions for multimodal routing. **Deferred** until the feed contract (endpoint, auth, IDs, stale-data rules) is confirmed — see E-I §4.32.22 | Stretch (SG2) | https://ltp.umich.edu/2020/02/02/new-magic-bus-system-to-go-live-february-3/ (developer API sign-up via the Magic Bus site) |
| WeatherKit | (listed above under Apple SDKs) | Stretch (SG1) | https://developer.apple.com/weatherkit/ |

---

## Explicitly Not Used

To prevent accidental scope creep, the following are out of scope per E-H/E-I and should **not** be added as dependencies: Wi-Fi/BSSID positioning, BLE beacon SDKs, ARKit / camera room-sign recognition, automated floorplan-extraction (CV) libraries, and any server-side routing engine.
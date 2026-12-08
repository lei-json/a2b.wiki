# Code Review

## MVP Code Review

Each member is the primary owner of the Trello cards listed under their name, which hold the links to the code they are responsible for, and the backup speaker for the owner listed. Each card has a single owner.

### James

**Backup speaker for:** Mahima

**Primary owner of these Trello cards:**
- [North Campus building destinations](https://trello.com/c/uRJx7raP)
- [BBB and EECS Graph Construction (indoor and outdoor)](https://trello.com/c/7p0llk7j)
- [Trip exclusions](https://trello.com/c/wRp6CJ0G)

### Mahima

**Backup speaker for:** James

**Primary owner of these Trello cards:**
- [Packaging & versioning](https://trello.com/c/wrqDacD0)
- [Outdoor GPS tracking & deviation](https://trello.com/c/tlZs0Xm4)

### Jason

**Backup speaker for:** William

**Primary owner of these Trello cards:**
- [Weather context](https://trello.com/c/c7VGhxfk)
- [Provider integration & evaluation](https://trello.com/c/p4zAGNal)
- [Natural-language preferences & lifetime](https://trello.com/c/IkGnLU7s)

### William

**Backup speaker for:** Jason

**Primary owner of these Trello cards:**
- [Leg switching & static indoor guidance](https://trello.com/c/Rru8hi7s)
- [Session persistence and restore](https://trello.com/c/JhbyGUU8)
- [Step-free routing](https://trello.com/c/IqxW0e9A)

## Skeletal Product Code Review (11/17)

Each member is the primary owner of the modules listed under their name and the backup speaker for the owner(s) listed. File paths are relative to the repository root.

### James — Graph building, validation and route search

**Backup speaker for:** Mahima

**Map converter (validation and graph building)**
- `tools/convert/a2b_convert/validate.py`
- `tools/convert/a2b_convert/graph.py`
- `tools/convert/a2b_convert/align.py`
- `tools/convert/a2b_convert/geometry.py`
- `tools/convert/a2b_convert/oracle.py`
- `tools/convert/a2b_convert/__init__.py`
- `tools/convert/a2b_convert/__main__.py`
- `tools/convert/pyproject.toml`
- `tools/convert/environment.yml`
- `tools/basemap/export_buildings.py`
- `tools/gpx/walk_to_gpx.py`
- `app/RouteFinder/sync_map_assets.sh`
- `.github/workflows/map.yml`

**Route search**
- `app/RouteFinder/Sources/RouteFinder/Search.swift`
- `app/RouteFinder/Sources/RouteFinder/Cost.swift`
- `app/RouteFinder/Sources/RouteFinder/Index.swift`
- `app/RouteFinder/Sources/RouteFinder/Overlay.swift`
- `app/RouteFinder/Package.swift`
- `.github/workflows/route.yml`

**Tests and data:** `tools/convert/tests/` (`test_validate.py`, `test_graph.py`, `test_align.py`, `test_outdoor.py`, `test_real_package.py`, `fixtures/`), `CostTests.swift`, `IndexTests.swift`, `CaseTests.swift`, `AcceptanceTests.swift`, `Support.swift`, `golden_path_ids.txt`, the `map/` folder, the bundled `a2b_map.sqlite` and floorplans

### Mahima — Map data, directory, endpoints and map drawing

**Backup speaker for:** James

**Map converter (data loading and package writing)**
- `tools/convert/a2b_convert/load.py`
- `tools/convert/a2b_convert/schema.sql`
- `tools/convert/a2b_convert/write.py`
- `tools/convert/a2b_convert/checksum.py`

**Map store and directory**
- `app/RouteFinder/Sources/MapStore/MapStore.swift`
- `app/RouteFinder/Sources/MapStore/MapGraph.swift`
- `app/RouteFinder/Sources/MapStore/MapDirectory.swift`
- `app/RouteFinder/Sources/MapStore/BundledMap.swift`

**Endpoint resolution and GPS feed**
- `app/RouteFinder/Sources/RouteFinder/EndpointResolver.swift`
- `app/RouteFinder/Sources/RouteFinder/MapCoordinates.swift`
- `app/RouteFinder/Sources/RouteFinder/LocationFeed.swift`

**Screens and map drawing**
- `app/A2B/A2B/HomeAndSearch.swift`
- `app/A2B/A2B/MapCanvas.swift`

**Tests:** `test_write.py`, `test_checksum.py`, `tools/convert/tests/vectors/`, `EndpointResolverTests.swift`, `BuildingResolutionTests.swift`, `MapStoreTests.swift`, `BundledAssetTests.swift`, `SearchSuggestionTests.swift`, `ThinGPSTests.swift`

### Jason — Ranking and route options

**Backup speaker for:** William

**Ranking engine**
- `app/RouteFinder/Sources/RouteFinder/Ranking/Preference.swift`
- `app/RouteFinder/Sources/RouteFinder/Ranking/PreferenceLifetime.swift`
- `app/RouteFinder/Sources/RouteFinder/Ranking/EffectiveWeights.swift`
- `app/RouteFinder/Sources/RouteFinder/Ranking/WeightCalculator.swift`
- `app/RouteFinder/Sources/RouteFinder/Ranking/WeatherContext.swift`
- `app/RouteFinder/Sources/RouteFinder/Ranking/RouteCandidate.swift`
- `app/RouteFinder/Sources/RouteFinder/Ranking/RouteScorer.swift`
- `app/RouteFinder/Sources/RouteFinder/Ranking/RouteRankingEngine.swift`
- `app/RouteFinder/Sources/RouteFinder/Ranking/TradeoffExplainer.swift`

**Route Finder facade, metrics and alternatives**
- `app/RouteFinder/Sources/RouteFinder/RouteFinder.swift`

**Route screen and app root**
- `app/A2B/A2B/RouteScreen.swift`
- `app/A2B/A2B/A2BApp.swift`
- `app/A2B/A2B/Theme.swift`

**Tests:** `Rank1PresetTests.swift`, `RankingTests.swift`, `RouteRankingEngineTests.swift`, `RouteScorerTests.swift`, `TradeoffExplainerTests.swift`

### William — Navigation

**Backup speaker for:** Jason

**Navigation session, arrival and rerouting**
- `app/RouteFinder/Sources/RouteFinder/NavigationSession.swift`
- `app/RouteFinder/Sources/RouteFinder/Route.swift`

**Instructions and alternative selection**
- `app/RouteFinder/Sources/RouteFinder/Instructions.swift`
- `app/RouteFinder/Sources/RouteFinder/Ranking.swift`

**Navigation screen and trip model**
- `app/A2B/A2B/NavigateScreen.swift`
- `app/A2B/A2B/TripModel.swift`

**Tests and app files:** `NavigationSessionTests.swift`, `InstructionTests.swift`, `RouteSessionTests.swift`, `ReroutingTests.swift`, `MainTripScriptTests.swift`, the Xcode project and scheme, `A2B.xcconfig`, `Signing.example.xcconfig`, `Buildings.json`, `MainTrip.gpx`
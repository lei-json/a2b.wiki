# Project Architecture and Features

## Story Map

![A2B Story Map: 39 features in Skeletal, MVP and two stretch-goal bands, across six user stages](https://github.com/lei-json/a2b/blob/master/A2B_Story_Map_Revised%20%281%29.png?raw=true)

This page covers every Story Map feature that runs below the user interface: the campus map, the Route Finder, context-aware ranking, weather, typed preferences and the navigation session. The screens that sit on top of them are described on the [View UI/UX](View_UI_UX) page. Each section says what the feature does, how we built it and why, and links to the code that implements it. All code links are pinned to commit [`5be869f`](https://github.com/lei-json/a2b/tree/5be869fcab486de590e192cacd08f57ad4f4a7f0), so line numbers stay correct as the repository changes.

## Engine Architecture

A2B has its own engine. It is split into three parts that run at different times and in different places.

1. **The map pipeline** runs offline on a team laptop. We trace each floor plan by hand in QGIS. A Python conversion tool checks the tracing, joins floors and buildings into one routable graph, and writes a single read-only SQLite file, the **map package**. The package is committed to the repository and bundled into the app.
2. **The on-device engine** is the Swift package `app/RouteFinder`. It loads the map package when the app starts and does all routing, ranking and trip tracking on the phone. It has two libraries. `MapStore` reads the package, and `RouteFinder` holds everything else. Neither library imports SwiftUI, so the whole engine can be tested with `swift test` without a simulator.
3. **Two network services** are optional. The National Weather Service gives current weather, and our preference proxy (a Cloudflare Worker) asks a language model to turn typed text into a preference. The engine treats both as extras. If either one is slow or unreachable, the user still gets a route.

The app target (`app/A2B`) connects the engine to the screens. `TripModel` is the one object the screens talk to. It holds the current trip, sends user actions to the engine, and feeds it GPS fixes from CoreLocation.

```mermaid
flowchart TD
    subgraph Offline["Offline: map pipeline (Python, team laptop)"]
        QGIS["QGIS tracing<br/>map/gpkg/*.gpkg, OUTDOOR.gpkg,<br/>buildings.csv, floors.csv"]
        V["VCN-1 Validate<br/>validate.py"]
        A["VCN-2 Align<br/>align.py"]
        G["VCN-3 Graph<br/>graph.py"]
        W["VCN-5 Write + checksum<br/>write.py"]
        QGIS --> V --> A --> G --> W
    end

    PKG[("Map package<br/>a2b_map.sqlite + floor plans")]
    W -->|"sync_map_assets.sh"| PKG

    subgraph Engine["On device: RouteFinder Swift package"]
        MS["MapStore<br/>load + verify package"]
        IDX["RouteSearch.build<br/>route index"]
        EP["IOPE-1 Endpoint resolver<br/>search, rooms, buildings, GPS"]
        RS["IOPE-2 A* search<br/>IOPE-A1 step-free, IOPE-A2 exclusions"]
        RR["IOPE-3 Route record<br/>legs, metrics, geometry"]
        INS["IOPE-4 Instructions"]
        RANK["RANK-1..6 Ranking engine<br/>presets, alternatives,<br/>scoring, explanations"]
        WX["WX-1..3 CampusWeather"]
        NLP["NLP-1..5 PreferenceInterpreter"]
        NAV["NAV-1 NavigationSession<br/>NAV-3 GPS, NAV-4 legs,<br/>NAV-6 arrival, IOPE-A3 reroute"]
        LF["LocationFeed<br/>live, replay, simulated"]
    end

    PKG --> MS --> IDX
    IDX --> EP
    IDX --> RS
    EP -->|"origin, destination"| NAV
    NAV -->|"plan / reroute request"| RS
    RS -->|"RoutePath"| RR --> INS
    RS -->|"candidate paths"| RANK
    WX -->|"WeatherContext"| RANK
    NLP -->|"Preference"| RANK
    RANK -->|"ranked options + explanations"| NAV
    RR -->|"Route"| NAV
    LF -->|"LocationFix"| NAV

    subgraph Cloud["Network (optional, fail soft)"]
        NWS["National Weather Service<br/>api.weather.gov"]
        PROXY["Preference proxy<br/>Cloudflare Worker"]
        LLM["LLM provider<br/>OpenRouter / Groq / Cerebras"]
        PROXY --> LLM
    end
    NWS --> WX
    NLP <-->|"text to JSON form"| PROXY

    subgraph App["App target (SwiftUI)"]
        TM["TripModel"]
        SA["NAV-2 SessionArchive<br/>SwiftData"]
        UI["Screens"]
    end
    UI <--> TM
    TM <--> NAV
    TM <--> SA
    CL["CoreLocation GPS"] --> LF
```

Control flows from the top of the diagram down and data flows back up. A trip goes like this. The user picks a start and a destination, and the **endpoint resolver** turns them into points on the graph. The **navigation session** asks the **search** for a baseline route. If the user has set a preference, or the weather is bad, the **ranking engine** also asks the search for alternatives, scores them using the **weather** reading and the **preference**, and returns them in order with an explanation for each. Once the user presses Go, the session takes in GPS fixes. It moves the outdoor steps along, switches between outdoor and indoor legs at building doors, asks the search for a new route when the user walks off the current one, and decides when the trip has arrived. Throughout the trip the app saves the session to SwiftData, so it can be restored if the app is closed.

Five rules hold everywhere in the engine:

- **The map is read-only.** Nothing on the phone ever edits the map package.
- **Routes are immutable.** Once the search has made a route, nothing edits it. To change path, a trip asks for a new route and makes it the active one.
- **Only the search makes routes.** The ranking engine, the session and the language model never invent or edit a route. They only order routes the search made, or ask it for a new one.
- **Fail soft.** Weather, language model and ranking failures each fall back to something that works. The user always gets at least the baseline route.
- **Plain data.** The engine uses flat arrays, structs, enums and `Result` values. It uses Apple's system frameworks and nothing else, with no third-party packages.

---

## Campus Map (VCN, CX)

### Floor tracing and graph construction (VCN-1, VCN-2, VCN-3)

No usable indoor map of North Campus exists, so we made one. Each floor's PNG floor plan is georeferenced in QGIS, and we trace on top of it. Each hallway is drawn as a line down its middle. Each room is a point placed on the hallway outside its main door. Stairs, elevators, building-to-building connectors and exterior entrances are points tagged with what they are and which floors they join. Every hallway also records who may use it (public, private or service) and whether it is step-free. Each floor is its own GeoPackage file in [`map/gpkg/`](https://github.com/lei-json/a2b/tree/5be869fcab486de590e192cacd08f57ad4f4a7f0/map/gpkg). Git cannot merge these binary files, so only one person traces a given floor at a time. Two helper scripts set up the QGIS project and new floor files: [`tools/qgis/project.py`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/qgis/project.py) and [`new_floor.py`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/qgis/new_floor.py). They save the tracer from setting dozens of form defaults by hand.

The conversion tool, [`tools/convert/a2b_convert`](https://github.com/lei-json/a2b/tree/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert), turns those files into a graph in three stages. The [stage runner](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/__init__.py#L16) stops after the first stage that finds a problem.

**Validation (VCN-1).** [`validate.py`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/validate.py#L561) checks every traced feature against 24 numbered rejection rules. For example: a value must come from the allowed list, a point must sit on a hallway, a stair must join floors that exist, and an outdoor path must end exactly on an entrance. It reports every problem at once, so a tracer can fix them all in one pass. A tracer runs `python -m a2b_convert validate` before asking for review.

**Alignment (VCN-2).** Connected buildings number their floors differently. For example, Dow floor 2 is the same physical level as GGBL floor 1. [`align.py`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/align.py#L71) gives every floor a shared **level** from [`map/floors.csv`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/map/floors.csv) and keeps each building's own label. Routing then uses the level, and directions use the label people see on the wall. It also [pairs the two sides of each doorway](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/align.py#L32) between buildings and rejects a pair whose sides are more than 1 m apart.

**Graph derivation (VCN-3).** [`graph.py`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/graph.py#L658) cuts hallway lines wherever they meet or a point attaches to them. It merges cut ends that lie within 1 cm of each other into nodes. Every room, landing, connector and entrance gets its own node, joined to the hallway by a zero-length edge. A route can therefore end at a room but never pass through one, and every stair or door a route uses adds its fixed cost. Node and edge IDs are [assigned by sorting on content](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/graph.py#L560), not on the order the files were read. The same map therefore always gives the same package, byte for byte. CI builds the package twice and compares the checksums to prove this. A final [connectivity check](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/graph.py#L582) rejects any public room that can't reach every other one, and [the one-way check](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/graph.py#L597) does the same for exit-only doors.

The design of the converter, its 24 rules and the bugs found while building it are documented in [`tools/convert/README.md`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/README.md).

### MVP floors (VCN-A1)

The MVP map covers six floors in four buildings: Dow 1&ndash;2, GGBL 1&ndash;2, BBB 1 and EECS 1. BBB 1 joins Dow 1 through a doorway. EECS's indoor connectors land on floors we did not trace, so the converter leaves them out with a warning, and EECS 1 is reached through its entrances and the outdoor network. The remaining floors are kept, half-traced, in [`map/gpkg/untraced/`](https://github.com/lei-json/a2b/tree/5be869fcab486de590e192cacd08f57ad4f4a7f0/map/gpkg/untraced), which the converter does not read, so an unfinished floor can never break the build.

### Outdoor walkway network (CX-1)

Outdoor paths come from OpenStreetMap footways. We imported them with QGIS's QuickOSM plugin, then cleaned them up and checked them on foot. They are stored in `map/gpkg/OUTDOOR.gpkg`. The converter runs the same graph algorithm on them as on an indoor floor, with two differences ([outdoor network design](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/README.md#51-the-outdoor-network-cx-1)). First, two outdoor paths join only where both have a vertex, because a crossing without one may be a bridge over an underpass. Second, an outdoor path that ends on a traced entrance [is merged into that entrance's node](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/graph.py#L501), which joins the indoor and outdoor graphs. Each outdoor edge records whether it is covered, and the ranking engine uses that to count outdoor exposure.

### North Campus building destinations (CX-A2)

Many students want to go to a building rather than a room, and most North Campus buildings have no indoor map. Every building in [`map/buildings.csv`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/map/buildings.csv) is therefore a destination. A building we did not trace is reached at a destination pin on the outdoor network, and a traced building is reached at the best entrance. The converter [writes a row for every building](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/write.py#L94), with its footprint, centre and destination node. It also [writes every name and nickname](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/write.py#L76) that search should accept.

### Directory and map package (VCN-4, VCN-5)

The converter writes a [room directory](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/write.py#L40) in which "GGBL 1571", "1571 GGBL" and "G.G. Brown 1571" all lead to the same room. [`write.py`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/write.py#L144) writes all the tables in one transaction against the fixed [`schema.sql`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/schema.sql). It then records a manifest with the schema version, build number, source commit and a [`checksum_v1`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/checksum.py) taken over the raw stored values. The new package [replaces the previous build](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/__init__.py#L41) only after every check passes, so a failed build never leaves a broken package behind. [`sync_map_assets.sh`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/sync_map_assets.sh) copies the package and floor plans into the Swift package's resources. A test fails if the bundled copy no longer matches a fresh build.

On the phone, [`MapStore.loadPackage`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/MapStore/MapStore.swift#L18) opens the package read-only with SQLite and refuses one with a newer schema. It [recomputes the checksum in Swift](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/MapStore/MapStore.swift#L146) and compares it with the manifest. It reads every required column strictly, so a NULL never quietly becomes 0. The result is an immutable [`MapGraph`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/MapStore/MapGraph.swift#L3) of nodes, edges, floors and landings, plus a [`MapDirectory`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/MapStore/MapDirectory.swift#L1) of buildings, rooms and aliases. A corrupted or newer package gets a typed error and an error screen, not a crash.

---

## Route Finder (IOPE)

The Route Finder answers "how do I get from here to there?" The full design is in [`app/RouteFinder/README.md`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/README.md).

### Route index

When the app starts, [`RouteIndex.build`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Index.swift#L71) turns the map graph into flat arrays. Each node gets a slot, and each public edge gets two **half-edges**, one per direction, with that direction's cost in whole milliseconds. Integer costs make every search exactly repeatable, and a fixed tie-break means two equally short paths always resolve the same way. The [cost table](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Cost.swift#L33) walks indoors at 1.3 m/s and outdoors at 1.4 m/s. Fixed costs are added for doors (10 s for an entrance, 2.5 s for a connector), for elevators (40 s to wait, plus 2.5 s per half-level) and for stairs (5 s to enter, plus 7.5 s per half-level going up or 5.5 s going down). Private and service corridors are left out of the index entirely, so no route can use them. The index is built once and never changed. Each search gets its own small `Trip` object, so nothing one request does can affect the next.

### Endpoint resolution and search suggestions (IOPE-1)

[`EndpointResolver`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/EndpointResolver.swift#L74) turns what the user typed or tapped into a point on the graph. [`suggestions(for:)`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/EndpointResolver.swift#L165) matches room numbers, aliases and building names by prefix as the user types. Typed text is normalized by [`aliasKey`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/EndpointResolver.swift#L360), which lowercases it and drops spaces, dots, hyphens and the word "room", so "GGBL 1571", "ggbl-1571" and "Room GGBL 1571" all give the same key. A [room](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/EndpointResolver.swift#L225) resolves to its node. A [building](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/EndpointResolver.swift#L246) resolves to the reachable marked entrance that is the shortest walk from the start, taking the step-free setting into account. That entrance is kept through alternatives and reroutes unless the user reports it blocked. A [GPS fix](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/EndpointResolver.swift#L287) snaps to the nearest outdoor path, and a fix less accurate than 20 m is refused, because a start in the wrong place is worse than asking. Ambiguous or unknown input returns a typed reason such as "already there" or "not on the map". The resolver never guesses silently.

### Route search (IOPE-2)

The search is a single [A\* implementation](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Search.swift#L132) over the index, with a hand-written binary heap. Its heuristic is the straight-line distance at the fastest walking speed, rounded down, which never overestimates. Every rule about where a route may go is a [`Filter`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Search.swift#L5) on edges, and every rule about how much a route costs is a [`CostProfile`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Cost.swift#L73). Baseline routes, reroutes and ranking alternatives therefore all use the same search with different settings. A GPS start or end that falls in the middle of an edge gets a temporary node from a per-request [overlay](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Overlay.swift#L53), so the shared index is never modified. When no path exists, the search [runs again with constraints dropped](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/RouteFinder.swift#L291) to work out why, and returns a specific failure such as "no step-free route" instead of a generic error. Each path gets a [`path_id`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/RouteFinder.swift#L575) fingerprint of its edges, which ranking uses to recognise duplicate routes.

We test the search against an independent Python [oracle](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/a2b_convert/oracle.py), which computes the expected cost between every pair of public nodes with its own cost function. The Swift tests check that A\* returns exactly that cost for every pair: about 374,000 searches on the first two floors, and more on the MVP map.

### Route record and metrics (IOPE-3)

A [`Route`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Route.swift#L32) is the immutable record the rest of the app refers to. [`makeRoute`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Route.swift#L86) splits the path into [legs](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Route.swift#L5) by mode (indoor or outdoor) and by floor. Together the legs cover every half-edge and every instruction exactly once, in order, and the floor-plan view and the session both read the route leg by leg. It also builds drawable geometry in map metres and [`RouteMetrics`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/RouteFinder.swift#L111): walking time, distance, outdoor time, floor changes, stairs, elevator rides and connectors used. Ranking compares routes on these metrics, and the explanations quote them.

### Turn-by-turn instructions (IOPE-4)

[`instructions(in:destination:)`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Instructions.swift#L30) turns a path into plain-language steps. A trip begins with a start step and ends with an arrival step that names the room. A turn is found by comparing the bearing of the last segment of the incoming hallway with the bearing of the first segment of the outgoing one. That way a curved hallway is not mistaken for a turn, and a turn is only announced at a real junction. Stairs, elevators, doors and connectors each get their own step. A connector crossing announces the new building and its floor label, for example "Take the connector into GGBL. You are now on GGBL floor 1, the same level as Dow 2." Steps shorter than 5 m merge into the next one, and distances round to 5 m. Each step records the edges it covers, its walking time, its floor, and the [nearest room number](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Instructions.swift#L219), which the indoor screen shows as a landmark.

### Step-free routing (IOPE-A1)

The map records what each path physically requires, separately from who may use it. Step-free routing is a hard rule. When it is on, the search [filter drops every edge](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Search.swift#L14) that is not step-free, so a step-free route can never contain a stair. If no step-free route exists, the user is told so, and the search never quietly falls back to one with stairs. The same filter applies to every alternative and every reroute, because they all go through the same search.

### Trip exclusions and rerouting (IOPE-A2, IOPE-A3)

During a trip the user can report that an elevator is out of service or a passage is closed. [`reportUnavailable`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L494) [converts the report into excluded edges](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/RouteFinder.swift#L464) and adds them to the session's constraints. They stay excluded for the rest of the trip. Every reroute (walking off the route, "reroute from here", a blocked passage or a different door) goes through one path: the current position, the session's original destination, its constraints, and the search settings of the option the user picked, sent to [`RouteSearch.reroute`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/RouteFinder.swift#L219). A successful reroute is installed straight away. The old route stays in the session's history, and the app shows how much time it added. Automatic reroutes are rate-limited and wait after a failure, so a jittery GPS signal can't flood the search. The operations and their outcomes are listed in [the RouteFinder README, section 12](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/README.md#12-rerouting-and-trip-exclusions-iope-a2-iope-a3).

---

## Context-Aware Route Selection (RANK, WX, NLP)

This is the project's novel feature. The shortest route is rarely the whole answer on campus. In January, a route that is two minutes longer but stays inside through connected buildings is often the better one. Ranking finds such alternatives, ranks them for the user's preference and the current weather, and explains each trade-off in numbers.

### Preset model (RANK-1)

A [`Preference`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/Preference.swift#L32) has a [preset](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/Preference.swift#L4) (Fastest, Balanced or Stay Indoors) and optional modifiers: an outdoor tolerance, "fewer floor changes", and a maximum number of extra minutes. [`EffectiveWeights`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/WeightCalculator.swift#L4) maps these to numeric weights using a published table. Balanced weights outdoor time &times;1, Stay Indoors weights it &times;4, a low outdoor tolerance doubles the outdoor weight, and "fewer floor changes" triples the floor-change weight. Fastest with no modifiers means the baseline route alone, and it also stops the weather from adding alternatives. A preference also has a [lifetime](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/PreferenceLifetime.swift#L10): this trip, today (until local midnight), or until changed. A fourth preset, Avoid Bus, belongs to the bus stretch goal and behaves like Balanced until that goal is built.

### Alternative generation (RANK-2)

With no preference and no weather trigger, the user sees the baseline route only. Otherwise the [ranking engine](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/RouteRankingEngine.swift#L253) asks [`alternativeRoutes`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/RouteFinder.swift#L245) for routes with deliberately different trade-offs, each produced by the same A\* with a different cost profile:

- **all-indoor**, which excludes outdoor edges;
- **mostly-outdoor**, which makes corridors in buildings other than the start and end cost four times as much and adds 60 s to each connector;
- **exclude-stairs**, when it applies;
- up to three **penalty rounds**, each making the edges of earlier routes cost more, so the search finds a genuinely different path.

The search builds and checks every candidate under the trip's own constraints, so an alternative can never break the step-free rule or use an excluded elevator. [`distinctAlternatives`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking.swift#L4) then drops candidates slower than 1.5 &times; the baseline + 5 minutes, and candidates that share more than 80% of their length with a route already kept. A candidate can still be kept despite the overlap if its outdoor time or floor-change count differs enough to matter.

### Scoring, pruning and fallback (RANK-3, RANK-4, RANK-6)

Each candidate is [scored in "felt seconds"](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/RouteScorer.swift#L18), where lower is better:

> score = walking time + outdoor time &times; outdoor weight &times; (1 + 2 &times; weather discomfort) + floor changes &times; floor weight + stair floors &times; stair weight

Because of the weather term, the penalty for time spent outside can triple in heavy rain or bitter cold. Before ranking, [`isClearlyInferior`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/RouteScorer.swift#L44) drops any route that another route beats or ties on time, outdoor time and floor changes, while being strictly better on at least one. Such a route is never worth offering. The whole pipeline of search, filtering, scoring and pruning runs inside a [1.5-second budget](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/RouteRankingEngine.swift#L212). If time runs out, the task is cancelled, or anything fails, the engine returns the baseline alone with a status saying why. The baseline is already on screen before ranking starts, so the user can press Go at any time.

### Trade-off explanations (RANK-5)

Each option carries a [one-line explanation](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/TradeoffExplainer.swift#L51) built from fixed templates and the route metrics, compared with the fastest option. Examples are "+2 min, all indoors", "about the same time, 3 min less outside" and "+1 floor change". When the weather triggered the alternatives, the explanation starts with the strongest discomfort factor, such as "Rain now:" or "Cold today:". The explanations never use free text or a language model. Every number can be traced back to the metrics, and an explanation can't contradict the route it describes.

### Weather context (WX-1, WX-2, WX-3)

[`CampusWeather`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/CampusWeather.swift#L66) is an actor that fetches the [latest observation](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/NationalWeatherService.swift#L6) from the National Weather Service station at Ann Arbor airport (KARB). It needs no API key and no paid developer account. The actor caches a reading for 15 minutes and shares one request between callers that ask at the same time. Each request gives up after 3 seconds. The observation becomes a [discomfort score](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/CampusWeather.swift#L117) between 0 and 1. It adds up cold (below 10 &deg;C feels-like) or heat (above 27 &deg;C), precipitation (0.3 for light rain, up to 0.8 for heavy or mixed precipitation) and wind (above 8 m/s). A missing, stale or failed reading counts as discomfort 0. Weather can therefore make the outdoor term of the score larger, but bad data can never make it smaller. With no preference set, a fresh reading with discomfort of 0.5 or more is enough to generate alternatives, scored with Balanced weights. The `--rain` launch argument replaces the reading with moderate rain for demos.

### Typed preferences (NLP-1 to NLP-5)

The user can type a request such as "I don't want to freeze today" instead of tapping a preset. [`PreferenceInterpreter`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/PreferenceInterpreter.swift#L44) sends the text (trimmed to 200 characters) and the current preference to our proxy. It never sends the location, the destination or any identity. The language model has one job: fill in a fixed form defined in [`preference-contract.json`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Resources/preference-contract.json), with a preset, three modifiers and an `off_topic` flag. The app and the proxy share this one file, so the two sides can't disagree about the form. The app [checks every reply](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/Ranking/PreferenceInterpreter.swift#L100). Unknown values are dropped, minutes are limited to 0&ndash;15, and an off-topic reply changes nothing. A reply that names only a modifier ("I'm fine with stairs") updates the current preference instead of replacing it. The model never sees the map and never picks a route. Its only output is a `Preference`, which goes through the same RANK-1 table as a tapped preset.

The [proxy](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/preference-proxy/worker.mjs#L171) is a Cloudflare Worker. Its job is to keep provider API keys out of the app. It requests strict JSON-schema output, rejects any reply that is not a JSON object and tries again with another provider (up to four attempts), and [spreads requests across a weighted pool](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/preference-proxy/worker.mjs#L50) of providers (OpenRouter by default, with Groq and Cerebras as fallbacks). A [Durable Object](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/preference-proxy/worker.mjs#L219) remembers which provider is rate-limited and backs off from it, waiting 30 seconds at first and longer after each failure. If the proxy is unreachable, slow or returns something invalid, the app keeps the previous preference and the preset buttons still work. To evaluate providers (NLP-5), [`PreferenceEvaluationTests`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Tests/RouteFinderTests/PreferenceEvaluationTests.swift) sends a fixed, labeled set of [preference requests](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Tests/RouteFinderTests/Fixtures/preference-requests.json) to a deployed proxy and reports how many replies match the expected preference.

---

## Navigation Session (NAV)

### Session lifecycle (NAV-1)

A trip is a [`NavigationSession`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L8), a value type that owns everything about the trip from planning to arrival. That includes the destination, constraints, exclusions, ranked options, the active route, the route history and the current step. It moves through eight [states](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L9): planned, started, tracking, deviated, rerouting, paused, arrived and ended. Every operation checks that its transition is allowed and logs an event with the old state, the new state and the trigger. An invalid call throws and changes nothing. [`planTrip`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L226) goes from a request to a session with ranked options in one call. [`advanceStep`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L387) moves indoor guidance forward one tap at a time. Because the session is a plain value with no clock or GPS inside it, every transition can be tested by passing in the time and the fixes.

### Session persistence (NAV-2)

Students close apps mid-walk. While a trip is under way, the app saves a [checkpoint](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L1012) of the session to SwiftData through [`SessionArchive`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/SessionArchive.swift#L167). It saves on every state change and [at a regular interval](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L565) during guidance. When the app is reopened, it [restores the unfinished trip](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L637), provided the trip is recent and was planned on the same map package version. A route from an older map could point at edges that no longer exist, so such a trip is discarded. Finished trips are kept with their event logs.

### Outdoor GPS tracking and deviation (NAV-3)

[`LocationFeed`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/LocationFeed.swift#L34) wraps CoreLocation as an `AsyncStream` of fixes in map metres. It can also replay a recorded walk or simulate one along a route, which is how we test guidance without walking. The `--log-walk` launch argument records real walks, and [`walk_to_gpx.py`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/gpx/walk_to_gpx.py) turns a recording into a GPX file for the Simulator. Every fix goes through one entry point, [`session.receive`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L591). On an outdoor leg it moves the steps forward as the user walks and snaps the fix to the outdoor network. It counts the user as off-route only when the snapped point is farther from the leg than both 15 m and the fix's own error radius, continuously for 10 seconds. It then requests one reroute from the current position. Stale fixes and gaps in the stream reset that timer, so a single bad reading can't trigger a reroute.

### Switching between outdoor and indoor legs (NAV-4)

GPS is unreliable indoors, so indoor legs use the floor plan and tap-to-advance steps. The session [switches to the indoor leg](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L654) when a fix within 18 m of the route's door shows the user is inside the building, has stopped at the door, or is within 8 m of it. A fix that is not very accurate near the door also counts, because GPS accuracy drops as you go inside. It ignores the door if the user is clearly heading for a different one. It [switches back outdoors](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L678) when accurate fixes put the user outside the building near the route's exit, or more than 10 m outside it for 10 seconds. "I'm inside" and "I'm outside" buttons ([`goInside` / `goOutside`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L539)) let the user override it at any time.

### Arrival rules (NAV-6)

How a trip arrives depends on the destination type. For an outdoor destination, it [arrives automatically](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L777) when valid GPS fixes stay within 15 m of the destination for 5 continuous seconds. For an indoor room, the user confirms with "I've arrived". Manual confirmation works for either type. A caller can't fake arrival by sending an arrival event directly. If arrival was confirmed by mistake, [`undoArrival`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Sources/RouteFinder/NavigationSession.swift#L817) returns to the last step. An outdoor destination re-arms only after GPS has left the 15 m radius, so the user isn't immediately arrived again.

---

## How It's Tested

Each layer has its own tests, and CI runs them. The converter has a pytest suite in [`tools/convert/tests`](https://github.com/lei-json/a2b/tree/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/convert/tests) that includes a deliberately broken map file for each rejection rule. The [`map` workflow](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/.github/workflows/map.yml) builds the package twice on every map change and checks that the checksums match. The Swift package has Swift Testing suites in [`app/RouteFinder/Tests`](https://github.com/lei-json/a2b/tree/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/RouteFinder/Tests/RouteFinderTests). They cover the all-pairs oracle check, every preset and modifier combination, ranking fallback under injected faults, weather parsing, the proxy contract, every session transition, rerouting, and replayed GPS walks. The [`route` workflow](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/.github/workflows/route.yml) runs these suites on a macOS runner for every pull request to `master`. The proxy has its own Node tests, [`proxy.test.mjs`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/tools/preference-proxy/proxy.test.mjs).

## Not Implemented

The stretch goals on the Story Map were not started:

- **Stretch Goal 1, bus trips from anywhere:** CX-A1 (off-network walking leg with MapKit), TR-1 to TR-4 (transit feed, stop linking and reliability), MM-1 to MM-5 (transit trip candidates and walk vs. bus comparison) and NAV-5 (bus ride tracking).
- **Stretch Goal 2, indoor positioning:** PDR-1 to PDR-4 (sensor logging, step, heading and level-change estimation), LOC-1 to LOC-5 (map-constrained tracking, position evidence and starting-position estimate), LOC-A1 (indoor deviation detection) and LOC-A2 (automatic indoor arrival).

The engine leaves room for both. The graph schema already has a `stop` node kind. The Avoid Bus preset and its bus penalty are in the weight table. The session already has an indoor-confidence path that the planned LOC-A2 signal would feed.

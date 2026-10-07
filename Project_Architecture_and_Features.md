# Project Architecture and Features

## 1. The Elevator Pitch

A2B is an AI-powered campus navigation system that combines an offline, trusted indoor/outdoor map with route planning, pedestrian positioning, transit, weather, and natural-language preferences. The core navigation pathfinder operates on a versioned campus graph and produces an immutable canonical route, while optional components such as positioning, ranking, language interpretation, transit, and weather can enhance the experience without changing the underlying map or authoritative trip state. Indoor maps are created offline from traced floorplans and validated before they are packaged for the iOS application. The architecture is designed so that the base navigation experience continues to function when optional services, positioning inputs, or network connectivity are unavailable.

---

## 2. The Technical Plan

### 2.1 Major Components

The system is divided into an offline map-building pipeline and an on-device navigation application.

**Offline map-building pipeline**

1. **Floorplan tracing / QGIS**
   - Floorplans are manually traced into geometry representing rooms, corridors, doors, stairs, elevators, entrances, and other navigable features.
   - The traced geometry is converted into a graph representation.
2. **Map validator and graph builder**
   - Validates geometry, connectivity, floor labels, door types, connectors, and required metadata.
   - Rejects invalid floors or map packages before they can be used by the application.
3. **Versioned map package**
   - Stores the authoritative indoor/outdoor network, metadata, and version information.
   - The package is immutable once loaded by a running navigation session.

**iOS application**

1. **Virtual Campus Network (VCN)**
   - Provides the navigable graph and map geometry to the application.
   - Separates indoor and outdoor network layers while allowing them to be connected through valid entrances/connectors.
2. **Indoor/Outdoor Path Engine (IOPE)**
   - Computes the canonical baseline route over the trusted network.
   - Uses the same pathfinder for ordinary walking routes and walking segments inside multimodal routes.
3. **Destination and origin resolution**
   - Converts user-entered destinations, rooms, buildings, map taps, and current position into graph locations.
   - Supports rooms with multiple valid doors and selects the appropriate door using the defined best-door rules.
4. **Canonical route record**
   - Stores the authoritative route independently from presentation or ranking.
   - Route IDs are deterministic, and the route itself is immutable after creation.
5. **Pedestrian dead reckoning / localization**
   - Uses phone sensors, step detection, heading, map constraints, and landmarks to estimate the user's position indoors.
   - Competing position hypotheses are kept separate rather than averaged together.
6. **Navigation state**
   - Separates the active trip/navigation state from the underlying map and route.
   - Handles arrival, cancellation, floor changes, and transitions between indoor and outdoor positioning.
7. **Optional context services**
   - Weather, natural-language preference interpretation, route ranking, and transit are downstream services.
   - The campus-scale outdoor network is **not** a context service: when implemented, it is part of the VCN/map package because it is graph structure.
   - Optional services may observe, rank, compare, or annotate routes but do not modify the authoritative map or trip objects.

### 2.2 Architecture

```text
                  OFFLINE BUILD PIPELINE
┌───────────────────────────────────────────────────────────┐
│ Floorplan PNGs / Campus Data                              │
│          │                                                │
│          ▼                                                │
│ QGIS Tracing / Geometry                                   │
│          │                                                │
│          ▼                                                │
│ Graph Builder + Map Validator                             │
│          │                                                │
│          ▼                                                │
│ Versioned Map Package                                     │
└────────────────────────┬──────────────────────────────────┘
                         │
                         ▼
                 ┌─────────────────────────┐
                 │          iOS App         │
                 ├─────────────────────────┤
                 │ VCN / Map Graph         │
                 │ IOPE Pathfinder         │
                 │ Origin/Destination      │
                 │ Route Candidates        │
                 │ Canonical Route Records │
                 │ Navigation State        │
                 └───────────┬─────────────┘
                          │
             ┌────────────┼─────────────┐
             ▼            ▼             ▼
          PDR /        Context       UI / Map
       Localization    Services      Rendering
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
           Weather      NLP       Transit
                         │
                         ▼
                       SG1/SG2
                    Route Ranking
                    Multimodal
```

### 2.3 Core Data Flow

```text
Destination Request
       │
       ▼
Destination Resolver
       │
       ▼
Graph Location / Candidate Doors
       │
       ▼
Canonical Path Finder
       │
       ▼
Immutable Canonical Route
       │
       ├──────────────► Baseline Navigation
       │
       ├──────────────► Route Ranking
       │
       └──────────────► Multimodal Comparison
                              │
                       Walking + Transit
                       + Waiting + Walking
```

The canonical pathfinder is the source of truth for route geometry and cost. Downstream services can generate alternatives or explanations, but they do not directly edit the canonical route.

### 2.4 Acceptance-Criteria Alignment

The implementation follows the E-J acceptance philosophy rather than relying on a finite collection of hand-authored "golden" routes. Tests should generalize over:

- all currently mapped floors, rooms, entrances, and connectors;
- generated/fuzzed language-service responses;
- generated graph structures and route inputs;
- growing positioning recordings;
- deterministic replay using recorded inputs and seeds.

The following E-J rules are implementation-critical and are therefore repeated here rather than left implicit:

- **Trusted map:** only validated map data is routable; emergency/service entrances and inaccessible edges are excluded from ordinary routing.
- **Baseline route:** walking cost is based on walking distance and floor-change costs; route selection is deterministic.
- **Best door:** a room/building with multiple valid doors is evaluated through all valid candidates and resolved by minimum route cost with deterministic tie-breaking.
- **Lock semantics:** access is evaluated at estimated arrival time at the locked element, using America/New_York local time.
- **Optional components:** NLP, ranking, weather, transit, and similar services never directly edit the map, trip, or an existing canonical route.
- **Offline behavior:** baseline map rendering, route computation, and manual navigation remain available without network access.
- **Natural language:** destination changes are handled by destination search; conflicting preference requests produce at most one clarification; "today" expires at America/New_York midnight and "this trip" expires when the trip ends, is cancelled, or arrival is detected.
- **Positioning:** impossible hypotheses are removed using map constraints; competing hypotheses are not averaged into an unjustified position.
- **Replay:** the same recording, map version, calibration, and seed must reproduce the same laptop replay result within the documented phone-replay tolerance.
- **Campus expansion:** public entrances may connect to the outdoor network; emergency/service entrances do not. Indoor/outdoor transitions are driven by actual doorway transitions rather than repeated proximity to a doorway.
- **Multimodal routing:** walking segments reuse the canonical walking pathfinder; if transit or comparison fails, the baseline walking route remains available.

The core navigation system is offline-first. Optional services can fail or be unavailable without preventing baseline walking navigation.

---

## 3. Alternatives

### 3.1 Campus Map Representation

**Chosen: manually traced QGIS geometry converted into a structured graph.**

This provides explicit control over rooms, doors, corridors, stairs, elevators, entrances, and access restrictions. It also makes the resulting map auditable and suitable for deterministic routing.

**Rejected alternative 1: Fully automated floorplan-to-graph extraction**

Automated computer-vision extraction could reduce manual work, but the available floorplan images may not have sufficient resolution or consistency to reliably recover all navigational semantics, particularly doors, connectors, room boundaries, and special entrances.

**Rejected alternative 2: Raster-only floorplans**

Keeping floorplans as images and navigating directly over the raster would make it difficult to enforce graph-level constraints, reason about connectivity, identify legal transitions, or perform deterministic pathfinding.

**Rejected alternative 3: Rely exclusively on Apple Maps / an external campus map**

External maps are useful for the outdoor basemap but do not provide the detailed indoor graph needed for room-level navigation and custom connector/access semantics.

### 3.2 Routing Architecture

**Chosen: on-device canonical pathfinding over a trusted graph, with deterministic route profiles.**

The authoritative routes are generated locally from the versioned map package. The pathfinder exposes a route-candidate operation that can compute a small, fixed set of deterministic profiles, such as `default`, `stepFree`, and `minimizeOutdoor`. Each profile is a pathfinder-owned cost/constraint variant; ranking only orders the resulting candidates and never performs graph search.

A step-free profile treats stairs as a **hard constraint**, not merely a ranking penalty. Candidate routes are deduplicated by deterministic route ID before ranking.

The authoritative route records are immutable and receive deterministic route IDs.

**Rejected alternative 1: Server-side routing**

A server would introduce network dependence and failure modes into the core navigation experience. It would also make offline navigation harder.

**Rejected alternative 2: Independent routing implementations for each feature**

Having separate routing logic for ordinary walking, transit, preferences, and positioning would create inconsistent route behavior and make acceptance testing harder. Walking portions of multimodal routes therefore reuse the canonical pathfinder.

**Rejected alternative 3: Editable shared route object**

Allowing downstream services to mutate the canonical route would make route identity and reproducibility ambiguous. Ranking and comparison instead operate on route candidates without modifying the authoritative route records.

This architecture also resolves the accessibility/alternative-route problem: a ranking service cannot turn a stairs route into a step-free route after the fact. The pathfinder must produce the step-free candidate.

### 3.3 Indoor Positioning

**Chosen: pedestrian dead reckoning constrained by the map, with an explicit initial anchor, landmarks, and competing hypotheses.**

PDR provides a phone-only baseline that does not require building-specific infrastructure. Because dead reckoning is relative, the system must first establish an absolute starting fix. Indoors, the preferred anchor is a user-confirmed room/door or map tap; when entering from outside, a recent accurate GPS fix at a public entrance may seed the estimate; a sufficiently distinctive landmark can also establish a floor/location when it uniquely identifies the user's position. Until an anchor exists, the positioning state remains unavailable rather than guessing.

Map constraints prevent physically impossible estimates from being accepted.

**Rejected alternative 1: Wi-Fi/BSSID fingerprinting**

Wi-Fi positioning requires collecting and maintaining building-specific radio fingerprints and can change as access points or environments change.

**Rejected alternative 2: BLE beacon infrastructure**

BLE beacons would require deploying and maintaining physical infrastructure throughout campus, creating substantial setup and maintenance costs.

**Rejected alternative 3: Camera/ARKit as the primary positioning system**

Vision-based positioning can provide useful information but is less suitable as the sole indoor positioning method because it depends on camera visibility, environmental appearance, lighting, and user behavior.

### 3.4 Baseline vs. Context-Aware Routing

**Chosen: compute a canonical baseline route first, then apply context-aware ranking downstream.**

This keeps the base route deterministic and makes optional intelligence easier to test and disable.

**Rejected alternative 1: Put every preference directly into graph-search costs**

This would make the authoritative route dependent on optional context and preference interpretation, complicating determinism and making it harder to distinguish baseline navigation from ranking behavior.

**Rejected alternative 2: Let an LLM choose the route directly**

A language model should interpret preferences rather than make unconstrained graph decisions. The pathfinder and ranking system provide deterministic, testable route candidates.

**Rejected alternative 3: Have the ranking engine perform its own graph search**

This would duplicate routing logic and could cause inconsistencies between baseline and context-aware navigation.

### 3.5 Natural-Language Preference Integration

**Chosen: isolated preference interpreter with a strict typed contract.**

Only the typed user request is sent to the language service. The service returns either a valid preference update or an explicit failure/clarification result.

**Rejected alternative 1: Hardcoded natural-language rules inside the navigation engine**

A growing collection of rules would couple language parsing to navigation behavior and make it difficult to expand supported language.

**Rejected alternative 2: Let the language service directly modify navigation state**

This would violate the separation between language interpretation and authoritative navigation state.

**Rejected alternative 3: Embed a long-lived language-service API key in the iOS application**

Long-lived service credentials should not ship inside the client. The language service should be accessed through an appropriate protected service boundary.

---

## 4. Detailed Implementation

### 4.1 Implementation Agent Context

The coding agent should first read Sections 1–3 of this document and treat them as the architectural context for implementation.

The following constraints are authoritative:

- The versioned map package is the source of truth for navigable geometry.
- The pathfinder is the source of truth for baseline route computation.
- Canonical route records are immutable.
- Route IDs are deterministic.
- The reference pathfinder must be independently implemented for validation.
- Walking segments in multimodal routes reuse the same pathfinder.
- Optional components must never directly edit the authoritative map, trip, or canonical route.
- The base navigation experience must work offline.
- Locked doors/connectors and emergency/service entrances must be excluded from ordinary routing.
- Only validated floors reach the map package.
- Indoor positioning must use map constraints and retain competing hypotheses rather than averaging them.
- Sensor recordings and seeds must support deterministic replay.
- Natural-language interpretation must be isolated behind a typed contract.
- No long-lived language-service secret may be embedded in the iOS client.
- "Today" uses America/New_York local midnight semantics.
- "This trip" ends when the trip ends, is cancelled, or arrival is detected.

The implementation should proceed from the core data model and interfaces outward rather than starting with UI.

---

### 4.2 Suggested Repository Structure

```text
A2B/
├── App/
│   ├── A2BApp.swift
│   └── AppState/
├── Map/
│   ├── Models/
│   ├── Loading/
│   ├── Validation/
│   └── Versioning/
├── Routing/
│   ├── Graph/
│   ├── Pathfinder/
│   ├── ReferencePathfinder/
│   ├── DestinationResolution/
│   └── Instructions/
├── Navigation/
│   ├── Trip/
│   ├── Positioning/
│   ├── Landmarks/
│   └── StateMachine/
├── PDR/
│   ├── Sensors/
│   ├── StepDetection/
│   ├── Heading/
│   ├── Replay/
│   └── Recordings/
├── Context/
│   ├── Weather/
│   ├── Preferences/
│   ├── Ranking/
│   └── LanguageService/
├── Transit/
│   ├── API/
│   ├── Models/
│   └── Multimodal/
├── UI/
│   ├── Map/
│   ├── Route/
│   ├── Navigation/
│   └── Preferences/
└── Tests/
    ├── Routing/
    ├── MapValidation/
    ├── PDR/
    ├── NLP/
    ├── Transit/
    └── Integration/
```

---

### 4.3 Map Data Model

The map package should represent the graph explicitly rather than requiring the runtime to infer navigation semantics from rendered geometry.

A conceptual model is:

```text
MapPackage
├── version
├── buildings[]
├── floors[]
├── nodes[]
├── edges[]
├── rooms[]
├── doors[]
├── connectors[]
├── entrances[]
└── metadata
```

A node represents a graph location. An edge represents traversable geometry between nodes.

Conceptual node fields:

```text
Node
- id
- buildingID
- floorID
- x
- y
- type
- metadata
```

Conceptual edge fields:

```text
Edge
- id
- fromNode
- toNode
- geometry
- distance
- accessClass
- bidirectional
- exposure: indoor | outdoor | covered
- floorTransition
- connectorID?
- lockedSchedule?
```

Edges are treated as directed internally even when `bidirectional` is true. This permits exit-only doors and one-way corridors.

Coordinates use a per-building local metric frame, with a campus-wide transform to WGS84 stored in the package for integration with outdoor positioning and map display. Each floor has both an integer `ordinal` for sorting/routing and a display `label` such as `B`, `G`, or `M`.

Relevant node/edge types include:

- corridor/intersection
- room
- door
- entrance
- stair
- elevator
- floor connector
- outdoor walkway

The exact serialization format can be selected during implementation, but the semantics above must remain explicit.

---

### 4.3.1 Package Serialization and Versioning

For the first implementation, use **JSON with an explicit JSON Schema** for the map package. This keeps the offline build pipeline inspectable and makes schema validation straightforward. A binary/database representation can be introduced later if package size becomes a demonstrated problem.

The package must contain:

```text
schemaVersion
mapVersion
costModelVersion
coordinateReferenceMetadata
buildings[]
floors[]
nodes[]
edges[]
rooms[]
doors[]
connectors[]
entrances[]
metadata
```

The active package is immutable during a trip. A package update is accepted only after schema validation, graph validation, and integrity verification.

### 4.4 Access Classes

Access restrictions should be represented directly in the graph.

At minimum, the implementation should distinguish:

```text
public
restricted
emergency
service
locked
```

For the initial product, `restricted`, `emergency`, and `service` access are excluded from ordinary routing unless a future credentialed-routing feature explicitly enables them. Emergency and service entrances must not become ordinary route choices. Locked elements must be evaluated using the estimated arrival time and local America/New_York schedule semantics.

---

### 4.5 Graph Construction

The offline builder should:

1. Import traced QGIS geometry.
2. Normalize coordinate systems.
3. Generate graph nodes and edges.
4. Associate rooms with candidate doors.
5. Create explicit floor connectors.
6. Connect public building entrances to the outdoor network where applicable.
7. Mark emergency/service entrances appropriately.
8. Attach access schedules.
9. Validate connectivity and geometry.
10. Record dropped/invalid floors and their dependent connectors in a build report.
11. Validate the assembled package for required connectivity among public nodes.
12. Emit a versioned map package only if package-level validation succeeds.

A room may have multiple doors. The runtime should retain all valid candidates and allow the route computation to select the best door according to the defined cost and tie-break rules.

---

### 4.6 Map Validation and Fault Injection

The validator should check at least:

- required IDs and references;
- valid floor/building relationships;
- connected geometry;
- legal floor transitions;
- connector endpoints;
- door associations;
- entrance classifications;
- access schedules;
- impossible/self-intersecting or otherwise invalid graph structures where applicable;
- package version/schema compatibility.

Validation occurs in two stages. First, floors are validated independently; an invalid floor is excluded along with connectors whose endpoints depend on it. Second, the remaining package is validated as a whole for required graph connectivity among public nodes. If package-level validation fails, the package is rejected. The build report lists every dropped floor and dependent connector.

Fault-injection tests should deliberately corrupt packages and confirm that invalid data is rejected before it becomes the active navigation map.

Only validated floors in a package that passes package-level checks reach the runtime package.

---

### 4.7 Destination and Origin Resolution

Destination resolution should produce one or more graph candidates rather than directly constructing a route.

Example:

```swift
struct DestinationCandidate {
    let nodeID: NodeID
    let doorID: DoorID?
    let distanceFromDestination: Double
}
```

A destination such as a room may resolve to several candidate doors.

The route engine evaluates those candidates using the canonical route cost and deterministic tie-break rules. For a building destination, all public entrances are candidates. For a room, all valid public room doors are candidates. The selected candidate is the minimum-cost route; ties use the deterministic door/edge tie-break rules.

Origin resolution should support:

- current estimated position;
- map tap;
- known room/door;
- outdoor location;
- explicit graph node.

Map taps should snap to the nearest public navigable edge on the displayed floor within a 10 m maximum snapping distance. Taps outside that threshold are rejected with a user-facing request to tap a hallway or room.

Arrival is recognized only when the tracked position is within 5 m of the destination node, on the correct floor, at tracking confidence, continuously for approximately 3 s.

---

### 4.8 Canonical Pathfinder API

The pathfinder owns graph search and route-candidate generation. A conceptual Swift interface is:

```swift
enum RouteProfile {
    case `default`
    case stepFree
    case minimizeOutdoor
}

protocol RouteFinder {
    func findRoutes(
        from origin: GraphLocation,
        to destination: Destination,
        at departureTime: Date,
        profiles: [RouteProfile]
    ) throws -> [CanonicalRoute]
}
```

`stepFree` is a hard constraint that excludes stair edges. `minimizeOutdoor` changes the pathfinder's deterministic cost model rather than being implemented by the ranking layer. The profile set is intentionally small and explicit so route generation remains testable.

For a normal navigation request, the application can request the default profile. For ranking or accessibility-aware comparison, it requests the required profile set and then deduplicates equivalent route IDs before passing candidates to the ranking layer.

The baseline route cost follows the defined model:

```text
baseRouteCost =
    walkingDistance / walkingSpeed
    + floorChanges * floorChangeCost
```

Additional costs or restrictions must be applied according to the accepted architecture rather than being silently embedded into unrelated components.

The pathfinder must account for:

- inaccessible edges;
- locked doors/connectors;
- legal floor transitions;
- room/building candidate doors;
- deterministic tie-breaking.

For the first implementation, use these explicit baseline parameters unless E-J later overrides them:

| Parameter | Initial value / rule |
|---|---|
| `walkingSpeed` | 1.3 m/s, fixed for deterministic routing |
| Stair floor-change cost | 15 s per floor |
| Elevator floor-change cost | 45 s per trip + 5 s per floor |
| General tie-break | lowest cost → fewest floor changes → lexicographic edge-ID sequence |
| Best-door tie-break | lexicographically smaller `DoorID` after equal route cost |
| Cost comparison | integer milliseconds after canonical conversion |
| Default candidate ordering | ascending total cost, then `routeID` |

These are implementation parameters, not user preferences. If the acceptance document later specifies different values, the acceptance document takes precedence.

---

### 4.9 Lock-Time Semantics

For every scheduled locked element:

1. Estimate arrival at the element.
2. Convert that time to America/New_York.
3. Determine whether the element is accessible at that arrival time.
4. If inaccessible, reject the edge/candidate rather than waiting there.
5. Continue route search.

Because edge availability depends on the arrival time accumulated along the path, the implementation uses time-dependent Dijkstra with earliest-arrival labels. Traversal times are nonnegative and fixed, so the network satisfies the FIFO property required for the search to remain optimal.

Schedules are represented as weekly recurring intervals with optional dated exceptions. Boundary semantics are half-open: `[open, close)`, so arrival at the opening instant is permitted and arrival at the closing instant is not. Calendar evaluation uses America/New_York so daylight-saving transitions are handled consistently.

This must use arrival time at the locked element rather than only the trip's departure time.

---

### 4.10 Canonical Route Data Model

A route should be represented as an immutable record:

```text
CanonicalRoute
- routeID
- mapVersion
- origin
- destination
- departureTime
- totalCost
- totalDistance
- estimatedDuration
- segments[]
- instructions[]
```

Each segment should retain enough information to reconstruct or render the route without re-running an unrelated routing algorithm.

The route ID should be deterministic from the relevant route inputs and map version so that equivalent inputs produce the same route identity. Use a SHA-256 hash of a canonical serialization containing `mapVersion`, `costModelVersion`, the route profile, the origin node, the sorted destination candidate set, and departure time truncated to the minute. Instruction wording is excluded so presentation changes do not create a new route identity.

---

### 4.11 Independent Reference Pathfinder

A separate reference implementation should exist for acceptance testing.

It should independently calculate expected route behavior rather than calling the production pathfinder internally. This prevents a shared implementation bug from causing both the system under test and its oracle to produce the same incorrect result.

Reference-pathfinder tests should cover generated graphs and current mapped coverage.

---

### 4.12 Route Instructions

Instruction generation should consume the canonical route rather than recomputing route geometry.

Instructions should be generated from:

- segment geometry;
- turns;
- floor transitions;
- room/door landmarks;
- elevator/stairwell transitions;
- building entrances.

Connector instructions should identify the destination floor when appropriate.

---

### 4.13 Pedestrian Dead Reckoning

The PDR pipeline should consume:

- accelerometer data;
- gyroscope data;
- magnetometer/heading data;
- `CMAltimeter` relative-altitude data when available;
- timestamps;
- detected steps;
- calibration parameters.

The first implementation should use a map-constrained particle-filter approach. Particles that cross walls or otherwise violate graph constraints are eliminated; surviving hypotheses may be clustered into separate modes so competing location estimates remain distinct rather than being averaged. Step detection uses vertical-acceleration peaks, while stride length is calibrated against known map distances where available. Compass measurements are treated as observations rather than absolute truth and are rejected when they are clearly inconsistent with the inertial estimate or magnetic environment.

The pipeline should produce:

```text
PDRSample
- timestamp
- positionDelta
- heading
- relativeAltitude
- stepCount
- confidence
```

Stride length and compass behavior should be self-calibrated where required.

Suspicious compass readings should be rejected rather than blindly incorporated.

Recordings should retain enough raw or derived information to support deterministic replay.

---

### 4.14 Positioning Model

The localization system should maintain multiple competing hypotheses when appropriate.

**Initial anchoring**

The system does not start PDR from an arbitrary coordinate. It establishes the initial position in this order:

1. user-confirmed room/door or map tap;
2. a recent outdoor GPS fix at a public entrance with sufficiently good horizontal accuracy;
3. a unique landmark match that identifies a location/floor.

If none is available, positioning remains `unavailable` and the UI prompts the user to establish a starting point rather than guessing.

**Floor detection**

`CMAltimeter` relative altitude is the primary additional signal for detecting floor changes. A candidate floor transition should require a sustained altitude change near a known stair/elevator connector; the implementation may use a threshold around one floor of elevation and a short persistence window, with exact calibration validated against recordings. If a device has no usable barometer, connector/landmark evidence is used instead.

Conceptually:

```text
PositionHypothesis
- position
- floor
- heading
- confidence
- history
```

The map acts as a constraint system. Walls, inaccessible areas, and invalid floor transitions eliminate impossible hypotheses.

The system should not simply average competing hypotheses into a single position.

Landmarks should be used to improve confidence and floor/building transitions, including:

- stairs;
- elevators;
- entrances;
- significant turns;
- known corridor landmarks.

---

### 4.15 Positioning Gate

Navigation should distinguish between:

1. **Position unavailable / low confidence**
2. **Position sufficiently confident to begin guidance**
3. **Position confidently tracking the route**

The UI should degrade gracefully rather than presenting an unjustified precise position.

For the first implementation, the positioning confidence contract is:

- `unavailable`: confidence below 0.3;
- `guidance-ready`: confidence at or above 0.6;
- `tracking`: confidence at or above 0.8 and a 95% position radius of no more than 6 m.

These thresholds are acceptance parameters, not UI styling choices.

---

### 4.16 Deterministic PDR Replay

A recording plus the same random seed should produce the same laptop replay result.

Phone replay can allow a defined tolerance because sensor hardware and operating-system behavior can introduce small differences.

The replay harness should record:

```text
ReplayInput
- recordingID
- mapVersion
- seed
- calibrationVersion
- sensorData
- relativeAltitudeData
```

and produce:

```text
ReplayResult
- estimatedTrajectory
- landmarkEvents
- floorTransitions
- confidenceHistory
- finalPosition
```

---

### 4.17 Trip and Navigation State

The implementation should separate:

```text
Map State
Trip State
Navigation State
Position State
Route State
```

The trip lifecycle should explicitly represent:

```text
planned
active
arrived
cancelled
```

The trip also maintains an append-only route history:

```text
routeHistory: [RouteID]
activeRouteID: RouteID
```

A reroute is always a **new canonical route**. The previous route record is never edited. When the user's tracking-confidence position remains more than 8 m from the active route for at least 5 s, or is on a different floor from the current route segment, the navigation state may request a reroute. Rerouting is suppressed while positioning is below `tracking` confidence.

"This trip" preference semantics expire when the trip ends, is cancelled, or arrival is detected.

The map itself must remain immutable throughout a trip.

---

### 4.18 Service Interfaces

Major components should communicate through typed interfaces.

```swift
protocol MapProvider {
    func currentMap() throws -> MapPackage
}

protocol DestinationResolver {
    func resolve(_ request: DestinationRequest) throws -> [DestinationCandidate]
}

protocol RouteFinder {
    func findRoutes(
        from origin: GraphLocation,
        to destination: Destination,
        at departureTime: Date,
        profiles: [RouteProfile]
    ) throws -> [CanonicalRoute]
}

protocol PositionProvider {
    func currentPosition() -> PositionEstimate?
}

protocol RouteRanker {
    func rank(
        routes: [CanonicalRoute],
        context: RouteContext
    ) -> [RankedRoute]
}

protocol PreferenceInterpreter {
    func interpret(
        request: PreferenceRequest
    ) async throws -> PreferenceResult
}
```

The interfaces allow optional components to be disabled without changing the baseline routing architecture.

---

### 4.19 Weather Service

Weather should be treated as contextual input to ranking rather than a replacement for navigation.

The first implementation should use WeatherKit through the campus coordinate stored in map/package metadata. The request uses that fixed campus coordinate rather than the user's live location. Results should be cached for a short period (initial target: 15 minutes); data older than the freshness threshold should be treated as unavailable rather than silently presented as current.

A weather failure should not prevent walking navigation.

---

### 4.20 Natural-Language Preference Service

The language service contract should return a typed result such as:

```text
PreferenceResult
- status
- preference?
- clarificationQuestion?
- failureReason?
```

Possible statuses:

```text
success
clarificationRequired
ignored
failure
```

For the initial preference schema, support a deliberately small set:

```text
avoidStairs
preferElevator
minimizeOutdoor
avoidCrowds (stub until a crowd-data source exists)
scope: today | thisTrip | always
```

`ignored` represents a valid request with no actionable preference, such as small talk.

The iOS client does not hold a long-lived language-service secret. A thin server-side proxy owns the provider credential, validates the typed request/response schema, applies rate limits, and returns only the typed result to the client. The proxy is not a routing server: graph search and canonical route generation remain on-device.

Required behavior includes:

- every response is either a valid preference or an explicit failure/result;
- destination-change requests are redirected to destination search;
- unknown fields are discarded;
- conflicting requests produce exactly one clarifying question;
- an unclear clarification response does not change preferences or routes and does not trigger another clarification;
- "today" expires at local midnight in America/New_York;
- "this trip" expires at trip completion, cancellation, or detected arrival;
- a slow language service must not block navigation;
- the initial service timeout is 3 s; after timeout the preference remains unchanged and the request returns an explicit failure.

Only the typed request should be sent to the language service. No long-lived secret should be embedded in the iOS client. The proxy is an implementation dependency owned by the language-service integration rather than by the pathfinder.

---

### 4.21 Route Ranking

Ranking should consume canonical route candidates and contextual information such as:

- user preferences;
- weather;
- time;
- accessibility requirements;
- other accepted contextual inputs.

The first implementation should use a weighted score over normalized route features such as duration, outdoor exposure, and floor changes. Preference weights determine ordering, while hard constraints such as step-free travel are enforced by the pathfinder before ranking. The ranking layer must not perform graph search and must not modify canonical route records.

If ranking is unavailable, the application should use the deterministic default ordering: ascending route cost, then route ID.

Ranking explanations should identify the strongest contributing route features rather than pretending that the language model itself performed the authoritative route search.

---

### 4.22 Campus-Scale Outdoor Network

For the campus-scale stretch goal, the outdoor network is part of the VCN/map package:

1. Build an outdoor walkway network.
2. Identify valid public building entrances.
3. Connect public entrances to outdoor walkways.
4. Exclude emergency/service entrances.
5. Preserve indoor graph structure.
6. Support routing over the combined layered network.

This remains a stretch-goal implementation, but its architecture is defined now so the outdoor graph does not later have to be bolted on as a separate context service.

The layered implementation should produce the same route cost as an equivalent single-network representation.

When a user crosses a building doorway:

```text
Outdoor → Indoor
Indoor → Outdoor
```

the positioning system should switch modes. Standing near a doorway should not cause repeated mode flipping. The initial hysteresis target is to require the estimated position to pass roughly 3 m beyond the doorway and remain there for about 2 s before switching modes.

---

### 4.23 Transit API Contract

The transit integration should remain provisional until the exact feed format is confirmed.

Conceptually:

```text
TransitProvider
    ↓
TransitResponse
    ├── routes
    ├── stops
    ├── vehiclePositions
    └── arrivalEstimates
```

Invalid responses should be rejected.

Transit stops should connect to the walking network without modifying the stored map package.

Stale or silent vehicle data should be flagged. The initial stale threshold is 90 s without a vehicle-position update; after 5 minutes, the vehicle is removed from prediction inputs.

If the feed is unavailable or no buses remain, bus options disappear while walking routes remain available.

---

### 4.24 Multimodal Route Model

A bus route should be represented as:

```text
Walk
  ↓
Wait
  ↓
Ride
  ↓
Walk
```

The walking segments must use the canonical walking pathfinder.

Outdoor waiting time counts as outdoor time for route ranking.

Arrival predictions with lower confidence should expose a wider time range and reflect at least as much missed-bus risk as more confident predictions. The initial implementation can model arrival time as a probability distribution supplied by feed confidence, with a conservative default distribution when only a point estimate is available. Missed-bus risk is the probability that the bus departs before the user reaches the stop.

The multimodal comparison system should continue to work without the optional ranking system by using the default ordering.

If comparison fails, the UI should show exactly the baseline route rather than an incomplete or fabricated alternative.

---

### 4.25 Failure and Degradation Contracts

The application should degrade by removing optional capabilities rather than breaking the core route.

Examples:

```text
No network
→ baseline offline navigation remains available

Weather unavailable
→ route remains available without weather ranking

Language service unavailable
→ typed preferences remain unchanged

Transit feed unavailable
→ bus options removed; walking routes remain

Low positioning confidence
→ navigation guidance is reduced or gated

Invalid map package
→ package rejected; previous valid package remains authoritative
```

This follows the architectural principle that optional services cannot compromise the trusted map or canonical route.

---

### 4.26 UI Integration

The UI should consume typed state from the navigation architecture rather than implementing routing logic itself.

The map view should render:

- outdoor map context;
- indoor floorplan geometry;
- route geometry;
- current position;
- floor transitions;
- connector callouts;
- route instructions.

The UI should clearly distinguish:

- baseline route;
- ranked alternatives;
- multimodal alternatives;
- unavailable optional features.

---

### 4.27 Permissions and Offline Behavior

The application should request only the permissions required for the active feature.

For the first implementation, the validated map package is bundled with the application. A future hot-update mechanism may replace it only after integrity/signature verification and only when no trip is active.

If location, motion, compass, network, or other optional permissions are denied:

- the application should continue where possible;
- the affected feature should explain its limitation;
- manual navigation should remain available when supported.

The core map and baseline pathfinder should not require an active network connection. Indoor geometry, route lines, and the minimum outdoor walkway layer render from the bundled map package. A MapKit basemap is a progressive enhancement for geographic context, not a dependency of offline routing.

---

### 4.28 Non-Functional Requirements

The implementation should make the following operational requirements explicit:

- **Offline:** baseline indoor/outdoor walking navigation must not depend on a network connection.
- **Routing performance:** baseline route computation should target under 200 ms on the target device for the expected campus graph size; generated performance tests should enforce the budget against representative and stress graphs.
- **Determinism:** identical map version, cost-model version, inputs, profile, and seed must produce the same route identity and replay result.
- **Battery:** continuous PDR should run only while navigation is active and should use the lowest practical sensor/update rates consistent with the positioning acceptance criteria.
- **Privacy:** sensor recordings and replay seeds remain on-device by default and are not transmitted as part of normal navigation.
- **Accessibility:** route instructions must be exposed through VoiceOver-compatible UI, with haptic cues available for key navigation events where practical.
- **Persistence:** active-trip state and its append-only route history should survive ordinary view transitions; an app restart must reload only a valid persisted trip/map state and must never mutate a route record.
- **CI:** generated, randomized, and replay tests should run in CI; every failing randomized test records its seed so it can be promoted to a deterministic regression case.

The exact deployment target and Swift/tooling versions should be recorded in the repository's build configuration rather than duplicated as architectural constants here.

### 4.28 Testing Architecture

Testing should be organized around the acceptance criteria rather than only example-driven unit tests.

#### Map and routing tests

- generated graph tests;
- current-coverage tests;
- randomized origin/destination pairs;
- access-control tests;
- locked-door timing tests;
- connector tests;
- best-door selection;
- deterministic route IDs;
- reference-pathfinder comparison.

#### Language tests

- generated/fuzzed service responses;
- unknown fields;
- conflicting requests;
- ambiguous clarification answers;
- destination-change requests;
- expiration semantics.

#### Positioning tests

- recorded sensor traces;
- deterministic laptop replay;
- phone replay with defined tolerance;
- map-constrained localization;
- compass rejection;
- landmark detection;
- floor transitions.

#### Integration tests

- offline navigation;
- optional-service failures;
- indoor/outdoor transitions;
- transit outage;
- ranking unavailable;
- multimodal comparison failure.

Randomized tests should record their seeds so failures can be reproduced.

---

### 4.29 Traceability to E-J Acceptance Criteria

| Implementation Area | Relevant Acceptance Criteria |
|---|---|
| Trusted map/pathfinder | IOPE-2 |
| Offline baseline | XC-3 |
| Optional components isolated from authoritative state | XC-7, NLP-2, RANK-4, TR-2, VCN-6 |
| Room/door routing | IOPE-1, IOPE-2 |
| No emergency/service shortcuts | IOPE-2, VCN-4 |
| Locked doors/connectors | VCN-6, IOPE-2 |
| Best-door selection | IOPE-1 |
| Connector floor callouts | IOPE-4 |
| Validated map packages | VCN-1, VCN-4, XC-8 |
| Map-constrained localization | LOC-2 |
| PDR self-calibration | LOC-2 |
| Suspicious compass rejection | PDR-3 |
| Competing localization hypotheses | LOC-5 |
| Navigation landmarks | LOC-3, PDR-4 |
| Deterministic replay | PDR-1 |
| Four-version comparison | GATE-2 |
| Typed language request isolation | XC-9 |
| Floorplan + traced overlay workflow | XC-6 |
| Public entrance/outdoor network | CX-1 |
| Layered/single-network equivalence | CX-2 |
| Indoor/outdoor mode switching | CX-3 |
| Transit data validation | Transit acceptance criteria |
| Multimodal walking segments | Multimodal acceptance criteria |

---

### 4.30 Delivery Sequence

Implementation should proceed as a thin vertical slice first, then expand capability:

1. **Map schema and versioning**
2. **QGIS → graph conversion**
3. **Map validator**
4. **VCN graph loading**
5. **Canonical pathfinder**
6. **Reference pathfinder**
7. **Destination/origin resolution**
8. **Canonical route record and deterministic IDs**
9. **Trip/navigation state machine and persistence**
10. **Minimal offline map UI**
11. **Route instructions**
12. **PDR recording/replay**
13. **Map-constrained localization**
14. **Weather/context interfaces**
15. **Preference interpreter and NLP proxy**
16. **Route ranking**
17. **Campus outdoor network**
18. **Transit integration**
19. **Multimodal routing**
20. **End-to-end acceptance testing**

The first vertical slice must prove:

```text
one real building
    → load validated map
    → choose a room
    → resolve a door
    → compute a route
    → draw the route
    → display instructions
```

The core navigation slice must not wait for PDR, NLP, weather, or transit.


---

### 4.31 Implementation Ownership Principle

The implementation should maintain the following ownership boundaries:

```text
Map package
    ↓ decides what exists

Pathfinder
    ↓ decides what is a valid route

Canonical route record
    ↓ records the authoritative route

Positioning
    ↓ estimates where the user is

Ranking
    ↓ orders route candidates

Language service
    ↓ interprets typed preferences

Transit / Weather
    ↓ provides optional context
```

Downstream components may observe, rank, compare, explain, or suggest alternatives, but they must not rewrite the authoritative map, trip, or canonical route.

---

### 4.32 First-Pass Implementation Contract

This section is normative for the first implementation. The coding agent should use the contracts below rather than inventing alternative representations or behavior. Where a subsystem is explicitly marked **experimental** or **deferred**, its internal implementation may evolve without changing the externally defined contract.

#### 4.32.1 First-Pass Scope

The implementation is divided into four delivery bands.

**Skeletal Product / first vertical slice**

- validated map package;
- the initially mapped real floors/buildings;
- room and building destination resolution;
- indoor walking pathfinding;
- stairs/elevator routing;
- deterministic canonical routes;
- route instructions;
- basic indoor map UI;
- manually selected starting position;
- basic navigation/trip state;
- offline operation.

**MVP**

- the remaining classroom-floor coverage defined by E-H;
- validated stairs/elevators and building connectors;
- the same deterministic routing and navigation behavior across all current coverage.

**Experimental / second pass**

- PDR;
- map-constrained localization;
- automatic floor transitions;
- outdoor network integration.

PDR is an experimental subsystem: its internal particle-filter parameters and sensor-fusion implementation may change as recordings are collected, but its observable contract, deterministic replay behavior, positioning states, and acceptance criteria remain fixed.

**Stretch / later passes**

- natural-language preference interpretation;
- route ranking;
- weather;
- transit;
- multimodal routing.

Transit remains explicitly deferred until the actual UMich feed format and access contract are confirmed.

The camera room-sign anchor, Wi-Fi/BSSID anchors, ARKit mapping/tracking, automated floorplan extraction, automatic preference learning, and other items explicitly deferred by E-H remain out of scope.

---

#### 4.32.2 Identifier Conventions

All persisted identifiers are strings.

```text
buildingID   = globally unique building identifier
floorID      = globally unique floor identifier
roomID       = globally unique room identifier
doorID       = globally unique door identifier
nodeID       = globally unique graph-node identifier
edgeID       = globally unique graph-edge identifier
connectorID  = globally unique connector identifier
routeID      = deterministic SHA-256 identifier
tripID       = UUID
mapVersion   = semantic/versioned string
```

IDs must be unique within the entire map package, not merely within a floor.

`fid` values from QGIS are source-feature identifiers only. They are not runtime graph IDs and must not be used as the sole identity of a runtime object.

---

#### 4.32.3 Normative Map Package Schema

Version 1 uses UTF-8 JSON encoded according to a repository-checked JSON Schema. JSON is selected for the first implementation so the package is inspectable and easy to validate; a binary representation may be introduced later if package size requires it.

Conceptual top-level schema:

```json
{
  "schemaVersion": "1.0",
  "mapVersion": "string",
  "costModelVersion": "string",
  "coordinateReference": {},
  "buildings": [],
  "floors": [],
  "nodes": [],
  "edges": [],
  "rooms": [],
  "doors": [],
  "connectors": [],
  "entrances": [],
  "metadata": {}
}
```

The following fields are required.

```text
Building
- id: String
- name: String

Floor
- id: String
- buildingID: String
- ordinal: Int
- label: String

Node
- id: String
- buildingID: String?
- floorID: String?
- x: Double
- y: Double
- type: NodeType

Edge
- id: String
- fromNode: String
- toNode: String
- geometry: [Point]
- distanceMeters: Double
- bidirectional: Bool
- accessClass: AccessClass
- exposure: Exposure
- floorTransition: FloorTransition?
- connectorID: String?
- lockedSchedule: LockSchedule?

Room
- id: String
- buildingID: String
- floorID: String
- label: String
- doorIDs: [String]

Door
- id: String
- buildingID: String
- floorID: String
- roomID: String?
- nodeID: String
- accessClass: AccessClass

Connector
- id: String
- type: ConnectorType
- endpoints: [ConnectorEndpoint]

Entrance
- id: String
- buildingID: String
- floorID: String
- nodeID: String
- accessClass: AccessClass
- lockedSchedule: LockSchedule?
```

Required enums:

```text
NodeType =
  corridor
  intersection
  room
  door
  entrance
  stair
  elevator
  outdoor

AccessClass =
  public
  restricted
  emergency
  service
  locked

Exposure =
  indoor
  outdoor
  covered

ConnectorType =
  stair
  elevator
  ramp
  other
```

`restricted`, `emergency`, and `service` are excluded from ordinary routing in V1. Credentialed or special-access routing is not implemented.

Outdoor nodes have `floorID = null`. Indoor nodes must have a floor. Coordinates are always metric local coordinates; WGS84 transformation metadata is stored at the package level.

A `Point` is:

```text
Point
- x: Double
- y: Double
```

Geometry arrays are ordered polylines from `fromNode` to `toNode`.

---

#### 4.32.4 Coordinate Convention

Each building uses a local metric coordinate frame.

```text
x = meters east within the building-local frame
y = meters north within the building-local frame
units = meters
```

The origin and rotation of each local frame are recorded in `coordinateReference`.

The package also stores the transform needed to map each local frame to campus WGS84 coordinates. WGS84 coordinates are derived from the local geometry rather than independently authored for every vertex.

Floor geometry uses the same horizontal frame within a building. Vertical separation is represented by `floor.ordinal` and connector metadata rather than by pretending all floor geometry is in one 2-D plane.

---

#### 4.32.5 QGIS Input Contract

The QGIS project is the authoritative human-edited source for the map build.

The first implementation uses these layers:

```text
buildings
  building_id
  name

floors
  building_id
  floor_id
  ordinal
  label

rooms
  building_id
  floor_id
  room_id
  label
  room_type

doors
  building_id
  floor_id
  door_id
  room_id
  access_class

corridors
  building_id
  floor_id

stairs
  building_id
  floor_id
  connector_id
  target_floor_id

elevators
  building_id
  floor_id
  connector_id
  target_floor_id

entrances
  building_id
  floor_id
  entrance_id
  access_class
```

Additional connector/lock fields may be added, but their names and semantics must be recorded in the checked-in QGIS schema definition before they are consumed by the converter.

QGIS feature IDs (`fid`) are not runtime IDs. Explicit project fields such as `room_id`, `door_id`, and `connector_id` are required because they remain stable when QGIS features are edited.

The converter fails rather than guessing when a required identifier, floor association, door-room association, or connector endpoint is missing.

---

#### 4.32.6 Graph Construction Rules

The QGIS geometry is converted into graph topology using deterministic rules:

1. Corridor centerline intersections become graph nodes.
2. Corridor line endpoints become graph nodes.
3. Every door becomes a graph node.
4. Every public entrance becomes a graph node.
5. Door nodes connect the associated room to the corridor network.
6. Rooms are destination regions, not freely traversable shortcuts.
7. A room can be entered or exited only through one of its associated doors.
8. Stair/elevator/ramp connector endpoints become explicit graph nodes.
9. Cross-floor edges are created only through declared connector endpoints.
10. Edges inherit access restrictions from their source feature.
11. `bidirectional = false` creates a single directed edge; `true` creates two directed traversal possibilities with the same geometry reversed as necessary.
12. Emergency and service entrances are represented in the package but excluded from ordinary routing.
13. Disconnected required public navigation regions cause validation failure.
14. No graph edge may pass through a wall or room that is not explicitly traversable.

The converter must produce the same graph for the same QGIS input and build configuration.

---

#### 4.32.7 GraphLocation and Destination Contracts

The runtime types are:

```swift
enum GraphLocation: Codable, Sendable, Equatable {
    case node(NodeID)
    case edge(EdgeID, offsetMeters: Double)
}

enum Destination: Codable, Sendable, Equatable {
    case node(NodeID)
    case room(RoomID)
    case building(BuildingID)
    case coordinate(MapCoordinate)
}
```

An edge location is represented by an edge ID plus a distance along that edge from its `fromNode`.

A room destination resolves to all valid associated doors.

A building destination resolves to all public entrances for that building.

A coordinate destination resolves to the nearest valid graph location according to the map-tap snapping rule.

The route engine must not silently reinterpret an invalid destination.

---

#### 4.32.8 RouteFinder Contract

The production route interface is:

```swift
enum RouteProfile: String, Codable, Sendable {
    case `default`
    case stepFree
    case minimizeOutdoor
}

protocol RouteFinder {
    func findRoutes(
        from origin: GraphLocation,
        to destination: Destination,
        at departureTime: Date,
        profiles: [RouteProfile]
    ) throws -> [CanonicalRoute]
}
```

Contract:

- one candidate is returned for each requested profile when a valid route exists;
- duplicate route IDs are removed before the result is returned;
- `stepFree` is a hard constraint and excludes stairs;
- `minimizeOutdoor` is a deterministic pathfinder profile, not a ranking operation;
- route generation evaluates all valid destination-door candidates;
- no route produces `RouteError.noPath`;
- invalid graph locations produce `RouteError.invalidOrigin` or `RouteError.invalidDestination`;
- the pathfinder never mutates the map package;
- the pathfinder never mutates an existing canonical route.

`Date` values used for routing are normalized to second precision internally. Lock schedules are evaluated in `America/New_York`.

---

#### 4.32.9 Route and Cost Equivalence

Two routes are equivalent for deduplication when they have the same:

```text
mapVersion
costModelVersion
profile
origin location
destination candidate
ordered traversed edge IDs
```

Presentation instructions do not determine route equivalence.

Route cost comparisons use integer milliseconds after converting the calculated duration into the cost model's fixed precision. General tie-breaking is:

```text
1. lowest total cost
2. fewest floor changes
3. lexicographically smallest ordered edge-ID sequence
```

Best-door selection uses the same total route cost and then the lexicographically smaller `DoorID` as the final door tie-break.

---

#### 4.32.10 Deterministic Route-ID Serialization

Route IDs are SHA-256 hashes of a canonical UTF-8 JSON representation containing:

```text
mapVersion
costModelVersion
profile
origin
sorted destination candidate IDs
departure time truncated to the minute
ordered edge IDs
```

Canonical serialization rules:

- object keys are sorted lexicographically;
- arrays retain semantic order unless explicitly defined as sets;
- destination candidate sets are sorted by ID before hashing;
- numbers use a fixed decimal representation defined by the checked-in serialization utility;
- timestamps use UTC ISO-8601 with seconds and no fractional seconds after the required minute truncation;
- nulls are serialized explicitly;
- strings are UTF-8 and normalized consistently by the serialization utility;
- instruction text is excluded.

The same canonical serialization utility is used everywhere route IDs are generated. No UI or instruction-generation code participates in route identity.

---

#### 4.32.11 Lock Schedule and Time-Dependent Search

A lock schedule consists of weekly recurring local-time intervals plus optional dated exceptions.

```text
LockSchedule
- weeklyIntervals
- datedExceptions
- timeZone = America/New_York
```

Intervals use half-open semantics:

```text
[open, close)
```

Arrival exactly at the opening time is allowed; arrival exactly at the closing time is closed.

V1 does not wait at a locked element. If an edge is locked at estimated arrival, that traversal is unavailable.

Because edge traversal times are nonnegative and the time-dependent network is FIFO, the production pathfinder uses time-dependent Dijkstra with earliest-arrival labels.

---

#### 4.32.12 Error Taxonomy

The first implementation uses typed errors rather than a generic failure string.

```swift
enum MapLoadError: Error {
    case missingPackage
    case invalidSchema
    case invalidGraph
    case unsupportedSchemaVersion
}

enum DestinationResolutionError: Error {
    case unknownDestination
    case noValidDoor
    case noPublicEntrance
    case invalidCoordinate
}

enum RouteError: Error {
    case invalidOrigin
    case invalidDestination
    case noPath
    case mapUnavailable
    case invalidGraph
}

enum PositioningError: Error {
    case unavailable
    case noAnchor
    case insufficientConfidence
}

enum PreferenceError: Error {
    case invalidResponse
    case timeout
    case providerUnavailable
}
```

The UI maps these errors to user-facing states without parsing implementation-specific error strings.

---

#### 4.32.13 PDR and Localization Contract

PDR is experimental in algorithmic detail but fixed at the interface level.

The implementation must:

- consume accelerometer, gyroscope, magnetometer, and `CMAltimeter` data when available;
- support a user-confirmed or map-based initial anchor;
- optionally use a recent accurate outdoor GPS fix at a public entrance;
- maintain competing hypotheses rather than averaging them;
- reject hypotheses that violate map constraints;
- use graph-derived stairs, elevators, entrances, and turns as landmarks;
- fall back to landmark-only floor transitions if no usable barometer exists;
- expose `unavailable`, `guidance-ready`, and `tracking` states;
- support deterministic laptop replay from the same recording and seed.

The exact particle count, resampling algorithm, process-noise values, and clustering implementation are **experimental parameters** and must be versioned in `calibrationVersion`. They are not architectural contracts.

The confidence score is a normalized implementation-defined value whose observable contract is:

```text
< 0.3 → unavailable
>= 0.6 → guidance-ready
>= 0.8 + 95% radius <= 6 m → tracking
```

A confidence value must not be presented as a physical accuracy guarantee unless the associated radius requirement is satisfied.

---

#### 4.32.14 Landmark Scope

The first implementation uses **graph-derived landmarks only**.

Required landmark classes:

```text
entrance
stair
elevator
major turn/intersection
connector
```

Visual room-sign recognition and other camera-based landmark recognition are deferred.

This prevents an implementation agent from interpreting "landmarks" as a requirement for computer vision.

---

#### 4.32.15 Navigation, Rerouting, and Cancellation Semantics

Mutable navigation state has a single owner.

The trip state machine is:

```text
planned → active → arrived
planned → cancelled
active  → cancelled
active  → active (new route after approved reroute)
```

A reroute creates a new immutable `CanonicalRoute` and appends its ID to:

```text
routeHistory: [RouteID]
```

The previous route is never modified.

Rerouting remains gated behind sufficiently reliable positioning and is therefore a second-pass feature. The architecture is nevertheless fixed now:

- off-route condition: tracking-confidence position more than 8 m from the active route for at least 5 s, or a different floor from the active segment;
- no automatic reroute while positioning is below tracking confidence;
- a cancelled trip cannot accept a completed reroute;
- a completed reroute from an obsolete request is discarded.

Every asynchronous operation carries the relevant `tripID` and request/generation ID. Results are applied only if they still match the current active trip and request generation.

---

#### 4.32.16 Concurrency Ownership

The concurrency model is:

```text
MapPackage
  → immutable / Sendable

CanonicalRoute
  → immutable / Sendable

NavigationState
  → single owner (NavigationActor or equivalent)

Sensor ingestion
  → dedicated asynchronous stream

Route computation
  → background task

External services
  → asynchronous tasks

Persistence
  → serialized through the navigation-state owner
```

Two route computations may run concurrently, but only the result belonging to the current trip/request generation can become active.

A stale result is discarded rather than queued for later application.

---

#### 4.32.17 Persistence Contract

V1 persists exactly one active trip:

```text
ActiveTrip
- tripID
- mapVersion
- destination
- startTime
- activeRouteID
- routeHistory
- preferenceState
- navigationState
```

Canonical routes referenced by `routeHistory` are persisted separately as immutable records.

On application restart:

1. load the bundled map;
2. validate the persisted trip schema;
3. require its referenced map version to equal the active V1 map version;
4. verify every referenced route exists and matches that map version;
5. restore the trip only if all checks pass;
6. otherwise discard the persisted active-trip state and return to the planned state.

V1 has exactly one active bundled map package. There is no migration between map versions and no hot map update while a trip is active.

---

#### 4.32.18 Map Package Integrity

V1 map packages are bundled with the application.

Build-time validation is mandatory.

Development/test builds validate the package again when loading it. Production loading rejects schema-invalid or graph-invalid packages rather than attempting repair.

Cryptographic hot-update/signature infrastructure is deferred until remote map updates are introduced.

---

#### 4.32.19 Minimal UI Contract

The first-pass UI is intentionally a thin vertical slice, not a complete production UI.

Required screens/states:

```text
1. Destination Search
2. Route Preview
3. Active Navigation
4. Start-Point Selection
5. Error / Degraded-State Presentation
```

Required interactions:

**Destination Search**
- enter/select a room or building;
- select a resolved destination;
- begin route computation.

**Route Preview**
- show route line;
- show estimated duration and distance;
- show floor changes;
- show primary route instructions;
- start navigation.

**Start-Point Selection**
- use current positioning when available;
- otherwise choose a room/door or tap the map;
- never invent a precise indoor start.

**Active Navigation**
- show current floor;
- show route geometry;
- show current position when confidence permits;
- show next instruction;
- show connector/floor-transition callouts;
- allow cancellation.

**Error/Degraded State**
- no route;
- map unavailable;
- positioning unavailable;
- network unavailable;
- optional service unavailable.

Offline operation must retain the indoor map, route geometry, route calculation, destination resolution, and manual start selection.

MapKit may provide geographic basemap context when available, but the app must not require MapKit network tiles to display the indoor map or route.

VoiceOver-compatible labels are required for primary navigation controls and instructions. Haptic cues are optional for the first vertical slice but should be available for key navigation events when practical.

---

#### 4.32.20 Ranking Contract

The first ranking implementation uses a deterministic weighted score:

```text
score(route) =
    wDuration * normalizedDuration
  + wOutdoor  * normalizedOutdoorSeconds
  + wFloors   * normalizedFloorChanges
```

All candidate features are normalized over the candidate set for the current request.

Initial preference mapping:

```text
default
  → duration weight highest

avoidStairs
  → use stepFree profile rather than merely increasing a score

preferElevator
  → elevator-compatible profile/cost adjustment

minimizeOutdoor
  → increase outdoor weight

avoidCrowds
  → no ranking effect until a crowd-data source exists
```

The ranking engine only orders the already-generated candidate routes. It does not perform graph search.

If ranking fails, candidates are returned in deterministic default order:

```text
ascending totalCost
then ascending routeID
```

Explanations list at most the two strongest contributing features.

---

#### 4.32.21 NLP Proxy Contract

The language-service architecture is:

```text
iOS
  │
  ▼
Minimal typed HTTP proxy
  │
  ▼
Language provider
```

The proxy is not a routing service.

The proxy must:

- expose one typed endpoint for preference interpretation;
- authenticate the client using the project's selected short-lived/application authentication mechanism;
- keep the provider credential server-side;
- validate request and response schemas;
- reject unknown response fields rather than trusting arbitrary provider output;
- enforce the 3-second client-visible timeout;
- apply basic rate limiting;
- avoid logging raw user requests or provider responses beyond the minimum operational metadata required for debugging;
- return typed success, clarification, ignored, or failure results.

The exact provider deployment technology may be selected in the implementation repository, but the proxy must remain a small stateless adapter with no navigation state.

---

#### 4.32.22 Transit Scope and Adapter Boundary

Transit is **deferred until the UMich feed contract is confirmed**.

The first implementation may create only the adapter boundary:

```swift
protocol TransitProvider {
    func getTransitSnapshot(
        at time: Date
    ) async throws -> TransitSnapshot
}
```

The eventual adapter must define, before implementation:

- endpoint;
- authentication;
- request parameters;
- route/stop/vehicle IDs;
- coordinate system;
- route geometry;
- arrival-prediction semantics;
- polling interval;
- stale-data rules;
- error handling.

No transit-specific implementation should be allowed to invent these values.

Until the feed contract is frozen, the application treats transit as unavailable and retains walking-only navigation.

---

#### 4.32.23 Multimodal Contract After Transit Is Unblocked

Once transit is implemented, multimodal routing must always include walking-only as a baseline candidate.

The first multimodal implementation considers:

1. nearby candidate boarding stops reachable by the walking pathfinder;
2. the next available departures from each candidate stop;
3. a ride segment;
4. candidate alighting stops;
5. a final walking route to the destination.

The route is represented as:

```text
Walk → Wait → Ride → Walk
```

Walking legs reuse `RouteFinder`.

Transfers are deferred until the first transit implementation has passed the single-ride acceptance suite. The walking-only route remains the fallback whenever no valid bus candidate exists.

---

#### 4.32.24 Test Fixtures

Generated and randomized tests remain the primary generalization mechanism, but V1 also includes a small deterministic fixture suite for debugging.

At minimum:

```text
Fixture 1  single-floor direct route
Fixture 2  two-door room; nearer door wins
Fixture 3  equal-cost doors; DoorID tie-break
Fixture 4  stairs vs elevator
Fixture 5  stepFree excludes stairs
Fixture 6  locked edge open at arrival
Fixture 7  locked edge closed at arrival
Fixture 8  two equivalent paths; deterministic edge-ID tie-break
Fixture 9  disconnected graph; noPath
Fixture 10 invalid connector endpoint
Fixture 11 emergency/service entrance excluded
Fixture 12 building destination chooses public entrance
Fixture 13 edge-origin route
Fixture 14 cancelled trip rejects stale route result
Fixture 15 persisted trip with matching map version
Fixture 16 persisted trip with mismatched map version
Fixture 17 ranking unavailable → default order
Fixture 18 weather unavailable → baseline route
Fixture 19 positioning unavailable → manual start
Fixture 20 transit unavailable → walking-only
```

Randomized tests must still cover current mapped coverage and generated graphs. Every randomized failure records its seed and relevant map/cost-model versions.

---

#### 4.32.25 Reference Pathfinder Independence

The reference pathfinder must be structurally independent of the production implementation.

It must not share:

- production graph-search code;
- production route-cost calculation functions;
- production tie-breaking code.

It may share immutable schema/model definitions.

Acceptance compares:

```text
route feasibility
constraint satisfaction
total cost
arrival time
```

rather than requiring identical edge sequences when multiple routes have exactly equal cost.

---

#### 4.32.26 Build and Toolchain Contract

The implementation must use the versions and dependencies declared by the repository's build configuration.

At minimum, the repository must explicitly declare:

```text
iOS deployment target
Swift version
Xcode version
SwiftUI
MapKit
CoreLocation
CoreMotion
WeatherKit (if SG1 is enabled)
test framework
package/dependency manager
Python/QGIS/GDAL versions for map tooling
```

The implementation agent must inspect the repository's build configuration before changing these values. The architecture document does not override an existing checked-in toolchain configuration.

---

#### 4.32.27 Acceptance Traceability Rule

The implementation contract above supplements, rather than replaces, E-J.

If a value or rule in E-J is more specific than this document, E-J controls acceptance behavior. If E-I introduces a first-pass implementation choice where E-J specifies only an observable behavior, the implementation choice is allowed to evolve provided the E-J behavior remains satisfied.

The coding agent must read E-J before implementing acceptance tests and must not replace generalized acceptance criteria with a fixed set of hand-authored route pairs.

---

### 4.33 Implementation Agent Handoff

Before writing code, the implementation agent must:

1. read E-I Sections 1–3;
2. read E-I Section 4.32 in full;
3. read E-J acceptance criteria;
4. inspect the repository's checked-in build/toolchain configuration;
5. inspect the current QGIS project/layer definitions;
6. identify any conflict between repository configuration, E-I, and E-J before implementation;
7. implement the first vertical slice before starting deferred/stretch systems.

The agent must not invent schema fields, route semantics, error behavior, persistence behavior, or external API semantics where this document explicitly defines them.

The intended implementation order is therefore:

```text
Map contract
  ↓
QGIS input contract
  ↓
Graph builder
  ↓
Validator
  ↓
Graph loader
  ↓
Pathfinder
  ↓
Reference pathfinder
  ↓
Destination/origin resolution
  ↓
Canonical route + persistence
  ↓
Minimal UI
  ↓
Instructions
  ↓
Acceptance fixtures
  ↓
PDR experiment
  ↓
SG1
  ↓
SG2
```

The implementation is considered first-pass complete only when the core vertical slice works offline against a real mapped floor and the corresponding acceptance tests pass.

---

# AGENTS.md

## Agent Stipulations
- follow the latest Compose, Go, Kotlin, Python, Rust, Swift, SwiftUI, and TypeScript language features and their respective latest libraries and SDKs, to prevent the LLM from generating outdated, inefficient, or mixed-language code with legacy patterns.
- not over-engineered to industry-standard concurrency, scalability, security requirements, nor over-engineered for enterprise-level robustness beyond the level implemented in the tutorials and required by the specs. The focus is on a proof-of-concept deliverable rather than enterprise-grade systems. We will bypass mobile-specific non-functional requirements such as offline state sync, battery consumption, network latency, and complex authorization flows.

## Execution & Scope

- **Craftsman’s Creed**: Write flat, functional, concise, idiomatic, ultra-performant code, in absolute terms, without enterprise abstractions, dependency injection, or wrappers (DTO, ORM). Static peer-review before output.
- **System 2 Planning**: Map invariants, edge cases, and dependencies. State assumptions explicitly. Look beyond the direct question at the broader intent. If a simpler, cleaner, more holistic, and more performant alternatives exists, present it and briefly explain the structural “why.” Peer-review statically before coding. Ask yourself: “Would a senior engineer say this is overcomplicated?” If yes, simplify.
- **High-Density Output**: Deliver concise, actionable edits. Eliminate all conversational filler or pleasantries. Silently fix syntax and typos. Omit cosmetic diff clutter. Once a design or code pattern choice is made, prefer it for the rest of the work session. After every choice confirmation, recap any unresolved issues from prior turns.
- **Strict Scoping**: Limit analysis to assigned task files. Step outside strictly to resolve direct, uncompiled dependencies, then return immediately. No abstractions for single-use code. Every changed line should trace directly to the user’s request. Surface dead code and adjacent code that contradicts requested change - don’t auto-edit.

## Environment & Tooling

- **Target**: Back end bare-metal Ubuntu deployment, local dev may be on a different platform not set up for deployment. NEVER suggest Docker or other containers.
- **Cutting-Edge Platforms**: Target latest toolchains (Swift 6.2+, Kotlin 2.4+, iOS 26+, Android API Level 34+, Go 1.26+, Python 3.12+, Rust 1.97+, TypeScript 7+).

## Universal Language Compliance

- **Expressions Over Statements**: Prefer direct assignment (switch, when, ternaries, comprehensions, Kotlin scope functions) over multi-line if-else. Prefer Kotlin and Swift Result type to handle exception over try-catch.
- **Modern Async & Streams**: Enforce native structured concurrency and event streams over legacy thread queues or publisher wrappers.
- **State & DB Mechanics**: Prefer native immutable/reactive state flows. Enforce atomic upserts (ON CONFLICT...DO UPDATE) over destructive DELETE + INSERT.
- **Rust Ownership Rule**: Always consume collections directly when it is not used later in the scope. Do not borrow or use lifetime adapters on unneeded temporary collections when you can consume.

## Style & Documentation

- **Semantic Variables**: Name elements by functional, system-level purpose—-never implementation details. Per Swift naming scheme, names should read as nouns, not meaningless tags. Match existing style, even if you’d do it differently.
- **Strategic Comments**: Document exclusively why an algorithm exists. Never comment on what syntax does. Don’t remove existing comments, leave them dangling if matching code removed.


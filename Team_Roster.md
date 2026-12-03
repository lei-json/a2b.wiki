# Team Roster

A2B is an iPhone app that gives step-by-step directions to classrooms in the connected North Campus buildings (BBB, Dow, GGBL and EECS), and ranks indoor and outdoor routes for the weather and the user's preferences. Every member built the SwiftUI screens for their own features and helped hand-trace the building floorplans in QGIS.

### James — Map and Routing Lead

James built the foundation that the rest of A2B runs on. He wrote the conversion tool that turns our hand-traced QGIS floorplans into a validated, versioned map package, and led the mapping of GGBL, Dow, BBB and EECS, including the connectors between buildings whose floor numbers don't line up. He also built the outdoor walkway network that lets the app route to any North Campus building. In the app he implemented the A\* route search at its core, as well as mid-trip rerouting and trip exclusions such as "elevator out." James also wrote the team's technical implementation proposal using the Elephant and Goldfish Model. He set the architecture, the rule that every optional feature must fall back to the basic route when it fails, and the week-by-week schedule the team worked to.

### Mahima — UI/UX Design Lead

Mahima shaped how A2B looks and feels. She designed most of our Figma prototypes, turning the story map into the screen flows we usability-tested and then built in SwiftUI. On the engineering side, she built the room directory, which recognizes the many ways students write a room ("GGBL 1571", "1571 GGBL", "G.G. Brown 1571"). She also built the logic that turns a search, a tapped room or a GPS location into a start point or destination. Her other features were the arrival rules that end each trip exactly once, outdoor GPS tracking that notices when a user leaves the route, and checks on the map package so the app never loads a corrupted or incompatible map.

### William — Navigation and Guidance Lead

William built what takes over once the user taps Go. He designed the navigation session that carries a trip from start to arrival through wrong turns, reroutes and pauses. He then built the switch between GPS guidance outdoors and step-by-step floorplan guidance indoors, and saved trips so they survive the phone locking or the app closing. He also wrote the instruction generator, which turns a route into plain-language directions that call out connectors and floor-number changes. Beyond guidance, he built the alternative-route generation behind the app's indoor-versus-outdoor comparison, and step-free routing: a strict rule for accessibility that guarantees a route never includes a stair.

### Jason — Ranking and Context Lead

Jason owned context-aware route ranking, the project's main new idea. He built the route measurements and the preset modes (Fastest, Balanced, Stay Indoors). He also wrote the scoring that weighs time, time outdoors, floor changes and stairs, drops routes that are worse in every way, and falls back to the basic route if anything goes wrong. Each option comes with a short, number-based explanation of its trade-off ("+1 min, all indoors"). For the MVP he added live weather, so cold or rain changes how routes rank. He also connected a cloud language model that turns typed requests like "I don't want to freeze today" into a checked preference, with timeouts, no location data sent, a fallback to the preset buttons, and a labeled test set to measure accuracy.
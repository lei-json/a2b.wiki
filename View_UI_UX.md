# View and UI/UX

A2B's interface is built around one idea: **the map is the screen.** The map of North Campus, with the floor plans of Dow, GG Brown, BBB and EECS drawn into it, always fills the display. Each step of a trip is a panel that slides up over the bottom of the map. A student is usually walking with the phone in one hand, so the panel keeps every decision within thumb reach, while the map above it shows where the route goes. This page walks through the screens in the order a student meets them, explains why each one looks and behaves the way it does, and shows how our usability test changed the design.

The SwiftUI code lives in [`app/A2B/A2B`](https://github.com/lei-json/a2b/tree/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B). All code links are pinned to commit `5be869f`, so line numbers stay correct as the repository changes.

**Demo video:** [Final UI/UX demo](https://youtu.be/sfm7lipsZU8) &middot; **Prototype:** [Figma Make prototype](https://www.figma.com/make/MsigbktYPhQ312OYokOjoG/A2B-Campus-Navigation-Prototype?t=d1uEEdQcx1ckWGYF-20&fullscreen=1)

## UX Flow

<img width="1000" alt="A2B UX flow: every screen from opening the app to arriving, grouped into Open, Plan, Review, Navigate and Arrive" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/ux-flow.png?raw=true" />

The flow is split into the five stages of a trip: **Open**, **Plan**, **Review**, **Navigate** and **Arrive**. Each phone is one screen, labelled with its screen ID (S0, S1, S2 and so on) and a milestone chip. Thick blue arrows are the main path through a trip, thin blue arrows are branches caused by the user's input or the trip's state, purple arrows are branches that only exist with a stretch goal, and dark chips are jumps to a screen far away on the diagram. Every map, route, room number and instruction in the diagram comes from A2B's real map data. The screens in the stretch-goal columns (bus trips and indoor positioning) were designed but not built. They are described at the end of this page.

## Visual Design

The palette is small on purpose. A single blue ([`brand`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/Theme.swift#L9)) marks everything the user can act on and the route itself. Green is kept for "you are making progress": the direction banner during guidance and the arrival screen. Red is kept for ending a trip and for failures, and a dark amber is used for accessibility warnings. The map is drawn in quiet greys and greens, so the route line is always the strongest thing on it. Every screen uses the same [`BottomPanel`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/Theme.swift#L55), with the same corner radius, margins and button heights. We built our own panel rather than using a native sheet because the map camera needs to know the panel's height. The camera frames the route in the part of the map the panel leaves visible, so the route is never hidden behind the controls.

The [`RootView`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/A2BApp.swift#L41) layers the current screen's panel over the map and switches between the five screens as the trip moves along. The [camera framing](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/A2BApp.swift#L192) changes with the stage. Home shows the whole mapped area, Review fits the whole route, and Navigate zooms in to the current and next step, which is the only scale at which the floor plans are readable. The user can pinch and drag the map at any time, and a Recenter button brings it back. The camera also recentres on its own when the step changes, the way other navigation apps do. The OpenStreetMap credit sits just above the panel on every screen, as the licence requires.

---

## 1. Open: Starting a Trip

<img width="1000" alt="Flow 1, starting a trip: the Start, Home, no-GPS fallback and Resume trip screens" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-01.png?raw=true" />

**Start (S0).** The [first question](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/HomeAndSearch.swift#L170) the app asks is "Where are you starting?", with two choices: **Outdoors** (find me with GPS) or **Indoors** (choose the room I'm in). We ask this before anything else because GPS is unreliable inside buildings. A fix taken inside GG Brown can be off by tens of metres, and a route that starts in the wrong hallway is worse than no route at all. Asking first means nobody relies on GPS indoors by accident. Choosing Indoors goes straight to the room picker.

**Home (S1).** The [home panel](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/HomeAndSearch.swift#L21) holds a single large "Where to?" field and a small "From Current location" line underneath, which the user can tap to change the start. The map above shows the whole mapped area with the user's position. We kept Home to one action because almost every trip begins with choosing a destination.

**No GPS fallback (S1b).** If GPS can't produce a usable fix within 10 seconds, or the fix is less accurate than 20 m, the panel [changes to "We can't find your location"](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/HomeAndSearch.swift#L80) with one button: **Choose a room**. The app never guesses a start from a bad fix. It tells the user why it needs help and offers the one action that gets them moving.

**Resume trip (S1a).** If the app was closed in the middle of a trip within the last two hours, Home shows a [Resume trip row](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/HomeAndSearch.swift#L57) under the search field, with the destination and the time left. One tap [restores the trip](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L585) at the step where it was left. Picking a new destination discards the saved trip instead. Students often lock their phone or switch apps between classes, so losing the trip would mean planning it again. In testing, all four participants resumed a trip after reopening the app (Task 10) with the expected three taps.

## 2. Plan: Choosing Where to Go

<img width="1000" alt="Flow 2, selecting a location: search results for rooms and buildings, and the route preview" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-02.png?raw=true" />

**Search (S2).** Tapping "Where to?" opens a [search sheet](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/HomeAndSearch.swift#L92) with the keyboard already up. Results update as the user types. A room shows as "Room 2114" with its building's full name underneath, and a building shows its name with the word "Building". Search matches room numbers, building codes, full names and nicknames, so "dow 21", "2114" and "GG Brown" all find what the student means ([`searchResults`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L289)). Pressing Return picks a result only when exactly one matches, so the app never silently chooses between two rooms with the same number. When nothing matches, the list says "No matching rooms" instead of going blank (S2a).

**Choosing a start (S2c).** The same sheet doubles as the start picker. Its first row is "Current location", followed by the same room search. One component for both keeps the behaviour identical. A student who has learned how to find a destination already knows how to find a start.

<img width="1000" alt="Flow 3, handling location issues: a start off the mapped area and an estimated indoor start" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-03.png?raw=true" />

**Location problems.** When the start or destination can't be used, the [route panel turns into a failure panel](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L48). It states the problem in plain words, such as "No route from here fits your accessibility settings" or "You're already here", and offers **Change start**, **Change destination**, and a way back to the previous route if there was one. Every failure has a way out on screen. The two other screens in this flow, a start outside the mapped area (S2d) and an estimated indoor start (S2e), belong to the stretch goals and are design only.

## 3. Review: Comparing Routes

<img width="1000" alt="Flow 4, comparing routes: Fastest, Balanced and Stay Indoors options with weather reasons" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-04.png?raw=true" />

The [Route screen](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L29) is where A2B's main feature, context-aware routing, becomes visible. The map draws the selected route across buildings and floors. The panel is ordered from the most important information to the least:

1. **Summary.** The [trip time](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L129) in large type, then the time spent outside and the arrival time, then a **"Why:"** line that explains the selected route in numbers, such as "Rain now: +1 min, 3 min less outside". The [explanation](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L155) comes from fixed templates filled in with the route's own measurements, never from a language model, so it can't contradict the route.
2. **Presets.** [Three buttons](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L169), **Fastest**, **Balanced** and **Stay Indoors**, choose what matters most. The active one is filled in blue. When bad weather has produced alternatives without the user asking, Balanced shows as selected, because that's how the alternatives were ranked.
3. **Options.** Each route is a [card](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L218) titled **Recommended**, **Fastest**, **All indoors** or **Alternative**, with its time and a one-line trade-off. Tapping a card selects it and redraws the route on the map. When there is nothing to compare, the baseline appears alone as "Fastest route".
4. **Start, destination and Preferences.** These are listed below the options because they are set already and rarely change at this point.
5. **Go.** A full-width button at the very bottom, where the thumb rests.

The order follows the questions a student asks: how long will this take, and what do I give up for it? Time and the trade-off therefore come first. The baseline route is on screen the moment the destination is chosen, and the alternatives appear when ranking finishes, so the user can press Go at any moment without waiting.

### Route Preferences and Accessibility

<img width="1000" alt="Flow 5, route preferences and accessibility: the Route preferences sheet, a typed preference applied, and wheelchair-accessible routing" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-05.png?raw=true" />

The [Preferences button](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L79) opens the [Route preferences sheet](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L272). The button also names the settings that are active, for example "Preferences &middot; Keeping you indoors &middot; Wheelchair accessible", so a route that changed has a visible cause. The sheet holds two things:

- **"In your own words."** A [text field](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L312) where the student types what they want, such as "keep me indoors, it's cold". Example phrases sit underneath. When the user taps **Apply Changes**, the route screen shows "Reading your preference" while a language model [turns the text into a preset and modifiers](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L376), and the routes re-rank. The user's own words stay in the field, so changing the preference means editing the text and applying again. If the service doesn't answer, the previous preference stays in place and the preset buttons still work.
- **Wheelchair accessible.** A [switch](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L402) described as "Uses accessible entrances, ramps, and elevators. Never stairs." It is a hard rule: every option obeys it, and if no route qualifies the app says so instead of quietly falling back to one with stairs. When it is off, any option that uses stairs carries an amber [**"Not wheelchair accessible"**](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L235) label.

Both parts of this sheet were redesigned after testing. The previous version had a separate "Edit wording" step, "Did you mean&hellip;?" suggestions, and a switch labelled "Step-free route". See [Change 2](#change-2-simplified-route-preferences).

## 4. Navigate: Following Directions

<img width="1000" alt="Flow 7, following directions: outdoor step, indoor step, final leg and the expanded steps list" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-07.png?raw=true" />

The [Navigate screen](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L5) splits guidance into a green banner at the top and a panel at the bottom. The map between them zooms in to the current step, shows only that step's floor plan, and marks the route already walked.

**The direction banner.** The [banner](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L53) shows the current instruction in large type, such as "Turn left toward room 1370", with its distance and floor label. Outdoors it also shows the next step. Tapping the banner [expands it into the list of remaining steps](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L101). The list used to be a separate Directions tab that half our testers never found ([Change 5](#change-5-simplified-directions)). If GPS goes quiet outdoors, the banner says "Waiting for GPS" instead of showing a position that is out of date.

**The bottom panel.** The [panel](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L117) shows the time and steps left in large type, with an **End trip** button in red at the top right. Under them are the buttons for the current leg. The buttons depend on where the user is:

- **Outdoors** ([buttons](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L187)), GPS moves the steps along by itself. The buttons are **I'm inside**, which overrides automatic entrance detection, **Reroute from here**, and **I've arrived** when the destination is outdoors.
- **Indoors** ([buttons](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L201)), GPS isn't trusted, so the user moves through the steps by tapping. The main button names a landmark the user can check, **I'm near 1370**, instead of a generic "Next". A room number is something a student can read off the wall, so the tap confirms where they are, not just that they want the next line of text. **I'm outside** and **I've arrived** appear when they apply.
- **Last confirmed: near 1370.** Indoors, the panel shows the [last checkpoint the user confirmed](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L137), and the map shows a marker there instead of a moving dot. The app only knows the last step confirmed indoors, so showing a live-looking dot would claim more than it knows. Post-test responses showed this distinction needed to be clearer ([Change 7](#change-7-clearer-indoor-navigation)).

**Off route and a different door.** When GPS shows the user has walked away from an outdoor route, the banner switches to "Off route &middot; Finding a new route from here&hellip;" and the step buttons are hidden until the new route arrives (S4i). When GPS puts the user next to a door of the destination building that isn't on the route, the panel asks ["Did you go in a different door?"](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L159) with **Yes, reroute from this door** and **No, keep my route** (S4j). After any reroute, a short notice states how much time it added, for example "Route updated. +1 min".

**Ending a trip.** **End trip** asks for [confirmation](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L37) ("End this trip?" with **End trip** and **Keep navigating**), because one accidental tap would throw away the trip. We used an alert rather than an action sheet because iOS 26 shows an action sheet as a popover that hides its cancel button. While guidance is on screen, the phone doesn't auto-lock.

### Something Wrong? Fixing Your Location and Blocked Paths

<img width="1000" alt="Flow 8, fixing your location: I'm somewhere else lists nearby rooms and doors" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-08.png?raw=true" />

<img width="1000" alt="Flow 9, reporting a blocked path: choose the blocked step, then the rerouted route or a kept route" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-09.png?raw=true" />

Every problem during a trip starts from one place: the **Something wrong?** link at the bottom of the Navigate panel. It opens a [sheet with two choices](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L219):

- **I'm lost** opens [I'm somewhere else](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L283) (S4g). It lists the rooms along the route as landmarks, and the doors of the destination building under "Different door". Picking one [reroutes from there](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L763). We list nearby landmarks rather than a full room search because someone who is lost can see the room numbers around them, but doesn't know which of 200 rooms to search for. All four testers corrected their location with the expected four taps (Task 14).
- **Path blocked** asks ["Which step is blocked?"](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L240) and lists the remaining steps, numbered. Tapping one [reports that part of the route](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L731) and reroutes around it straight away (S4e). The blocked section stays excluded for the rest of the trip. If there's no other way, the route is kept and the panel says "Every way from here passes something you reported blocked. Keeping your current route." (S4f). Students describe a blockage by where it is on their route ("the hallway after the stairs"), not by a map ID, so the list uses the steps they are already reading. This flow replaced a "Path blocked" item hidden in a More menu that one tester never found ([Change 3](#change-3-simplified-navigation-controls) and [Change 6](#change-6-clearer-blocked-path-reporting)).

## 5. Arrive

<img width="1000" alt="Flow 11, completing the trip: You've arrived, Not here? Continue directions, and automatic arrival outdoors" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-11.png?raw=true" />

The [arrival screen](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/HomeAndSearch.swift#L204) says **You've arrived** in large green type with the destination's name, a **Finish trip** button, and a secondary button, **Not here? Continue directions**. For an outdoor destination, arrival is detected automatically once GPS has kept the user within 15 m of it for five seconds (S6a). For a room, the student confirms with I've arrived, because the app can't see that they are at the right door. If they confirmed too early, Not here? Continue directions [puts them back on the last step](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/TripModel.swift#L551) without replanning. This button used to say "Resume directions", which one tester read as "start over" ([Change 4](#change-4-clearer-arrival-and-recovery)).

## The Map

[`MapCanvas`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/MapCanvas.swift#L79) draws the whole map in a single SwiftUI `Canvas`. From the bottom up, it draws the building outlines, the georeferenced floor-plan images, the outdoor paths, the building labels, any blocked sections in red, the route, and finally the user's position or last checkpoint. During guidance the route is drawn in three colours: grey for the part already walked, blue for what is left, and green for the current step, drawn last so a route that doubles back can't hide it. It is drawn by us rather than with MapKit because MapKit has no indoor floor plans for these buildings, and the route has to sit precisely on hallways that only exist in our own map data. During guidance only the current floor's plan is drawn, so a route that changes floors never shows two plans stacked on top of each other. Building labels show only when zoomed out, where they help orient the user. When zoomed in, they would cover the floor plans' own room numbers. The [`MapScene`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/MapCanvas.swift#L7) is prepared once at launch, so nothing is decoded while the map is moving.

## Designed but Not Built

The UX flow also includes screens for the two stretch goals. They exist in the Figma prototype only.

<img width="1000" alt="Flow 6, transit options: walk or bus, walk to the stop, and the bus ride" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-06.png?raw=true" />

**Walk or bus (S3f, S4k, S4l).** A route option that combines walking with a Magic Bus ride, guidance to the stop, and a ride screen that warns before the user's stop.

<img width="1000" alt="Flow 10, indoor positioning and ending a trip: live indoor position, a missed turn, and the end-trip confirmation" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/flow-10.png?raw=true" />

**Indoor positioning (S2e, S4m, S4n, S6b).** An estimated position from the phone's motion sensors, a "Fix my location" step for when it drifts, missed-turn detection, and automatic arrival indoors. The End-trip confirmation in this flow is built. The indoor positioning screens are not.

---

## Usability Testing

### Method

We ran a moderated usability test on the Figma prototype with four participants. Each session had one teammate running the test and another recording it. Participants were given 17 tasks covering the whole trip: finding a route, understanding and choosing between options, setting preferences and accessibility, following directions, recovering when something goes wrong, and arriving. For each task we counted the taps taken against the expected number, and whether the participant finished. A short questionnaire followed each session.

| Tester | Recorder | Participant | Recording |
|---|---|---|---|
| James | William | P1 | [Video](https://youtu.be/qb2ASQjUHE8) |
| James | William | P2 | [Video](https://youtu.be/VbicNDmnNto) |
| Mahima | Jason | P3 | [Video](https://youtu.be/5yRgMZKaseQ) |
| Jason | Mahima | P4 | [Video](https://youtu.be/cpCadkB6k9Y) |

Highlights from all four sessions: [best-of moments](https://youtu.be/Xd79jX1vZ1w). Timestamps below refer to this video.

### Quantitative Results

Average taps count successful attempts only and are rounded.

| Task | Description | Expected taps | Average taps | Completed |
|---|---|---|---|---|
| 1 | Find route to EECS 1005 | 3 | 4 | 3/4 |
| 2 | Explain recommended route | 1 | 1 | 3/4 |
| 3 | Identify buildings and floors | 0 | 0 | 4/4 |
| 4 | Select fastest route | 2 | 2 | 3/4 |
| 5 | Select more-indoor route | 2 | 2 | 3/4 |
| 6 | Set indoor route preference | 3 | **7** | 4/4 |
| 7 | Edit preference wording | 3 | 3 | **2/4** |
| 8 | Find wheelchair-accessible route | 2 | 2 | 3/4 |
| 9 | Start recommended route | 4 | 4 | 4/4 |
| 10 | Resume trip after reopening app | 3 | 3 | 4/4 |
| 11 | Identify last confirmed location | 0 | 0 | 4/4 |
| 12 | View remaining directions | 2 | 2 | **2/4** |
| 13 | Report blocked path and reroute | 4 | **8** | 3/4 |
| 14 | Correct current location | 4 | 4 | 4/4 |
| 15 | Complete trip and confirm arrival | 2 | 3 | 4/4 |
| 16 | Resume directions after arrival | 1 | 1 | 3/4 (one gave up after 22 taps) |
| 17 | End trip early | 3 | 4 | 4/4 |

Overall, **57 of 68** task attempts succeeded, and **8 of 17** tasks were completed by every participant. Starting a trip, resuming one, correcting a location and ending a trip all went to plan. The problems clustered in five places: preferences (Tasks 6 and 7), accessibility (Task 8), finding the remaining directions (Task 12), reporting a blocked path (Task 13), and recovering after arrival (Task 16).

### What We Learned

- **Preferences.** The difference between typing a preference, seeing how the app read it, and editing it was not clear. Everyone managed to set an indoor preference, but it took more than twice the expected taps. Only half could change the wording afterwards, because "Edit wording" was a separate step they didn't expect.
- **Accessibility.** Several participants missed the "Step-free" switch, and some chose the "Fewer floor changes" route believing it was the wheelchair-accessible one. Our wording told people what the route avoids, not who it is for. Worse, it let them believe a route was accessible when it wasn't.
- **Navigation controls.** The Navigate screen had two different "More" buttons that opened different menus. "Path blocked" was hidden in one of them, so the action a student most needs when something goes wrong was the hardest to find.
- **Arrival recovery.** One participant read "Resume directions" as "restart the trip" and spent 22 taps trying to get back on track.
- **Indoor navigation.** Questionnaire answers showed participants weren't sure how the app knew where they were indoors. The interface didn't separate "the last place you confirmed" from live tracking clearly enough.

### Changes Made

Each change below links the finding to what we changed and where it is in the code. The left image is the prototype that was tested, and the right image is the redesign.

#### Change 1: Simplified Route Planning

<img width="260" alt="Before: route schematic with Why this route, Other routes and Preferences as separate rows" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-1-before.png?raw=true" /> <img width="260" alt="After: one map-based route panel with time, explanation, options, start and destination" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-1-after.png?raw=true" />

Tasks 1, 4 and 5 (finding a route, and choosing the fastest or the more-indoor option) each had one participant who didn't finish. The tested design spread route planning across a schematic diagram, a "Why this route?" row, an "Other routes" page and a "Preferences" row. We merged them into [one map-based Route panel](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L29). The real route is drawn on the map, every option is visible at once, and the "Why" explanation is always shown rather than behind a tap.

#### Change 2: Simplified Route Preferences

<img width="260" alt="Before: Route preferences with a Step-free route switch and a Set preference button" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-2-before.png?raw=true" /> <img width="260" alt="After: In your own words field, Wheelchair accessible switch and Apply Changes" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-2-after.png?raw=true" />

Task 6 took 7 taps against 3 expected, only 2 of 4 participants finished Task 7, and Task 8 showed the step-free option being missed (best-of 1:36, 2:34 and 3:14). We removed "Edit wording" and the "Did you mean: More Indoors?" suggestions. The typed preference now [stays in the field and is edited in place](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L293), and the app interprets it automatically. "Step-free route" became [**Wheelchair accessible**](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L283), with a description of what it guarantees. Any option that isn't accessible now [says so explicitly](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/RouteScreen.swift#L235), so "Fewer floor changes" can no longer be mistaken for an accessible route.

#### Change 3: Simplified Navigation Controls

<img width="260" alt="Before: Navigate screen with a top More button, Directions and More rows" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-3-before.png?raw=true" /> <img width="260" alt="After: green direction banner, End trip button and a Something wrong? link" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-3-after.png?raw=true" />

Two "More" buttons with different contents confused participants (best-of 0:00), and Task 13 took 8 taps against 4 expected, with one participant not finishing. We removed the duplicate controls. **End trip** [moved onto the main panel](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L125), and every kind of trouble now starts from one visible [**Something wrong?**](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L148) link. The usability report proposed renaming More to "Help". We chose "Something wrong?" instead, because it describes the situation the user is in rather than the kind of menu.

#### Change 4: Clearer Arrival and Recovery

<img width="260" alt="Before: arrival with a Resume directions action" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-4-before.png?raw=true" /> <img width="260" alt="After: You've arrived with Finish trip and Not here? Continue directions" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-4-after.png?raw=true" />

In Task 16, one participant gave up after 22 taps because "Resume directions" sounded like starting over (best-of 3:42). The button now reads [**Not here? Continue directions**](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/HomeAndSearch.swift#L214). It names the situation ("not here") and the result ("continue"), so the user knows they won't lose their place.

#### Change 5: Simplified Directions

<img width="260" alt="Before: a separate Directions page listing every step" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-5-before.png?raw=true" /> <img width="260" alt="After: the direction banner expanded into the remaining steps" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-5-after.png?raw=true" />

Only 2 of 4 participants could find the remaining directions in Task 12 (best-of 4:32). They looked at the current instruction, not at a separate Directions tab. We removed the tab and made the [direction banner expand into the step list](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L101) when tapped. The list now opens from the place people were already looking.

#### Change 6: Clearer Blocked-Path Reporting

<img width="260" alt="Before: Path blocked form with a suggested start and suggested blocked passage" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-6-before.png?raw=true" /> <img width="260" alt="After: a detour found with the added time" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-6-after.png?raw=true" />

The tested "Path blocked" form asked users to confirm a suggested start and a "suggested blocked passage", in terms that meant little to them. The redesign asks [**Which step is blocked?**](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L240) and lists the user's own remaining steps. The redesign mockup asked users to confirm the detour ("Use this route") before switching. In the built app, choosing a step reroutes straight away and then shows the added time ("Route updated. +2 min"). Someone standing at a locked door wants a way around it, not another decision, and the time notice still tells them what the detour costs.

#### Change 7: Clearer Indoor Navigation

<img width="260" alt="Before: route schematic diagram" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-7-before.png?raw=true" /> <img width="260" alt="After: the route drawn on the real floor plan with a last-confirmed checkpoint" src="https://github.com/lei-json/a2b/blob/master/docs/wiki/ui/change-7-after.png?raw=true" />

Questionnaire answers showed participants didn't understand how the app knew their indoor position. The tested design drew an abstract schematic of the route. We replaced it with the real floor plans, drawn by [`MapCanvas`](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/MapCanvas.swift#L79), so the route can be matched against the hallways the student sees. Indoors, the panel now states ["Last confirmed: near 1370"](https://github.com/lei-json/a2b/blob/5be869fcab486de590e192cacd08f57ad4f4a7f0/app/A2B/A2B/NavigateScreen.swift#L137) and the map marks that checkpoint instead of a live dot. Each step's button names the room the user should be near, so the way the app tracks progress indoors (the user confirms landmarks) is visible in the interface itself.

### Lessons Learned

Four principles came out of the test and guided the final design. **Prefer direct interactions:** edit text where it is rather than through a separate "Edit" step. **Name accessibility plainly:** "Wheelchair accessible" is understood where "Step-free" is not, and a route that isn't accessible should say so. **One control per job:** duplicate buttons with different menus cost more than they save. **Put critical actions in plain sight:** "End trip" and "Something wrong?" are on the main screen because a student who needs them is usually in a hurry.

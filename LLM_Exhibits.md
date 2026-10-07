# LLM Exhibits

## a. One-Page Audit Table

| Exhibit Name | Key Criticisms Identified | Adjustment Made | Final Outcome |
| :--- | :--- | :--- | :--- |
| E-A - Stakeholder Pain Points | G-A noted that some identified pains were workarounds rather than independent problems, and multimodal/transit needs were overstated as primary pains rather than constraints. | Re-framed problems to focus on campus-specific local knowledge breaking down (indoor orientation, undiscoverable routes), treating weather/transit as contextual constraints. | A clear hierarchy of problems anchoring the MVP on indoor navigation and local routes. |
| E-B - Stakeholder Desires and A2B Solution Hypotheses | G-B stressed the need to distinguish directly expressed desires (simple maps, live transit) from inferred solutions (room-to-room routing, unified multimodal optimization). | Clarified the evidentiary chain (behavior → pain → need → hypothesis) and elevated "complex routing, simple presentation" to a core design principle. | Validated that the indoor routing graph is the correct solution hypothesis, while unified multimodal optimization remains a hypothesis to test. |
| E-C - Deeply Embedded AI Product Concept | G-C argued the concept was too broad for an MVP. Including weather, transit, personalization, and indoor navigation simultaneously is unrealistic. AI cannot safely invent floor connections. | Separated route calculation from interpretation. Consolidated features into three core systems and restricted MVP to verified routes with basic weather/preferences. | A narrowed MVP that selects a destination, generates manually verified routes, applies context, recommends a route, and explains the tradeoff. |
| E-D - Final Feature List | (Incorporated G-C feedback) Required clear separation of core features necessary for the MVP from conditional capabilities. | Separated core MVP (Verified Campus Network, Classroom-to-Classroom Navigation) from conditional capabilities (Transit, Route recovery, Automatic learning). | A prioritized feature set with a highly scoped and realistic first release ready for capacity analysis. |
| E-E - Scope and Rigorous-Feature Analysis | G-D found that the original analysis double-counted shared architectural dependencies across story arcs, which artificially inflated the scope. | Separated Rigorous Features from shared architectural dependencies. Identified the Pathfinding Engine as the shared Pivotal Node. | A common foundation established where the shared routing infrastructure is built once, and context/transit layers act as downstream consumers. |
| E-F - Stretch Goal 1: Context-Aware Route Selection | G-E identified the risk of state coupling; stretch features mutating canonical base routes would cause cascading failures if weather or NLP fails. | Established a one-directional state boundary. Stretch layers are constrained to return rankings without overwriting route data, with fallback to default routing. | High architectural leverage achieved. Context-aware routing operates safely as an optional fail-soft enrichment layer. |
| E-G - Stretch Goal 2: Transit-Aware Route Comparison | G-E highlighted the runtime dependency risk if SG2 requires SG1 to succeed first, or if transit data failures break base navigation. | Enforced independence from SG1. Ensured transit remains optional side information that disappears gracefully upon failure. | Multimodal comparison integrated safely without compromising the base routing system's reliability. |

## b. One-page summary of each Exhibits E-A to E-G and G-A to G-E

### Exhibit E-A — Stakeholder Pain Points
Exhibit E-A identifies the navigation problems found across the five stakeholder interviews and establishes the user problem A2B is trying to solve. The strongest finding is complex indoor navigation, reported across all five interviews. Students struggle once they enter large or interconnected campus buildings because of confusing corridors, basements, inconsistent floor numbering, difficult-to-find classrooms, and unclear entrances and exits. This suggests that existing navigation often succeeds at getting students to a building but breaks down when they need to navigate inside it.

A second major problem is that useful indoor shortcuts are difficult to discover. Four of five interviewees described behavior related to indoor cut-throughs or campus-specific routes. Students generally learn these through trial and error, physical signs, friends, or repeated experience rather than through navigation apps. This creates a gap between the routes students eventually learn from experience and the routes digital navigation systems actually expose.

Weather adds another dimension. Four of five interviewees changed how they traveled because of cold, rain, or snow. They might walk through buildings, wait for a bus, leave earlier, or otherwise accept a different route to reduce outdoor exposure. The exhibit therefore treats weather not as an unrelated problem but as a routing constraint that changes which valid route is desirable. 

Transit introduces additional uncertainty. Three of five interviewees reported problems such as inaccurate arrival estimates, delays, overcrowding, buses going out of service, and skipped stops. More broadly, students balance several factors when deciding how to travel: time, weather, indoor access, convenience, transit availability, and reliability. The interviews therefore do not support the assumption that the mathematically shortest route is always the route a student actually wants.

Finally, changing conditions such as construction, crowds, and busy passing periods can reduce a route's usefulness, although these concerns were less consistently reported. Across all of these problems, students compensate through manual workarounds: following signs and arrows, asking other people, FaceTiming friends, visiting buildings in advance, using trial and error, and eventually relying on experience.

### Exhibit G-A — Senior PM Critique of Pain-Point Identification
Exhibit G-A reviews E-A from a senior product-management perspective and asks whether the pain points are actually supported by the interviews or whether the team has allowed its proposed solution to influence its interpretation of the research.

The critique concludes that the strongest validated problem is indoor and campus-specific navigation. Confusing interconnected buildings, mismatched floor numbers, basements, difficult corridors, rooms, and entrances appear repeatedly in the interviews. This should therefore anchor both the MVP and the value proposition. The closely related problem of reaching a building but still being unable to find the correct classroom should be elevated and potentially combined with indoor navigation into a single overarching problem: existing navigation stops at the building when students actually need door-to-door guidance. 

Indoor shortcuts are also strongly supported, although the critique recommends more precise language. Instead of implying that students simply cannot discover shortcuts, the stronger claim is that campus-specific indoor routes and connections are difficult to discover digitally.

Weather remains valid but should not be treated as a separate problem equal in importance to indoor navigation. It changes which route students prefer and is therefore a contextual routing constraint. Transit is also supported, but the evidence most directly establishes transit uncertainty—bad ETAs, delays, crowding, and skipped stops—rather than proving that students explicitly demand sophisticated walking/transit optimization.

The critique also separates actual pains from evidence of those pains. Asking friends, following signs, and learning through trial and error are workarounds, not necessarily independent user problems. Similarly, multimodal travel exists, but the team should avoid assuming that “fastest” is always the objective because weather, convenience, and reliability also matter. Crowding and construction are real but weaker findings and should remain secondary.

The final PM synthesis reduces the broad list to a clearer hierarchy: one central problem—navigation breaks down when campus-specific local knowledge becomes necessary—with three major manifestations: indoor orientation/room finding, undiscoverable local routes and entrances, and context-sensitive route choice involving weather/transit.

### Exhibit E-B — Stakeholder Desires and A2B Solution Hypotheses
Exhibit E-B converts the stakeholder problems from E-A into desired capabilities and possible A2B responses, while carefully distinguishing what students directly expressed from what the team inferred as a potential solution.

The clearest directly supported desire is simple, easy-to-follow navigation. Students value straightforward maps and directions rather than complicated interfaces. They also value campus-specific knowledge, including useful entrances, exits, shortcuts, and building connections. A2B could therefore combine a simple presentation with information that ordinary mapping systems often lack. Live visual transit information is another directly supported desire: some interviewees specifically valued being able to see where buses physically were rather than relying only on textual arrival estimates.

Other capabilities are strongly supported but are more accurately described as inferred product opportunities. One is classroom-to-classroom navigation. Students repeatedly described reaching the right building but struggling with the room, floor, corridor, entrance, or internal route. They did not necessarily explicitly request a room-to-room navigation system, but their problems strongly suggest that such a system could be useful.

Weather-aware routing follows the same pattern. Students clearly change their behavior during rain, snow, and cold, suggesting that A2B could reduce outdoor exposure when selecting among routes. Likewise, interviewees demonstrate multimodal behavior involving walking, buildings, and buses. A2B could potentially compare those options and provide a route suited to the user's circumstances. Routes that respond to changing conditions are another possible extension. 

The exhibit makes an important distinction about evidence. Simple maps, entrance information, live bus locations, and campus-specific guidance are directly supported by interview comments. Room-to-room navigation and weather-aware routing are strongly inferred from observed problems. Unified multimodal optimization, adaptive rerouting, and embedded AI are A2B's solution hypotheses rather than features explicitly requested by interviewees.

### Exhibit G-B — Senior PM Critique of Desire/Gain Identification
Exhibit G-B reviews E-B and focuses on whether each proposed “desire” was actually expressed by stakeholders or inferred by the A2B team.

Room-to-room indoor navigation is considered a strong product requirement, but the exhibit notes that not every interviewee literally requested a digital room-to-room navigation system. Instead, repeated problems finding rooms, corridors, floors, and entrances make this a strong inferred desire. Campus-specific shortcuts are even more directly grounded because students already use these routes and describe learning them manually.

“Insider guidance” is also useful but should be described carefully. Students clearly rely on people, signs, help desks, trial and error, and local knowledge. The product interpretation is to digitize that knowledge. The evidence does not establish that all interviewees explicitly requested “human-like insider guidance.”
Weather-aware routing is similarly a strong inference from observed behavior. Students change their routes because of weather, but they did not necessarily ask an app to automatically optimize around it. Live bus locations, by contrast, have strong direct support: participants explicitly value seeing where buses physically are. A2B should use transit information to support route decisions without turning itself into another dedicated bus application. 

The largest inference is the idea of one optimized route combining walking, indoor routes, and buses. Students demonstrate multimodal behavior, but that does not mean they explicitly requested a unified optimization engine. That is A2B's product hypothesis and should be tested rather than presented as an interview finding.

The exhibit also elevates simplicity from an isolated feature into a design principle: “Complex routing, simple presentation.” Adaptive rerouting remains a reasonable but under-validated future hypothesis.

The central PM lesson is to use the chain:
Observed behavior → validated pain/desire → user need → A2B solution hypothesis.
For example, students learning EECS/GGBL shortcuts through trial and error is the observation; digital tools failing to expose those connections is the pain; reliable connected-building guidance is the need; an indoor routing graph is A2B's proposed solution. 

### Exhibit E-C — Deeply Embedded AI Product Concept
Exhibit E-C defines what the intelligent core of A2B should actually be. Instead of creating several disconnected AI features or attaching a chatbot to a normal map, the exhibit proposes one intelligent routing system. The key question is whether A2B can take several physically valid campus routes and use campus knowledge, current conditions, and user preferences to recommend and explain the route that makes the most sense.

The concept has three major parts. First is the Trusted Campus Network. A2B should build and verify a network covering the LCSIB–BBB–Dow–GGBL–EECS micro-campus, including rooms, entrances, hallways, stairs, indoor connections, and outdoor paths. This verified information determines which routes physically exist. Critically, AI should not invent building connections. The trusted network and normal routing logic establish route validity.

Second is Context-Aware Route Intelligence. Once the routing system generates valid candidate routes, A2B can compare them using travel time, indoor/outdoor exposure, weather, and explicit user preferences. Users might choose Fastest, Stay Indoors, Avoid Bus, or Balanced, while natural-language requests such as “keep me inside today” can provide temporary context. AI's role is especially useful in interpreting these requests, balancing competing preferences, and explaining why one route is better suited to the situation.

Third is Adaptive Guidance and Feedback. A2B should provide simple classroom-to-classroom instructions and collect structured reports such as Locked Entrance, Route Inaccessible, Wrong Connection, and Confusing Directions. Live route recovery should only become important if indoor positioning is accurate enough to reliably detect deviations. Automatic preference learning and crowdsourced updates should come later.

The MVP is intentionally narrow: LCSIB–BBB–Dow–GGBL–EECS. A student chooses a destination, the system generates verified routes, considers weather and a few explicit preferences, recommends one, and explains the tradeoff. 

The complete conceptual flow is:
Verified paths → candidate routes → context and preferences → intelligent route selection → simple explanation → feedback.

### Exhibit G-C — Senior Product Manager Critique of Deeply Embedded AI
Exhibit G-C evaluates E-C and asks a more demanding question: what is the smallest version of A2B that actually proves embedded AI improves navigation?

The critique supports E-C's basic direction. AI should participate in routing decisions rather than simply appear as a chatbot. However, the original concept is closer to A2B's long-term vision than a realistic first product. Weather, transit, personalization, localization, rerouting, feedback learning, and indoor navigation cannot all be treated as equally essential MVP requirements.

The strongest capability is Context-Aware Route Planning. Traditional routing should determine which paths are physically possible and calculate measurable characteristics such as travel time and outdoor exposure. AI becomes valuable when interpreting less structured intent such as “I'm late” or “keep me inside.” The recommended separation is therefore route calculation versus route interpretation.

The “AI Insider Navigator” is valuable, but it depends on trustworthy indoor data. AI cannot safely invent hallways, floor connections, or entrances. Therefore, the GGBL–Dow–EECS network should be manually created and verified first. Likewise, personalization should initially use explicit options such as Fastest, Stay Indoors, Avoid Bus, and Balanced rather than attempting automatic long-term learning. 

Weather should be merged into context-aware routing rather than treated as a separate AI system. Transit should remain limited because reliable multimodal comparison adds substantial complexity and uncertainty. Route recovery depends heavily on indoor positioning and should not be promised until its accuracy is demonstrated. Feedback should initially be structured, with AI potentially identifying patterns later rather than automatically rewriting the trusted network.

The seven ideas are ultimately consolidated into three systems: Trusted Campus Network, Context-Aware Route Intelligence, and Adaptive Guidance/Learning.

The recommended MVP is straightforward: select a destination, generate several verified routes, use weather plus a small number of preferences to recommend one, and explain the tradeoff.

### Exhibit E-D — Final Feature List
Exhibit E-D turns the product concept into a prioritized feature set, separating what belongs in the core MVP from conditional capabilities and later expansion.

The core begins with a Verified Campus Network covering LCSIB, BBB, Dow, GGBL, and EECS. The network contains rooms, entrances, hallways, stairs, indoor building connections, and outdoor paths. On top of this, Classroom-to-Classroom Navigation moves A2B beyond ordinary building-level directions by guiding a student to the actual room. The system must also generate multiple valid Indoor and Outdoor Route Options, including building cut-throughs and campus-specific shortcuts. 

The next group of features determines which valid route to recommend. Context-Aware Route Selection compares travel time, outdoor exposure, weather, and user preferences instead of automatically selecting the shortest route. Explicit preferences include Fastest, Stay Indoors, Avoid Bus, and Balanced. A Natural-Language Trip Preference feature allows temporary requests such as “keep me inside today” or “I'm late, give me the fastest route.” Weather becomes another routing input, allowing A2B to favor indoor routes during rain, snow, or cold when appropriate.

The system should then provide an AI Route Explanation, clearly stating why a route was selected and communicating tradeoffs—for example, explaining that a route takes one additional minute but keeps the student mostly indoors. Simple Turn-by-Turn Guidance hides the complexity of the underlying route, while Structured Route Feedback allows users to report concrete problems. 

Two capabilities are explicitly conditional. Transit can be incorporated where reliable, but the first version should not depend on transit to demonstrate A2B's core value. Route recovery is also conditional on sufficiently accurate indoor positioning.
Later features include automatic preference learning, AI-assisted analysis of repeated feedback, expanded campus coverage, more complete multimodal routing, and hallway-level live rerouting. 

### Exhibit E-E — Scope and Rigorous-Feature Analysis
Exhibit E-E evaluates the project's candidate story arcs using a target capacity of four Rigorous Features and asks which functionality provides the strongest base scope versus which functionality should become a stretch goal.

The original analysis considered three main arcs. Indoor Classroom-to-Classroom Navigation had a weight of 100 and initially contained two Rigorous Features: Verified Campus Network and Indoor-Outdoor Pathfinding Engine. Context-Aware Route Selection had a weight of 60 and three features: Weather Data API, Context-Aware Route Ranking Engine, and Natural-Language Preference Interpreter. Transit-Aware Route Comparison had a weight of 40 and two features: Campus Transit Data API and Multimodal Route Comparison Engine. A fourth, very low-priority Changing-Conditions Route Adaptation arc was also represented.

The first calculation made Indoor Classroom-to-Classroom Navigation the strongest base-scope candidate, followed by Context-Aware Route Selection and Transit-Aware Route Comparison. Starting from indoor navigation, adding context awareness required three new features, while transit required two. 

The exhibit was then updated to account for shared architectural dependencies. Context-Aware Route Selection cannot operate by itself: it also needs the Verified Campus Network and Indoor-Outdoor Pathfinding Engine because a ranking engine needs actual routes to rank. Transit comparison similarly needs those shared base capabilities before it can compare walking/indoor routes with transit.

This changed the apparent scoring. Transit-Aware Route Comparison contained four total features once its base dependencies were included, Indoor Navigation contained two, and Context-Aware Selection contained five. More importantly, the expansion costs became clearer. If Indoor Navigation is already implemented, Context-Aware Selection costs three net-new features, while Transit-Aware Comparison costs two. Conversely, adding Indoor Navigation after either dependent arc costs zero because those base capabilities would already exist. 

The practical interpretation is that the project has a shared routing foundation. Feature counts should distinguish total dependencies from genuinely new work rather than charging every story arc repeatedly for the same routing infrastructure.

### Exhibit G-D — Pivotal Node & Rigorous Feature Architecture Audit
Exhibit G-D moves from product design into an architecture audit. It concludes that the three main story arcs contain legitimate Rigorous Features, but their original descriptions leave out important shared routing dependencies.

For Indoor Classroom-to-Classroom Navigation, the Verified Campus Network and Indoor-Outdoor Pathfinding Engine both qualify as Rigorous Features. The network is not simple stored data if it represents relationships among buildings, floors, rooms, corridors, entrances, stairs, elevators, and outdoor connections. The Indoor-Outdoor Pathfinding Engine is the pivotal node because without it the system cannot transform that topology into an actual route.

For Context-Aware Route Selection, all three proposed features remain rigorous: the Natural-Language Preference Interpreter, Weather Data API, and Context-Aware Route Ranking Engine. But the ranking engine cannot operate by itself because it needs candidate routes. Therefore, it depends on the shared campus topology and route-generation system. The Context-Aware Ranking Engine remains the arc's pivotal node because it transforms routes plus preferences/context into the selected ordering. 

The same problem appears in Transit-Aware Route Comparison. The Transit Data API and Multimodal Comparison Engine are legitimate Rigorous Features, but they also require candidate routes and pedestrian topology. The Multimodal Comparison Engine is the pivotal node because it integrates transportation alternatives.

The resulting architecture has a common foundation:
Campus Topology / Verified Campus Network → Route Generation / Pathfinding → candidate routes, after which Context-Aware Ranking and Multimodal Comparison operate as downstream consumers. 

The exhibit then makes a crucial distinction among three concepts. A Rigorous Feature is substantive functionality delivered by a CUJ. An architectural dependency is a shared capability multiple CUJs require. A Pivotal Node is the load-bearing capability whose removal prevents that particular CUJ from completing.

Counting the shared routing engine separately for every arc would artificially inflate scope. It should instead exist once as shared infrastructure.

### Exhibit E-F — Stretch Goal 1: Context-Aware Route Selection
Exhibit E-F defines Context-Aware Route Selection as the first stretch goal built on top of Indoor Classroom-to-Classroom Navigation.

The stretch goal introduces three net-new Rigorous Features: the Weather Data API, Context-Aware Route Ranking Engine, and Natural-Language Preference Interpreter. However, it does not need to rebuild the core navigation system. Instead, it reuses the Verified Campus Network, Indoor-Outdoor Pathfinding Engine, canonical candidate routes, and existing origin/destination state. This gives the stretch goal high architectural leverage. 

Its architectural role is deliberately limited: it ranks routes; it does not determine whether those routes physically exist. The base pathfinder generates valid routes. Context-aware functionality then considers weather and user intent and changes their ordering or chooses among them.

This separation creates an important state boundary. Weather information and interpreted preferences should remain separate from the canonical origin, destination, and candidate routes. The ranking system should return an ordering or selected route without rewriting the underlying route data. That prevents an optional feature from corrupting the base navigation system.

The exhibit also defines explicit failure behavior. If weather information is missing or stale, A2B should fall back to context-free/default ranking. If natural-language interpretation fails, the unusable preference should simply be ignored. If the ranking engine itself fails, the app should return to the pathfinder's original route ordering. In all three cases, navigation still works. 

The intended failure sequence is therefore:
Context unavailable → default ranking → navigation continues. 

### Exhibit E-G — Stretch Goal 2: Transit-Aware Route Comparison
Exhibit E-G defines Transit-Aware Route Comparison as the second stretch goal. It adds transit to A2B without creating a separate navigation architecture.

This expansion requires two net-new Rigorous Features: the Campus Transit Data API and the Multimodal Route Comparison Engine. Like Stretch Goal 1, it has high architectural leverage because it reuses the existing route-generation pipeline and canonical candidate routes. Transit becomes another possible route option that can be compared against existing indoor and walking routes.

The key architectural rule is that transit remains optional side information. Transit positions, ETAs, and multimodal candidates should not overwrite or become authoritative over the origin, destination, campus topology, base candidate routes, or route validity. The base routing system remains the source of truth for the underlying campus navigation.

E-G also establishes an important relationship between the two stretch goals. Although Transit-Aware Comparison may be implemented after Context-Aware Selection, implementation order must not create runtime dependency. Transit comparison should be capable of consuming the base routes directly even when weather information, natural-language preferences, or context-aware ranking are unavailable. In other words, Stretch Goal 2 must not require Stretch Goal 1 to succeed first. 

Failure is handled gracefully. If transit information is missing or stale, transit alternatives disappear and the app continues with indoor/walking navigation. If the comparison engine cannot produce a valid result, the base route remains available.

The final architectural flow becomes:
Campus Network / Topology → Indoor-Outdoor Pathfinding → Canonical Candidate Routes → optional Context-Aware Ranking → optional Multimodal/Transit Comparison → Selected Route/UI.

Weather, preferences, and transit enter from the side. The base pathfinder owns route validity; the stretch goals own route preference and comparison. 

### Exhibit G-E — Architectural Leverage & Cascading-Failure Audit
Exhibit G-E examines whether Stretch Goals 1 and 2 genuinely reuse the base architecture and whether adding them could cause failures that break the original MVP. The overall conclusion is that both stretch goals have high architectural leverage.

Context-Aware Route Selection reuses campus topology, the Indoor-Outdoor Pathfinding Engine, candidate routes, and origin/destination state while adding weather, natural-language preferences, and contextual ranking. Transit-Aware Route Comparison similarly reuses the routing foundation while adding transit information and multimodal comparison.

The main danger is state coupling. Weather API failure is low-risk if A2B simply returns to default ranking. A failed or incorrect natural-language interpretation should not alter the canonical trip state. A ranking-engine failure becomes dangerous only if context-aware ranking is the only way to select a route. Transit API failures should simply remove transit alternatives. Likewise, failure of the multimodal engine should leave walking and indoor routes untouched.

The highest-risk scenario occurs if a stretch layer overwrites the canonical candidate routes produced by the base pathfinder. The solution is to preserve those base routes and have stretch features return rankings, references, or derived alternatives instead of mutating them. Another high-risk scenario occurs if Stretch Goal 2 becomes dependent on Stretch Goal 1 merely because it was implemented later. Transit comparison must still work against the base routes when weather or NLP is unavailable.

The recommended state boundary is therefore strictly one-directional:
Campus Network / Topology → Indoor-Outdoor Pathfinding → Canonical Candidate Routes → optional Context-Aware Ranking → optional Multimodal/Transit Comparison → Selected Route/UI.

Weather, preferences, and transit enter as side inputs. The base pathfinder owns route validity; stretch layers own preference and comparison. This produces two deliberate failure behaviors:
Context unavailable → default ranking → navigation continues.
Transit unavailable → transit candidate omitted → indoor/walking navigation continues.

The final engineering decision is therefore that the three-feature SG1 and two-feature SG2 expansions are justified. Their value comes from adding substantial new behavior while reusing expensive base infrastructure. The constraint is that both remain fail-soft enrichment layers, never owners of the base routing state.

## c. Full Exhibits E-A to E-G and G-A to G-E

# **Exhibit E-A: Stakeholder Pain Points**

1. **Complex indoor navigation (5/5):** Students struggle with  
   interconnected buildings, confusing corridors, basements,  
   inconsistent floor numbering, classrooms, entrances, and exits.  
2. **Indoor shortcuts are difficult to discover (4/5):** Useful  
   building cut-throughs are often learned through trial and error,  
   signs, friends, or repeated experience rather than navigation apps.  
3. **Navigation often stops at the building level:** Students may reach  
   the correct building but still struggle to find the correct room,  
   entrance, exit, floor, or internal route. This overlaps with the  
   broader indoor-navigation problem.  
4. **Weather changes which route is desirable (4/5):** Cold, rain, and  
   snow cause students to seek indoor paths, wait for buses, leave  
   earlier, stay inside, or choose another travel option. Weather is a  
   routing constraint rather than a separate navigation problem.  
5. **Transit information can be unreliable (3/5):** Students reported  
   inaccurate arrival estimates, delays, overcrowding, buses going out  
   of service, and skipped stops.  
6. **Students balance several factors when choosing routes:** Route  
   choice can depend on time, indoor access, weather, convenience, bus  
   availability, and reliability. The interviews do not show that the  
   shortest route is always preferred.  
7. **Changing campus conditions can reduce route usefulness:**  
   Crowding, construction, temporary bus routes, and busy passing  
   periods can affect navigation decisions, but this was less  
   consistently mentioned.

Students currently work around these problems using physical signs and  
arrows, asking other people, FaceTiming friends, trial and error,  
visiting buildings beforehand, and repeated experience.

# **Exhibit E-B: Stakeholder Desires and A2B Solution Hypotheses**

1. **Simple, easy-to-follow navigation:** Directly expressed by  
   interviewees. A2B can provide one clear map and understandable  
   directions.  
2. **Campus-specific guidance, entrances, and shortcuts:** Directly  
   supported by interview comments and observed behavior. A2B can  
   surface useful entrances, exits, indoor connections, and shortcuts.  
3. **Live visual transit information:** Directly expressed by  
   interviewees who valued seeing where buses physically are and using  
   that information to time their trips.  
4. **Guidance to the actual room:** Strongly inferred from repeated  
   difficulty finding classrooms, floors, corridors, and entrances. A2B  
   can extend navigation from building-to-building to  
   classroom-to-classroom.  
5. **Less outdoor exposure in bad weather:** Inferred from students  
   changing their routes during cold, rain, and snow. A2B can consider  
   weather and indoor connections when selecting routes.  
6. **Help choosing between walking, indoor paths, and transit:** A  
   product hypothesis based on observed multimodal travel behavior. A2B  
   can compare available travel options and provide one route  
   appropriate to the user's situation.  
7. **Routes that respond to changing conditions:** A secondary product  
   hypothesis. A2B can adjust guidance when relevant route or transit  
   conditions change.

The interviews directly support simple maps, useful entrance  
information, live visual bus locations, and campus-specific guidance.  
Room-to-room navigation and weather-aware routing are strongly inferred  
from observed problems. Unified multimodal optimization, adaptive  
rerouting, and embedded AI are A2B solution hypotheses rather than  
features explicitly requested by interviewees.

# **Exhibit E-C: Deeply Embedded AI Product Concept**

A2B should focus on one intelligent routing system rather than several  
separate AI features. The MVP should prove that, given multiple valid  
campus routes, A2B can use campus-specific knowledge, current context,  
and student preferences to recommend and explain the route that makes  
the most sense.

## **1\. Trusted Campus Network**

* Build a verified network for the LCSIB \-- BBB \-- Dow \-- GGBL \-- EECS  
  micro-campus.  
* Include rooms, entrances, hallways, stairs, indoor building  
  connections, and outdoor paths.  
* Use this trusted information to generate physically valid indoor and  
  outdoor candidate routes.  
* Do not rely on AI to invent or assume building connections.

## **2\. Context-Aware Route Intelligence**

* Compare valid routes using travel time, indoor versus outdoor  
  exposure, weather, and explicit user preferences.  
* Let users choose simple preferences such as **Fastest**, **Stay**  
  **Indoors**, **Avoid Bus**, or **Balanced**.  
* Let AI interpret temporary requests such as "keep me inside today"  
  or "I'm late, give me the fastest route."  
* Use AI to balance competing preferences and explain why one valid  
  route is better suited to the current situation.  
* Treat weather as an input into route selection rather than a  
  separate feature.  
* Keep transit available where reliable, but do not make it essential  
  to proving the first MVP.

For example:

> **Recommended: LCSIB → BBB → Dow → GGBL → EECS**  
> 12 min, mostly indoors

> **Fastest: Outdoor route**  
> 11 min, 8 min outside

> Recommended because heavy snow makes the indoor route only 1 minute  
> slower.

## **3\. Adaptive Guidance and Feedback**

* Give simple classroom-to-classroom directions for the selected  
  route.  
* Support route recovery only if indoor positioning proves accurate  
  enough to detect meaningful route deviations.  
* Collect structured feedback such as **Locked entrance**, **Route**  
  **inaccessible**, **Wrong connection**, and **Confusing directions**.  
* Use AI later to identify repeated patterns in feedback for human  
  verification before changing the trusted campus network.  
* Treat automatic long-term preference learning and crowdsourced  
  network updates as later features rather than MVP requirements.

## **MVP Focus**

The first version should focus only on **LCSIB \-- BBB \-- Dow \-- GGBL \--**  
**EECS**.

A student selects a classroom or destination. A2B generates several  
routes using verified campus paths, considers current weather and a  
small number of explicit preferences, recommends one route, and explains  
the tradeoff.

The MVP should answer one main question:

**Given several verified ways to reach a destination, can A2B use**  
**current context and student preferences to recommend and explain a**  
**better route?**

The core A2B flow is:

**Verified paths → candidate routes → context and preferences →**  
**intelligent route selection → simple explanation → feedback**

The shortest route should not automatically be treated as the best  
route. A student may prefer a slightly longer route if it keeps them  
indoors, avoids an unreliable bus, uses an easier entrance, or is  
simpler to follow.

AI should be used where interpretation is needed, such as understanding  
user intent, balancing competing preferences, explaining route choices,  
interpreting uncertainty, and finding patterns in feedback. Ordinary  
routing should still handle tasks that do not require AI, such as  
determining which verified paths physically connect.

# **Exhibit E-D: Final Feature List**

Based on the stakeholder findings and the refined A2B product concept,  
the following is the final feature list.

## **Core MVP Features**

* **Verified campus network:** Map rooms, entrances, hallways, stairs,  
  indoor building connections, and outdoor paths across the LCSIB \--  
  BBB \-- Dow \-- GGBL \-- EECS scope.  
* **Classroom-to-classroom navigation:** Guide students beyond the  
  building entrance to the correct room using verified indoor and  
  outdoor paths.  
* **Indoor and outdoor route options:** Generate multiple valid ways  
  to reach a destination, including useful building cut-throughs and  
  campus-specific shortcuts.  
* **Context-aware route selection:** Compare valid routes using travel  
  time, indoor versus outdoor exposure, weather, and user preferences  
  rather than automatically choosing the shortest path.  
* **Explicit route preferences:** Let users choose preferences such as  
  **Fastest**, **Stay Indoors**, **Avoid Bus**, or **Balanced**.  
* **Natural-language trip preferences:** Allow users to give temporary  
  instructions such as "keep me inside today" or "I'm late, give me  
  the fastest route."  
* **Weather-aware routing:** Use current weather as context when  
  ranking routes, especially when indoor paths can reduce exposure to  
  rain, snow, or cold.  
* **AI route explanation:** Explain why a route was recommended and  
  clearly communicate important tradeoffs, such as taking one extra  
  minute to remain mostly indoors.  
* **Simple turn-by-turn guidance:** Present complicated campus routes  
  as clear, easy-to-follow directions through entrances, hallways,  
  stairs, building connections, and classrooms.  
* **Structured route feedback:** Let users report issues such as  
  **Locked entrance**, **Route inaccessible**, **Wrong connection**,  
  and **Confusing directions**.

## **Limited or Conditional MVP Features**

* **Transit information and comparison:** Incorporate campus transit  
  where reliable, but do not make transit necessary for the first  
  version to demonstrate A2B's core value.  
* **Route recovery:** Recalculate and provide updated guidance when a  
  user deviates from the route, but only if indoor positioning is  
  accurate enough to support it reliably.

## **Later Features**

* **Automatic preference learning:** Learn recurring user preferences  
  over time after enough real usage exists.  
* **AI-assisted feedback analysis:** Identify repeated patterns in  
  route reports and surface them for human verification before  
  changing the trusted campus network.  
* **Expanded campus coverage:** Extend the verified network beyond  
  LCSIB \-- BBB \-- Dow \-- GGBL \-- EECS.  
* **More complete multimodal routing:** Expand transit integration and  
  comparisons once reliable transit and routing data are available.  
* **Live hallway-level rerouting:** Add more precise indoor rerouting  
  if indoor positioning proves accurate enough.

{  
    "Indoor Classroom-to-Classroom Navigation": {  
        "weight": 100,  
        "features": {  
            "Verified Campus Network",  
            "Indoor-Outdoor Pathfinding Engine"  
        }  
    },  
    "Context-Aware Route Selection": {  
        "weight": 60,  
        "features": {  
            "Weather Data API",  
            "Context-Aware Route Ranking Engine",  
            "Natural-Language Preference Interpreter"  
        }  
    },  
    "Transit-Aware Route Comparison": {  
        "weight": 40,  
        "features": {  
            "Campus Transit Data API",  
            "Multimodal Route Comparison Engine"  
        }  
    },  
    "Changing-Conditions Route Adaptation": {  
        "weight": 1,  
        "features": {  
            "Route Condition State Store",  
            "Dynamic Route Re-Ranking Engine"  
        }  
    }  
}

# **Exhibit E-E: Python Output** 

Target Capacity (T): 4 Rigorous Features

\=== Top 3 Base Scopes \===  
\- Indoor Classroom-to-Classroom Navigation: Score 33.3 (Weight 100, Nodes: 2\)  
  Features: {'Indoor-Outdoor Pathfinding Engine', 'Verified Campus Network'}n  
\- Context-Aware Route Selection: Score 30.0 (Weight 60, Nodes: 3\)  
  Features: {'Natural-Language Preference Interpreter', 'Weather Data API', 'Context-Aware Route Ranking Engine'}n  
\- Transit-Aware Route Comparison: Score 13.3 (Weight 40, Nodes: 2\)  
  Features: {'Multimodal Route Comparison Engine', 'Campus Transit Data API'}n  
\=== STRETCH GOAL EXPANSIONS \===

Evaluating expansions for: \[Indoor Classroom-to-Classroom Navigation\]  
  Stretch Goal 1: Context-Aware Route Selection  
    Cost: 3 net-new nodes \-\> {'Natural-Language Preference Interpreter', 'Weather Data API', 'Context-Aware Route Ranking Engine'}  
  Stretch Goal 2: Transit-Aware Route Comparison  
    Cost: 2 net-new nodes \-\> {'Multimodal Route Comparison Engine', 'Campus Transit Data API'}

Evaluating expansions for: \[Context-Aware Route Selection\]  
  Stretch Goal 1: Indoor Classroom-to-Classroom Navigation  
    Cost: 2 net-new nodes \-\> {'Verified Campus Network', 'Indoor-Outdoor Pathfinding Engine'}  
  Stretch Goal 2: Transit-Aware Route Comparison  
    Cost: 2 net-new nodes \-\> {'Multimodal Route Comparison Engine', 'Campus Transit Data API'}

Evaluating expansions for: \[Transit-Aware Route Comparison\]  
  Stretch Goal 1: Indoor Classroom-to-Classroom Navigation  
    Cost: 2 net-new nodes \-\> {'Verified Campus Network', 'Indoor-Outdoor Pathfinding Engine'}  
  Stretch Goal 2: Context-Aware Route Selection  
    Cost: 3 net-new nodes \-\> {'Natural-Language Preference Interpreter', 'Weather Data API', 'Context-Aware Route Ranking Engine'}

# **Updated Exhibit E-E**

{  
    "Indoor Classroom-to-Classroom Navigation": {  
        "weight": 100,  
        "features": {  
            "Verified Campus Network",  
            "Indoor-Outdoor Pathfinding Engine"  
        }  
    },  
    "Context-Aware Route Selection": {  
        "weight": 60,  
        "features": {  
            "Verified Campus Network",  
            "Indoor-Outdoor Pathfinding Engine",  
            "Weather Data API",  
            "Context-Aware Route Ranking Engine",  
            "Natural-Language Preference Interpreter"  
        }  
    },  
    "Transit-Aware Route Comparison": {  
        "weight": 40,  
        "features": {  
            "Verified Campus Network",  
            "Indoor-Outdoor Pathfinding Engine",  
            "Campus Transit Data API",  
            "Multimodal Route Comparison Engine"  
        }  
    },  
    "Changing-Conditions Route Adaptation": {  
        "weight": 1,  
        "features": {  
            "Verified Campus Network",  
            "Indoor-Outdoor Pathfinding Engine",  
            "Route Condition State Store",  
            "Dynamic Route Re-Ranking Engine"  
        }  
    }  
}

\=== Top 3 Base Scopes \===  
\- Transit-Aware Route Comparison: Score 40.0 (Weight 40, Nodes: 4\)  
  Features: {'Campus Transit Data API', 'Verified Campus Network', 'Multimodal Route Comparison Engine', 'Indoor-Outdoor Pathfinding Engine'}n  
\- Indoor Classroom-to-Classroom Navigation: Score 33.3 (Weight 100, Nodes: 2\)  
  Features: {'Verified Campus Network', 'Indoor-Outdoor Pathfinding Engine'}n  
\- Context-Aware Route Selection: Score 30.0 (Weight 60, Nodes: 5\)  
  Features: {'Context-Aware Route Ranking Engine', 'Verified Campus Network', 'Weather Data API', 'Natural-Language Preference Interpreter', 'Indoor-Outdoor Pathfinding Engine'}n  
\=== STRETCH GOAL EXPANSIONS \===

Evaluating expansions for: \[Transit-Aware Route Comparison\]  
  Stretch Goal 1: Indoor Classroom-to-Classroom Navigation  
    Cost: 0 net-new nodes (100% architectural overlap)  
  Stretch Goal 2: Context-Aware Route Selection  
    Cost: 3 net-new nodes \-\> {'Weather Data API', 'Context-Aware Route Ranking Engine', 'Natural-Language Preference Interpreter'}

Evaluating expansions for: \[Indoor Classroom-to-Classroom Navigation\]  
  Stretch Goal 1: Context-Aware Route Selection  
    Cost: 3 net-new nodes \-\> {'Weather Data API', 'Context-Aware Route Ranking Engine', 'Natural-Language Preference Interpreter'}  
  Stretch Goal 2: Transit-Aware Route Comparison  
    Cost: 2 net-new nodes \-\> {'Campus Transit Data API', 'Multimodal Route Comparison Engine'}

Evaluating expansions for: \[Context-Aware Route Selection\]  
  Stretch Goal 1: Indoor Classroom-to-Classroom Navigation  
    Cost: 0 net-new nodes (100% architectural overlap)  
  Stretch Goal 2: Transit-Aware Route Comparison  
    Cost: 2 net-new nodes \-\> {'Campus Transit Data API', 'Multimodal Route Comparison Engine'}

# **Exhibit E-F: Stretch Goal 1**

## **Context-Aware Route Selection**

Starting from the **Indoor Classroom-to-Classroom Navigation** base  
scope:

* **Cost:** 3 net-new Rigorous Features  
  * Weather Data API  
  * Context-Aware Route Ranking Engine  
  * Natural-Language Preference Interpreter  
* **Architectural leverage:** High. This stretch goal reuses the  
  Verified Campus Network, Indoor-Outdoor Pathfinding Engine,  
  canonical candidate routes, and origin/destination state from the  
  base scope.  
* **Role:** An optional decision layer that enriches and re-ranks  
  routes already produced by the base pathfinder. It does not generate  
  or determine the validity of the underlying route.  
* **State boundary:** Weather context and interpreted preferences  
  remain separate from canonical origin/destination and  
  candidate-route state. The ranking layer should return an ordering  
  or derived selection without mutating the base routes.  
* **Failure containment:**  
  * If weather data is unavailable or stale, use  
    context-free/default ranking.  
  * If natural-language preference interpretation fails, ignore the  
    unusable preference and preserve the base route.  
  * If context-aware ranking fails, fall back to the pathfinder's  
    default route ordering.  
* **Required behavior:** Base Indoor Classroom-to-Classroom Navigation  
  must remain independently executable.

**Failure mode:** Context unavailable → default ranking → navigation  
continues.

# **Exhibit E-G: Stretch Goal 2**

## **Transit-Aware Route Comparison**

Starting from the **Indoor Classroom-to-Classroom Navigation** base  
scope:

* **Cost:** 2 net-new Rigorous Features  
  * Campus Transit Data API  
  * Multimodal Route Comparison Engine  
* **Architectural leverage:** High. This stretch goal reuses the base  
  route-generation pipeline and canonical candidate routes while  
  adding transit as another route option.  
* **Role:** An optional comparison layer. It compares transit  
  alternatives against the canonical indoor/walking routes rather than  
  creating a separate navigation architecture.  
* **State boundary:** Transit data and multimodal candidates remain  
  optional side inputs. They must not overwrite or become  
  authoritative over origin/destination state, campus topology, base  
  candidate routes, or base route validity.  
* **Independence from Stretch Goal 1:** Implementation order does not  
  create a runtime dependency. Transit comparison must be able to  
  consume the canonical base routes directly even if weather data,  
  preference interpretation, or context-aware ranking is unavailable.  
* **Failure containment:**  
  * If transit positions, ETAs, or other transit data are  
    unavailable or stale, omit transit alternatives.  
  * If multimodal comparison cannot produce a valid result, continue  
    with the indoor/walking route.  
  * Failure of Stretch Goal 1 must not prevent Stretch Goal 2 from  
    comparing transit against the base route.  
* **Required behavior:** Base Indoor Classroom-to-Classroom Navigation  
  must remain independently executable.

**Failure mode:** Transit unavailable → transit candidate omitted →  
indoor/walking navigation continues.

## **Stretch Goal Architecture Boundary**

The stretch goals follow a one-directional dependency flow:

**Campus Network / Topology → Indoor-Outdoor Pathfinding Engine →**  
**Canonical Candidate Routes → optional Context-Aware Ranking → optional**  
**Multimodal / Transit Comparison → Selected Route / Navigation UI**

Weather, natural-language preferences, and transit data enter as side  
inputs. The base pathfinder owns **route validity**. Stretch Goals 1 and  
2 own **route preference and comparison** and operate as fail-soft  
consumers of base routing output.

# **Exhibit G-A — Senior PM Critique of Pain-Point Identification**

| E-A Pain Point | PM Critique | Recommended Treatment |
| ----- | ----- | ----- |
| **1\. Navigating inside complex and interconnected buildings is confusing** | **Very strongly supported and appropriately identified as the central pain.** The interviews repeatedly describe mismatched floors, indistinguishable corridors, basements, connected buildings, and difficulty maintaining orientation. Rahil specifically describes entering EECS on one numbered floor and effectively arriving on another in GGBL; another participant calls the GGBL/Dow/EWRE/EECS area "that whole mess." Interviews Interviews | **Keep as the primary pain point.** This should anchor the value proposition and MVP. |
| **2\. Useful indoor shortcuts and building connections are not shown by normal navigation apps** | **Strong problem, but slightly conflates two things:** discovering a shortcut and being unable to digitally route through it. Evidence is especially strong for experienced students learning useful paths through trial and error. Rahil explicitly says cutting through EECS/GGBL is faster and that he learned the Dow→GGBL connection through trial and error. Interviews | **Keep, but sharpen:**"Campus-specific indoor routes and connections are difficult to discover digitally." That wording stays closer to observed evidence. |
| **3\. Weather changes which route is actually desirable** | **Well supported, but weather is a routing constraint rather than an independent navigation problem.** Students change behavior because of rain/snow/cold: waiting for buses, leaving earlier, staying inside, or using buildings as tunnels. Rahil explicitly says bad weather makes the complicated indoor connection more desirable. Interviews | **Keep as a contextual pain/route constraint, not a top-level problem equal to indoor navigation.** It strengthens dynamic routing. |
| **4\. Campus transit is unpredictable or difficult to optimize with walking** | **Valid, but the wording combines two distinct pains.** The interviews directly establish unreliable ETAs, crowding, delays, skipped stops, etc. Evidence for "optimization with walking" exists, but is less direct. Thomas, for example, experienced full buses skipping his stop and responded by walking elsewhere. Interviews | **Rewrite as:** "Transit uncertainty makes route decisions harder." Multimodal optimization should be positioned as A2B's response, not assumed to be the stakeholder's stated pain. |
| **5\. Finding the correct classroom, entrance, or destination is harder than simply finding the building** | **Strong and strategically important.** This is one of the best links between the interviews and A2B's room-level graph. Participants could locate buildings but still struggled with rooms, basements, useful entrances, and internal destinations. Thomas had to ask around to find EECS 1003\. Interviews | **Keep and elevate.** Consider combining \#1 and \#5 into one overarching pain: "Existing navigation stops at the building when students need door-to-door guidance." |
| **6\. Students rely on workarounds and local knowledge because digital navigation is incomplete** | **Strong evidence, but this is better understood as evidence of the unmet need than as an independent pain.** Asking people, following signs, trial and error, visiting buildings beforehand, etc. are coping behaviors caused by \#1/\#2/\#5. | **Do not present as an equal standalone pain.** Use it as proof of severity: *students compensate for inadequate digital navigation with manual workarounds.* |
| **7\. The fastest route can require combining several travel methods or changing routes midway** | **Supported, but solution language is creeping in.** Students clearly switch buses, walk portions, cut through buildings, and coordinate destinations. However, "fastest route" assumes speed is always the optimization target when interviews also show weather exposure and convenience matter. | **Rewrite as:** "The preferred route can span multiple modes and tradeoffs." This leaves room for time, weather, walking, and transit reliability. |
| **8\. Crowding and changing campus conditions can make an otherwise correct route worse** | **Real but weakest of the eight.** There are concrete examples—full buses skipping stops, construction, busy passing periods—but evidence is thinner and heterogeneous. One participant specifically notes that 10-minute class-change periods are much busier than mid-day. Interviews | **Keep as secondary/future validation.** Don't let it expand MVP scope until you establish that A2B can obtain sufficiently reliable condition data. |

### **G-A PM synthesis**

The strongest validated problem is narrower than the full product vision:

> **Students can generally get to the correct area/building, but existing tools break down when campus navigation becomes locally complex: connected buildings, inconsistent floors, hidden indoor connections, specific rooms, and useful entrances/exits.**

That's a stronger product story than treating eight pains as equally important. The current proposal already points in this direction with its goal of **door-to-door rather than building-to-building** navigation. Project Proposal

I'd organize the pain hierarchy as **one core pain with three major manifestations**: indoor orientation/room finding; undiscoverable local routes/entrances; and context-sensitive route choice (weather/transit). Crowding/construction can sit below those as secondary conditions.

---

# **Exhibit G-B — Senior PM Critique of Desire / Gain Identification**

| E-B Desired Feature | PM Critique | Recommended Treatment |
| ----- | ----- | ----- |
| **1\. Indoor, room-to-room navigation through complex buildings** | **Strong need, but "desired feature" slightly overstates direct evidence.** Interviewees repeatedly demonstrate the problem, but not all explicitly request a digital room-to-room system. This is primarily an **inferred product requirement from a strongly validated need**. | **Keep at the center, but label evidence accurately:** "Strong inferred desire." The product hypothesis is that room-level routing solves the validated indoor-navigation problem. |
| **2\. Campus-specific indoor shortcuts and building cut-throughs** | **Strongly grounded.** Multiple students actually use these routes and describe discovering them manually. Participant 4 explicitly says North Campus buildings can be accessed more easily by cutting through other buildings. Interviews | **Keep.** This is arguably A2B's most differentiated capability relative to generic navigation. |
| **3\. Clear "insider" guidance, including useful entrances/exits** | **Good insight, but avoid claiming all 5/5 explicitly desire "human-like insider guidance."** What the data establishes is that students currently rely on signs, people, help desks, trial-and-error, and entrance knowledge. Turning that into digital insider guidance is a **product interpretation**. | **Keep, but phrase as:** "Digitize campus-specific guidance students currently obtain manually." That's more defensible. |
| **4\. Weather-aware routing that can favor indoor paths** | **Good product inference from strong behavioral evidence.**Students clearly modify travel because of weather, but they generally describe their behavior rather than explicitly asking an app to automatically optimize it. | **Keep as an inferred desire**, and potentially allow a user preference such as "minimize outdoor walking" rather than assuming weather should always override time. |
| **5\. Live visual bus locations and useful transit information** | **Very well grounded and genuinely direct.** Participants explicitly praise physical bus-location displays. Rahil says knowing exactly where the bus is helps estimate its arrival; Thomas likes MDex's live bus view. Interviews Interviews | **Keep, but don't overbuild it.** A2B doesn't need to become another bus app; transit information should support route decisions. |
| **6\. One optimized route combining walking, indoor paths, and buses** | **Compelling product concept, but this is one of E-B's biggest inference jumps.** Interviews demonstrate multimodal behavior; they do not clearly establish that 4/5 explicitly want a single optimization engine. That's the team's solution hypothesis. | **Reclassify as a product opportunity**, not a directly validated desire. Test it in usability/prototype research. |
| **7\. Simple, easy-to-follow map and directions** | **Directly supported and important.** Participants explicitly value simplicity, maps/routes, and optimal entrances. This should be treated as a UX requirement across the product rather than merely another feature. One interviewee specifically said they prefer a map that is simple and easy to follow. Interviews | **Keep, but classify as a design principle:** "Complex routing, simple presentation." This aligns particularly well with the existing benefit slide. |
| **8\. Routes that adapt when current conditions change** | **Reasonable but under-validated.** Students experience construction, full buses, delays, etc., but automatic rerouting itself wasn't strongly requested. | **Treat as future/secondary hypothesis.** Validate after the core indoor graph works. |

### **G-B PM synthesis**

The most important distinction I'd introduce is **Observed Desire vs. Inferred Product Opportunity**.

The interviews directly support desires for **simple directions, useful entrance information, physical/live bus visibility, and access to the kind of local guidance currently obtained from people/signs**. They strongly imply value in **room-level indoor routing, weather-aware paths, and indoor shortcuts**. The idea that A2B should combine all of those into a **single AI-optimized multimodal route** is the team's product hypothesis—not something five interviewees independently asked for.

That doesn't make the hypothesis weak. In fact, it is exactly where product design should add value. But you should not present the solution itself as if stakeholders explicitly requested it.

## **The biggest change I would make to E-A/E-B**

Right now, the research and solution are starting to bleed together. Your proposal says A2B combines outdoor walking, indoor shortcuts, transit, and weather into one optimized route, and the technical design then implements that through graph mapping, APIs, and AI. Project Proposal That's fine **after** identifying the user problem.

I would therefore use this chain in your final analysis:

**Observed behavior → validated pain → user need → A2B hypothesis**

For example:

**Observed:** Students cut through EECS/GGBL and learn the path through trial and error.  
**Pain:** Existing digital tools don't expose useful indoor connections.  
**Need:** Students need reliable guidance through connected buildings.  
**A2B hypothesis:** An indoor graph can surface those connections automatically.

That framing makes the work feel substantially more like **product discovery** and less like reverse-engineering interview findings to justify features you had already chosen. It also fits the current MVP focus on the **GGBL/Dow/EECS micro-campus**, which is a sensible place to validate the hardest and most differentiated part of the concept before expanding. Project Proposal

# **Exhibit G-D: Pivotal Node & Rigorous Feature Architecture Audit**

**Architectural assessment:** The three proposed arcs contain legitimate Rigorous Features, but the current classifications **under-specify the shared routing/data layer**. In particular, the Context-Aware and Transit-Aware arcs cannot independently complete their workflows using only the listed nodes: both require a dependable source of candidate routes and campus-network topology.

### **1\. Pivotal Node Audit**

| Story Arc | Current Rigorous Features | Rigorous? | Pivotal Node(s) | Missing Required Nodes / Dependencies |
| ----- | ----- | ----- | ----- | ----- |
| **Indoor Classroom-to-Classroom Navigation** | Verified Campus Network; Indoor-Outdoor Pathfinding Engine | **Yes** | **Indoor-Outdoor Pathfinding Engine** | **Campus Map / Building-Floor Graph Data Store** or equivalent persistent topology layer |
| **Context-Aware Route Selection** | Natural-Language Preference Interpreter; Weather Data API; Context-Aware Route Ranking Engine | **Yes** | **Context-Aware Route Ranking Engine** | **Route Generation / Routing Engine**; shared Campus Network/Topology; weather-data normalization/cache |
| **Transit-Aware Route Comparison** | Multimodal Route Comparison Engine; Campus Transit Data API | **Yes** | **Multimodal Route Comparison Engine** | **Route Generation / Routing Engine**; campus pedestrian topology; transit schedule/stop normalization and temporal state |

### **2\. Feature-by-Feature Classification**

#### **A. Indoor Classroom-to-Classroom Navigation**

**Verified Campus Network — Rigorous Feature**

This qualifies if it represents more than a simple collection of classroom records. A campus network must maintain relationships such as:

* building → floor → room connectivity;  
* entrances, corridors, stairs/elevators and outdoor connectors;  
* accessibility or traversal constraints;  
* graph relationships used by the routing algorithm.

That is effectively a **relational/graph topology problem**, rather than CRUD.

**Indoor-Outdoor Pathfinding Engine — Rigorous Feature and Pivotal Node**

This is clearly architectural: it transforms the campus topology into a viable route and must reconcile indoor and outdoor graph segments. Without it, the CUJ cannot produce navigation instructions.

**Potentially missing:** the persistent **Campus Topology / Map Data Store**. If "Verified Campus Network" already explicitly owns this graph and its persistence, it does not need to be counted separately. If it is merely a verification/validation service, however, the topology store is a genuine missing dependency.

---

#### **B. Context-Aware Route Selection**

All three listed nodes qualify as Rigorous Features:

* **Natural-Language Preference Interpreter** — transforms unstructured user intent into structured routing constraints.  
* **Weather Data API** — an external dependency with variable/current data.  
* **Context-Aware Route Ranking Engine** — performs multi-factor route transformation/ranking.

However, the arc has an architectural gap:

> **The ranking engine needs candidate routes to rank.**

Weather and preferences modify route selection; they do not themselves generate the underlying routes.

Therefore this arc should depend on a shared:

**Route Generation / Routing Engine → candidate routes → Context-Aware Route Ranking Engine**

The ranking engine is the **pivotal node for the context-selection behavior**, while the routing engine is a **shared architectural dependency** rather than something that should be artificially counted as a new feature for every arc.

A second useful dependency is a **weather normalization/cache layer**, particularly if the application needs consistent route decisions across a session rather than issuing an unstructured live API request for every calculation.

---

#### **C. Transit-Aware Route Comparison**

Both current nodes qualify:

* **Campus Transit Data API** — external dependency and inherently dynamic/temporal data.  
* **Multimodal Route Comparison Engine** — combines alternative transportation modes and performs nontrivial route comparison.

The missing dependency is again **candidate-route generation**.

For example, the comparison engine needs to receive something conceptually like:

> walking route \+ campus transit route \+ transfer information \+ travel-time/cost/accessibility attributes

It cannot derive those alternatives merely from transit API data unless the API itself is explicitly responsible for the complete routing computation.

The **Multimodal Route Comparison Engine** is therefore the pivotal node for this arc.

The transit integration also requires **temporal normalization** of stops, schedules, service windows, transfers, and potentially real-time vehicle information. Whether those belong inside the Transit Data API adapter or are separate nodes depends on the implementation boundary.

---

# 

# **Revised Architecture**

A cleaner architecture is therefore:

                   ┌──────────────────────────┐  
                    │ Campus Topology /        │  
                    │ Verified Campus Network  │  
                    └────────────┬─────────────┘  
                                 │  
                                 ▼  
                    ┌──────────────────────────┐  
                    │ Route Generation /       │  
                    │ Routing Engine           │  
                    └───────┬──────────┬───────┘  
                            │          │  
                 ┌──────────┘          └──────────┐  
                 ▼                                ▼  
       Context-Aware Ranking              Multimodal Comparison  
              Engine                            Engine  
                 ▲                                ▲  
          ┌──────┴──────┐                  ┌──────┴──────┐  
          │             │                  │             │  
          ▼             ▼                  ▼             ▼  
     Preference     Weather API       Transit API   Transit state  
     Interpreter

With the first CUJ using:

Campus Topology  
      ↓  
Indoor-Outdoor Pathfinding Engine  
      ↓  
Navigation Result

### **Pivotal-node interpretation**

| Arc | Primary Pivotal Node | Why it is load-bearing |
| ----- | ----- | ----- |
| Indoor Classroom-to-Classroom Navigation | **Indoor-Outdoor Pathfinding Engine** | Converts campus topology into a traversable indoor/outdoor route |
| Context-Aware Route Selection | **Context-Aware Route Ranking Engine** | Converts user preferences \+ environmental context into the selected route |
| Transit-Aware Route Comparison | **Multimodal Route Comparison Engine** | Integrates and compares transportation alternatives |

## **Scope/Scoring Implication**

The original output's **3, 3, and 2-node counts are defensible as feature-specific counts**, but they should **not be interpreted as complete dependency counts**.

The important distinction is:

* **Rigorous Feature count:** what the CUJ substantively delivers/owns.  
* **Architectural dependency:** a shared capability required by multiple CUJs.  
* **Pivotal Node:** the articulation-point capability whose removal prevents that particular CUJ from completing.

If the shared **Route Generation / Routing Engine** is counted independently in every arc, the target-capacity calculation will artificially inflate the scope because the same architectural capability is being charged repeatedly. For a graph-based scope model, I would represent it **once as a shared node** and show the three arcs consuming it.

### **Final G-D determination**

**No basic CRUD operations are being incorrectly promoted to Rigorous Features in the three supplied lists.** The principal issue is instead **omission of shared architectural dependencies**, especially the route-generation/topology layer.

Consequently, the strongest revision to the original Exhibit E-E is **not to replace the six listed features**, but to make their dependency graph explicit and distinguish **arc-specific Pivotal Nodes from shared infrastructure**. This preserves the intended target-capacity model while making the architecture actually executable end-to-end.

# **Exhibit G-E: Architectural Leverage & Cascading-Failure Audit**

**Lead engineering assessment:** Both stretch goals have **high architectural leverage** because they extend the base routing pipeline rather than replace it. However, they should be implemented as **optional decision layers downstream of base route generation**. Neither stretch goal should own or mutate the base navigation state. With that boundary, failures in weather, NLP, or transit data degrade route quality/comparison features without breaking the core Indoor Classroom-to-Classroom Navigation workflow.

### **1\. Architectural Leverage Audit**

| Expansion | Reuses from Base / Prior Scope | Net-New Capability | Architectural Leverage |
| ----- | ----- | ----- | ----- |
| **Stretch Goal 1: Context-Aware Route Selection** | Campus topology, Indoor-Outdoor Pathfinding Engine, candidate routes, origin/destination state | Weather context, natural-language preferences, contextual route ranking | **High** — enriches and re-ranks routes already produced by the base routing layer |
| **Stretch Goal 2: Transit-Aware Route Comparison** | Base route generation, candidate routes, contextual ranking pipeline | Campus transit data and multimodal comparison | **High** — adds transit as another route option without requiring a second navigation architecture |

### **2\. State-Management & Cascading-Failure Audit**

| Risk | Failure Scenario | Base-Scope Impact | Required Isolation |
| ----- | ----- | ----- | ----- |
| **Weather API dependency** | Weather request fails, times out, or returns stale data | **Low** if isolated | Fall back to context-free ranking; base route remains valid |
| **Preference interpreter** | NLP incorrectly parses “avoid outside” or produces no usable preference | **Low** | Store interpreted preferences separately from canonical origin/destination and route state |
| **Ranking engine** | Context-aware ranking fails | **Medium** if it becomes the only route-selection path | Preserve the base pathfinder's default route ordering as a fallback |
| **Transit API dependency** | Bus positions/ETAs unavailable or stale | **Low** if isolated | Remove transit alternatives and continue with walking/indoor routes |
| **Multimodal comparison** | Transit comparison cannot calculate a valid route | **Low** | Treat multimodal routes as optional candidates rather than required navigation state |
| **Shared candidate-route state** | Stretch layers overwrite, delete, or mutate routes generated by the base pathfinder | **High** | Maintain immutable/canonical base candidates; ranking layers return ordered references or derived candidates |
| **Chained SG1 → SG2 dependency** | SG2 requires successful weather/NLP processing before comparing transit | **High** | SG2 should consume base candidate routes directly; SG1 context should be optional enrichment |

### **3\. Recommended State Boundary**

The architecture should preserve a one-directional dependency flow:

**Campus Network / Topology**  
→ **Indoor-Outdoor Pathfinding Engine**  
→ **Canonical Candidate Routes**  
→ optional **Context-Aware Ranking**  
→ optional **Multimodal / Transit Comparison**  
→ **Selected Route / Navigation UI**

Weather, natural-language preferences, and transit data should enter as **side inputs**, not become part of the canonical routing state.

This means the base pathfinder owns **route validity**, while the stretch layers own **route preference and comparison**.

### **4\. Cascading-Failure Assessment**

**Stretch Goal 1 introduces a manageable cascading-failure risk.** The main architectural danger is making the Context-Aware Route Ranking Engine the mandatory gateway between route generation and navigation. If that engine fails and the application has no preserved default route, an optional stretch feature can accidentally disable the base scope. The correct failure mode is:

**Context unavailable → default ranking → navigation continues.**

**Stretch Goal 2 has greater potential for accidental coupling because it builds after SG1.** Implementation order should **not** imply runtime dependency. The Multimodal Route Comparison Engine should be capable of comparing transit against the canonical base route even when weather data, preference interpretation, or contextual ranking is unavailable. Its failure mode should be:

**Transit unavailable → transit candidate omitted → indoor/walking navigation continues.**

### **5\. Engineering Decision**

The **3-node SG1 and 2-node SG2 expansions are architecturally justified** because they achieve substantial new behavior while reusing the expensive base routing infrastructure. The primary constraint is **failure containment**.

Neither stretch goal should mutate or become authoritative over:

**origin/destination state → campus topology → base candidate routes → base route validity.**

Instead, SG1 and SG2 should operate as **fail-soft consumers of base routing output**. Under this architecture, the project gains context-aware and multimodal behavior without creating a cascading dependency where failure of an external API, NLP interpretation, or comparison engine disables the MVP.

**Recommended architecture:** **Base routing remains independently executable; SG1 and SG2 are composable enrichment layers.**

# **Exhibit G-A — Senior PM Critique of Pain-Point Identification**

| E-A Pain Point | PM Critique | Recommended Treatment |
| ----- | ----- | ----- |
| **1\. Navigating inside complex and interconnected buildings is confusing** | **Very strongly supported and appropriately identified as the central pain.** The interviews repeatedly describe mismatched floors, indistinguishable corridors, basements, connected buildings, and difficulty maintaining orientation. Rahil specifically describes entering EECS on one numbered floor and effectively arriving on another in GGBL; another participant calls the GGBL/Dow/EWRE/EECS area "that whole mess." Interviews Interviews | **Keep as the primary pain point.** This should anchor the value proposition and MVP. |
| **2\. Useful indoor shortcuts and building connections are not shown by normal navigation apps** | **Strong problem, but slightly conflates two things:** discovering a shortcut and being unable to digitally route through it. Evidence is especially strong for experienced students learning useful paths through trial and error. Rahil explicitly says cutting through EECS/GGBL is faster and that he learned the Dow→GGBL connection through trial and error. Interviews | **Keep, but sharpen:**"Campus-specific indoor routes and connections are difficult to discover digitally." That wording stays closer to observed evidence. |
| **3\. Weather changes which route is actually desirable** | **Well supported, but weather is a routing constraint rather than an independent navigation problem.** Students change behavior because of rain/snow/cold: waiting for buses, leaving earlier, staying inside, or using buildings as tunnels. Rahil explicitly says bad weather makes the complicated indoor connection more desirable. Interviews | **Keep as a contextual pain/route constraint, not a top-level problem equal to indoor navigation.** It strengthens dynamic routing. |
| **4\. Campus transit is unpredictable or difficult to optimize with walking** | **Valid, but the wording combines two distinct pains.** The interviews directly establish unreliable ETAs, crowding, delays, skipped stops, etc. Evidence for "optimization with walking" exists, but is less direct. Thomas, for example, experienced full buses skipping his stop and responded by walking elsewhere. Interviews | **Rewrite as:** "Transit uncertainty makes route decisions harder." Multimodal optimization should be positioned as A2B's response, not assumed to be the stakeholder's stated pain. |
| **5\. Finding the correct classroom, entrance, or destination is harder than simply finding the building** | **Strong and strategically important.** This is one of the best links between the interviews and A2B's room-level graph. Participants could locate buildings but still struggled with rooms, basements, useful entrances, and internal destinations. Thomas had to ask around to find EECS 1003\. Interviews | **Keep and elevate.** Consider combining \#1 and \#5 into one overarching pain: "Existing navigation stops at the building when students need door-to-door guidance." |
| **6\. Students rely on workarounds and local knowledge because digital navigation is incomplete** | **Strong evidence, but this is better understood as evidence of the unmet need than as an independent pain.** Asking people, following signs, trial and error, visiting buildings beforehand, etc. are coping behaviors caused by \#1/\#2/\#5. | **Do not present as an equal standalone pain.** Use it as proof of severity: *students compensate for inadequate digital navigation with manual workarounds.* |
| **7\. The fastest route can require combining several travel methods or changing routes midway** | **Supported, but solution language is creeping in.** Students clearly switch buses, walk portions, cut through buildings, and coordinate destinations. However, "fastest route" assumes speed is always the optimization target when interviews also show weather exposure and convenience matter. | **Rewrite as:** "The preferred route can span multiple modes and tradeoffs." This leaves room for time, weather, walking, and transit reliability. |
| **8\. Crowding and changing campus conditions can make an otherwise correct route worse** | **Real but weakest of the eight.** There are concrete examples—full buses skipping stops, construction, busy passing periods—but evidence is thinner and heterogeneous. One participant specifically notes that 10-minute class-change periods are much busier than mid-day. Interviews | **Keep as secondary/future validation.** Don't let it expand MVP scope until you establish that A2B can obtain sufficiently reliable condition data. |

### **G-A PM synthesis**

The strongest validated problem is narrower than the full product vision:

> **Students can generally get to the correct area/building, but existing tools break down when campus navigation becomes locally complex: connected buildings, inconsistent floors, hidden indoor connections, specific rooms, and useful entrances/exits.**

That's a stronger product story than treating eight pains as equally important. The current proposal already points in this direction with its goal of **door-to-door rather than building-to-building** navigation. Project Proposal

I'd organize the pain hierarchy as **one core pain with three major manifestations**: indoor orientation/room finding; undiscoverable local routes/entrances; and context-sensitive route choice (weather/transit). Crowding/construction can sit below those as secondary conditions.

# 

# **Exhibit G-B — Senior PM Critique of Desire / Gain Identification**

| E-B Desired Feature | PM Critique | Recommended Treatment |
| ----- | ----- | ----- |
| **1\. Indoor, room-to-room navigation through complex buildings** | **Strong need, but "desired feature" slightly overstates direct evidence.** Interviewees repeatedly demonstrate the problem, but not all explicitly request a digital room-to-room system. This is primarily an **inferred product requirement from a strongly validated need**. | **Keep at the center, but label evidence accurately:** "Strong inferred desire." The product hypothesis is that room-level routing solves the validated indoor-navigation problem. |
| **2\. Campus-specific indoor shortcuts and building cut-throughs** | **Strongly grounded.** Multiple students actually use these routes and describe discovering them manually. Participant 4 explicitly says North Campus buildings can be accessed more easily by cutting through other buildings. Interviews | **Keep.** This is arguably A2B's most differentiated capability relative to generic navigation. |
| **3\. Clear "insider" guidance, including useful entrances/exits** | **Good insight, but avoid claiming all 5/5 explicitly desire "human-like insider guidance."** What the data establishes is that students currently rely on signs, people, help desks, trial-and-error, and entrance knowledge. Turning that into digital insider guidance is a **product interpretation**. | **Keep, but phrase as:** "Digitize campus-specific guidance students currently obtain manually." That's more defensible. |
| **4\. Weather-aware routing that can favor indoor paths** | **Good product inference from strong behavioral evidence.**Students clearly modify travel because of weather, but they generally describe their behavior rather than explicitly asking an app to automatically optimize it. | **Keep as an inferred desire**, and potentially allow a user preference such as "minimize outdoor walking" rather than assuming weather should always override time. |
| **5\. Live visual bus locations and useful transit information** | **Very well grounded and genuinely direct.** Participants explicitly praise physical bus-location displays. Rahil says knowing exactly where the bus is helps estimate its arrival; Thomas likes MDex's live bus view. Interviews Interviews | **Keep, but don't overbuild it.** A2B doesn't need to become another bus app; transit information should support route decisions. |
| **6\. One optimized route combining walking, indoor paths, and buses** | **Compelling product concept, but this is one of E-B's biggest inference jumps.** Interviews demonstrate multimodal behavior; they do not clearly establish that 4/5 explicitly want a single optimization engine. That's the team's solution hypothesis. | **Reclassify as a product opportunity**, not a directly validated desire. Test it in usability/prototype research. |
| **7\. Simple, easy-to-follow map and directions** | **Directly supported and important.** Participants explicitly value simplicity, maps/routes, and optimal entrances. This should be treated as a UX requirement across the product rather than merely another feature. One interviewee specifically said they prefer a map that is simple and easy to follow. Interviews | **Keep, but classify as a design principle:** "Complex routing, simple presentation." This aligns particularly well with the existing benefit slide. |
| **8\. Routes that adapt when current conditions change** | **Reasonable but under-validated.** Students experience construction, full buses, delays, etc., but automatic rerouting itself wasn't strongly requested. | **Treat as future/secondary hypothesis.** Validate after the core indoor graph works. |

I read all three exhibits. From a **staff software engineer** perspective, Exhibit E-C is essentially the **technical/product bridge between the validated user research in E-A/E-B and the architecture A2B would eventually implement**.

### **What E-A and E-B establish**

**Exhibit E-A \= “What problems actually exist?”** It ranks the pain points supported by the five interviews. The strongest findings are complex indoor navigation (5/5), hard-to-discover indoor shortcuts (4/5), navigation stopping at the building rather than the room, and weather affecting route choices (4/5). Pasted markdown

**Exhibit E-B \= “What does the user need?”** It converts those problems into desired capabilities: simple navigation, campus-specific entrances/shortcuts, transit information, room-level guidance, weather-aware routing, and help choosing among walking/indoor/transit options. Importantly, E-B explicitly admits that users **didn't ask for an LLM or AI**; AI is A2B's proposed implementation mechanism. Pasted markdown

That distinction is important engineering-wise. You don't want to start with *“we need AI; what problem can we use it for?”* E-A → E-B establishes the problem independently first.

### **So what is Exhibit E-C doing?**

E-C asks the next engineering/design question:

> **Given these validated problems and desired capabilities, where could deeply embedded AI actually contribute to A2B's core functionality?**

The key phrase is **deeply embedded**. The document explicitly says AI should be part of the navigation behavior rather than “an AI chatbot added on top of an otherwise ordinary maps app.” Pasted markdown

So E-C proposes seven possible AI behaviors: context-aware route selection, an indoor “insider” navigator, personalized route preferences, weather-aware routing, transit-vs-walk reasoning, route recovery, and learning campus knowledge from aggregated feedback.

The common architectural idea is that **AI participates in deciding the route**, not merely explaining it afterward.

For example, suppose the routing graph produces:

**Route A:** 11 min, 8 min outdoors  
**Route B:** 12 min, 2 min outdoors through GGBL/EECS

A conventional shortest-path system might automatically return A. E-C proposes that A2B consider weather, indoor connections, transit conditions, and potentially the user's preferences before determining what “best” means. Pasted markdown

That's the central concept.

### **From a staff-engineering perspective, there is one important caveat**

E-C is currently a **concept exploration, not yet a technical architecture**.

Some things described as “AI” don't necessarily require an LLM. Weather-aware routing, rerouting after deviation, multimodal path selection, and route weighting can potentially be implemented with deterministic graph algorithms and cost functions.

For example, conceptually:

`route cost = travel time + weather penalty + outdoor exposure + transit uncertainty + user preference`

The LLM/embedded model becomes more compelling for things such as interpreting natural-language feedback (“keep me inside”), converting complex indoor paths into understandable instructions, extracting structured preferences from feedback, or reasoning when inputs aren't easily represented as fixed rules.

That actually makes E-C's design constraint valuable: the Elephant was specifically instructed to challenge assumptions rather than jump into code. Pasted markdown

### **The cleanest way to understand E-C**

Think of the exhibits as a pipeline:

**E-A: What hurts?**  
→ confusing buildings, hidden shortcuts, weather, transit uncertainty.

**E-B: What would help?**  
→ simple room-to-room guidance that understands campus-specific routes and conditions.

**E-C: Where should intelligence live?**  
→ inside the routing loop:

**destination → available campus paths → current conditions → user preferences → route selection → simple guidance → feedback → improved future routing**

That's almost exactly what the combined concept at the end of E-C proposes. Pasted markdown

So if I were reviewing this as a staff SWE, I'd describe E-C's purpose as:

**“Explore where AI can provide meaningful, deeply embedded functionality within A2B's navigation system, while grounding each idea in validated stakeholder pain points and requirements rather than adding AI for its own sake.”**

The next engineering step would be to take those **7 E-C ideas and separate what genuinely needs AI/LLM reasoning from what should be conventional software/graph algorithms**. That's probably the most important technical challenge to the exhibit.

## **\[Exhibit G-C\] — Senior Product Manager Critique of Exhibit E-C**

### **Overall assessment**

Exhibit E-C moves A2B in the right direction: **AI is embedded in the routing decision itself rather than attached as a chatbot.** The strongest product idea is the combination of indoor paths, outdoor paths, weather, transit, and user preferences into a route that can change depending on context.

However, E-C currently describes something closer to the **long-term vision of A2B** than a realistic first product. Several ideas overlap, some assume capabilities that will be difficult to support, and the exhibit occasionally calls something "AI" when conventional routing logic may be sufficient.

The main product-management challenge is therefore:

> **What is the smallest version of A2B that proves embedded AI actually improves campus navigation?**

For the proposed GGBL–Dow–EECS micro-campus, A2B should prove one thing extremely well: **given multiple valid ways to reach a destination, can the system choose and explain a better route using campus-specific indoor knowledge and changing context?**

---

### **1\. Context-Aware A2B Route Planner**

**What works:** This is the strongest idea in E-C and should be the center of the product. It directly differentiates A2B from a conventional shortest-path campus map. The snow example clearly demonstrates why "best" does not always mean "fastest."

**Challenge:** What exactly is AI deciding?

Travel time, outdoor exposure, number of building transitions, weather, and transit wait time can all be represented numerically. A traditional routing algorithm could calculate several possible routes. AI becomes valuable when it interprets less structured context such as:

> "I'm already late, just get me there fastest."

or

> "It's freezing. I don't care if it takes a few minutes longer."

The product should therefore separate **route calculation** from **route interpretation**. A routing system should determine which paths are physically possible. AI can help interpret user intent, balance competing preferences, and explain why one candidate route fits the situation.

**PM recommendation:** Make this the core A2B capability.

---

### **2\. AI Indoor "Insider" Navigator**

**What works:** This addresses one of the clearest user problems: navigation does not stop when someone reaches the exterior of a building. Classroom-to-classroom navigation is much more compelling than building-to-building navigation.

**Challenge:** AI cannot reason reliably about indoor connections unless A2B first has trustworthy indoor data. The hard product problem is not generating:

> "Continue through the hallway toward EECS."

It is knowing that the hallway exists, where it leads, which floor it connects to, and whether students can actually use it.

This means the **campus knowledge graph is more important than the generated language**.

**PM recommendation:** For the MVP, manually create and verify the GGBL–Dow–EECS indoor network. Let AI reason over that trusted information rather than expecting AI to discover the building structure itself.

---

### **3\. Personalized Route Preference AI**

**What works:** Personalization fits the underlying problem because students clearly have different definitions of a good route.

**Challenge:** "Gradually learns" introduces substantial complexity before A2B has enough usage data to learn anything meaningful. It also creates a product transparency problem: users should understand why their routes are changing.

There is a simpler MVP.

Instead of initially learning preferences invisibly, allow lightweight preferences such as:

**Fastest · Stay Indoors · Avoid Bus · Balanced**

AI can also interpret natural-language preferences such as "keep me inside today" as temporary trip context.

**PM recommendation:** Begin with explicit preferences. Treat long-term automatic preference learning as a later feature once real usage exists.

---

### **4\. Weather-Aware Indoor/Outdoor Route Reasoning**

**What works:** This is an excellent demonstration of embedded intelligence because weather actually changes the usefulness of the physical network.

**Challenge:** This substantially overlaps with Idea 1\. Weather should not become its own routing system. It is an **input into context-aware routing**.

The more interesting product question is how much inconvenience justifies changing the route. If an indoor route takes 30 seconds longer, the answer may be obvious. If it takes eight minutes longer, the system should not blindly select it because it is snowing.

**PM recommendation:** Merge this into Context-Aware Route Planning and use it as one of the clearest demonstrations of why context changes route ranking.

---

### **5\. Transit-or-Walk Decision Assistant**

**What works:** Students currently have to mentally compare transportation modes. Combining them into one decision is useful.

**Challenge:** The concept risks expanding the MVP significantly. Reliable multimodal routing requires usable transit data, walking estimates, transfer/wait assumptions, and enough confidence to compare them fairly.

A2B should also avoid presenting uncertain transit estimates as precise facts.

Instead of pretending:

> "Bus will take 11 minutes."

the product could communicate uncertainty:

> "Walking is about 9 minutes. The bus may be faster if it arrives within the next 2 minutes."

That is potentially more useful than false precision.

**PM recommendation:** Keep transit in the architecture, but do not make it essential to proving the first GGBL–Dow–EECS MVP.

---

### **6\. AI Route Recovery**

**What works:** Recovery is important because indoor navigation becomes frustrating immediately if one wrong turn destroys the route.

**Challenge:** The exhibit assumes A2B knows the user's indoor location accurately enough to determine that they entered the wrong hallway. That is a major technical assumption.

GPS alone will not reliably provide hallway-level indoor positioning. Wi-Fi-based positioning may help, but its achievable accuracy needs to be tested rather than assumed.

There is also an important distinction:

**Rerouting is not inherently AI.** Once the user's position is known, conventional graph-routing algorithms can calculate another path.

AI may add value by interpreting ambiguous location signals or producing understandable recovery instructions, but it should not be used merely so the feature can be labeled AI.

**PM recommendation:** Keep route recovery as a goal, but validate indoor positioning before making hallway-level rerouting a core promise.

---

### **7\. Campus Knowledge That Improves From Feedback**

**What works:** E-C correctly recognizes that crowdsourced information cannot immediately become routing truth. The proposed verification layer is important.

**Challenge:** This is a classic cold-start problem. A new A2B deployment will not have enough users or reports for repeated patterns to mean much.

Feedback also has different levels of importance:

> "I like this entrance better."

is fundamentally different from:

> "This door is locked."

The second can invalidate a route entirely.

**PM recommendation:** Start with structured reports such as **Locked entrance**, **Route inaccessible**, **Wrong connection**, and **Confusing directions**. AI can later cluster repeated reports and surface them for human verification rather than automatically changing the routing graph.

---

## **Product consolidation**

Seven separate AI features are unnecessary. From a product perspective, E-C can be reduced to **three systems**:

**1\. Trusted Campus Network**  
A verified representation of rooms, entrances, hallways, stairs, indoor connections, outdoor paths, and eventually transit connections.

**2\. Context-Aware Route Intelligence**  
Generate valid candidate routes, then choose among them using travel time, indoor/outdoor exposure, weather, available transit, accessibility constraints, and explicit user preferences. AI is most useful for interpreting context and balancing competing objectives rather than inventing physical routes.

**3\. Adaptive Guidance and Learning**  
Explain the selected route simply, recover when reliable positioning indicates the user has deviated, collect structured feedback, and use repeated verified information to improve the campus network.

This architecture is much cleaner than treating every behavior as an independent AI feature.

---

## **Critical assumptions E-C should challenge**

The largest unresolved assumption is **indoor positioning**. Before promising hallway-level navigation, the team needs evidence that it can locate users accurately enough inside GGBL, Dow, and EECS.

The second is **indoor data availability**. Someone must establish which entrances, hallways, floors, stairs, elevators, and building connections exist and are usable.

The third is **AI necessity**. Every feature should pass a simple test:

> **Would a deterministic algorithm solve this just as well?**

If yes, use the deterministic system. AI should be concentrated where ambiguity exists: interpreting intent, balancing contextual preferences, translating complex routes into useful instructions, interpreting uncertain signals, and finding patterns in feedback.

The fourth is **scope**. Weather \+ indoor routing \+ transit \+ personalization \+ indoor localization \+ dynamic rerouting \+ crowdsourced learning is too much to validate simultaneously. The MVP should prove the differentiating behavior before expanding the network.

---

# **Recommended A2B MVP**

The first version should focus exclusively on the **GGBL–Dow–EECS micro-campus** already identified in the proposal.

A student selects a classroom or location. A2B knows several verified ways of getting there, including indoor building connections. It generates candidate routes and considers current weather plus a small number of explicit preferences. It then recommends a route and explains the tradeoff.

For example:

> **Recommended: Go through GGBL → EECS**  
> 12 min · mostly indoors 

> **Fastest:** Outdoor route  
> 11 min · 8 min outside 

> *Recommended because heavy snow makes the indoor route only 1 minute slower.*

That single interaction demonstrates the project's strongest claim:

**A2B does not merely tell students where paths are. It reasons about which valid campus path makes the most sense for this trip.**

---

## **Suggested priority**

| Capability | MVP | Later |
| ----- | ----- | ----- |
| Verified GGBL–Dow–EECS network | ✓ | Expand campus |
| Room/entrance-level destinations | ✓ |  |
| Indoor \+ outdoor candidate routes | ✓ |  |
| Weather as routing context | ✓ |  |
| Explicit route preferences | ✓ |  |
| AI explanation of route choice | ✓ |  |
| Transit comparison | Limited | ✓ |
| Automatic preference learning |  | ✓ |
| Hallway-level live rerouting | Only if positioning proves viable | ✓ |
| Crowd-learning routing network |  | ✓ |

### **Final PM critique**

E-C's **product direction is stronger than its scope discipline**. The differentiated idea is not seven AI features; it is one intelligent routing system built on trustworthy campus-specific knowledge.

The product should therefore be framed around:

**Verified paths → candidate routes → context \+ preferences → intelligent route selection → simple explanation → feedback.**

That gives A2B a much clearer embedded-AI story while keeping the first implementation technically defensible.

# **Exhibit G-D: Pivotal Node & Rigorous Feature Architecture Audit**

**Architectural assessment:** The three proposed arcs contain legitimate Rigorous Features, but the current classifications **under-specify the shared routing/data layer**. In particular, the Context-Aware and Transit-Aware arcs cannot independently complete their workflows using only the listed nodes: both require a dependable source of candidate routes and campus-network topology.

### **1\. Pivotal Node Audit**

| Story Arc | Current Rigorous Features | Rigorous? | Pivotal Node(s) | Missing Required Nodes / Dependencies |
| ----- | ----- | ----- | ----- | ----- |
| **Indoor Classroom-to-Classroom Navigation** | Verified Campus Network; Indoor-Outdoor Pathfinding Engine | **Yes** | **Indoor-Outdoor Pathfinding Engine** | **Campus Map / Building-Floor Graph Data Store** or equivalent persistent topology layer |
| **Context-Aware Route Selection** | Natural-Language Preference Interpreter; Weather Data API; Context-Aware Route Ranking Engine | **Yes** | **Context-Aware Route Ranking Engine** | **Route Generation / Routing Engine**; shared Campus Network/Topology; weather-data normalization/cache |
| **Transit-Aware Route Comparison** | Multimodal Route Comparison Engine; Campus Transit Data API | **Yes** | **Multimodal Route Comparison Engine** | **Route Generation / Routing Engine**; campus pedestrian topology; transit schedule/stop normalization and temporal state |

### **2\. Feature-by-Feature Classification**

#### **A. Indoor Classroom-to-Classroom Navigation**

**Verified Campus Network — Rigorous Feature**

This qualifies if it represents more than a simple collection of classroom records. A campus network must maintain relationships such as:

* building → floor → room connectivity;  
* entrances, corridors, stairs/elevators and outdoor connectors;  
* accessibility or traversal constraints;  
* graph relationships used by the routing algorithm.

That is effectively a **relational/graph topology problem**, rather than CRUD.

**Indoor-Outdoor Pathfinding Engine — Rigorous Feature and Pivotal Node**

This is clearly architectural: it transforms the campus topology into a viable route and must reconcile indoor and outdoor graph segments. Without it, the CUJ cannot produce navigation instructions.

**Potentially missing:** the persistent **Campus Topology / Map Data Store**. If "Verified Campus Network" already explicitly owns this graph and its persistence, it does not need to be counted separately. If it is merely a verification/validation service, however, the topology store is a genuine missing dependency.

---

#### **B. Context-Aware Route Selection**

All three listed nodes qualify as Rigorous Features:

* **Natural-Language Preference Interpreter** — transforms unstructured user intent into structured routing constraints.  
* **Weather Data API** — an external dependency with variable/current data.  
* **Context-Aware Route Ranking Engine** — performs multi-factor route transformation/ranking.

However, the arc has an architectural gap:

> **The ranking engine needs candidate routes to rank.**

Weather and preferences modify route selection; they do not themselves generate the underlying routes.

Therefore this arc should depend on a shared:

**Route Generation / Routing Engine → candidate routes → Context-Aware Route Ranking Engine**

The ranking engine is the **pivotal node for the context-selection behavior**, while the routing engine is a **shared architectural dependency** rather than something that should be artificially counted as a new feature for every arc.

A second useful dependency is a **weather normalization/cache layer**, particularly if the application needs consistent route decisions across a session rather than issuing an unstructured live API request for every calculation.

---

#### **C. Transit-Aware Route Comparison**

Both current nodes qualify:

* **Campus Transit Data API** — external dependency and inherently dynamic/temporal data.  
* **Multimodal Route Comparison Engine** — combines alternative transportation modes and performs nontrivial route comparison.

The missing dependency is again **candidate-route generation**.

For example, the comparison engine needs to receive something conceptually like:

> walking route \+ campus transit route \+ transfer information \+ travel-time/cost/accessibility attributes

It cannot derive those alternatives merely from transit API data unless the API itself is explicitly responsible for the complete routing computation.

The **Multimodal Route Comparison Engine** is therefore the pivotal node for this arc.

The transit integration also requires **temporal normalization** of stops, schedules, service windows, transfers, and potentially real-time vehicle information. Whether those belong inside the Transit Data API adapter or are separate nodes depends on the implementation boundary.

---

# 

# **Revised Architecture**

A cleaner architecture is therefore:

                   ┌──────────────────────────┐  
                    │ Campus Topology /        │  
                    │ Verified Campus Network  │  
                    └────────────┬─────────────┘  
                                 │  
                                 ▼  
                    ┌──────────────────────────┐  
                    │ Route Generation /       │  
                    │ Routing Engine           │  
                    └───────┬──────────┬───────┘  
                            │          │  
                 ┌──────────┘          └──────────┐  
                 ▼                                ▼  
       Context-Aware Ranking              Multimodal Comparison  
              Engine                            Engine  
                 ▲                                ▲  
          ┌──────┴──────┐                  ┌──────┴──────┐  
          │             │                  │             │  
          ▼             ▼                  ▼             ▼  
     Preference     Weather API       Transit API   Transit state  
     Interpreter

With the first CUJ using:

Campus Topology  
      ↓  
Indoor-Outdoor Pathfinding Engine  
      ↓  
Navigation Result

### **Pivotal-node interpretation**

| Arc | Primary Pivotal Node | Why it is load-bearing |
| ----- | ----- | ----- |
| Indoor Classroom-to-Classroom Navigation | **Indoor-Outdoor Pathfinding Engine** | Converts campus topology into a traversable indoor/outdoor route |
| Context-Aware Route Selection | **Context-Aware Route Ranking Engine** | Converts user preferences \+ environmental context into the selected route |
| Transit-Aware Route Comparison | **Multimodal Route Comparison Engine** | Integrates and compares transportation alternatives |

## **Scope/Scoring Implication**

The original output's **3, 3, and 2-node counts are defensible as feature-specific counts**, but they should **not be interpreted as complete dependency counts**.

The important distinction is:

* **Rigorous Feature count:** what the CUJ substantively delivers/owns.  
* **Architectural dependency:** a shared capability required by multiple CUJs.  
* **Pivotal Node:** the articulation-point capability whose removal prevents that particular CUJ from completing.

If the shared **Route Generation / Routing Engine** is counted independently in every arc, the target-capacity calculation will artificially inflate the scope because the same architectural capability is being charged repeatedly. For a graph-based scope model, I would represent it **once as a shared node** and show the three arcs consuming it.

### **Final G-D determination**

**No basic CRUD operations are being incorrectly promoted to Rigorous Features in the three supplied lists.** The principal issue is instead **omission of shared architectural dependencies**, especially the route-generation/topology layer.

Consequently, the strongest revision to the original Exhibit E-E is **not to replace the six listed features**, but to make their dependency graph explicit and distinguish **arc-specific Pivotal Nodes from shared infrastructure**. This preserves the intended target-capacity model while making the architecture actually executable end-to-end.

# **Exhibit G-E: Architectural Leverage & Cascading-Failure Audit**

**Lead engineering assessment:** Both stretch goals have **high architectural leverage** because they extend the base routing pipeline rather than replace it. However, they should be implemented as **optional decision layers downstream of base route generation**. Neither stretch goal should own or mutate the base navigation state. With that boundary, failures in weather, NLP, or transit data degrade route quality/comparison features without breaking the core Indoor Classroom-to-Classroom Navigation workflow.

### **1\. Architectural Leverage Audit**

| Expansion | Reuses from Base / Prior Scope | Net-New Capability | Architectural Leverage |
| ----- | ----- | ----- | ----- |
| **Stretch Goal 1: Context-Aware Route Selection** | Campus topology, Indoor-Outdoor Pathfinding Engine, candidate routes, origin/destination state | Weather context, natural-language preferences, contextual route ranking | **High** — enriches and re-ranks routes already produced by the base routing layer |
| **Stretch Goal 2: Transit-Aware Route Comparison** | Base route generation, candidate routes, contextual ranking pipeline | Campus transit data and multimodal comparison | **High** — adds transit as another route option without requiring a second navigation architecture |

### **2\. State-Management & Cascading-Failure Audit**

| Risk | Failure Scenario | Base-Scope Impact | Required Isolation |
| ----- | ----- | ----- | ----- |
| **Weather API dependency** | Weather request fails, times out, or returns stale data | **Low** if isolated | Fall back to context-free ranking; base route remains valid |
| **Preference interpreter** | NLP incorrectly parses “avoid outside” or produces no usable preference | **Low** | Store interpreted preferences separately from canonical origin/destination and route state |
| **Ranking engine** | Context-aware ranking fails | **Medium** if it becomes the only route-selection path | Preserve the base pathfinder's default route ordering as a fallback |
| **Transit API dependency** | Bus positions/ETAs unavailable or stale | **Low** if isolated | Remove transit alternatives and continue with walking/indoor routes |
| **Multimodal comparison** | Transit comparison cannot calculate a valid route | **Low** | Treat multimodal routes as optional candidates rather than required navigation state |
| **Shared candidate-route state** | Stretch layers overwrite, delete, or mutate routes generated by the base pathfinder | **High** | Maintain immutable/canonical base candidates; ranking layers return ordered references or derived candidates |
| **Chained SG1 → SG2 dependency** | SG2 requires successful weather/NLP processing before comparing transit | **High** | SG2 should consume base candidate routes directly; SG1 context should be optional enrichment |

### **3\. Recommended State Boundary**

The architecture should preserve a one-directional dependency flow:

**Campus Network / Topology**  
→ **Indoor-Outdoor Pathfinding Engine**  
→ **Canonical Candidate Routes**  
→ optional **Context-Aware Ranking**  
→ optional **Multimodal / Transit Comparison**  
→ **Selected Route / Navigation UI**

Weather, natural-language preferences, and transit data should enter as **side inputs**, not become part of the canonical routing state.

This means the base pathfinder owns **route validity**, while the stretch layers own **route preference and comparison**.

### **4\. Cascading-Failure Assessment**

**Stretch Goal 1 introduces a manageable cascading-failure risk.** The main architectural danger is making the Context-Aware Route Ranking Engine the mandatory gateway between route generation and navigation. If that engine fails and the application has no preserved default route, an optional stretch feature can accidentally disable the base scope. The correct failure mode is:

**Context unavailable → default ranking → navigation continues.**

**Stretch Goal 2 has greater potential for accidental coupling because it builds after SG1.** Implementation order should **not** imply runtime dependency. The Multimodal Route Comparison Engine should be capable of comparing transit against the canonical base route even when weather data, preference interpretation, or contextual ranking is unavailable. Its failure mode should be:

**Transit unavailable → transit candidate omitted → indoor/walking navigation continues.**

### **5\. Engineering Decision**

The **3-node SG1 and 2-node SG2 expansions are architecturally justified** because they achieve substantial new behavior while reusing the expensive base routing infrastructure. The primary constraint is **failure containment**.

Neither stretch goal should mutate or become authoritative over:

**origin/destination state → campus topology → base candidate routes → base route validity.**

Instead, SG1 and SG2 should operate as **fail-soft consumers of base routing output**. Under this architecture, the project gains context-aware and multimodal behavior without creating a cascading dependency where failure of an external API, NLP interpretation, or comparison engine disables the MVP.

**Recommended architecture:** **Base routing remains independently executable; SG1 and SG2 are composable enrichment layers.**




---

# AGENTS.md and Honor Code and Peer-Review Pledge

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

## Honor Code and Peer-Review Pledge

We, the undersigned, HAVE received aid from one or more 
LLMs or automated coding assistants on this submitted work. If we 
received aid, the specific tools used were Claude Opus 5.5, Gemini 3.1 Pro, Claude Opus 4.6, GPT-OSS 120b, GPT Sol 5.6. Regardless of assistance, we fully understand  and can defend all code and design choices within this submission. We 
further stipulate that we have peer reviewed every file in the submitted
project code base and confirm that every team member understands the 
execution paths of their assigned modules. We have not concealed any 
violations of the Honor Code.
    
Signed: James Stierle  Date: October 7th, 2026

Signed: Jason Lei  Date: October 7th, 2026

Signed: Mahima Shah  Date: October 7th, 2026

Signed: William Guo  Date: October 7th, 2026

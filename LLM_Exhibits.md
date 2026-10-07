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
[View Full Exhibits in EGMScoping-1.pdf](EGMScoping-1.pdf)

# Elephant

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

# Goldfish

I reviewed **Exhibits E-A and E-B against the five stakeholder interviews, the original questionnaire, and the current A2B proposal/value proposition**. The original research goal was explicitly to learn about indoor-building difficulty, shortcuts, schedules, weather, transportation, and shortcomings in current tools, so those are the dimensions I used for the PM critique. Questionnaire

One important PM issue before the exhibits: **E-A and E-B are generally directionally strong, but they occasionally turn observed behavior into a stronger product requirement than the interviews actually establish.** The clearest validated problem is indoor/campus-specific navigation. Transit and weather are meaningful contextual factors, but the evidence is somewhat less universal. That distinction matters because A2B's current proposition combines indoor shortcuts, transit, weather, and room-level routing into one optimized route. Project Proposal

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

eli5 what you are telling me

Basically, I'm saying **your E-A and E-B are good and mostly supported by your interviews**. You don't need to redo everything. The main issue is that in a few places, you're saying **“students want X” when the interviews actually only show a problem that X could solve.**

Think of it like this:

**What the student said/did:**

> “I got lost in EECS and had to ask someone.”

**What you KNOW from that:**  
→ Finding rooms inside buildings is difficult.

**What you can reasonably infer:**  
→ Better indoor directions would help.

**What you DON'T technically know yet:**  
→ “The student wants an AI-powered room-to-room navigation system.”

They never specifically asked for AI navigation. **That's your solution to their problem.**

### **So, for E-A — Pain Points**

Your strongest findings are basically:

1. **Indoor navigation sucks.** Students get confused by floors, rooms, corridors, connected buildings, etc.  
2. **Apps don't know the useful campus shortcuts.** Students learn things like cutting through EECS/GGBL from friends, signs, or trial and error.  
3. **Getting to the building isn't enough.** They still need to find the right room, entrance, floor, basement, etc.  
4. **Weather changes what route people want.** Sometimes they'd rather stay indoors even if another route is technically faster.  
5. **Buses are unpredictable.** ETAs, crowding, delays, skipped stops, etc.  
6. **Sometimes the best trip involves multiple things** — walk → bus → walk through building, for example.

The other things you listed, like students relying on signs/friends, are **more like evidence that these problems exist**rather than completely separate problems.

### **For E-B — What students want**

Some things students **actually told you they like/want**, such as:

* simple maps/directions  
* seeing where the bus physically is  
* knowing the best entrance  
* useful local/“insider” information

Other things are **your team's proposed solution based on their problems**, such as:

* room-to-room navigation  
* automatically weather-aware routes  
* one route combining buses \+ walking \+ indoor shortcuts  
* automatically changing the route when conditions change

Those are still **good ideas**. I'm just saying don't write:

> **“4/5 students wanted one optimized multimodal route.”**

because they didn't literally say that.

Instead:

> **“4/5 demonstrated multimodal travel behavior, suggesting an opportunity for unified routing.”**

That is much more defensible.

### **The easiest way to remember it**

Your project should tell this story:

**Student behavior → Problem → Need → Our solution**

For example:

> Students learn EECS/GGBL shortcuts through trial and error  
> ↓  
> **Problem:** Current apps don't show indoor campus shortcuts  
> ↓  
> **Need:** Easier guidance through connected buildings  
> ↓  
> **A2B solution:** Map those connections and automatically route through them

So I'm **not saying your ideas are wrong**. I'm saying your research will sound stronger if you're careful about distinguishing:

**“The interviews proved this is a problem”**

from

**“Based on that problem, we think this feature is the solution.”**

And your **strongest overall finding** is very clear: students can usually get to a building, but **navigation breaks down once you need campus-specific knowledge—rooms, floors, connected buildings, shortcuts, entrances, etc.** That's exactly where A2B has a strong reason to exist. Interviews

tell me what to feed into my elephant, the critqiue

Yes — if by **Elephant** you mean you need to feed it the critique so it can generate the next exhibits, I'd give it something like this. This keeps the critique actionable without telling it to throw away E-A/E-B.

> **Senior PM Critique of Exhibits E-A and E-B**

> Overall, Exhibits E-A and E-B identify the right themes and are well grounded in the five stakeholder interviews. However, the analysis should more clearly distinguish between **directly observed stakeholder pain points/desires** and **product features inferred by the team as solutions**.

> **Critique of E-A — Pain Points**

> * Indoor navigation is the strongest and most consistently validated pain point. Students struggle with interconnected buildings, inconsistent floor numbering, corridors, basements, classrooms, and entrances.  
> * Missing indoor shortcuts/building connections is also strongly supported. Students often discover these routes through trial and error, signs, friends, or experience rather than navigation apps.  
> * Difficulty finding specific classrooms, entrances, and exits is strongly supported and could potentially be grouped with the broader indoor-navigation problem rather than treated as completely separate.  
> * Weather is clearly important, but it should be framed as a **routing constraint/context** that changes which route is desirable rather than as a standalone navigation problem.  
> * Transit uncertainty is supported, especially inaccurate ETAs, delays, crowding, and skipped stops. However, "difficulty optimizing transit with walking" goes beyond what participants directly stated and is partly a product interpretation.  
> * Reliance on signs, friends, asking people, and trial and error is better treated as **evidence of existing navigation failures/workarounds** rather than a separate pain point.  
> * Multimodal travel is supported by observed behavior, but avoid assuming that "fastest" is always the goal. Students also care about weather exposure, convenience, and reliability.  
> * Crowding, construction, and changing conditions are legitimate but less consistently supported and should remain secondary.

> **Critique of E-B — Desired Features**

> * Simple maps/directions, useful entrance information, live visual bus locations, and campus-specific/local guidance have the strongest **direct evidence** from participants.  
> * Indoor room-to-room navigation is strongly justified by the problems observed, but it is primarily an **inferred product requirement** rather than something all five participants explicitly requested.  
> * Campus-specific indoor shortcuts are strongly supported because participants already use these routes and describe difficulty discovering them.  
> * Weather-aware routing is a reasonable solution inferred from participants changing their behavior during rain, snow, and cold, but participants did not necessarily explicitly request automatic weather-aware routing.  
> * "One optimized route combining walking, indoor paths, and buses" is a promising **A2B product hypothesis**, but the interviews show multimodal behavior rather than four participants explicitly requesting a unified optimization engine.  
> * Adaptive rerouting for changing conditions is also a reasonable product hypothesis but has weaker direct validation and should be considered secondary.

> **Recommended framing**

> For each finding, distinguish:

> **Observed behavior/evidence → Validated pain or desire → User need → A2B solution hypothesis**

> Example:

> Students learn EECS/GGBL shortcuts through trial and error → Current navigation tools do not expose useful indoor connections → Students need easier guidance through interconnected campus buildings → A2B can use an indoor routing graph to surface those routes automatically.

> The revised exhibits should **not discard the existing findings or rankings unnecessarily**. Instead, tighten wording where the current exhibits overstate what interviewees explicitly requested, consolidate overlapping pain points where appropriate, and clearly label product features that are inferred solutions rather than directly stated stakeholder desires.

That's the critique I would feed it. It preserves what your team already did while telling Elephant **exactly what needs fixing and why**.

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

# Goldfish (tables)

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


# Midterm Assignment – Answer Sheet

**Student name:** Robert-Andrei Gaibar
**Date:** 16th December 2026

## Preparation: existing Digital Twins

### Example 1: Digital Twin Rotterdam (Rotterdam 3D/ Open Urban Platform)

**Link for access:** https://www.rotterdam.nl/werken-leren/3d/

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | To make urban planning and management more efficient, and to act as a shared platform where the city, companies and residents can connect their applications using open standards |
| What questions can it answer? | For example: what does a building and its surrounding look like in 3D, where are trees, cables and underground containers, and, for the emergency services, which risks are near a building (such as moored cruise ships) |
| What is positive? | The 3D city model is open data, it is meant to support many city departments, and the Veiligheidsregio is a real partner. This shows that emergency services can benefit from a twin. |
| What would you have done differently? | Most of the emergency functions are not public, so as an outsider it is hard to see what their twin actually does. I would also publish clear indicators and standard service endpoints. |
| Who are the target audience and stakeholders? | The municipality, the Veiligheidsregio, companies (e.g. BMW, Woonstad Rotterdam), researchers and residents |
| How are outcomes measured? | I could not find published indicators. The value is mostly described through use cases, which is something I want to do better in my own twin. |

### Example 2: Virtual Berlin (3D city model of Berlin)

**Link for access:** https://www.virtual-berlin.de

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | To present Berlin as a business location in 3D, and to offer the city model as open data for planning, research and companies. |
| What questions can it answer? | What a location and its surroundings look like, where planned projects are, and, through the Solar Atlas, how suitable each roof is for solar panels and how much energy it could produce. |
| What is positive? | It covers the whole city (more than 550,000 buildings in CityGML), it is free to download, and the solar layer shows how a 3D model can answer a concrete question per building. |
| What would you have done differently? | It feels mostly static and focused on visualisation and marketing. I would add dynamic data and design it around one specific user decision. |
| Who are the target audience and stakeholders? | Investors and companies, the Senate administration, planners, researchers and homeowners (for solar potential). |
| How are outcomes measured? | The solar layer gives a measurable value per roof (suitability and potential yield), but I found no indicators for the platform as a whole. |

What I take from these examples: both are strong 3D models, but neither clearly shows how its outcomes are measured. For my own twin I therefore start from one user question and define indicators first.

## 1. Decision Making

### 1.1 Your study case

**Study case:** 
An ambulance response digital twin for the municipality of Enschede. I include a 10 km buffer in the road network, because some posts serving Enschede are outside the city (Hengelo, Haaksbergen).

I chose Enschede because response times can change a lot over a short distance here. There is a dense centre with multi-story flats, but also rural villages such as Boekelo and Usselo. In addition, there is only one emergency department, the Medisch Spectrum Twente (MST), and just a few posts nearby, so I expect that even one road closure could leave part of the city outside the norm.


**What is your Digital Twin goal?**

The goal of my digital twin is to show which addresses in Enschede are at risk of missing the 15-minute ambulance response norm, both right now and for the coming days, and which action could bring them back within the norm.

In the Netherlands, an ambulance has to arrive within 15 minutes for at least 95% of life-threatening (A1) calls. These 15 minutes are roughly split into 2 minutes of triage at the control room, 1 minute to leave the post and 12 minutes of driving. Posts are planned so that 97% of residents are within 12 minutes of driving. However, this planning uses static yearly models, which miss two things that my twin focuses on:
1. **The city as it is today:** roadworks, closures and rush hour change drive times every day.
2. **The vertical “last metre”:** the 15 minutes stop at the address, but reaching a patient on the 15th floor takes extra minutes. This is why I would need a 3D city model, since a 2D drive-time map cannot show it.


**What questions can your Digital Twin answer?**

1. Which addresses can currently be reached within 12 minutes of driving and what share of residents is that compared with the 97% norm?
2. How many residents lose coverage because of current and planned road closures and where do they live?
3. Which buildings have a long last-metre time because of their height?
4. Which addresses exceed 15 minutes in total once dispatch, driving and the last metre are added together?
5. At which hours of the day does coverage drop below the norm?
6. How much would coverage improve if a standby ambulance were placed at a certain location or if a closure were moved to the night?


**Who are your target audience and stakeholders?**

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Ambulance Oost planner | The person who plans ambulance posts and standby positions in Twente | Not being surprised by coverage dropping below the norm and having evidence for where to put standby vehicles | Up-to-date coverage, results per address, the option to test scenarios, and assumptions that are clearly shown | Medium, since they use maps every day but are not GIS analysts | High, because they know the norms, the fleet, and the area very well |
| Control room shift leader (Meldkamer Oost-Nederland) | Dispatches ambulances and moves free vehicles to fill gaps | Seeing straight away which part of the city is uncovered| One simple and fast screen, without any analysis steps | Low to medium, as they mostly use operational map tools | High, because they work with the norm every shift |
| Municipality of Enschede, roadworks coordinator | Approves road closures and temporary traffic measures | Being able to approve roadworks without putting emergency access at risk | The impact of a planned closure before approving it, and data they can open in their own GIS | High, since they work with GIS on a daily basis | Low, as they usually do not know the ambulance norms in detail |
| Residents and local council | The people who depend on the ambulance service | Reassurance and more transparency | A simple public map with aggregated coverage only, never individual incidents | Low, as they are the general public | Low, they mostly know the "15 minutes" from the news |

**Summary of the user requirements: what are the expected outcomes and measurements?**

Users mainly want to see where coverage is too low and how many people are affected, compared with the norms. They also want to know what changed (closures versus a normal day), when (rush hour) and which buildings are a problem because of their height. Finally, they need a before/after comparison that proves an action helps, and visible assumptions, otherwise I doubt a planner would trust the results.

**How will you measure these outcomes?**

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| 1. Drive-time coverage | Share of residents (CBS 100m grid) that can be reached within 12 min of driving from the nearest post, calculated with pgRouting. The target is at least 97% | % of residents | Every 10 min (live), plus a daily report |
| 2. Coverage lost to closures | Residents and addresses that move from within 12 min to beyond 12 min because of NDW closures, compared with baseline without closures | Number of residents and addresses | Every 10 min, and once for each roadworks permit |
| 3. Vertical access time | 1min for parking, plus walking to the entrance, plus number of storeys x time per storey. I estimate storeys as (3DBAG roof height - ground height) / 3m | Minutes per building | Once per 3DBAG release (yearly) |
| 4. Addresses beyond 15 min | Addresses where 3 min dispatch + drive time + vertical access time is more than 15 min | Number and % of addresses | Every 10 min, plus a daily summary |
| 5. Hours below norm | Number of hours per day in which indicator 1 is below 97%, using hourly speed factors from NDW | Hours per day | Daily, reviewed weekly |
| 6. Post → patient → hospital | Share of residents for whom the trip from post to address and then on to MST takes 45 min or less | % of residents | Monthly, and for every scenario |

Scenarios are compared by the change in indicators 1 and 4.

## 2. Collection and Interactions

### 2.1 Data needs

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| 3D buildings (3DBAG LoD1.3) | Building height to estimate storeys, and the 3D view | Yes | Open (CC BY 4.0; credit "© 3DBAG by tudelft3d and 3DGI") | https://3dbag.nl | Download the tiles as CityJSON/GeoPackage and process them with cjio |
| Addresses and building use (BAG) | Number of addresses per building | Yes | Open (public domain) | https://api.pdok.nl/kadaster/bag/ogc/v2 | OGC API Features with a bounding box |
| Population (CBS 100m grid) | Residents per grid cell | Yes | Open (CC BY 4.0) | https://api.pdok.nl/cbs/vierkantstatistieken100m/ogc/v1 | OGC API Features |
| Municipal boundary | Defines the study area | Yes | Open (CC BY 4.0) | https://api.pdok.nl/kadaster/brk-bestuurlijke-gebieden/ogc/v1 | OGC API Features |
| Road Network | Routable graph | Yes | Open (ODbL, share-alike) | OpenStreetMap, https://download.geofabrik.de | Import with osm2pgrouting |
| Maximum speeds | To fill in missing OSM speeds | Yes | Open (CC0) | Rijkswaterstaat road attributes, https://data.overheid.nl | CSV download and spatial matching |
| Closures and roadworks | Live state of the road network | Yes | Open (NDW terms of use) | NDW, https://opendata.ndw.nu (Melvin) | Read the DATEX II feed every 10 min |
| Historical traffic speeds | Hourly speed factors | Partly | Open (NDW terms of use) | NDW Dexter, https://docs.ndw.nu | One-time download |
| Ambulance posts and hospital | Start and end points of the routes | Partly | Public information | Ambulance Oost, MST, OSM | Digitise them myself |
| Live ambulance positions and incident data | Vehicle availability and validation | No | Confidential | Ambulance Oost/control room | Not used. Instead I assume the nearest post has a free vehicle and check plausibility against published RIVM/AZN figures. I will not scrape P2000 messages because of privacy |
| Time per storey | Vertical access model | No | - | - | I will assume a value and run a sensitivity analysis (15/30/45s) |

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

![Architecture and data interactions](figures/track-a/architecture.png)
*Figure 1 – Architecture (orange = live data).*

Where possible, I link datasets through shared identifiers, and otherwise through spatial joins. 3DBAG and BAG share the BAG building ID, so storeys and number of addresses can be combined per building. Each address is snapped to the nearest road node, and the residents of each CBS cell are divided over its addresses. Speed limits and NDW closures are matched spatially to the OSM edges.

The data also interacts over time: a new closure changes edge costs, then drive times, then the indicators and finally the building colours in 3D.

### 3.2 How can you process the data?

First, I load everything into PostGIS and build a pgRouting graph, with edge cost = length/(maximum speed x a factor per road class). Then I estimate storeys from 3DBAG, calculate drive times from all posts to every address and grid cell and add dispatch and last-metre time. Every 10 minutes the NDW closures are applied and only the affected areas are recalculated. Finally, the results are published as OGC API - Features and 3D Tiles, with scenarios through OGC API - Processes (see Figure 2). 

### 3.3 Flowchart

![Flowchart of the Digital Twin](figures/track-a/methodology_flowchart.png)
*Figure 2 – Workflow.*

### 3.4 Methods and tools

I did the Track A exercises, but I chose a coded workflow, mainly because the live NDW link and the services I provide need it.

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Data Access | OGC API queries and downloads | Python, GDAL (QuickOSM for quick checks) | PDOK offers OGC APIs and scripts make the process repeatable |
| City-wide 3D buildings | LoD1.3 heights converted to storeys | 3DBAG, cjio | For my question only the building height matters, not the roof shape. LoD1.3 also keeps the scene light, so in this case a higher LoD is not automatically better |
| Detailed model and video | Modelling one high-rise in detail (entrance, stairs, lift) and rendering flythrough | Blender, Twinmotion | I used both in the Track A exercises. They are great for one detailed model and a video, but not for thousands of georeferenced buildings, so that part is done in Python |
| Storage | Spatial database | PostGIS | One central database for everything, and simpler than 3DCityDB since I only need footprints, heights and a few attributes |
| Routing | Multi-source Dijkstra | pgRouting | Routing runs directly next to the data and unlike ArcGIS Network Analyst it does not need a license |
| Live data | Parsing DATEX II and matching it to road edges | Python, cron | NDW publishes these feeds as open data |
| Services | OGC API - Features and Processes | pygeoapi | Open standards with OpenAPI documentation, so other GIS software, dashboards or even AI agents can use them |
| Visualisation | 3D Tiles with data-driven styling | pg2b3dm, CesiumJS | Open source and runs in the browser. Compared to Unity, it also handles geospatial standards much better |

Core: drive-time indicators, one closure scenario, the Features service and the 3D view. Extensions if time allows: the live NDW feed, the scenario service, hourly speeds and the detailed model.

## 4. Insights

### 4.1 UI mockup

![UI mockup of the Digital Twin](figures/track-a/ui_mockup.png)
*Figure 3 – Planner view (placeholder values).*

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

The planner opens a web page, so nothing needs to be installed. Buildings are coloured green (<= 12 min), amber (12-15 min) or red (> 15 min), and a side panel compares the indicators with their norms. Clicking a building shows its storeys, addresses, drive time and last-metre time, so the planner can see whether the problem is the road or the building. With the time slider they can look at rush hours and in the scenario panel they can place a standby point or draw a closure and compare the result before and after. Because the services are open standards, the municipality can also load them in QGIS.

**What are the expected outcomes?**

I expect the twin to give the planner an early warning when coverage drops, with evidence for where a standby vehicle would help. The municipality can check emergency access before approving roadworks, for example moving work to the night. The twin also makes the vertical dimension visible, with a list of tall buildings where the total response exceeds 15 minutes even though the drive time is fine.

However, the results are estimates based on assumed speeds and time per storey, and they assume the nearest post always has a free vehicle. The twin should therefore support the official planning models, not replace them.

---

## References

- Ambulancezorg Nederland (2024). *Sectorkompas Ambulancezorg 2024*.
- Biljecki, F., Ledoux, H., & Stoter, J. (2016). An improved LOD specification for 3D building models. *CEUS*, 59, 25–37.
- Cárdenas-León, I., Nourian, P., Koeva, M., & Pfeffer, K. (2026a). Where to start with urban digital twins? *CEUS*, 131, 102512.
- Gemeente Rotterdam (2024). *Rotterdam 3D*. https://www.rotterdam.nl/werken-leren/3d/
- Krüger, A., & Kolbe, T. H. (2012). Building analysis for urban energy planning using key indicators on virtual 3D city models – the Energy Atlas of Berlin. *ISPRS Archives*, XXXIX-B2, 145–150.
- Peters, R., Dukai, B., Vitalis, S., van Liempt, J., & Stoter, J. (2022). Automated 3D reconstruction of LoD2 and LoD1 models for all 10 million buildings of the Netherlands. *Photogrammetric Engineering & Remote Sensing*, 88(3), 165–170.
- RIVM (2025). *Referentiekader spreiding en beschikbaarheid ambulancezorg 2025*.
- Tweede Kamer (2025). Aanhangsel Handelingen 2024–2025, nr. 1661.

_AI use: I drafted this plan with help from an AI assistant (Claude). More details will follow in the "How did I use AI" section of the final report._

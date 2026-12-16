# Midterm Assignment – Answer Sheet

**Student name:** _your name_
**Date:** _submission date_

## Preparation: existing Digital Twins

### Example 1: _name of the Digital Twin_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |

### Example 2: _name of the Digital Twin_

**Link for access:** _URL_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Your answer here._ |
| What questions can it answer? | _Your answer here._ |
| What is positive? | _Your answer here._ |
| What would you have done differently? | _Your answer here._ |
| Who are the target audience and stakeholders? | _Your answer here._ |
| How are outcomes measured? | _Your answer here._ |

## 1. Decision Making

### 1.1 Your study case

**Study case:** 
An ambulance response digital twin for the municipality of Enschede. I include a 10 km buffer in the road network, because some posts service Enschede are outside the city (Hengelo, Haaksbergen).

I chose Enschede because response times can change a lot over a short distance here. There is a dense centre with multi-story flats, but also rural villages such as Boekelo and Usselo. In addition, there is only one emergency department, the Medisch Spectrum Twente (MST), and just a few posts nearby, so I expect that even one road closure could leave part of the city outside the norm.


**What is your Digital Twin goal?**

The goal of my digital twin is to show which addresses in Enschede are at risk of missing the 15-minute ambulance response norm, and both right now and for the coming days, and which action could bring them back within the norm.

In the Netherlands, an ambulance has to arrive within 15 minutes for at least 95% of life-threatening (A1) calls. These 15 minutes are roughly split into 2 minutes of triage at the control roo, 1 minute to leave the post and 12 minute of driving. Posts are planned so that 97% of residents are within 12 minutes fo driving. However, this planning uses static yearly models, which miss two things that my twin focuses on:
**The city as it is today**: roadworks, closure and rush hour change drive times every day.
The vertical “last metre”: the 15 minutes stop at the address, but reaching a patient on the 15th floor takes extra minutes. This is why I would need a 3D city model, since a 2D drive-time map cannot show it.


**What questions can your Digital Twin answer?**

1. Which addresses can currently be reached within 12 minutes of driving and what share of residents is that compared with the 97% norm?
2. How many residents lose coverage because of current and planned road closures and where do they live?
3. Which building have a long last-metre time because of their height?
4. Which addresses exceed 15 minutes in total once dispatch, driving and the last metre are added together?
5. At which hours of the day does coverage drop below the norm?
6. How much would coverage improve if a standby ambulance were placed at a certain location or if a closure were moved to the night?


**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Ambulance Oost planner | The person who plans ambulance posts and stanby positions in Twente | Not being surprised by coverage dropping below the norm and having evidence for where to put standby vehicles | Up-to-date coverage, results per address, the option to test scenarios, and assumptions that are clearly shown | Medium, since they use maps every day but are not GIS analysts | High, because they know the norms, the fleet, and the area very well |
| Control room shift leader (Meldkamer Oost-Nederland | Dispatches ambulances and moves free vehicles to fill gaps | Seeing straight away which part of the city is uncovered| One simple and fast screen, without any analysis steps | Low to medium, as they mostly use operational map tools | High, because they work with the norm every shift |
| Municipality of Enschede, roadworks coordinator | Approves road closures without putting emergency access at risk | The impact of a planned closure before approving it, and data they can open in their own GIS | High, since they work with GIS on a daily basis | Low, as they usually do not know the ambulance norms in detail |
| Residents and local council | The people who depend on the ambulance service | Reassurance and more transparency | A simple public map with aggregated coverage only, never individual incidents | Low, as they are the general public | Low, they mostly know the "15 minutes" from the news |

**Summary of the user requirements: what are the expected outcomes and measurements?**

Users mainly want to see where coverage is too low and how many people are affected, compared with the norms. They also want to know what changed (closures versus a normal day), when (rush hour) and which buildings are a problem because of their height. Finally, they need a before/after comparison that proves an action helps, and visible assumptions, otherwise I doubt a planner would trus the results

_Your answer here._

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Drive-time coverage | Share of residents (CBS 100m grid) that can be reached within 12 min of driving from the nearest post, calculated with pgRouting. The target is at least 97% | % of residents | Every 10 min (live), plus a daily report |
| Coverage lost to closures | Residents and addresses that move from within 12 min to beyond 12 min because of NDW closures, compared with baseline without closures | Number of residents and addresses | Every 10 min, and once for each roadworks permit |
| Vertical access time | 1min for parking, plus walking to the entrance, plus number of storeys x time per storey. I estimate storeys as (3DBAG roof height - ground height) / 3m | Minutes per building | Once per 3DBAG release (yearly) |
| Addresses beyond 15 min | Addresses where 3 min dispatch + drive time + vertical access time is more than 15 min | Number and % of addresses | Every 10 min, plus a daily summary |
| Hours below norm | Numbers of hours per day in which indicator 1 is below 97%, using hourly speed factors from NDW | Hours per day | Daily, reviewed weekly |
| Post -> Patient -> Hospital | Share of residents for whom the trip from post to address and then on to MST takes 45 min or less | % of residents | Monthly, and for every scenario |

Scenarios are compared by the change in indicators 1 and 4.

## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| 3D buildings (3DBAG LoD1.3) | Building height to estimate storeys, and the 3D view | Yes | Open (CC BY 4.0; credit "© 3DBAG by tudelft3d and 3DGI") | https://3dbag.nl | Download the tiles as CityJSON/GeoPackage and process them with cjio |
| Addresses and building use (BAG) | Number of addresses per building | Yes | Open (public domain) | https://api.pdok.nl/kadaster/bag/ogc/v2 | OCG API Features with a bounding box |
| Population (CBS 100m grid) | Residents per grid cell | Yes | Open (CC by 4.0) | https://api.pdok.nl/kadaster/bag/ogc/v2 | OGC API Features |
| Municipal boundary | Defines the study area | Yes | Open (CC by 4.0) | https://api.pdok.nl/kadaster/brk-bestuurlijke-gebieden/ogc/v1 |  OCG API Features |
| Road Network | Routable graph | Yes | Open (ODbL, share-alike) | OpenStreetMap, https://download.geofabrik.de | Import with osm2pgrouting |
| Maximum speeds | To fill in missing OSM speeds | Yes | Open (CC0) | Rijkswaterstaat road attributes, https://data.overheid.nl | CSV download and spatial matching |
| Closures and roadworks | Live state of the road network | Yes | Open (NDW terms of use) | NDW, https://opendata.ndw.nu (Melvin) | Read the DATEX II feed every 10 min |
| Historical traffic speeds | Hourly speed factors | Partly | Public information | NDW Dexter, https://docs.ndw.nu | One-time download |
| Ambulance posts and hospital | Start and end points of the routes | Partly | Public information | Ambulance Oost, MST, OSM | Digitise them myself |
| Live ambulance positions and incident data | Vehicle availability and validation | No | Confidential | Ambulance Oost/control room | Not used. Instead i assume the nearest post has a free vehicle and check plausibility against published RIVM/AZN figures. I will not scrape P2000 messages because of privacy |
| Time per storey | Vehicle access model | - | - | I will assume a value and run a sensitivity analysis (15/30/45s) |

Add as many datasets as you need.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

_Your answer here._

### 3.2 How can you process the data?

_Your answer here._

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

<!-- Uncomment and update this line to show your image:
![Flowchart of the Digital Twin](figures/flowchart.png)
-->

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| _Processing or visualization step_ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

## 4. Insights

### 4.1 UI mockup

Create the mockup by hand, in Figma or with a similar tool, and save an image in `figures/`.

<!-- Uncomment and update this line to show your image:
![UI mockup of the Digital Twin](figures/ui-mockup.png)
-->

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

_Your answer here._

**What are the expected outcomes?**

_Your answer here._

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
| --- | --- | --- | --- | --- | --- |
| Control room shift leader (Meldkamer Oost-Nederland | Dispatches ambulances and moves free vehicles to fill gaps | Seeing straight away which part of the city is uncovered| One simple and fast screen, without any analysis steps | Low to medium, as they mostly use operational map tools | High, because they work with the norm every shift |

**Summary of the user requirements: what are the expected outcomes and measurements?**

_Note_: this is not related to the performance of the Digital Twin nor to the quality of your work. Think of what are the users expectations and what are the things they want to see in the Digital Twin.

_Your answer here._

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| _Example: Shaded sidewalks_ | _Sidewalk in shade at 15:00, measured with a 3D GIS shadow analysis._ | _% of sidewalk length_ | _Monthly_ |
| _Indicator 1_ | _Your answer here._ | _Your answer here._ | _Your answer here._ |
| _Indicator 2_ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

Add as many indicators as you need.

## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| _Dataset_ | _Your answer here._ | _Your answer here._ | _Your answer here._ | _Your answer here._ | _Your answer here._ |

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

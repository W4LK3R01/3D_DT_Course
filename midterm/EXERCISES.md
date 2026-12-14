# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** _your name_
**Date:** _submission date_

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [X] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: Visualising existing data

**Result**

![Exercise 1 heightmap](figures/track-a/R_34FN2.png)

[Exercise 1 buildings (OBJ)](figures/track-a/Untitled.obj)

**Reflection**

- **What did you do?**
  I built a 3D model of the University of Twente campus, based on the AHN3 surface model. I put it in TerreSculptor first, changed dimensions, inverted it, cropped it to the campus, lowered the height scale, resampled it to UE and exported it.
  For the second part, i took two tiles from 3DBAG as OBJ, imported them to Blender, joined them, moved them to origin, aligned them north, separated the buildings by loose parts and then exported the result as one singular OBJ.  
- **What did you struggle with, and how did you solve it?**
  Only problem I encountered was differentiating between the edit mode and object mode in Blender and messed up the scene initially, but I restarted the last part of the exercise and did it correctly.
- **How useful is it for your own digital twin? Will you use it in your final?**
  I believe this will be very useful for my final since it gives me a starting point and a good idea of the workflow, finding the terrain, using Blender, 

### Exercise A2: QGIS in Blender

**Result**

![Exercise 2 Building Plot](figures/track-a/exercise2+3.blend)

**Reflection**

- **What did you do?**
  I made a building in QGIS on the UT campus, creating a "Buffer" and a "Difference" for the water pond in the middle of the building, which i connected to a nearby river. Then, I exported the layers to Blender with an extra addon GIS, then i turned them into a 3D model plot with the campus map reference under it.

  Note: I had written this file after I finished all exercises, and since exercises 2 and 3 mix their results and plots, I did not save the initial plot from exercise 2 and I only have the building from exercise 3. I deeply apologise for this and I hope that this proves that I did do exercise 2.
- **What did you struggle with, and how did you solve it?**
  I struggled a bit with the water plot initially since I did not exactly understand how i was supposed to represent it, and also i forgot to save the layer itself, and whenever I imported it in Blender, it never showed up. After i fixed it and saved the difference, my the campus reference did not show since it was visible only from top view by default.
- **How useful is it for your own digital twin? Will you use it in your final?**
  I think this helps me since if i want to make a digital twin, it teaches me how to find it on the map, how to play a random building i would build and also export it to blender.

### Exercise A3: Creating a 3D building in Blender

**Result**

![Exercise 3 result](figures/track-a/exercise2+3.blend)

**Reflection**

- **What did you do?**
  I learned how to do basic modelling in Blender through inset, extrude, loop cuts and bevel by practicing them on the initial cube. Then, i used the plot from exercise 2 to create a campus building, i made it similar to Carre but i tried giving it a castle-like design, i added windows, red patterns around it, blue windows and two entrances. i changed its materials and checked if all the faces are in the same direction
- **What did you struggle with, and how did you solve it?**
  Blender was crashing everytime i tried changing the material on the building, and i had to change my GPU backend from Vulkan to OpenGL, which fixed it. I also had issues with the face orientation since i learned that newer blender versions only show wrong faces in red, and i chose my material to be red as well, however, i solved it quickly with Solid view.
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A4: _name of the exercise_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A5: _name of the exercise_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

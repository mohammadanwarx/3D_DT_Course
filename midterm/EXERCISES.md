# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** _(Mo) Mohamedelmustafa Gasmalla_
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

- [ ] **Track A – no programming:** the 5 initial exercises
- [✓] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---


---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**
![Exercise B1 result](figures/track-b/b1_2result.png)
![Exercise B1 result](figures/track-b/b1_1result.png)
![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**  
  _In this exercise, we built a cross-domain digital twin that integrates data from multiple sectors (energy, ecology, and mobility) and analysed it to create insightful layers. Following the tutorial, I have built a study area manifest, starting by using the neighbourhood boundary from the national register (CBS), requesting all the data (CBC, AHN, OSM, bag3D, bag) from PDOK through OGC API and testing that the response message is supposed to be (200).<br> In the second step, I created a unified building dataset from 3D bag, which contains sparse but rich geometric information, and bag, which contains rich other attribute data; I grouped them to create building objects. <br><br>To answer the questions: how much energy buildings use and how much their roofs generate. We used PV data, and I calculated the PV kilowatt-peak by estimating the size of the solar panel that can fit on the roof area, then calculating the yearly solar electricity that is generated from the roof. <br> The next step is to calculate canopy height using the two AHN products (DSM and DTM). For every cell above the ground, we can check and measure canopy height using DSM-DTM where trees are≥ 3m. Furthermore, for the mobility part, I extracted bus stops and charging stations from OSM points, which were then used to calculate layers such as distance to bus stops and distance to EV charging stations.<br> <br> We integrated all the different sectors, added them to the building attributes, and calculated the opportunity score using different weights for each feature. Finally, I tried to visualise our processed layers both in QGIS 3D visualisation and on CesiumJS._  

- **What did you struggle with, and how did you solve it?**  
  _I struggled in many places in this exercise, where I encountered coding errors, starting with requesting OGC APIs from different PDOK services, which returned 404 bad request, and I faced issues in task 17, where I couldn't calculate PV\_kwp correctly. I used debugging techniques and consulted AI tools to resolve these issues, which improved my understanding of the workflow and the causes of the errors._
  
- **How useful is it for your own digital twin? Will you use it in your final?**
  _This is the most useful exercise for my project, as I am also planning to work with solar energy and energy in general using the same PV data, which gave me a clear idea of how to build and design a workflow in this direction._

### Exercise B2: Sensor data integration

**Result**
![Exercise B2 result](figures/track-b/b2_result.png)
![Exercise B2 result](figures/track-b/b2_1result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**  

_In this exercise, I acquired hourly temperature data from a physical sensor on the RIVM platform using their API public open service (OGC SensorThings API), starting by creating a first test API using the library (FAST API) to build the backend application and (httpx) to initiate requests to the server. Secondly, we made an HTML page that was later designed with a specific template. Moreover, we inspected the  XML response from the (GetCapabilities) call from the RIVM server, which shows the service capabilities and metadata, to understand it and extract the main required information such as IDs for the sensor box and result categories, sensor name and location. This information helped with the next step, which is creating a configuration JSON file that contains the IDs for the sensor and the temperature result, and other configurations related to the call frequency (300 s) and what is considered an old value? (Every data point passed the 4-hour interval)._

_This configuration is helpful later when creating main.py and using it to build a Python workflow that calculates the required time for another request or identifies if the value is old or new._ 

_I built an (app.js) JavaScript file that takes the data from our backend (Python) and writes the values on our web page. Also, it uses Leaflet to plot the sensor location on an OpenStreetMap <br> After successfully requesting and receiving the required information, I modified the HTML file and added CSS styling to change the text styles and the main interface design._  

- **What did you struggle with, and how did you solve it?**   

_I struggled to inspect the server information because the XML response wasn't understandable enough for me to use its parameters for the request. I reviewed the OGCI SensorThings API guide and understood how to use it. <br> request to the Python backend and read the response resulted in many errors. After reviewing the exercise workflow from the start, I found that my files don't have the same exercise file structure._  

- **How useful is it for your own digital twin? Will you use it in your final?**   
  _This exercise is very useful for me. I am not planning to connect my final digital twin to a live sensor platform exactly as in the exercise. Still, I will use this information with FastAPI and the same workflow to generate hourly data from different platforms._

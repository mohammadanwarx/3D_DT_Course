# Midterm Assignment – Answer Sheet

**Student name:** _(Mo) Mohamedelmustafa Gasmalla_
**Date:** _12/15/2026_

## Preparation: existing Digital Twins

### Example 1: _Aadorp Energy Twin_

**Link for access:** _[Aadorp Energy Twin](https://aadorp-energy-dt.twinlink.eu)_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _To provide cross-domain, integrated insights on renewable energy potential, ecology, CO2 emissions, and mobility data. And provide scenario assessment in energy transition-based scenarios._ |
| What questions can it answer? | _How much energy do buildings consume? And can they generate renewable energy to reduce this consumption?  How much does it cost yearly, and how can this cost be reduced? What are the buildings far from the bus station?._ |
| What is positive? | _This digital twin allows the user to build new things and try different scenarios based on it; it also provides cross-domain data that interact together to create richer insights. And it directly addresses stockholders by simplifying complex information with understandable figures ( such as financial costs)._ |
| What would you have done differently? | _I will increase the depth of my estimations; for example, roof potentials should account for shadowing from trees and the roof's orientation to the sun. The cost of the panel should be considered. I will add future climate projections to try different scenarios under different climate scenarios. I will add wind turbines, as it's the most valuable source for renewable energy in the Netherlands_ |
| Who are the target audience and stakeholders? | _Municipality, energy companies,  planners and residance._ |
| How are outcomes measured? | _The outcomes are measured using energy indicators and scenario-based calculations, with some of them being actual data, such as energy consumption, and others estimated or measured, such as energy bills._ |

### Example 2: _Helsinki Heating Demand Prediction_

**Link for access:** _[Helsinki Heating Demand Prediction](https://kartta.hel.fi/3d/heating/Apps/Helsinki/view.html)_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _Helsinki Digital Twin is a digital twin focused on an energy and climate atlas. It helps the city, planners, and energy companies make better decisions, as the digital twin shows building-by-building energy consumption, heating demand, building solar potential, and CO2 emissions._ |
| What questions can it answer? | _What is building energy consumption? Heating demand? Its CO2 emissions and its solar energy potential?._ |
| What is positive? | _It's very simple to visualise and use it with clear layers and graph charts that show historical or projected data ._ |
| What would you have done differently? | _I think I will provide more detailed comparisons and scenario designs, since the digital twin only shows the current situation and doesn't simulate what will happen if we build something._ |
| Who are the target audience and stakeholders? | _The target audience is the Helsinki municipality, energy companies, and planners._ |
| How are outcomes measured? | _The digital twin provides different layers (CO2 emissions, energy demand, heating-saving potential) and uses pre-project climate and urban development scenarios to estimate how these parameters change._ |

## 1. Decision Making 

### 1.1 Your study case

**Study case:** _Hengelo Renewable Energy Twin._
_I have chosen the town of Hengelo because it already has a clear municipal plan for renewable energy, published alongside several challenges. Wind turbines have been studied in Hengelo, but many spatial constraints make it difficult due to limited space. <br> Moreover, the municipality published indicators of natural gas consumption amid the energy transition challenge of converting this demand to electricity. Therefore, my method investigates and addresses these challenges and simulates their scenarios._

**What is your Digital Twin goal?**

_The main goal of this digital twin is to enable Hengelo municipality and energy planners to simulate and plan for new renewable energy installations, such as rooftop solar panels and wind turbines. Moreover, it enables rapid assessments of potential future energy installations to determine how they could meet residential energy demand, reduce domestic natural gas use, and replace it with sustainable energy sources. <br><br> The digital twin aims to create a user-friendly environment that allows users to build new renewable energy installations, modify existing buildings and land uses, and run different scenarios on estimated energy generation and demand reduction. The platform will equip users with core exploration and analysis tools that enable them to interact actively with the platform, such as building and injecting solar panels directly on building roofs when space and geometry allow. Moreover, the digital twin will cross climatic parameters ( sun, wind) and how these current climate factors will impact energy generation under a changing climate; adding future climate projections and their different scenarios will allow developers to see the bigger picture; for instance, how current solar energy potential can change as we are living in a world of a changing climate. <br> <br> Furthermore, the platform aims to experiment with AI agent integration to help users explore different scenarios, find optimal low-cost, high-effectiveness new installations, and interact more effectively with the digital twin environment._

**What questions can your Digital Twin answer?**

- _The main questions are:<br><br> 1- What are the best places to establish new renewable energy (solar rooftop, wind turbines) installations? And what is the potential energy production from these installations in Hengelo?<br>2- To what extent could planned renewable energy projects meet residential electric demand? And reduce dependency on natural gas for domestic heating?<br> 3- How do urban characteristics (roof geometry, orientation, building height and surroundings) influence solar panel energy potentials?<br>4- To what extent could renewable energy reduce CO2 building emissions?<br>5- How can AI agents support renewable energy planning?_

**Who are your target audience and stakeholders?**

Add one row for each stakeholder.

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Municipality of Hengelo | Local government responsible for urban planning and the energy transition. | Reliable information to support planning and decision-making. | 3D visualisation, renewable energy potential assessments and scenario comparisons. | Medium – familiar with spatial information used in planning. | High – responsible for local energy and spatial planning. |
| Residents | People living in Hengelo. | Understanding renewable energy opportunities and potential benefits for their homes. | A simple interface showing rooftop solar potential, energy demand and understandable scenario results. | Low – limited need for specialised geospatial tools. | Low – general knowledge of household energy use and renewable energy. |
| Housing associations | Organisations managing residential properties. | Identifying opportunities to improve the energy performance of their housing stock. | Building-level solar potential, energy demand information and comparisons of improvement scenarios. | Medium – may use building and location-related information. | Medium – knowledge of residential buildings and energy efficiency. |
| Energy companies and developers | Companies involved in developing and installing solar panels and wind turbines. | Identifying suitable locations and estimating potential energy production. | Renewable energy potential assessments, spatial suitability analysis and scenario evaluation. | Medium – use spatial information for project planning. | High – specialised knowledge of renewable energy technologies and energy production. |
| Grid operator (Enexis) | Organisation responsible for managing the local electricity distribution network. | Understanding the potential impact of new renewable energy installations on the electricity network. | Spatial information on electricity generation and demand to support energy infrastructure planning. | High – works with geospatial network and infrastructure data. | High – specialised knowledge of electricity distribution and grid capacity. |
| Province of Overijssel | Regional government responsible for regional planning and energy policy. | Supporting regional renewable energy targets and spatial planning decisions. | Regional renewable energy potential assessments and spatial scenario comparisons. | Medium – uses geospatial information for regional planning. | High – responsible for regional energy and spatial policy. |


**Summary of the user requirements: what are the expected outcomes and measurements?**

_Note_: this is not related to the performance of the Digital Twin nor to the quality of your work. Think of what are the users expectations and what are the things they want to see in the Digital Twin.

_Your answer here._

**How will you measure these outcomes?**

Define a few SMART indicators. Each indicator must be Specific, Measurable, Achievable, Realistic and Timely.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| _Example: Shaded sidewalks_ | _Sidewalk in shade at 15:00, measured with a 3D GIS shadow analysis._ | _% of sidewalk length_ | _Monthly_ |
| _1 rooftop solar energy potential_ | _Estimate the annual electricity generation potential from PV data and geometry, orientation  and shading analysis._ | _kWh/year._ | _Annually._ |
| _2 Wind energy potential_ | _Estimate annual electricity generation from planned new wind turbines, using wind data and turbine specifications._ | _kWh/year._ | _Annually._ |
| _3 Renewable electricity contribution_ | _Measure the percentage of proposed renewable energy installations from the building's annual electric consumption data._ | _% from electricity demand._ | _Annually._ |
| _4 yearly natural gas consumption_ | _Upsample the natural gas consumption data from per district to per-building level to show how every building's natural gas consumption is estimated ._ | _m³/year._ | _Annually._ |
| _5 CO₂ emission_ | _i will use the official Dutch indicator that converts energy consumption to an emission factor._ | _tonnes CO₂/year._ | _Annually._ |
| _6 CO₂ emission reduction_ | _Estimate the annual reduction in CO₂ emissions under each renewable energy and heating electrification scenario compared with the baseline scenario.._ | _tonnes CO₂/year._ | _Annually._ |
| _7 shadowing analysis_ | _Estimate the shadow origntation and overlaps based on building data and trees and solar._ | _._ | _monthly._ |
| _7 future climate projections (sun, wind)_ | _i will use KNMI’23 Climate Scenarios and empoly future scinarios based on future climate projections solar, wind..etc._ | _multiple units._ | _multiple years._ |

Add as many indicators as you need.

## 2. Collection and Interactions

### 2.1 Data needs

Explain which data you need, whether it is available, and whether it is open source or proprietary.

# 2.1 Data Requirements

The following datasets are required to develop the 3D Digital Twin of Hengelo. They will support the 3D visualisation of the urban environment, the assessment of renewable energy potential, and the analysis of how locally generated renewable electricity could contribute to reducing residential dependence on natural gas.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
|---|---|---|---|---|---|
| **3D building models and attributes** | Represent buildings in the 3D environment and extract rooftop geometry for solar panel placement and potential calculations. | Yes | Open source | [3D BAG](https://3dbag.nl/) and [BAG / PDOK](https://www.pdok.nl/introductie/-/article/basisregistratie-adressen-en-gebouwen-ba-1) | Download 3D building models and building attributes for the study area and integrate them into CesiumJS. |
| **Elevation data (AHN)** | Provide terrain elevation and support the analysis of building heights, rooftop geometry and potential shading effects. | Yes | Open source | [Actueel Hoogtebestand Nederland (AHN)](https://www.ahn.nl/) | Download elevation data covering Hengelo and process it to support the 3D environment and spatial analysis. |
| **Solar radiation data** | Estimate the potential solar energy generation of rooftop photovoltaic (PV) systems. | Yes | Open source | [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/) | Retrieve solar radiation data for Hengelo and use it to estimate potential electricity generation from rooftop PV systems. |
| **Wind speed and direction** | Assess wind energy potential and estimate the potential electricity generation of selected wind turbine locations. | Yes | Open source | [KNMI Open Data](https://english.knmidata.nl/open-data) and [KNMI North Sea Wind Atlas](https://www.knmi.nl/research/observations-data-technology/projects/knw-atlas) | Access available wind observations and wind resource data for the study area. Use wind conditions relevant to the turbine hub height where available. |
| **Land use and land cover** | Identify land-use types and support the assessment of potential locations for wind turbines and other renewable energy infrastructure. | Yes | Open source | [WUR Land Use Database (LGN)](https://www.wur.nl/en/research-results/research-institutes/environmental-research/facilities-tools/land-use-database-of-the-netherlands) | Download land-use data covering Hengelo and integrate it into the spatial analysis. |
| **Wind energy planning areas** | Identify areas where wind turbines may be considered and account for relevant spatial planning restrictions. | Partly | Public planning information | [Municipality of Hengelo](https://www.hengelo.nl/) and [Province of Overijssel](https://www.overijssel.nl/onderwerpen/energie/windenergie/) | Collect relevant spatial planning information and identify potential constraints on wind turbine placement. |
| **Tree locations and attributes** | Represent existing trees in the 3D environment and estimate their potential shading effects on rooftop solar panels. | Yes | Municipal open geospatial data (licence to be verified) | [Hengelo Municipal Tree Dataset](https://services-eu1.arcgis.com/iiJ85WGSlJJ6wxnX/ArcGIS/rest/services/230912_Bomen_Hengelo_WFL1/FeatureServer) | Access the ArcGIS Feature Service, retrieve tree locations and available attributes, and integrate them into the 3D environment. |
| **Wind turbine and solar panel specifications** | Define the technical characteristics of renewable energy systems and estimate their electricity generation. | Yes | Open source and manufacturer specifications | [NREL Wind Energy](https://www.nrel.gov/wind/) and [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/) | Collect relevant technical specifications, including turbine power curves and PV system characteristics, for the energy calculations. |
| **Residential natural gas consumption** | Estimate residential gas demand and assess the potential contribution of renewable electricity to reducing natural gas consumption for space heating. | Partly | Open statistical data and modelled datasets | [CBS Open Data](https://www.cbs.nl/en-gb/our-services/open-data/statline-as-open-data) and [PBL / TNO](https://www.nplw.nl/) | Retrieve available consumption statistics or modelled energy demand data for Hengelo. Where building-level data are unavailable, use aggregated neighbourhood-level estimates and clearly document any allocation assumptions. |
| **Residential electricity consumption** | Estimate residential electricity demand and compare it with the potential electricity generation from rooftop solar PV systems and wind turbines. | Partly | Open statistical data | [CBS Open Data](https://www.cbs.nl/en-gb/our-services/open-data/statline-as-open-data) | Retrieve available electricity consumption statistics for Hengelo at the most detailed accessible spatial level. |

## Data Integration and Processing

The datasets will be collected from their respective sources and processed into compatible spatial formats before integration into the Digital Twin. Building models, elevation data and tree locations will provide the 3D representation of the urban environment. Solar radiation, wind conditions and renewable energy system specifications will support the estimation of potential electricity generation.

Residential energy consumption data will be used to compare estimated renewable electricity generation with existing energy demand. Particular attention will be given to residential natural gas consumption for space heating. The availability and spatial resolution of these consumption datasets will determine whether the comparison can be conducted at building or neighbourhood level.

The Hengelo municipal tree dataset will also be investigated to determine whether it contains additional attributes, such as tree height and crown dimensions. These attributes are important for representing vegetation in 3D and improving the estimation of potential shading effects on rooftop solar installations.
Add as many datasets as you need.

## 3. Process and Analysis

### 3.1 How can the data interact with each other?
_Building data will be integrated and spatially joined with other layers such as PV energy potential, electricity demand, natural gas consumption and reduction, alongside the solar panel that would be placed on its rooftops; trees can have a shadowing effect on the building rooftops' potential; future climate projection scenarios will allow the user to measure different climate scenarios and how they will impact our indicators accordingly.<br> The indicator layers will be dynamic, and their calculations will be managed with a Python backend workflow that automatically recalculates the indicators based on their dynamic inputs_

### 3.2 How can you process the data?

_For solar rooftop potential, I will use a Python library that I built last year with one of my colleagues; [Solar-Panel-Suitability-Mapping] https://github.com/mohammadanwarx/Solar-Panel-Suitability-Mapping <br>  The Python library uses a sequence of equations to analysis and callculate solar rooftop potential, by calculate shading, building orientations in relation to the sun and building roof geometry, and gives a score based on these parameters. the libarary use the folowing equistions:_

**1. Roof Area (Shoelace Formula)**

$$A = \frac{1}{2} \left| \sum_{i=0}^{n-1} (x_i y_{i+1} - x_{i+1} y_i) \right|$$

Calculates polygon area from coordinate pairs by summing cross products of consecutive vertices.

**2. Orientation Score**

$$O = 1 - \frac{|\theta - 180°|}{180}$$

Normalizes roof azimuth to [0,1] range where south-facing (180°) scores highest.

**3. Shading Intensity (per neighboring building)**

$$I_j = \frac{h_{diff}}{50} \times \left(1 - \frac{d_j}{L_{shadow}}\right) \times size_{factor}$$

Calculates shadow impact based on height difference, distance decay, and building size.

**4. Total Shading (RMS Aggregation)**

$$S_{total} = \sqrt{\frac{1}{k}\sum_{j=1}^{k} I_j^2}$$

Combines individual shadow contributions using root mean square to prevent overestimation.

**5. Annual Energy Potential**

$$E = A \times H \times \eta \times (1 - S)$$

Where: $A$ = roof area (m²), $H$ = solar irradiance (kWh/m²/year), $\eta$ = panel efficiency (0.18), $S$ = shading factor [0-1]

**6. Suitability Score**

$$Score = 100 \times (0.4E_{norm} + 0.2O_{norm} + 0.2(1-S) + 0.2A_{norm})$$

Weighted combination of normalized factors scaled to 0-100 range for building classification.

_Areas with Wind energy potential will be classified based on high wind resource availability and the availability of land for use that is relatively far from residential areas.<br> I will calculate electricity demand relative to the percentages of renewable energy contribution._<br>
$$REC = \frac{E_{\text{solar}} + E_{\text{wind}}}{E_{\text{demand}}} \times 100$$  
_and natural gas reduction due to the proposed renewable energy:_ <br>  
$$GR = \frac{G_{\text{baseline}} - G_{\text{scenario}}}{G_{\text{baseline}}} \times 100$$

### 3.3 Flowchart

Show the relationships and processes that need to occur in your Digital Twin. Save an image in `figures/` or write the flowchart in [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

<!-- Uncomment and update this line to show your image:
![Flowchart of the Digital Twin](figures/flowchart.png)
-->
![UI mockup of the Digital Twin](figures/hengelo_methodology.png)

### 3.4 Methods and tools

| **Step** | **Method** | **Tool** | **Why this choice?** |
|---|---|---|---|
| Spatial data preparation | Collect, clean, reproject and integrate building, terrain, land-use and tree datasets. | Python (GeoPandas), QGIS | To prepare consistent geospatial datasets for further analysis. |
| 3D urban modelling | Integrate building geometries, terrain and vegetation into a 3D urban environment. | 3D BAG, CesiumJS | To represent Hengelo's urban environment in an interactive 3D platform. |
| Rooftop solar suitability | Analyse rooftop orientation, slope, solar radiation and shading from surrounding buildings and trees. | Python, PVGIS, QGIS | To identify suitable rooftops and estimate their solar energy potential. |
| Wind energy suitability | Combine wind resource data with land use, residential locations and spatial constraints to identify potential turbine locations. | Python (GeoPandas), QGIS, KNMI data | To identify spatially suitable locations and assess wind energy potential. |
| Renewable energy modelling | Estimate annual electricity generation using solar radiation, wind conditions and renewable energy system specifications. | Python | To quantify potential electricity generation from solar PV and wind turbines. |
| Energy demand assessment | Analyse residential electricity and natural gas consumption using statistical and spatial data. | CBS data, Python, GeoPandas | To establish baseline residential energy demand and estimate building-level consumption. |
| CO₂ emissions assessment | Calculate operational CO₂ emissions from estimated electricity and natural gas consumption using emission factors. | Python, CO₂-emissiefactoren.nl | To estimate baseline emissions and evaluate potential reductions under alternative scenarios. |
| Climate scenario analysis | Compare historical climate conditions with future solar radiation, temperature and wind projections. | KNMI'23, Python (xarray) | To investigate how future climate conditions may affect renewable energy generation. |
| Scenario simulation | Modify renewable energy installations and compare their impacts on energy generation, demand and CO₂ emissions. | Python, CesiumJS | To evaluate alternative energy-transition scenarios interactively. |
| 3D visualisation and interaction | Visualise buildings, renewable energy installations, spatial suitability and energy indicators in an interactive environment. | CesiumJS, JavaScript | To provide an accessible 3D interface for exploring the results. |

## 4. Insights

### 4.1 UI mockup

Create the mockup by hand, in Figma or with a similar tool, and save an image in `figures/`.

#### Solar

| Aerial context | Roof planes + module slots | 3D PV layout |
|:---:|:---:|:---:|
| ![Aerial context of the building](figures/aerial_context.png) | ![Roof planes and module slots](figures/debug_slots.png) | ![3D view of solar panels on the roof](figures/lo2_solar_full.png) |

#### Wind

| Preview | Detail |
|:---:|:---:|
| ![Wind preview](figures/wind_preview.png) | ![Wind detail](figures/wind_detail.png) |

#### Final UI mockup

![UI mockup of the Digital Twin](figures/UI_mock.png)

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

_Users can visualise energy demand and consumption in a 3D digital environment, add new renewable energy installations (solar panels and wind turbines), and check the effect on electricity production; compare it with current consumption and natural gas reductions. Users can interact with an AI agent that helps them design and manage various renewable energy scenarios. With different future climate projections. <br><br>  Users can visualise deeper building insights; the auto-calculations, based on the changes that they make to the parameters, such as adding a new renewable energy installation, can update the estimated renewable electric energy and changing the climate projection scenario can help users see the future potential energy production for upcoming years based on their climate scenario._

**What are the expected outcomes?**

_The expected outcome is 3d digital twin environment that integrates different energy data and estimated layers per building ( PV, solar potential, wind potential, building energy and natural gas consumption), tree visualisation and the capability to design and add new renewable energy installations (wind turbines, solar panels) and see how adding objects dynamically changes the calculated indicators (mention in the indicator table), an AI agent that assists users in designing and managing renewable energy installations._

**5 Use of AI statement** 

I have used ChatGPT-6 only on the following sections : 

*  creating a final UI mock-up sketch (after describing it)
* in searching and modifying tables in these sections (2. Data Requirements - stakeholder table- 3.4 Methods and tools table)
* in creating and modifying the flowchart using draw.io software
# Midterm Assignment – Answer Sheet

**Student name:** Mohamedelmustafa Gasmalla  
**Date:** 11 December 2026

## Preparation: existing Digital Twins

### Example 1: Virtual Singapore

**Link for access:** [Virtual Singapore](https://www.nrf.gov.sg/programmes/virtual-singapore/)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | To provide a national-scale 3D model that combines geospatial, environmental and infrastructure data so that Singapore can test urban-development and emergency-response scenarios before implementing them in the physical city. |
| What questions can it answer? | How will a new building affect shadows, wind, views, traffic or energy demand? Where could emergency services be affected by an incident? Which development option best satisfies planning constraints? |
| What is positive? | It combines many domains in a shared 3D context and supports scenario comparison. The visual model makes complex spatial relationships understandable to planners and the public. |
| What would you have done differently? | I would make data provenance, update time and uncertainty visible for every layer. I would also provide a simpler public interface in addition to the professional planning interface. |
| Who are the target audience and stakeholders? | Planning agencies, municipalities, infrastructure and utility operators, emergency services, researchers, developers and residents. |
| How are outcomes measured? | By the number and quality of planning decisions supported, the time saved in analysis, scenario-comparison accuracy, data freshness and user feedback. Specific project indicators can include reduced planning conflicts and faster emergency-response planning. |

### Example 2: Helsinki 3D City Model

**Link for access:** [Helsinki 3D city model](https://www.hel.fi/en/decision-making/information-on-helsinki/maps-and-geographic-information/3d)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | To maintain an open 3D representation of Helsinki that supports city planning, energy analysis, communication and research. |
| What questions can it answer? | Which roofs are suitable for solar panels? How do buildings and terrain affect shadows and visibility? What does a proposed building look like in its urban context? Which public or private assets are located in a selected area? |
| What is positive? | It publishes reusable 3D data and examples, supports different levels of detail, and connects visualization with practical energy and planning analyses. |
| What would you have done differently? | I would connect the model more explicitly to near-real-time sensor streams and add a single dashboard showing data age, quality and uncertainty. |
| Who are the target audience and stakeholders? | City planners, architects, energy consultants, researchers, software developers, property owners and citizens. |
| How are outcomes measured? | Through downloads and API use, completed planning and energy studies, user testing, model accuracy, update frequency and the measurable energy or planning benefits of interventions. |

## 1. Decision Making

### 1.1 Your study case

**Study case:** Twekkelerveld neighbourhood, Enschede, Netherlands: a 3D neighbourhood twin for energy, urban ecology and mobility decisions.

**What is your Digital Twin goal?**

The goal is to create an understandable, evidence-based 3D view of Twekkelerveld that combines buildings, terrain, trees, energy estimates, mobility facilities and environmental observations. The twin will help users identify practical interventions—especially solar generation, tree planting and accessible mobility—while clearly distinguishing measured, registered and modelled information. It is a planning-support twin, not a fully automated control system.

**What questions can your Digital Twin answer?**

- Which buildings have the greatest estimated electricity demand and solar-generation potential?
- Which roofs are suitable for photovoltaic panels after considering roof size, height and orientation assumptions?
- Where are tree canopy gaps and which buildings or streets could benefit from additional shade?
- How are buildings, bus stops, charging points and nearby services distributed in the neighbourhood?
- How does the current temperature reading compare with the configured warm threshold of 25 °C?
- Which candidate intervention gives the best combined energy, ecological and accessibility benefit?
- How recent and reliable is each displayed dataset?

**Who are your target audience and stakeholders?**

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| Municipality of Enschede | Policy makers and urban planners responsible for neighbourhood investments | Clear evidence for comparing interventions and communicating plans | Accurate maps, scenario comparison, indicators and exportable results | High – works with spatial plans and maps | High – responsible for several urban-policy domains |
| Housing corporations | Owners and managers of many local dwellings | A prioritised list of buildings for renovation, insulation or PV | Building-level energy estimates, roof suitability and investment priorities | Medium – uses asset maps but not necessarily GIS analysis | High – strong housing and energy knowledge |
| Residents and neighbourhood organisations | People living and organising in Twekkelerveld | A safe, comfortable and greener neighbourhood with understandable information | Simple 3D navigation, transparent explanations and visible local benefits | Low – should not require GIS expertise | Low/medium – strong local knowledge, limited modelling knowledge |
| Energy advisers and grid/utility operators | Professionals assessing demand, generation and network impacts | Consistent building data and reproducible energy calculations | Building attributes, PV potential, demand estimates and downloadable data | High – routinely analyses spatial networks | High – energy domain specialists |
| Environmental and mobility planners | Professionals working on trees, shade, walking, cycling, public transport and charging | Evidence for locating green and mobility improvements | Canopy, street, bus-stop, charging-point and accessibility layers | High – uses spatial analysis | High – domain specialists |
| University/research users | Students and researchers testing urban-twin methods | Open, documented and reproducible data and code | Provenance, assumptions, APIs and repeatable processing | High | Medium/high |

**Summary of the user requirements: what are the expected outcomes and measurements?**

Users expect one map instead of disconnected datasets, a navigable 3D representation of buildings and the surrounding environment, understandable energy/ecology/mobility indicators, and a current sensor status. They must be able to select a building or area, inspect its values and assumptions, compare a proposed intervention with the baseline, and download or cite the result. Trust is important: every layer should show its source, date, classification (registered, measured or modelled) and important limitations.

The first release is expected to cover the Twekkelerveld boundary, show buildings at LOD1 or higher, include bus stops and charging points, and provide neighbourhood/building indicators for energy, canopy and access to services. Results are decision support and should not be presented as a building-energy audit or a real-time operational control system.

**How will you measure these outcomes?**

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| AOI 3D coverage | Buildings inside the registered Twekkelerveld boundary that have a valid geometry and height value in the viewer | % of buildings | Per release |
| Building inspection coverage | Buildings for which the user can open an information panel containing energy, geometry and provenance fields | % of buildings | Per release |
| PV opportunity coverage | Roof/building records for which an estimated PV opportunity is available and labelled as modelled | % of buildings | Monthly or per data release |
| Canopy gap identification | Area of the neighbourhood where the calculated tree-canopy indicator is below the project threshold and can be selected on the map | % of AOI | Quarterly |
| Mobility accessibility | Buildings within 500 m straight-line distance of a mapped bus stop, charging point or selected service | % of buildings | Quarterly |
| Sensor freshness | Latest temperature observation is no older than four hours | Pass/fail and hours since update | Every 5 minutes |
| Scenario response time | Time from changing a scenario control to seeing updated dashboard values | Seconds; target ≤ 5 s for cached calculations | Each user test |
| User task success | First-time users who can find one building, read its PV value and compare it with another building | % of test users; target ≥ 80% by 31 January 2027 | User test each release |

## 2. Collection and Interactions

### 2.1 Data needs

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| Twekkelerveld boundary and neighbourhood statistics | AOI, population, dwellings and average energy statistics | Yes | Open/public | [CBS via PDOK OGC API](https://api.pdok.nl/cbs/wijken-en-buurten-2024/ogc/v1/collections/buurten/items) | Query the neighbourhood code `BU01530301`; save the raw response and document retrieval date |
| Building footprints and attributes | Building geometry, use and address/building identifiers | Yes | Open/public | [BAG WFS via PDOK](https://service.pdok.nl/lv/bag/wfs/v2_0) | Download features intersecting the AOI and transform to EPSG:28992 |
| 3D building/roof geometry | LOD1/LOD2 visualisation, height and roof-part calculations | Yes | Open/public | [3DBAG](https://data.3dbag.nl/) | Query the AOI, clip to the boundary and retain source identifiers and height provenance |
| Terrain/elevation | Ground surface, building extrusion and ecology analysis | Yes | Open/public | [AHN via PDOK](https://service.pdok.nl/rws/actueel-hoogtebestand-nederland/wcs/v1_0) | Request the relevant raster tiles; derive or use DTM/DSM values in EPSG:28992 |
| Roads, paths, bus stops and services | Mobility and accessibility context | Yes | Open data/community | [OpenStreetMap Overpass](https://overpass-api.de/) | Query tagged features in the AOI; store the query and retrieval date |
| EV charging points | Mobility infrastructure and access analysis | Yes | Open/public | [Open Charge Map](https://openchargemap.org/site/develop/api) or a Dutch public charging-point feed | Download API results, filter to the AOI and retain coordinates/source |
| Solar radiation/PV yield | Roof PV generation estimate | Yes | Open/public | [PVGIS API](https://re.jrc.ec.europa.eu/api/v5_3/PVcalc) | Request a representative location and document assumptions; join the yield to roof/building calculations |
| Tree canopy/vegetation evidence | Ecology, shade and canopy-gap analysis | Partly | Open/public plus modelled | AHN DSM/DTM and OSM vegetation features | Derive vegetation height/canopy using DSM minus DTM, mask buildings and validate against mapped features |
| Hourly air-temperature observation | Demonstrate a changing sensor stream and warm-threshold status | Yes | Open/public | [RIVM SensorThings API](https://api.dataportal.nl/) (public OGC SensorThings service used in the exercise) | Request the configured `thing_id=12337` and `datastream_id=56014` through the FastAPI backend; cache the latest response |
| Building energy averages | Baseline electricity/gas demand estimates | Yes | Open/public, aggregated | CBS neighbourhood figures in the boundary manifest | Multiply neighbourhood averages by dwelling/building counts; label the result modelled and avoid claiming household-level measurement |

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

All spatial layers are clipped to the Twekkelerveld boundary and assigned a common analysis CRS (EPSG:28992). Buildings are the main join key: BAG/3DBAG geometry and height are joined to modelled energy demand, roof/PV estimates and nearby mobility/ecology indicators. Point layers such as bus stops and charging points are joined by nearest-distance or buffer analysis. AHN rasters provide terrain and vegetation-height context. The RIVM temperature stream is linked to the dashboard as a time-dependent observation rather than copied into static building attributes. Each record keeps its source, retrieval date, processing method and uncertainty/classification.

### 3.2 How can you process the data?

1. Validate source availability, licenses, coordinate systems and retrieval dates.
2. Download raw data without editing it; save a provenance table and the request parameters.
3. Reproject, repair geometries, clip all layers to the AOI plus a small analysis buffer, and standardise identifiers.
4. Build the 3D base from building footprints, terrain and building/roof heights.
5. Estimate building electricity/gas demand from CBS neighbourhood averages and dwelling counts. Estimate PV potential from roof area, roof form assumptions and PVGIS yield. Label these outputs as modelled.
6. Derive canopy and vegetation indicators from AHN DSM minus DTM, with buildings masked, and compare them with OSM features.
7. Calculate nearest distances/buffers to bus stops, charging points and selected services.
8. Serve the static 3D layers and dashboard indicators from prepared GeoJSON/3D outputs. Fetch the latest temperature observation periodically through the backend and mark it stale after four hours.
9. Render the map, charts and scenario results. Test the outputs against the SMART indicators and manually inspect a sample of buildings.

### 3.3 Flowchart

```mermaid
flowchart TD
    A[AOI: Twekkelerveld boundary] --> B[Download raw data]
    B --> C[Validate licenses, CRS, dates and geometry]
    C --> D[Standardise and clip to AOI]
    D --> E[3D base: terrain + LOD1/LOD2 buildings]
    D --> F[Energy: demand + PV potential]
    D --> G[Ecology: canopy and shade indicators]
    D --> H[Mobility: stops, chargers and service distances]
    I[RIVM SensorThings API] --> J[FastAPI cache and freshness check]
    E --> K[Spatial join by building/area ID]
    F --> K
    G --> K
    H --> K
    J --> L[Live sensor panel]
    K --> M[3D viewer and dashboard]
    L --> M
    M --> N[User selects building or scenario]
    N --> O[Indicators, comparison and documented decision insight]
```

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| AOI and spatial joins | Vector clipping, reprojection and nearest-distance joins | Python, GeoPandas, Shapely, PyProj | Reproducible and suitable for tabular/geospatial processing |
| Building model | Extrude footprints using source height values; retain source IDs | 3DBAG/BAG, GeoPandas, CesiumJS | Gives a useful LOD1/LOD2 context without inventing detailed geometry |
| Terrain and canopy | Raster subtraction (DSM − DTM), thresholding and building masking | PDAL/GDAL, rasterio, QGIS | Standard tools for elevation and vegetation-height analysis |
| Energy estimate | CBS averages × dwelling counts; roof area × PV assumptions × PVGIS yield | Python/pandas, PVGIS API | Transparent, repeatable and appropriate for an early planning estimate |
| Mobility analysis | Nearest-feature and buffer analysis | OSM/Overpass, GeoPandas, QGIS | Open sources and simple metrics that stakeholders can understand |
| Sensor integration | Periodic API request, cache, stale-value and threshold logic | FastAPI, httpx, JavaScript | Reuses the Track B prototype and separates the public UI from the upstream service |
| 3D visualisation | Interactive layers, selection, pop-ups and camera controls | CesiumJS with HTML/CSS/JavaScript | Browser-based 3D access and support for geospatial coordinates |
| Quality/provenance | Record source, date, method, license and data class for each output | JSON/CSV manifest and Git | Makes modelled versus measured values auditable |

## 4. Insights

### 4.1 UI mockup

The planned screen has a large Cesium 3D map on the left, a layer/scenario control column on the right, and a bottom information panel. The right column contains toggles for **Buildings**, **PV potential**, **Canopy gaps**, **Mobility**, and **Temperature**; a time/freshness badge is shown beside the temperature layer. Selecting a building opens its ID, height, estimated demand, PV potential, nearby mobility facilities, data class and source date. The bottom panel contains four cards: *energy*, *ecology*, *mobility* and *sensor status*, plus a baseline/scenario comparison.

```text
+-----------------------------------------------------------------------+
| Twekkelerveld 3D Digital Twin                 [data age: 2 min]       |
+---------------------------------------------+-------------------------+
|                                             | LAYERS                  |
|                                             | [x] Buildings           |
|              3D MAP                         | [x] PV potential        |
|       buildings / terrain / trees           | [x] Canopy gaps         |
|                                             | [x] Mobility            |
|          [click a building]                 | [x] Temperature         |
|                                             |                         |
|                                             | SCENARIO                |
|                                             | PV coverage [slider]   |
|                                             | New trees   [slider]   |
+---------------------------------------------+-------------------------+
| Selected building: BAG/3DBAG ID | height | demand | PV | provenance  |
| Energy  ...   Ecology ...   Mobility ...   Temperature ...            |
| [Baseline]  [Scenario]  [Compare]  [Export results]                   |
+-----------------------------------------------------------------------+
```

### 4.2 User interaction and expected outcomes

The user opens the web viewer, chooses a layer and navigates to the neighbourhood or searches for a building. Clicking a building opens its facts and provenance. The user can turn analytical layers on and off, filter buildings by PV potential or estimated demand, and move the PV/tree scenario sliders. The backend or cached analysis returns updated totals and the dashboard compares the scenario with the baseline. The user can inspect the live temperature value, its timestamp and whether it is stale. Finally, the user exports a map or table containing the selected indicators and source dates.

Expected outcomes are: (1) a planner can identify and compare candidate interventions; (2) a housing corporation can prioritise buildings for further energy investigation; (3) an environmental planner can locate canopy gaps and test tree-placement priorities; (4) a mobility planner can see underserved areas; and (5) residents can understand the trade-offs without needing specialist GIS knowledge. The output is a transparent prioritisation aid; detailed engineering design and regulatory decisions still require field surveys and specialist studies.

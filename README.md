# What would trees over Casuarina's open car parks do to surface heat?

A what-if for Casuarina in Darwin, made in [Plotlay](https://www.getplotlay.com/showcase/darwin-car-park-heat/): a tree
canopy over 40% of each of the **101 open car parks** (13.2 ha) mapped in OpenStreetMap in a
2 km box round Casuarina Square and Charles Darwin University, and what CSIRO's published Darwin relationship between
land cover and land surface temperature says it would do.

- On 100 m hexagons, the hottest goes from **+3.1 °C to +1.1 °C** against a block of grass
  and gardens; the 4 hexagons at +2 °C or more drop below it; 115 hexagons change, by up to
  −2.0 °C.
- Where a block is all car park, trees over 40% of it give **−2.4 °C** (95% interval of the coefficients
  −2.8 to −2.2 °C).

This is an **indicative surface heat**: land surface temperature on dry season mornings, worked out from two published
coefficients. It is not air temperature, not a measurement and not a forecast.

Open the [example in Plotlay](https://app.plotlay.io/?example=darwin-car-park-heat&as=client) (no account needed) and
switch between As it is and Trees over 40%.

![Indicative surface heat, as it is and with trees over the car parks](visuals/before_after.png)

## The model

CSIRO fitted the median dry season land surface temperature (Landsat, June to August 2018-19, about 10:20 am) of
1,097 residential Mesh Blocks in Darwin to their land cover (Meyers, Langston, Devereux and Lin 2020, Table
4): **-0.023 °C per percentage point of tree cover** and **+0.038 °C per
percentage point of bare ground, roads and paths**, R² 0.592. Plotlay applies the two to each hexagon's
shares of land cover. Grass, gardens, roofs and water are not in the published model and count as no change.

## What is here

| Path | What |
|---|---|
| `data/heat_hexagons.geojson`, `.csv` | Each 100 m hexagon: tree and paved shares with each option, the indicative heat with each, and the change |
| `data/heat_hexagons.topojson`, `heat_hexagons_wkt.csv` | The hexagons for Power BI: TopoJSON for the Shape Map (key `key`), CSV with WKT for Azure Maps |
| `data/land_cover.geojson` | OpenStreetMap's land cover over the box as Plotlay read it: cover, OSM way id, name, whether it is an open car park |
| `python/darwin_car_park_heat.ipynb` | Works out every number again from the shares and checks the shares with an overlay of its own |
| `visuals/` | Pictures from the app |

## Method

1. OpenStreetMap ways in a 2 km box centred on -12.3685, 130.877 (database at 2026-11-27T21:21:21Z): car parks, parks and
   grass, woods and scrub, water and buildings. Open car parks are `amenity=parking` that are not multi-storey,
   underground or on a roof. The largest with names in the map: Yellow C Carpark (Free) (0.56 ha), Blue F Carpark (0.51 ha), Green B Carpark (0.35 ha), Purple A Carpark (0.32 ha).
2. In Plotlay's Data layers, Analyse, "What if the ground changed?": the land cover from OpenStreetMap, heat hexagons of
   100 m, every open car park picked and given trees over 40% of it, kept as a design option.
3. Each hexagon's shares of trees and of paved and bare ground (overlaps counted once, the shape on top first), and
   the heat from the two coefficients for each option.

## Read it carefully

- Land surface temperature is not air temperature or how hot it feels.
- The coefficients come from differences between neighbourhoods, not from measuring a car park before and after
  planting, so they show an association, not a promise of cooling.
- The shade of trees over parked cars, irrigation and surface materials are not modelled. A Mesh Block is a few
  hectares; a single tree is below what the model can say.
- OpenStreetMap's land cover is what volunteers have mapped; small car parks and street trees can be missing.

## Sources and licences

- Coefficients cited from: Meyers J, Langston A, Devereux D and Lin B (2020) *Mapping land surface temperatures and
  heat-health vulnerability in Darwin*. CSIRO, Australia. Table 4.
  [PDF](https://research.csiro.au/darwinlivinglab/wp-content/uploads/sites/278/2020/12/CSIRO_Mapping_LST__Heat_Health_Vulnerability_In_Darwin_Final.pdf)
- Land cover © OpenStreetMap contributors, available under the
  [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). `data/` is a derived database and is
  shared under the ODbL 1.0 too.
- Pictures: Plotlay's Quiet base map, © OpenStreetMap contributors (ODbL), tiles Protomaps.

The code (the notebook) is MIT (see `LICENSE`). Independent work, not endorsed by CSIRO.

# Simulation Scenario

Every SUMO scenario has three ingredients: a **road network** (where vehicles can drive), **traffic demand** (which vehicles drive, when, and between which points), and **vehicle types** (how each vehicle behaves). This page explains how each was built for downtown Hartford, which choices we made deliberately, and which were left at defaults. These choices decide what the simulation can and cannot tell us, so please read the limitations at the end of each section.

## 1. The road network

### Where it comes from

The network was generated from **OpenStreetMap (OSM)**, the free, community-edited world map, using SUMO's OSM Web Wizard. We selected a rectangle of downtown Hartford between longitudes −72.6859 and −72.6654 and latitudes 41.7608 and 41.7715. That is roughly 1.7 km east to west and 1.2 km north to south. Roads crossing the edge of the rectangle are kept whole, so the finished network covers about **2.1 km × 2.0 km**.

The area runs from **Bushnell Park and the State Capitol** in the west, through the downtown street grid (Main, Trumbull, Pearl, State, and Asylum Streets and Capitol Avenue), to **Columbus Boulevard, the I-91 corridor, and the Connecticut River** in the east. The Founders Bridge crosses the river at the right edge of the screenshot on the [Home](Home) page.

OSM data is licensed under the Open Database License. Any figure or derived dataset we share must credit "© OpenStreetMap contributors" (see `docs/mapdata.md`).

### How it was converted

SUMO's `netconvert` tool turned the raw map (`osm_bbox.osm.xml.gz`) into a simulation network using the settings in `osm.netccfg`. The important settings are:

| Setting | Effect |
|---|---|
| `tls.guess-signals`, `tls.join` | OSM often marks traffic signals as single points, or as several points around one intersection. These options infer where signals are and merge nearby ones into one controller. The result has **71 signal programs**. |
| `tls.default-type = actuated` | Signals extend green phases when vehicles are waiting, instead of using fixed timings. |
| `tls.discard-simple` | Drops signals at simple junctions where OSM data is probably wrong. |
| `junctions.join` | Merges clusters of nodes at complex intersections into a single junction, which avoids unrealistic gridlock. |
| `ramps.guess` | Adds acceleration lanes at highway on-ramps where OSM doesn't map them. |
| `geometry.remove` | Simplifies road shapes to speed up the simulation. |

The finished network also contains footpaths, cycle paths, and sidewalks, because the Wizard imported every road type. Only roads open to passenger cars are used by our traffic.

### Limitations

- **Signal timings are guessed, not real.** We don't have the City of Hartford's or CTDOT's actual signal plans, so signal locations are inferred and phase timings are SUMO defaults. Signals strongly affect delay and braking behavior, so this is the biggest gap in the network.
- **Lane counts and turn lanes** come from OSM and may be incomplete for some streets.
- **The network is a closed box.** Traffic appears at the edges of the map and disappears there. Congestion that would back up from outside the area, such as I-84 or I-91 queues, is not modeled.

## 2. Traffic demand

### How trips were generated

The 1,024 trips in `osm.passenger.trips.xml` were generated with SUMO's `randomTrips.py` tool. The exact command is saved in `build.bat`. The main options are:

| Option | Value | Meaning |
|---|---|---|
| `-b 0 -e 3600` | 0–3600 s | Trips depart during the first simulated hour. |
| `--insertion-density` | 12 | About 12 new trips per hour for each kilometer of lane in the network, so larger, multi-lane roads generate more traffic. |
| `--fringe-factor` | 5 | A road on the edge of the map is 5× more likely to be chosen as a trip's start or end. This mimics through-traffic entering and leaving downtown. |
| `--min-distance` | 300 m | No trips shorter than 300 m. |
| `--fringe-start-attributes` | `departSpeed="max"` | Trips entering from the map edge start at full speed, as if driving in from outside. 209 trips have this (151 human, 58 AV). |
| `--trip-attributes` | `departLane="best"` | Each vehicle starts in the lane that suits its route. |
| `--seed` | 42 | Fixes the random generator so the same trips are produced every time. |

Each trip gives only a start road and an end road. SUMO computes the fastest route when the vehicle departs. The configuration's **rerouting** settings make SUMO update its estimate of each road's travel time every 10 seconds, averaged over the last 3 minutes. Vehicles therefore choose routes based on current conditions rather than empty-road speeds, so later traffic avoids streets that have become congested. Vehicles do not change route once they are on their way.

### Limitations

Random trips produce plausible-looking traffic, but the volumes are **not based on real Hartford counts**. Some streets will carry more traffic than in reality, and others less. The [Roadmap](Roadmap) describes how we plan to replace random trips with demand fitted to Connecticut DOT traffic counts.

## 3. Vehicle types: human drivers and AVs

The heart of our research question is the difference between how humans and automated vehicles drive. In SUMO, that difference is captured by each vehicle type's **car-following model**: the rule a vehicle uses every step to choose its speed, given its speed limit and the vehicle ahead of it.

Both types are defined at the top of `osm.passenger.trips.xml`:

```xml
<vType id="human_vehicle" vClass="passenger" carFollowModel="Krauss" color="gray"/>
<vType id="autonomous_vehicle"
       vClass="passenger"
       carFollowModel="ACC"
       tau="1.0"
       speedDev="0.0"
       color="blue"/>
```

Every trip is assigned one of these two types. 768 trips (75%) are human and 256 (25%) are AVs. The assignment was random, with seed 42.

### Human drivers: the Krauss model

**Krauss** is SUMO's default car-following model. It drives as fast as possible while always keeping enough distance to stop safely if the vehicle ahead brakes. Two default parameters make it human-like:

- **Driver imperfection (`sigma` = 0.5)**: at every step, the driver randomly slows down a little below the ideal speed. This creates the stop-and-go waves seen in real traffic.
- **Speed variation (`speedDev` = 0.1)**: each driver gets a personal speed factor, so some drive a few percent above the limit and some below.

Krauss is designed to be **collision-free**. It almost never needs to brake harder than its normal maximum (4.5 m/s²), which matters when we compare braking counts.

### AVs: the ACC model

**ACC (Adaptive Cruise Control)** is a car-following model based on research by Milanés and Shladover and by Xiao, Wang, and van Arem, and added to SUMO by Porfyri, Mintsis, and Mitsakis (2018) [1]. Instead of the safety-distance rule, it uses a feedback controller that tries to hold a target **time gap** to the vehicle ahead. Our settings are:

- **`tau="1.0"`**: target time gap of 1.0 second to the vehicle ahead.
- **`speedDev="0.0"`**: no speed variation. Every AV drives at exactly the speed limit when the road is clear.

ACC has no random imperfection, so AVs drive smoothly and identically.

### What our "AVs" are, and are not

ACC automates **speed only**, so on the SAE scale it is a **Level 1** feature. Steering, lane changes, and route choices still use SUMO's standard logic for both types. ACC was designed and tested for following vehicles on highways. It does not plan ahead for traffic lights, so it may approach a red light at full speed and then brake hard. Our results suggest this is exactly what happens (see [Results](Results)). Our simulated AVs are therefore a **conservative stand-in**: they show the effect of smoother, more uniform speed control, not of a vehicle that sees and anticipates the whole intersection the way a Level 4 robotaxi does.

## 4. Simulation settings

| Setting | Value | Why |
|---|---|---|
| Step length | 0.1 s | SUMO's documentation notes that ACC is known to produce collisions at the default 1-second step and recommends a smaller one, such as 0.1 s [1]. We changed from the default on December 1, 2026. |
| Duration | Until all vehicles finish (about 3,840 s) | Demand stops at 3,600 s, and the last trips finish a few minutes later. |
| Random seed | SUMO default | Results are fully repeatable. The same files give the same numbers on every run and computer, apart from tiny differences between SUMO versions. |

Because runs are repeatable, getting a different answer means changing something on purpose: a different seed (`--seed`), a different demand file, or different vehicle types. Next semester we plan to run many seeds and report averages with uncertainty ranges, rather than single runs.

## References

[1] Eclipse SUMO documentation, "ACC" car-following model. https://sumo.dlr.de/docs/Car-Following-Models/ACC.html

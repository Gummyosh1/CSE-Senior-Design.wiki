# Repository Structure

This page explains every file in the repository: what it is for, where it came from, and whether you should edit it. SUMO scenarios are made of many small XML files that reference each other by name, and it is easy to break a scenario by editing or regenerating the wrong one. Read this page before changing anything in `downtown-hartford/`.

## Overview

```
CSE-Senior-Design/
├── README.md                           Project overview and quick start
├── .gitignore
├── docs/
│   ├── mapdata.md                      Where the map data comes from and how to credit it
│   └── simulation-run-2026-11-18.md    Write-up of our first full simulation run
├── tools/                              Our Python analysis tools
│   ├── compare_types.py                Compares human and AV results from a run
│   └── set_av_share.py                 Makes a trip file with a different AV share
└── downtown-hartford/                  The SUMO scenario
    ├── osm.sumocfg                     ★ Main configuration: start here
    ├── osm.net.xml.gz                  Road network
    ├── osm.passenger.trips.xml         ★ Traffic demand and vehicle types
    ├── osm.poly.xml.gz                 Buildings, parks, water (drawing only)
    ├── output.add.xml                  Requests the per-road (edge) statistics output
    ├── osm.view.xml                    sumo-gui display settings
    ├── osm_bbox.osm.xml.gz             Raw OpenStreetMap download
    ├── osm.netccfg                     Settings used to build the network
    ├── osm.polycfg                     Settings used to build the polygons
    ├── osm.ogcfg                       Settings used by the OSM Web Wizard
    ├── build.bat                       Regenerates random traffic (see warning)
    ├── run.bat                         Opens the scenario in sumo-gui
    └── (output files from simulation runs, listed below)
```

The two files marked ★ are the ones you will most often read or change. Most other inputs were generated once by SUMO's **OSM Web Wizard**, the tool that downloads a map area and builds a starter scenario from it. We generated them on October 28, 2026 with SUMO 1.27.1.

## How the files connect

SUMO only reads `osm.sumocfg` directly. Everything else is loaded because the configuration names it:

```
osm.sumocfg
 ├── net-file          → osm.net.xml.gz           (roads, lanes, junctions, signals)
 ├── route-files       → osm.passenger.trips.xml  (who drives where, and how)
 ├── additional-files  → osm.poly.xml.gz          (background shapes)
 │                     → output.add.xml           (extra outputs to record)
 └── gui-settings-file → osm.view.xml             (only used by sumo-gui)
```

The files that **built** the network are a separate chain, and SUMO does not read them during a simulation:

```
osm_bbox.osm.xml.gz ──netconvert (osm.netccfg)──▶ osm.net.xml.gz
                    ──polyconvert (osm.polycfg)─▶ osm.poly.xml.gz
```

You only need this chain if you want to rebuild the network from the raw map, for example to change how traffic signals are guessed.

## Input files in detail

### `osm.sumocfg`: the scenario configuration

This is the file you pass to SUMO with `-c`. It lists the input files, the output files, and simulation settings. The settings that matter most for our research are:

| Setting | Value | Meaning |
|---|---|---|
| `step-length` | `0.1` | Simulated seconds per step. We set this to 0.1 on December 1, 2026, because the AV car-following model is designed for small steps. Before that it used SUMO's default of 1.0 second. |
| `ignore-route-errors` | `true` | Skip trips that can't be routed instead of stopping the simulation. |
| `tls.actuated.jam-threshold` | `30` | Lets traffic-actuated signals react to queues. |
| `device.rerouting.*` | `18`, `10` | SUMO updates its estimate of each road's travel time every 10 seconds, averaged over the last 18 updates (3 minutes). Each vehicle picks the fastest route from these estimates when it departs. |
| `tripinfo-output`, `statistic-output` | `tripinfos.xml`, `stats.xml` | The result files (see below). |

### `osm.net.xml.gz`: the road network

The compressed network file contains every road segment ("edge"), lane, junction, and traffic signal program. Do not edit it by hand. Use **netedit**, SUMO's network editor, or rebuild it with `netconvert` using `osm.netccfg`. The [Simulation Scenario](Simulation-Scenario) page describes what is in the network.

### `osm.passenger.trips.xml`: traffic demand and vehicle types

This file defines **two vehicle types** at the top, `human_vehicle` and `autonomous_vehicle`, followed by 1,024 `<trip>` entries. Each trip has an ID (`veh0` to `veh1023`), a departure time, start and end roads, and a `type` that assigns it to one of the two driver models. SUMO picks the actual route for each trip when it runs.

This is the file to edit if you want to change **how AVs drive** (edit the `autonomous_vehicle` line) or **which vehicles are AVs** (change trips' `type` attributes).

### `osm.poly.xml.gz` and `osm.view.xml`: display only

The polygon file holds buildings, parks, parking lots, and water from OpenStreetMap. It makes the map in sumo-gui recognizable, as in the screenshot on the [Home](Home) page, but has **no effect on traffic**. `osm.view.xml` selects the "real world" color scheme and a short default delay for sumo-gui.

### `output.add.xml`: per-road statistics

This file asks SUMO to write `edgeData.xml`, a summary of traffic on every road segment over each simulated hour. It is the format we will need later to compare the simulation with real Connecticut traffic counts (see [Roadmap](Roadmap)).

### `build.bat` and `run.bat`

`run.bat` runs `sumo-gui -c osm.sumocfg`. Despite its `.bat` name, `build.bat` is a **bash** script. It runs SUMO's `randomTrips.py` to generate a fresh set of random trips.

> ⚠️ **Running `build.bat` overwrites `osm.passenger.trips.xml` and deletes the vehicle types.** `randomTrips.py` knows nothing about our human/AV split. The new file will contain plain trips with no `human_vehicle` or `autonomous_vehicle` types, so every vehicle will use SUMO's default model. The script that originally assigned the 75%/25% split (with random seed 42) is not in the repository yet. Back up the trip file before running `build.bat`.

## Output files

Every run of `osm.sumocfg` writes or overwrites these files in `downtown-hartford/`:

| File | Contents |
|---|---|
| `tripinfos.xml` | One `<tripinfo>` record per completed trip: depart and arrival times, route length, duration, waiting time, time loss, and the vehicle type. **This is our main result file.** |
| `stats.xml` | Run-wide totals: vehicles inserted, average trip statistics, and a `<safety>` line counting collisions, emergency stops, and emergency braking. |
| `edgeData.xml` | Traffic counts, speeds, and densities for every road segment, per hour. |

The repository also contains outputs from earlier runs:

| File | Origin |
|---|---|
| `sim-log-step0.1.txt` | Full console log of the December 1, 2026 run with 0.1-second steps. It lists every emergency-braking and emergency-stop warning with vehicle, lane, and time. |
| `acc_tripinfos.xml`, `collisions.xml` | A November 3, 2026 run with **every** vehicle set to the AV type and 0.1-second steps. `collisions.xml` is empty, meaning no collisions occurred. |
| `tripinfos.csv` | A CSV export from an earlier run, before the human/AV vehicle types existed. All vehicles in it have the default type `veh_passenger`, so do not mix it with later results. |

**Recommendation:** output files are regenerated by every run and can be hundreds of kilobytes to megabytes each, so committing them makes the history noisy. We suggest adding them to `.gitignore` and recording important runs in `docs/` instead, as was done in `docs/simulation-run-2026-11-18.md`.

## Python tools

The `tools/` folder holds the project's own code: `compare_types.py` compares human and AV results from a run, and `set_av_share.py` creates trip files with a different share of AVs. Both are documented function by function in [Architecture and Technical Stack](Architecture-and-Technical-Stack#back-end-modules-python-tools) and used in [Running and Analyzing Simulations](Running-and-Analyzing-Simulations).

## Documentation files

- `docs/mapdata.md` states that the map comes from OpenStreetMap, available through Geofabrik's Connecticut extract, and explains the Open Database License (ODbL) attribution we must give when sharing derived work.
- `docs/simulation-run-2026-11-18.md` records the setup and results of the first full run. The [Results](Results) page summarizes it alongside later runs.

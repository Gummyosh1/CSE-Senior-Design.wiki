# Architecture and Technical Stack

This page describes how the project is put together: the tools it is built on, how data flows from a map to a set of results, what the user interface is, and what each module and function does. Our project is a simulation, not a web or mobile app, so the usual "front end" and "back end" map onto it as follows:

- The **user interface (front end)** is SUMO's graphical interface, `sumo-gui`, together with the files that control how the simulation is displayed.
- The **back end** is the SUMO simulation engine, the scenario files it runs, and the Python tools that build inputs and analyze outputs.

## Technical stack

| Layer | Technology | Version | Role in the project |
|---|---|---|---|
| Simulation engine | [Eclipse SUMO](https://eclipse.dev/sumo/) (`sumo`) | 1.27.1 (also tested on 1.28.0) | Moves every vehicle each 0.1-second step and writes the results |
| User interface | `sumo-gui` | Same as SUMO | Displays the network and vehicles, and lets us run, pause, and inspect the simulation |
| Network editor | `netedit` | Same as SUMO | Inspecting and editing roads, lanes, and signals (for example, future AV-only lanes) |
| Map data | [OpenStreetMap](https://www.openstreetmap.org/) | Downloaded October 28, 2026 | Source of downtown Hartford's roads, signals, buildings, and parks |
| Scenario generator | OSM Web Wizard (`osmWebWizard.py`) | Ships with SUMO | Downloads the map area and runs the build tools below |
| Network builder | `netconvert` | Same as SUMO | Converts OpenStreetMap data into the road network |
| Shape builder | `polyconvert` | Same as SUMO | Converts buildings, parks, and water into background shapes |
| Demand generator | `randomTrips.py` | Ships with SUMO | Generates the 1,024 random trips |
| Analysis | Python 3 | 3.9 or newer | Our scripts in `tools/` read SUMO's output files; they use only the Python standard library |
| Statistics (optional) | SciPy | Any recent version | Welch's t-test and Mann-Whitney U test for comparing human drivers and AVs |
| Display server (macOS only) | XQuartz | Latest | Required for `sumo-gui` to open a window on a Mac |
| Version control | Git and GitHub | — | Code, scenario files, and this wiki |

All files SUMO reads and writes are **XML**. Large inputs are gzip-compressed (`.xml.gz`), and SUMO reads them directly without unpacking.

## How the pieces fit together

```mermaid
flowchart LR
    subgraph Build["1. Build (run once)"]
        OSM["OpenStreetMap data<br/>osm_bbox.osm.xml.gz"] --> NC["netconvert"]
        OSM --> PC["polyconvert"]
        NC --> NET["Road network<br/>osm.net.xml.gz"]
        PC --> POLY["Background shapes<br/>osm.poly.xml.gz"]
        NET --> RT["randomTrips.py<br/>(build.bat)"]
        RT --> TRIPS["Trips + vehicle types<br/>osm.passenger.trips.xml"]
        TS["tools/set_av_share.py"] -.changes AV share.-> TRIPS
    end
    subgraph Run["2. Simulate (back end)"]
        CFG["osm.sumocfg"] --> ENG["SUMO engine"]
        NET --> ENG
        TRIPS --> ENG
        ADD["output.add.xml"] --> ENG
    end
    subgraph View["3. Watch (front end)"]
        ENG --> GUI["sumo-gui"]
        POLY --> GUI
        VIEW["osm.view.xml"] --> GUI
    end
    subgraph Analyze["4. Analyze"]
        ENG --> OUT["tripinfos.xml, stats.xml,<br/>edgeData.xml, run log"]
        OUT --> CT["tools/compare_types.py"]
        CT --> RES["Human vs. AV comparison"]
    end
```

A typical cycle has four stages:

1. **Build.** The scenario was built once with the OSM Web Wizard. We only rebuild when we change the map area or the network options.
2. **Simulate.** `sumo -c osm.sumocfg` loads the network and trips, runs until every vehicle has arrived, and writes the output files.
3. **Watch.** `sumo-gui -c osm.sumocfg` runs the same simulation on screen. The GUI changes nothing about the results; it is the same engine with a display.
4. **Analyze.** Our Python tools read the outputs and compare the two driver types.

## User interface (front end)

### sumo-gui

`sumo-gui` is the project's user interface. It is SUMO's own application, so we don't write UI code. Instead, we configure what it shows. Its main parts are:

| Part of the window | What it does |
|---|---|
| **Map view** | Draws roads, junctions, traffic signals, buildings, and every vehicle. Scroll to zoom, drag to pan. |
| **Toolbar: Run, Stop, Step** | Starts or pauses the simulation, or advances it one step at a time. |
| **Delay (ms)** | Slows playback so vehicles can be followed by eye. It does not change results. |
| **Time display** | Current simulation time in seconds. |
| **Message window** | Shows warnings during the run, including the emergency-braking warnings we study. |
| **Right-click menus** | Show any object's parameters, such as a vehicle's speed, route, and type. "Start Tracking" follows a vehicle as it moves. |
| **Locate menu** | Finds a vehicle, lane, or junction by its ID, for example a lane named in a braking warning. |

How to install and use it is covered step by step in [Getting Started](Getting-Started).

### Front-end modules

These files decide what the user sees. None of them affect simulation results.

| Module | Type | What it controls |
|---|---|---|
| `osm.view.xml` | View settings | Selects the "real world" color scheme and a 20 ms default playback delay. Loaded through `gui-settings-file` in `osm.sumocfg`. |
| `osm.poly.xml.gz` | Background shapes | Buildings, parks, parking lots, and water, so the map is recognizable as Hartford. |
| `color` attribute of each vehicle type | Vehicle styling | AVs are drawn **blue** and human drivers **gray**, set in `osm.passenger.trips.xml`. |
| `run.bat` | Launcher | Runs `sumo-gui -c osm.sumocfg` with one double-click on Windows. |

## Back end

### Simulation engine

The back end of every run is the SUMO engine. Each 0.1-second step it:

1. Inserts vehicles whose departure time has come, at the start of their trip.
2. Computes each vehicle's speed using its **car-following model**: Krauss for human drivers, ACC for AVs (see [Simulation Scenario](Simulation-Scenario)).
3. Decides lane changes, and checks traffic signals and right-of-way at junctions.
4. Moves every vehicle. Every 10 seconds it also updates its estimate of how long each road takes to drive, so vehicles that depart later choose routes that avoid current congestion.
5. Removes vehicles that have arrived, and records their trip results.

### Back-end modules: scenario files

| Module | Type | Responsibility | Edited by |
|---|---|---|---|
| `osm.sumocfg` | Configuration | Entry point. Names every input and output file and sets simulation options such as the 0.1-second step length. | Hand |
| `osm.net.xml.gz` | Road network | Edges (road segments), lanes, junctions, connections, and 71 traffic-signal programs. | netconvert or netedit |
| `osm.passenger.trips.xml` | Demand and vehicle types | Defines the `human_vehicle` and `autonomous_vehicle` types, then the 1,024 trips with their departure times, start and end roads, and type. | randomTrips.py, `set_av_share.py`, or hand |
| `output.add.xml` | Output request | Asks SUMO for `edgeData.xml`: traffic counts, speeds, and densities per road segment per hour. | Hand |
| `osm.netccfg` | Build configuration | The netconvert options used to build the network. | Generated by the Wizard |
| `osm.polycfg` | Build configuration | The polyconvert options used to build the background shapes. | Generated by the Wizard |
| `build.bat` | Build script (bash) | Reruns randomTrips.py. **Overwrites the trip file and removes the vehicle types**, so back the file up first. | Hand |

### Back-end outputs

| File | Written by | Contents |
|---|---|---|
| `tripinfos.xml` | `tripinfo-output` | One record per trip: duration, route length, waiting time, time loss, vehicle type |
| `stats.xml` | `statistic-output` | Run totals, including collisions, emergency stops, and emergency braking |
| `edgeData.xml` | `output.add.xml` | Per-road-segment traffic measures for each simulated hour |
| run log | `--log <file>` | Every warning, naming the vehicle, lane, and time |

Every field is explained in [Running and Analyzing Simulations](Running-and-Analyzing-Simulations).

### Back-end modules: Python tools

The `tools/` folder holds our own Python code. Both scripts use only the Python standard library, and are run from the `downtown-hartford/` folder.

#### `tools/compare_types.py`

Compares human-driven and AV trips from one run, and counts safety warnings by vehicle type.

```bash
python3 ../tools/compare_types.py tripinfos.xml osm.passenger.trips.xml run.log
```

| Function | Parameters | Returns | Purpose |
|---|---|---|---|
| `load_tripinfos(tripinfo_file)` | Path to `tripinfos.xml` | `dict` of vehicle type → list of trip attribute dicts | Reads every completed trip and groups it by vehicle type |
| `summarize(groups, metrics=METRICS)` | Output of `load_tripinfos`; list of attribute names | `dict` of vehicle type → `{"trips": n, metric: mean}` | Averages duration, waiting time, time loss, and route length per type |
| `load_vehicle_types(trips_file)` | Path to the trip file | `dict` of vehicle ID → type | Maps each vehicle to human or AV, since the log names vehicles but not types |
| `count_warnings(log_file, vtype_of, events=EVENTS)` | Path to a SUMO log; output of `load_vehicle_types`; event names | `dict` of event → `Counter` of type → count | Counts emergency-braking and emergency-stop warnings per type |
| `main(argv)` | Command-line arguments | — | Runs the steps above and prints a table |

Module constants: `METRICS` lists the trip attributes to average, and `EVENTS` lists the warning types to count.

#### `tools/set_av_share.py`

Creates a copy of the trip file with a different share of AVs, keeping every trip the same.

```bash
python3 ../tools/set_av_share.py osm.passenger.trips.xml 0.50 trips_av50.xml
sumo -c osm.sumocfg -r trips_av50.xml --tripinfo-output tripinfos_av50.xml --log run_av50.log
```

| Function | Parameters | Returns | Purpose |
|---|---|---|---|
| `choose_avs(trip_ids, share, seed=42)` | List of trip IDs; share from 0 to 1; random seed | `set` of trip IDs | Picks which trips become AVs. The same seed always picks the same trips. Raises `ValueError` if the share is outside 0–1. |
| `set_av_share(src, share, dst, seed=42)` | Input trip file; share; output path; seed | `int`: number of AV trips | Rewrites each trip's `type` and saves the result |
| `main(argv)` | Command-line arguments | — | Parses arguments and reports how many trips are AVs |

Module constants: `HUMAN` and `AV` hold the two vehicle-type IDs, which must match the `vType` definitions in the trip file.

### Vehicle-type definitions

The vehicle types are the closest thing the project has to classes: each defines how a whole group of vehicles behaves.

| Type ID | Car-following model | Key parameters | Drawn as |
|---|---|---|---|
| `human_vehicle` | Krauss (SUMO default) | Driver imperfection `sigma` 0.5, speed variation `speedDev` 0.1, time gap `tau` 1.0 s (all defaults) | Gray |
| `autonomous_vehicle` | ACC (Adaptive Cruise Control) | `tau` 1.0 s target time gap, `speedDev` 0.0 (no speed variation) | Blue |

Changing a type's attributes changes every vehicle of that type. The reasoning behind these choices, and their limits, are in [Simulation Scenario](Simulation-Scenario).

## Planned additions

Next semester's work adds to this architecture rather than replacing it (see [Roadmap](Roadmap)):

- **TraCI**, SUMO's Python control interface, to adjust AV behavior at traffic signals during a run.
- **The SSM device**, which writes a conflict file with time-to-collision and other near-miss measures.
- **`routeSampler.py`**, which will replace random trips with demand fitted to Connecticut DOT traffic counts.

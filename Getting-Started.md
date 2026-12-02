# Getting Started

This page takes you from a fresh computer to a running simulation of downtown Hartford. Following the steps takes about 20 minutes, most of it downloading. The last section covers the errors our team actually ran into while setting up, and how we fixed them.

## Requirements

| Requirement | Notes |
|---|---|
| **SUMO 1.27 or newer** | The scenario was built with SUMO 1.27.1 and also runs unchanged on 1.28.0. |
| **macOS, Windows, or Linux** | All three work. macOS needs one extra program (XQuartz) for the graphical interface. |
| **Python 3** (optional) | Only needed to run SUMO's helper tools, such as `randomTrips.py`, or to analyze results. |
| **Git** | To clone this repository. |

You do not need a powerful computer. On a laptop, one simulated hour of downtown Hartford traffic finishes in under 10 seconds without the graphical interface.

## 1. Install SUMO

Download the installer for your operating system from the official SUMO site, [eclipse.dev/sumo](https://eclipse.dev/sumo/).

- **Windows:** run the `.msi` installer. It normally sets the `SUMO_HOME` environment variable and adds SUMO to your `PATH`.
- **macOS:** run the `.pkg` installer. It installs SUMO under `/Library/Frameworks/EclipseSUMO.framework` and adds app shortcuts named **SUMO sumo-gui**, **SUMO netedit**, and **SUMO Scenario Wizard** to your Applications folder. It does **not** set up your terminal. Step 2 covers that.
- **Any platform with Python:** `pip install eclipse-sumo` installs the command-line programs without the installer.

On macOS, also install **XQuartz** from [xquartz.org](https://www.xquartz.org/). The SUMO graphical interface (`sumo-gui`) uses it to draw its window. **After installing XQuartz, log out of your Mac and log back in.** Until you do, sumo-gui will start and quit without showing anything.

## 2. Make SUMO available in your terminal (macOS)

The macOS installer does not add SUMO to your terminal's `PATH`. If you skip this step, typing `sumo-gui` gives `zsh: command not found: sumo-gui`. Run these lines once:

```bash
echo 'export SUMO_HOME="/Library/Frameworks/EclipseSUMO.framework/Versions/Current/EclipseSUMO"' >> ~/.zshrc
echo 'export PATH="$SUMO_HOME/bin:$PATH"' >> ~/.zshrc
echo 'export PROJ_DATA="$SUMO_HOME/share/proj"' >> ~/.zshrc
source ~/.zshrc
```

Then check that it worked:

```bash
which sumo-gui      # should print a path ending in /bin/sumo-gui
sumo --version      # should print "Eclipse SUMO sumo 1.27.1" or newer
```

The `SUMO_HOME` line also matters beyond the terminal. SUMO's Python tools and our build script look for their data files through it.

## 3. Get the repository

```bash
git clone https://github.com/Gummyosh1/CSE-Senior-Design.git
cd CSE-Senior-Design/downtown-hartford
```

Every SUMO command on this page must be run **from inside the `downtown-hartford` folder**. The configuration file refers to the network and trip files by name, so SUMO only finds them when it starts in that folder. Running from the repository root gives `Error: Could not access configuration 'osm.sumocfg'`.

## 4. Run the simulation

### With the graphical interface (to watch it)

```bash
sumo-gui -c osm.sumocfg
```

On Windows you can double-click `run.bat`, which runs the same command. On macOS you can also open the **SUMO sumo-gui** app and use **File → Open Simulation** (⌘O) to choose `osm.sumocfg`.

When the window opens, the Hartford map appears and the simulation is paused. Useful controls:

| Control | What it does |
|---|---|
| **▶ (Run)** or Space | Start or pause the simulation |
| **Step** (the button right of Stop) | Advance one simulation step |
| **Delay (ms)** box | Milliseconds to wait between steps. Use 100–200 to watch cars move; at 0 the full hour finishes in seconds. |
| Mouse wheel / drag | Zoom and pan the map |
| Right-click a vehicle → **Start Tracking** | Follow one vehicle around the map |

**AVs are drawn in blue and human-driven cars in gray**, so you can follow an AV by eye. You can also start with a delay already set: `sumo-gui -c osm.sumocfg --delay 150`.

### Without the interface (to get results)

```bash
sumo -c osm.sumocfg
```

This prints a summary when it finishes and writes the result files described in [Running and Analyzing Simulations](Running-and-Analyzing-Simulations). It does not need XQuartz.

A successful run ends with output like this:

```
Simulation ended at time: 3837.40.
Reason: All vehicles have left the simulation.
Vehicles:
 Inserted: 1024
 Running: 0
 Waiting: 0
```

"Inserted: 1024" with "Running: 0" means every trip in the scenario completed.

## Troubleshooting

These are the problems our team hit while setting up, in the order we hit them.

| Symptom | Cause | Fix |
|---|---|---|
| `zsh: command not found: sumo-gui` | SUMO is installed but not on your `PATH` (macOS) | Do step 2. |
| Double-clicking the **SUMO sumo-gui** app does nothing | XQuartz is missing, or you haven't logged out since installing it | Install XQuartz, then log out and back in. |
| A sumo-gui window opens but is empty and ▶ is grayed out | No simulation is loaded | Use **File → Open Simulation** and choose `osm.sumocfg`. |
| `Error: Could not access configuration 'osm.sumocfg'` | The terminal is in the wrong folder | `cd downtown-hartford` first. |
| `pj_obj_create: Cannot find proj.db` | SUMO can't find its map-projection database | Set `PROJ_DATA` as in step 2. This warning is **harmless** for our results (see below). |
| `X Fatal error` when starting sumo-gui from the terminal | The terminal can't connect to XQuartz | Run `open -a XQuartz` first. If it still fails, run `export DISPLAY=:0`. |
| The macOS **Scenario Wizard** opens in a web browser | Normal behavior | The Wizard builds *new* scenarios. It is not needed to run ours. |

### Is the `proj.db` warning a problem?

No. SUMO simulates everything on a flat x/y coordinate grid stored in the network file. `proj.db` is only used to convert those coordinates to latitude and longitude. Without it, the vehicles, timing, and all of our output files are unaffected. The only things that break are features that show real-world coordinates, such as the latitude/longitude readout when hovering over the map, satellite backgrounds, or output options ending in `.geo`.

## Next steps

- To understand what you are looking at, read [Simulation Scenario](Simulation-Scenario).
- To change the scenario or analyze a run, read [Running and Analyzing Simulations](Running-and-Analyzing-Simulations).

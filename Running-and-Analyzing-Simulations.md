# Running and Analyzing Simulations

The [Getting Started](Getting-Started) page shows how to open the scenario and watch it. This page is for producing results you can trust and compare: running SUMO from the command line, changing the experiment without editing the original files, reading the output files, and comparing human drivers with AVs.

All commands are run from the `downtown-hartford/` folder.

## The basic run

```bash
sumo -c osm.sumocfg --log run.log
```

`--log run.log` saves the console output to a file. **Always use it.** The log is the only place SUMO reports *which* vehicle had an emergency-braking event, where, and when. `stats.xml` only gives the totals.

## Changing the experiment without editing files

Any setting in `osm.sumocfg` can be overridden on the command line for a single run. This lets you test variations without changing the committed configuration.

| Goal | Option | Example |
|---|---|---|
| Use a different random seed | `--seed` | `--seed 7` |
| Try another step length | `--step-length` | `--step-length 1.0` |
| Use a different trip file | `-r` / `--route-files` | `-r trips_av50.xml` |
| Keep this run's outputs separate | `--tripinfo-output`, `--statistic-output` | `--tripinfo-output tripinfos_av50.xml` |
| Record collisions in detail | `--collision-output` | `--collision-output collisions.xml` |
| Scale all traffic up or down | `--scale` | `--scale 1.5` (50% more vehicles) |

For example, a second seed with its own output files:

```bash
sumo -c osm.sumocfg --seed 7 \
     --tripinfo-output tripinfos_seed7.xml \
     --statistic-output stats_seed7.xml \
     --log run_seed7.log
```

**Name every output file after the experiment.** By default, every run overwrites `tripinfos.xml` and `stats.xml`, and it is easy to lose a result that way.

## Reading the output files

### `tripinfos.xml`: one record per trip

Each completed trip produces a line like this (shortened):

```xml
<tripinfo id="veh15" depart="53.00" arrival="121.00" duration="68.00"
          routeLength="771.55" waitingTime="10.00" waitingCount="1"
          timeLoss="30.03" departDelay="0.26" vType="autonomous_vehicle" .../>
```

| Attribute | Meaning |
|---|---|
| `duration` | Seconds from departure to arrival. |
| `routeLength` | Meters driven. |
| `waitingTime` | Seconds spent nearly stopped (below 0.1 m/s), for example at red lights or in queues. |
| `waitingCount` | How many separate times the vehicle stopped. |
| `timeLoss` | Seconds lost compared with driving the whole route at the ideal speed. It includes waiting time, plus time lost slowing down and speeding up. **This is the best single measure of delay.** |
| `departDelay` | Seconds the vehicle had to wait to enter the network. |
| `vType` | `human_vehicle` or `autonomous_vehicle`. Group results by this. |

Waiting time and time loss are **parts** of the trip duration, not additions to it.

### `stats.xml`: run totals

The most important line for safety research is:

```xml
<safety collisions="0" emergencyStops="15" emergencyBraking="178"/>
```

- **Collisions**: vehicles that actually overlapped. SUMO's models are built to avoid them, so a count of 0 is expected and is **not** evidence that the traffic is safe.
- **Emergency braking**: a vehicle braked harder than its normal maximum (4.5 m/s² for our types) to avoid a collision. This is a near-miss signal.
- **Emergency stops**: a vehicle had to brake harder than even its emergency limit (9 m/s²), a deceleration no real car could manage, to stop at a red light it reached too fast. In our runs, every emergency stop happened at a red light.

### The log file: who, where, and when

Each warning in the log names the vehicle, the lane, and the time:

```
Warning: Vehicle 'veh89' performs emergency stop at the end of lane
'1301642767#3_0' because of a red traffic light (decel=-18.92, offset=0.99), time=313.00.
```

The lane ID (`1301642767#3_0`) is an OSM road ID, plus a segment number after `#`, plus a lane number after `_`. Look it up in sumo-gui with **Locate → Locate Lanes**, or by clicking the road and reading the parameter dialog. The network stores street names, so you can map warnings to streets such as "Capitol Avenue".

## Comparing human drivers and AVs

The script below prints average trip results for each vehicle type and counts the safety warnings for each type. It uses only the Python standard library. Save it as `compare_types.py` in `downtown-hartford/`.

```python
"""Compare human-driven and AV trips from one SUMO run.

Usage (from downtown-hartford/):
    python3 compare_types.py tripinfos.xml osm.passenger.trips.xml run.log
"""
import re
import sys
import statistics
import xml.etree.ElementTree as ET
from collections import Counter

tripinfo_file, trips_file, log_file = sys.argv[1:4]

# 1. Per-trip results, grouped by vehicle type
groups = {}
for trip in ET.parse(tripinfo_file).getroot().iter("tripinfo"):
    groups.setdefault(trip.get("vType"), []).append(trip.attrib)

metrics = ["duration", "waitingTime", "timeLoss", "routeLength"]
print(f"{'type':<20}{'trips':>7}" + "".join(f"{m:>13}" for m in metrics))
for vtype, trips in sorted(groups.items()):
    means = [statistics.mean(float(t[m]) for t in trips) for m in metrics]
    print(f"{vtype:<20}{len(trips):>7}" + "".join(f"{v:>13.1f}" for v in means))

# 2. Safety warnings from the console log, attributed to vehicle types
vtype_of = {t.get("id"): t.get("type")
            for t in ET.parse(trips_file).getroot().iter("trip")}
log = open(log_file).read()
for event in ["emergency braking", "emergency stop"]:
    ids = re.findall(rf"Vehicle '([^']+)' performs {event}", log)
    counts = Counter(vtype_of.get(i, "unknown") for i in ids)
    print(f"{event}: {len(ids)} events {dict(counts)}")
```

Output for the December 1, 2026 run:

```
type                  trips     duration  waitingTime     timeLoss  routeLength
autonomous_vehicle      256        170.0         56.4        106.6       1395.3
human_vehicle           768        175.8         63.0        112.5       1415.5
emergency braking: 178 events {'autonomous_vehicle': 178}
emergency stop: 15 events {'autonomous_vehicle': 15}
```

### Comparing fairly

Averages alone can mislead. Check these three things before claiming one group did better:

1. **Different routes.** The two groups did not drive the same trips. In the run above, AV routes were about 20 m shorter on average. Dividing total time loss by total distance (seconds of delay per kilometer) removes most of this effect.
2. **Chance.** With 256 AV trips, small differences can appear by luck. Use a statistical test, such as Welch's t-test or the Mann-Whitney U test (`scipy.stats.ttest_ind(..., equal_var=False)` and `scipy.stats.mannwhitneyu`), and repeat the run with several seeds.
3. **Model differences.** A difference between the groups can come from how SUMO's two models are built, not from humans versus automation. See the braking discussion on the [Results](Results) page.

## Changing the share of AVs

To study what happens as AVs become more common, create trip files with different AV shares. The script below keeps every trip the same and only changes which ones are AVs, so differences between runs come from the AV share alone. Save it as `set_av_share.py`:

```python
"""Re-assign human/AV types in a trip file to a chosen AV share.

Usage (from downtown-hartford/):
    python3 set_av_share.py osm.passenger.trips.xml 0.50 trips_av50.xml
"""
import random
import sys
import xml.etree.ElementTree as ET

src, share, dst = sys.argv[1], float(sys.argv[2]), sys.argv[3]
tree = ET.parse(src)
trips = list(tree.getroot().iter("trip"))

random.seed(42)                      # same seed as the original split
n_av = round(share * len(trips))
av_ids = {t.get("id") for t in random.sample(trips, n_av)}
for t in trips:
    t.set("type", "autonomous_vehicle" if t.get("id") in av_ids else "human_vehicle")

tree.write(dst, encoding="UTF-8", xml_declaration=True)
print(f"{n_av} of {len(trips)} trips are now AVs -> {dst}")
```

Then run with the new file and separate outputs:

```bash
python3 set_av_share.py osm.passenger.trips.xml 0.50 trips_av50.xml
sumo -c osm.sumocfg -r trips_av50.xml \
     --tripinfo-output tripinfos_av50.xml --statistic-output stats_av50.xml --log run_av50.log
```

This script does not reproduce the exact original 75%/25% assignment. That assignment was made by a script that isn't in the repository yet.

## Measuring near-misses directly

Emergency-braking counts are a rough signal. SUMO's **SSM device** (Surrogate Safety Measures) records standard traffic-safety indicators for every close interaction, such as time-to-collision (TTC), deceleration rate to avoid a crash (DRAC), and post-encroachment time (PET):

```bash
sumo -c osm.sumocfg --device.ssm.probability 1 \
     --device.ssm.measures "TTC DRAC PET" --device.ssm.file ssm.xml
```

`--device.ssm.probability 1` equips every vehicle. The output lists each conflict with the vehicles involved and the minimum TTC reached. These measures are widely used in road-safety research, so they are much closer to what an insurer could relate to crash risk than raw braking counts are. Adding them is part of our [Roadmap](Roadmap).

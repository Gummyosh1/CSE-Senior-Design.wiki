# Roadmap

This semester we built a working simulation of downtown Hartford and ran our first human-versus-AV comparisons. Next semester's goal is to turn that foundation into evidence The Hartford can use. That means making the AV model credible, grounding traffic in real Connecticut data, measuring safety the way researchers do, and answering the sponsor's specific questions about AV adoption and AV-only lanes.

The work is listed in the order we expect to do it, because each step makes the later ones more meaningful.

## 1. Make the AV model credible at intersections

**Problem.** Our results show the ACC model brakes hard at traffic lights (see [Results](Results)). Until this is fixed, every safety comparison mixes up "AV versus human" with "highway cruise control versus city driving."

**Options to evaluate:**
- **Signal-aware speed advice.** SUMO's GLOSA device (Green Light Optimal Speed Advisory) lets equipped vehicles adjust their speed to arrive at a signal while it is green, the way connected AVs are expected to.
- **Other car-following models.** CACC (Cooperative Adaptive Cruise Control) and the Extended Intelligent Driver Model (EIDM) are both available in SUMO. Each should be tested for how it approaches signals.
- **Custom control through TraCI**, SUMO's Python control interface. A script can read signal states each step and slow AVs down early. This takes the most work but gives full control.

**Done when:** AVs no longer produce emergency stops at red lights, and their braking behavior can be explained and defended to the sponsor.

## 2. Measure safety with surrogate safety measures

Emergency-braking counts are a rough, model-dependent signal. SUMO's SSM device records standard near-miss indicators for every vehicle interaction, including:

- **Time-to-collision (TTC)**: how many seconds until two vehicles would collide if neither changed speed.
- **Deceleration rate to avoid a crash (DRAC)**: how hard a driver must brake to avoid a collision.
- **Post-encroachment time (PET)**: how close in time two vehicles pass through the same spot.

Counting conflicts below accepted thresholds (for example, TTC under 1.5 seconds) gives a measure of risk that applies equally to both driver types. It is also the kind of measure road-safety research relates to real crashes. The command is documented in [Running and Analyzing Simulations](Running-and-Analyzing-Simulations#measuring-near-misses-directly).

## 3. Replace random traffic with real Connecticut counts

Our traffic is currently generated at random (see [Simulation Scenario](Simulation-Scenario)). The Connecticut Department of Transportation (CTDOT) publishes measured traffic volumes that can replace it:

- **Annual Average Daily Traffic (AADT)** for state and local roads, available from the CT GIS open data hub (geodata.ct.gov) as CSV, shapefile, or GeoJSON. Counts are refreshed on a three-year cycle, so some downtown segments may be a few years old.
- **Hourly counts by town**, from CTDOT's Traffic Monitoring Town Index. These suit our one-hour simulation better than daily totals.
- **Turning-movement counts** at intersections. These are the most detailed, but usually appear only in project studies. We plan to ask CTDOT's Traffic Monitoring office and the Capitol Region Council of Governments (CRCOG) whether they have counts for downtown Hartford.

**Method.** Match each count location to a road segment in our network, and write the counts into an edgeData file (the same format SUMO produces in `edgeData.xml`). Then use SUMO's `routeSampler.py` tool to choose a set of routes that reproduces the counts. Last, compare simulated and measured volumes on each counted road to show how well the simulation matches reality.

## 4. Run proper experiments

Single runs can't support conclusions (see [Results](Results)). Next semester's experiments will:

- **Repeat every scenario with many random seeds**, for example 20, and report averages with confidence intervals.
- **Sweep the AV share** from 0% to 100% in steps (0, 10, 25, 50, 75, 100%) using the `set_av_share.py` script. This directly addresses the sponsor's question: *what happens as human-driven cars are replaced by automated ones?* An early test at a 50% AV share already showed braking warnings rising with the number of AVs. That is one more reason to fix the AV model (step 1) before running the full sweep.
- **Normalize by exposure**: conflicts per vehicle-kilometer and per trip, not raw totals. More traffic always means more conflicts.

## 5. Model AV-only lanes

The Hartford asked how **dedicated AV lanes** would affect other drivers. SUMO supports this directly. Each lane has a list of allowed vehicle classes, and AVs can be given a class of their own. A first experiment would:

1. Give the AV type its own vehicle class, such as SUMO's spare class `custom1`.
2. Restrict one lane of a multi-lane corridor, such as Capitol Avenue or Columbus Boulevard, to that class using **netedit**.
3. Compare travel time and conflicts for **both** groups with and without the lane, and at several AV shares.

The interesting question is the trade-off. An AV lane may help AVs and reduce mixed-traffic conflicts, but it squeezes human drivers into fewer lanes, especially while AVs are rare.

## 6. Broaden the network

Our sponsor's focus area includes **Interstates 84 and 91** and the local streets around them. The current network contains I-91 along the river, but not the I-84/I-91 interchange or the highway approaches into downtown. Extending the map would let us study highway merging, where ACC is designed to work and where crash severity is highest.

## 7. Repository housekeeping

Smaller tasks that make the project easier to maintain:

- Add the script that assigns human and AV types to the repository, so the 75%/25% split can be reproduced exactly.
- Rename `build.bat` to `build.sh`, since it is a bash script, and stop it from silently erasing the vehicle types.
- Add simulation output files (`tripinfos.xml`, `stats.xml`, `edgeData.xml`, logs) to `.gitignore`, and record important runs in `docs/`.
- Save each experiment's settings, seed, and SUMO version with its results.

## How this connects to insurance

Simulation will not produce insurance prices. It can produce **evidence that pricing and product decisions depend on**: how conflict rates change as AV adoption grows, where on the road network risk concentrates, and whether infrastructure such as AV lanes shifts risk from one group of drivers to another. As liability moves from drivers toward manufacturers and fleet operators, those are the questions an insurer will need answered before real-world claims data exists. Our results must still be validated against real crash data before they inform any decision.

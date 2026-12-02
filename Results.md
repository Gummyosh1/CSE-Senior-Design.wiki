# Results

This page records what our simulation runs have shown so far, and how much weight each finding can carry. Every number comes from a run of the scenario described in [Simulation Scenario](Simulation-Scenario) and can be reproduced with the commands in [Running and Analyzing Simulations](Running-and-Analyzing-Simulations).

**Summary:** in a mixed traffic of 75% human-driven cars and 25% AVs, AVs spent noticeably less time stopped than human drivers, and that difference held up statistically. Their overall trip times were slightly shorter, but not by enough to rule out chance. On the other hand, **every emergency-braking event in the simulation came from an AV**, and most happened at or near signalized intersections. We believe this reflects the limits of SUMO's ACC model at traffic lights more than anything about real automated vehicles, and fixing it is our top modeling priority.

## The runs

| Run | Date | Step length | Vehicle mix | Purpose |
|---|---|---|---|---|
| A | Nov 3, 2026 | 0.1 s | 100% AV (1,024) | First test of the ACC model on the whole network |
| B | Nov 18, 2026 | 1.0 s | 75% human / 25% AV | First mixed-traffic run (written up in `docs/simulation-run-2026-11-18.md`) |
| C | Dec 1, 2026 | 0.1 s | 75% human / 25% AV | Run B repeated with the step length SUMO recommends for ACC |

All three runs use the same 1,024 trips. In every run, all 1,024 vehicles completed their trips, and SUMO recorded **zero collisions**.

## Finding 1: AVs spend less time stopped

![Average trip results and emergency-braking locations for run C](images/results-dec1-run.png)

*Figure 1. Left: average trip time, time loss, and time stopped per trip for human drivers and AVs in run C. Right: where the 178 emergency-braking events in run C occurred. "Inside intersections" means on the connecting lanes within a junction. Figure by the team.*

| Measure (average per trip) | Run B: Human | Run B: AV | Run C: Human | Run C: AV |
|---|---:|---:|---:|---:|
| Trips | 768 | 256 | 768 | 256 |
| Trip time (s) | 179.7 | 172.2 | 175.8 | 170.0 |
| Time loss (s) | 116.5 | 108.9 | 112.5 | 106.6 |
| Time stopped (s) | 63.7 | 58.3 | 63.0 | 56.4 |
| Route length (m) | 1,413.8 | 1,395.9 | 1,415.5 | 1,395.3 |
| Delay per km driven (s/km) | 82.4 | 78.0 | 79.5 | 76.4 |

AVs did better on every time measure, in both runs. Two checks keep this in proportion:

- **Route length.** AVs happened to get routes about 20 m shorter on average. Delay per kilometer corrects for this. The AV advantage shrinks to about 3–4 seconds per kilometer, but it does not disappear.
- **Statistical significance.** We compared the groups with Welch's t-test and the Mann-Whitney U test. A p-value under 0.05 is the usual threshold for a difference that probably isn't luck.

| Measure | Run B p-values (Welch / Mann-Whitney) | Run C p-values (Welch / Mann-Whitney) |
|---|---|---|
| Trip time | 0.190 / 0.140 | 0.273 / 0.354 |
| Time loss | 0.094 / 0.053 | 0.141 / 0.242 |
| Time stopped | 0.091 / 0.030 | **0.017 / 0.046** |

Only the **time stopped** difference passes in run C. The trip-time difference does not, so we cannot yet claim AVs make trips faster.

A plausible explanation for the time-stopped result is that ACC holds a steady gap and speed, while Krauss drivers randomly slow down (the imperfection described in [Simulation Scenario](Simulation-Scenario)). Those random slowdowns spread into stop-and-go waves, which add stops.

Run A, with only AVs, also points in this direction. Its average trip time was 171.3 s and time stopped was 57.5 s, compared with 174.4 s and 61.4 s for all vehicles in run C. Run A did not save a log, so its braking events are not available.

## Finding 2: All emergency braking came from AVs

| Safety measure | Run B (1.0 s steps) | Run C (0.1 s steps) |
|---|---:|---:|
| Emergency-braking events | 107 | 178 |
| … by human drivers | 0 | 0 |
| … by AVs | 107 | 178 |
| Different AVs involved | 86 of 256 | 87 of 256 |
| Emergency stops | 1 (AV) | 15 (all AVs, all at red lights) |
| Collisions | 0 | 0 |

Taken at face value, this would suggest AVs are *less* safe. We don't think that conclusion is supported, for three reasons.

1. **The two models aren't measured on equal terms.** Krauss, the human model, is built around guaranteed safe stopping distances and almost never brakes beyond its normal limit. It cannot produce these warnings in ordinary driving. ACC has no such guarantee. A count of zero for humans therefore says more about the Krauss model than about human drivers, who in reality cause most crashes.
2. **The step-length fix made it worse, not better.** SUMO's documentation warns that ACC misbehaves at 1-second steps. We expected run C to remove most of the warnings. Instead it raised braking from 107 to 178 and emergency stops from 1 to 15. The cause is not the step length.
3. **The braking happens at traffic lights.** All 15 emergency stops in run C were AVs stopping for red lights. The busiest locations were inside intersections and along signalized streets: Capitol Avenue, Pearl Street, Main Street, and Trumbull Street (Figure 1, right). ACC was designed to follow other cars on highways. It reacts to the vehicle ahead but does not plan for a signal changing in front of it, so an AV with a clear road keeps its speed until a red light forces a hard stop.

In short, our simulated AVs are an adaptive cruise control system driving through downtown traffic lights. That is a Level 1 feature, not a self-driving car. A real Level 4 vehicle, such as a Waymo robotaxi, anticipates signals and slows gradually. The braking result is valuable because it tells us **which part of the AV model needs work** before the safety comparison can mean anything for insurance.

## What these results can and cannot support

**Supported:**
- The scenario runs reliably and repeatably, and completes all 1,024 trips.
- In this network, the ACC vehicles stop less often and for less time than Krauss vehicles.
- SUMO's ACC model, as configured, brakes hard at signalized intersections.

**Not yet supported:**
- Any claim that AVs are safer or less safe than human drivers. The two models are not comparable on braking, and we have not measured surrogate safety indicators such as time-to-collision.
- Any claim about real Hartford traffic. Demand is random rather than based on traffic counts, and signal timings are guessed (see [Simulation Scenario](Simulation-Scenario)).
- Any estimate of insurance losses. Simulated near-misses would first need to be validated against real crash and claims data.

Each run is a single simulation with one random seed. Repeating runs B and C across many seeds, and comparing the spread of results, is the next step before any of these numbers is presented as a finding. The [Roadmap](Roadmap) lists this and the other improvements.

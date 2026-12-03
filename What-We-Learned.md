# What We Learned

None of us had used a traffic simulator before this project. Most of us had also never studied how auto insurance is priced or how autonomous vehicles are regulated. This page records what we learned this semester, how we learned it, and the tutorials, documentation, and papers we relied on, so that anyone picking up this work can follow the same path.

Each section ends with its sources. Every resource listed here is free to access unless marked otherwise.

---

## 1. SUMO basics

### What we learned

SUMO (Simulation of Urban Mobility) is an open-source **microscopic** traffic simulator: it moves every vehicle individually, one time step at a time, instead of modeling traffic as an average flow. It was started in 2001 at the German Aerospace Center (DLR) and is now an Eclipse Foundation project.

Our first big realization, recorded in our Week 1 check-in, was that **every simulation needs three things: a road network, traffic demand, and a configuration that ties them together.** Everything else in SUMO is a tool for building or analyzing one of those three. We also learned early that:

- The same roads can produce very different congestion depending on **routes and departure times**.
- **Traffic light timing** makes a large difference to queues and travel times.
- The graphical interface, `sumo-gui`, is the fastest way to spot bottlenecks and understand what the simulation is doing. Getting results, however, is easier from the command line with `sumo`.

### How we learned it

We started with a "familiarization week": we installed SUMO, learned the interface, and ran small test scenarios. Video tutorials were a big part of how we learned. The SUMO developers record a tutorial at their user conference every year, and we watched all of them from 2019 through 2026. The 2026 tutorial, which simulates pod cars (personal rapid transit), gave us our first intuition for why vehicle behavior matters to traffic flow: the pod cars avoid the slowdowns that regular cars hit. We also worked through several community tutorials, listed below. Between videos, we used the official written tutorials as step-by-step guides and the user documentation as a reference whenever something didn't work.

Installing SUMO on macOS taught us a few practical lessons that are now in [Getting Started](Getting-Started). The installer doesn't set up the terminal, the graphical interface needs XQuartz, and a "missing `proj.db`" warning is harmless for our purposes.

### Resources

- [SUMO documentation home](https://sumo.dlr.de/docs/): the reference we used most.
- [SUMO Tutorials index](https://sumo.dlr.de/docs/Tutorials/index.html). The beginner tutorials we recommend in order are [Hello World](https://sumo.dlr.de/docs/Tutorials/Hello_World.html), [Quick Start](https://sumo.dlr.de/docs/Tutorials/quick_start.html), and [OSM Web Wizard](https://sumo.dlr.de/docs/Tutorials/OSMWebWizard.html).
- [About Eclipse SUMO](https://eclipse.dev/sumo/about/): project background and what SUMO has been used for.
**Videos**

- SUMO User Conference tutorials by the SUMO developers, about an hour each:
  - [2026 tutorial](https://www.youtube.com/watch?v=zrMRpP47T_M): pod cars (personal rapid transit), saving and loading simulation states.
  - [2025 tutorial](https://www.youtube.com/watch?v=ccc2mnGX_Mg): OSM Web Wizard, railways, importing detector counts, electric vehicles.
  - [2024 tutorial](https://www.youtube.com/watch?v=9WCGxJDdY9s): debugging simulation warnings, pedestrian models.
  - Earlier years: [2019](https://www.youtube.com/watch?v=UeaeCdLt_1o), [2020](https://www.youtube.com/watch?v=aiOQbaB-pWo), [2021](https://www.youtube.com/watch?v=tlshWdzFWpY), [2022](https://www.youtube.com/watch?v=urKtJj87X5M), and [2023](https://www.youtube.com/watch?v=3J5KqOPT2qI). Written transcripts of every year are linked from the [Tutorials index](https://sumo.dlr.de/docs/Tutorials/index.html).
- Ethan Png, [SUMO ("Simulation of Urban MObility") Tutorial](https://www.youtube.com/watch?v=zQH1n0Fvxes) and [Tutorial 2](https://www.youtube.com/watch?v=DQq2mUbN27Q): a beginner walkthrough of SUMO's files and tools.
- KnowMaga, [Building SUMO Simulations: Basics](https://www.youtube.com/watch?v=PoqGzrw5dGQ): a long beginner session.
- avcourt, [Traffic Simulation with SUMO, NETEDIT, and TraCI](https://www.youtube.com/watch?v=YntoPdPFFkU): building a network by hand and controlling it from Python.
- RoadwayVR, [SUMO netedit Tutorial: Quick Start Guide to Building Networks](https://www.youtube.com/watch?v=cRDIIOVmHhI)

**Reference**

- P. A. Lopez et al., "[Microscopic Traffic Simulation using SUMO](https://doi.org/10.1109/ITSC.2018.8569938)," IEEE ITSC, 2018. This is SUMO's official reference paper, and the one to cite when using SUMO in a report.

---

## 2. Building a scenario: OSM Web Wizard, netconvert, and randomTrips

### What we learned

Real road networks come from **OpenStreetMap (OSM)**. SUMO's `netconvert` tool converts OSM map data into a SUMO network, and **`randomTrips.py`** generates traffic for it. The **OSM Web Wizard** runs both for you: you draw a box on a map in your browser, choose which road types and kinds of traffic to include, and it produces a complete scenario folder. That is how our downtown Hartford scenario was created.

Reading the files the Wizard produced taught us the most:

- **OSM data needs cleaning.** The documentation recommends a set of netconvert options because OSM often marks one intersection as several points, leaves out highway on-ramp lanes, and records traffic signals inconsistently. The Wizard applies options such as `--junctions.join`, `--ramps.guess`, and the `--tls.*` signal options automatically. We documented what each one does in [Simulation Scenario](Simulation-Scenario).
- **Traffic signals are guessed.** OSM doesn't store signal timings, so SUMO infers where signals are and uses default timings. This is one of the biggest gaps between our model and the real city.
- **Random traffic has knobs.** `--insertion-density` sets how much traffic each kilometer of road generates per hour, and `--fringe-factor` makes trips more likely to start and end at the edge of the map, imitating through-traffic. `--seed` makes the output repeatable.
- **Regenerating traffic can erase your work.** The Wizard's `build.bat` reruns randomTrips and overwrites the trip file, including our human and AV vehicle types. We learned this from reading the script, and it is now a warning in [Repository Structure](Repository-Structure).

### How we learned it

We watched several video walkthroughs of the OSM Web Wizard (listed below) and followed the written OSM Web Wizard tutorial to generate the scenario. Then we opened each generated configuration file next to the netconvert and randomTrips documentation to understand what every option was doing. Reading the generated files was slower than the tutorial, but it is what let us change the scenario with confidence.

### Resources

- [OSM Web Wizard tutorial](https://sumo.dlr.de/docs/Tutorials/OSMWebWizard.html)
- Video: Dr. Joanne Skiles, [How to Create a Network and Simulation in SUMO Using OpenStreetMap](https://www.youtube.com/watch?v=wZycufsTEGU): an 11-minute walkthrough from map to running simulation.
- Video: RoadwayVR, [How to Import OpenStreetMap to SUMO: OSM WebWizard & netconvert](https://www.youtube.com/watch?v=IHNNdFXAimQ): covers both the Wizard and running netconvert directly.
- Video: KEIM HS-Esslingen, [How to setup a SUMO Simulation Model from scratch with Open Streetmap Web Wizard](https://www.youtube.com/watch?v=Dh_0A-wOk84)
- [Importing OpenStreetMap networks](https://sumo.dlr.de/docs/Networks/Import/OpenStreetMap.html): includes the recommended netconvert options for OSM.
- [netconvert reference](https://sumo.dlr.de/docs/netconvert.html)
- [randomTrips.py and other trip tools](https://sumo.dlr.de/docs/Tools/Trip.html)
- [routeSampler.py](https://sumo.dlr.de/docs/Tools/Turns.html#routesamplerpy): the tool we plan to use next semester to fit traffic to real counts (see [Roadmap](Roadmap)).
- [OpenStreetMap](https://www.openstreetmap.org/) and the [OSM copyright and license page](https://www.openstreetmap.org/copyright), which explains the attribution we owe.

---

## 3. Car-following models: how simulated drivers behave

### What we learned

In SUMO, the difference between a human driver and an AV is mostly a choice of **car-following model**: the rule each vehicle uses at every step to pick its speed based on the vehicle ahead. A vehicle type (`vType`) picks the model and its parameters.

- **Krauss**, SUMO's default, keeps a safe stopping distance and adds random **driver imperfection** (`sigma`, 0.5 by default). The imperfection is what creates realistic stop-and-go waves.
- **ACC** (Adaptive Cruise Control) is based on controllers measured in real vehicles. It holds a target time gap (`tau`) to the vehicle ahead and has no randomness.
- **CACC** (Cooperative ACC) adds communication between vehicles, so they can follow at shorter gaps.
- `tau` is the desired time gap, `sigma` is driver imperfection, and `vClass` decides which lanes a vehicle may use. `vClass` is the setting we will need for AV-only lanes.

Our most important lesson came from our own experiment. SUMO's ACC documentation warns that the model misbehaves at the default 1-second step length. We expected that switching to 0.1-second steps would remove the emergency braking our AVs were showing. **It made the braking worse**: 107 events rose to 178, and every emergency stop happened at a red light. That told us the problem wasn't the step length. It was that ACC, designed for following cars on highways, doesn't anticipate traffic signals. We learned that **a model is only as good as the situations it was designed for**, and that a surprising result deserves a test rather than an explanation. The full story is on the [Results](Results) page.

### How we learned it

We watched a video tutorial on simulating mixed human and AV traffic in SUMO (below), read SUMO's vehicle-type documentation and the ACC model page, then read the original ACC/CACC research by Milanés and Shladover to understand what the model was built from. The step-length lesson came from running the experiment ourselves and comparing the two runs.

### Resources

- [Vehicle types and car-following models](https://sumo.dlr.de/docs/Definition_of_Vehicles%2C_Vehicle_Types%2C_and_Routes.html#car-following_models): the full list of models and default parameters.
- [ACC model documentation](https://sumo.dlr.de/docs/Car-Following-Models/ACC.html): includes the step-length warning.
- Video: RoadwayVR, [How to Simulate Mixed Autonomous Vehicle Traffic in SUMO (TraCI Tutorial)](https://www.youtube.com/watch?v=i5-swR3TeHM): setting up separate human and AV vehicle types and mixing them.
- V. Milanés and S. E. Shladover, "[Modeling cooperative and autonomous adaptive cruise control dynamic responses using experimental data](https://doi.org/10.1016/j.trc.2014.09.001)," *Transportation Research Part C*, vol. 48, 2014. A free copy is available on [HAL](https://hal.archives-ouvertes.fr/hal-01091160).

---

## 4. Surrogate safety measures

### What we learned

Simulated cars almost never crash, because their models are built to avoid collisions. Real crashes are also too rare to measure in a one-hour simulation. Traffic-safety researchers therefore count **near-misses** instead, using **surrogate safety measures**:

- **Time-to-collision (TTC):** seconds until two vehicles would collide if neither changed speed. Lower is more dangerous.
- **Deceleration rate to avoid a crash (DRAC):** how hard a driver must brake to avoid impact. Higher is more dangerous.
- **Post-encroachment time (PET):** the time between one vehicle leaving a conflict point and the next one arriving. Lower is more dangerous.

The FHWA's Surrogate Safety Assessment Model (SSAM) established a widely used rule: count a **conflict** when TTC is 1.5 seconds or less. SUMO's **SSM device** calculates these measures for every vehicle interaction. We also learned that **zero collisions in a simulation is not evidence of safety**. SUMO's own safety documentation makes the same point: unsafe behavior has to be configured deliberately.

For an insurer, conflict rates are the bridge between simulation and claims: conflicts per million vehicle-miles are a stand-in for how claim frequency might change. Our presentation maps each simulation output to an insurance question.

### How we learned it

We started with a short video explainer on time-to-collision, then read the SSM device documentation and the FHWA SSAM report, and studied how Papadoulis, Quddus, and Imprialou used SSAM conflict counts to estimate the safety impact of AVs on UK motorways. Their study is the model for our planned AV-share experiment.

### Resources

- Video: OpenTrafficCam, [Surrogate Safety Measures: TTC (Time To Collision)](https://www.youtube.com/watch?v=R2sF_RYHhj8): a short animated explanation of TTC.
- [SUMO SSM device](https://sumo.dlr.de/docs/Simulation/Output/SSM_Device.html): which measures it supports and how to enable it.
- [SUMO safety documentation](https://sumo.dlr.de/docs/Simulation/Safety.html): why default SUMO traffic is collision-free.
- D. Gettman, L. Pu, T. Sayed, and S. Shelby, "[Surrogate Safety Assessment Model and Validation: Final Report](https://www.fhwa.dot.gov/publications/research/safety/08051/)," FHWA-HRT-08-051, 2008.
- A. Papadoulis, M. Quddus, and M. Imprialou, "[Evaluating the safety impact of connected and autonomous vehicles on motorways](https://doi.org/10.1016/j.aap.2018.12.019)," *Accident Analysis and Prevention*, vol. 124, 2019. A free copy is in [Loughborough University's repository](https://repository.lboro.ac.uk/articles/journal_contribution/Evaluating_the_safety_impact_of_connected_and_autonomous_vehicles_on_motorways/9457877).

---

## 5. Analyzing results and statistical testing

### What we learned

A simulation produces thousands of numbers. Turning them into a defensible claim took more care than we expected:

- **Group by vehicle type.** `tripinfos.xml` records each trip's type, so human and AV results can be compared directly. Emergency-braking warnings, however, appear only in the console log, so SUMO should always be run with `--log`.
- **Normalize by exposure.** AVs in our runs happened to get slightly shorter routes. Comparing **delay per kilometer** instead of delay per trip removes that unfairness. The same idea applies to safety: conflicts per vehicle-kilometer, not raw totals.
- **Test whether a difference is real.** We used **Welch's t-test**, which compares averages without assuming the two groups vary equally, and the **Mann-Whitney U test**, which compares the groups without assuming normal distributions. That matters because trip times are skewed by a few very long trips. In our December 1 run, only the difference in *time stopped* passed the usual p < 0.05 threshold. The trip-time difference didn't, so we can't yet claim AVs make trips faster.
- **One run is not a result.** Each run uses one random seed. Next semester we will repeat every scenario across many seeds and report confidence intervals.

### How we learned it

We wrote Python tools to read the output files (now in the repository's `tools/` folder and documented in [Architecture and Technical Stack](Architecture-and-Technical-Stack)), and used the SciPy documentation to choose and run the statistical tests. We checked our numbers against SUMO's own summary files.

### Resources

- [SUMO tripinfo output](https://sumo.dlr.de/docs/Simulation/Output/TripInfo.html): what every field in `tripinfos.xml` means.
- [scipy.stats.ttest_ind](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html) (set `equal_var=False` for Welch's test) and [scipy.stats.mannwhitneyu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.mannwhitneyu.html)
- [TraCI](https://sumo.dlr.de/docs/TraCI.html): SUMO's Python interface for reading and controlling a running simulation, which we plan to use next semester.
- Video: RoadwayVR, [SUMO TraCI Quick Start: Python Scripting for Traffic Simulation](https://www.youtube.com/watch?v=bbAWNb1j1w0)

---

## 6. Autonomous vehicles and insurance

### What we learned

Our sponsor's core question is what happens to auto insurance when software, not a person, does the driving. We learned the vocabulary and the evidence base:

- **SAE automation levels.** SAE J3016 defines Levels 0 through 5. The key line falls between Levels 2 and 3. At Level 2 and below the human is driving, even with assistance. From Level 3 up the system is driving while engaged. Our simulated ACC vehicles automate only speed, which makes them **Level 1**.
- **How premiums work.** Expected loss is claim frequency times claim severity, and today both are rated mostly on the driver. A national NHTSA study found a driver-related critical reason in about 94% of crashes, which is why automation could change frequency so much.
- **Early real-world evidence.** A Swiss Re study of 25.3 million driverless Waymo miles found 88% fewer property-damage claims and 92% fewer bodily-injury claims than human drivers. A peer-reviewed study of 56.7 million miles found large reductions in injury crashes. Both cover limited cities and conditions, so they are promising but not yet proof for a whole insurance book.
- **Liability shifts toward the product.** As automation rises, fault moves from drivers toward manufacturers, software makers, and fleet operators. The UK has written this into law. In the US, it is still decided state by state and case by case.
- **New risks offset some of the gains.** Sensors make repairs costlier, a single software flaw can affect a whole fleet at once, and settling fault depends on vehicle data the manufacturer controls.
- **Crash reporting is uneven.** NHTSA's Standing General Order requires reporting of crashes involving Level 2 systems and automated driving systems, but data quality varies between companies.

### How we learned it

We researched these questions together using the sources below, discussed what we found as a team, and summarized it in our final presentation to The Hartford. Our sponsor's own questions shaped what we looked for: what happens if AVs replace human drivers, how AV-only lanes would affect traffic, and who should be insured when an AV crashes.

### Resources

- SAE International, "[J3016: Taxonomy and Definitions for Terms Related to Driving Automation Systems](https://www.sae.org/standards/content/j3016_202104/)," 2021. Free download with an SAE account. Philip Koopman's [J3016 User Guide](https://users.ece.cmu.edu/~koopman/j3016/index.html) is a helpful companion.
- J. M. Anderson et al., "[Autonomous Vehicle Technology: A Guide for Policymakers](https://www.rand.org/pubs/research_reports/RR443-2.html)," RAND, RR-443-2, 2016.
- NHTSA, "[Critical Reasons for Crashes Investigated in the National Motor Vehicle Crash Causation Survey](https://crashstats.nhtsa.dot.gov/Api/Public/ViewPublication/812115)," DOT HS 812 115, 2015.
- Swiss Re and Waymo, [liability-claims study of 25.3 million driverless miles](https://waymo.com/blog/2024/12/new-swiss-re-study-waymo/), December 2024.
- K. D. Kusano et al., "[Comparison of Waymo Rider-Only crash rates by crash type to human benchmarks at 56.7 million miles](https://doi.org/10.1080/15389588.2025.2499887)," *Traffic Injury Prevention*, 2025. A free copy is on [arXiv](https://arxiv.org/abs/2505.01515).
- NHTSA, [Standing General Order on Crash Reporting](https://www.nhtsa.gov/laws-regulations/standing-general-order-crash-reporting) for automated driving systems and Level 2 driver-assistance systems.
- UK [Automated and Electric Vehicles Act 2018](https://www.legislation.gov.uk/ukpga/2018/18) and [Automated Vehicles Act 2024](https://www.legislation.gov.uk/ukpga/2024/10).
- Connecticut Office of Legislative Research, [report 2026-R-0066](https://prdext2.cga.ct.gov/2026/rpt/pdf/2026-R-0066.pdf), comparing state insurance requirements for autonomous vehicles.
- The Hartford, [telematics and risk engineering services](https://www.thehartford.com/loss-control/telematics): useful context for how our sponsor already uses vehicle data.

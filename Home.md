# CSE Senior Design Team 1: AV Traffic Simulation for The Hartford

Welcome to the documentation for CSE Senior Design Team 1 (2026–27). Our team is working with **The Hartford**, the insurance company, to study one question: **when cars start driving themselves, what happens to the risk that auto insurance is built on?**

Auto insurance is priced from historical data about human drivers. Autonomous vehicles (AVs) have not been on the road long enough to produce that kind of history, so an insurer cannot simply look backward to price them. Our sponsor's approach is to **simulate a future that has not happened yet**. We use SUMO (Simulation of Urban Mobility), an open-source traffic simulator, to model real Hartford streets, mix in automated vehicles, and measure how traffic flow and safety indicators change.

![SUMO's view of the simulated downtown Hartford network](images/hartford-network-sumo-gui.png)

*Figure 1. The downtown Hartford road network as it appears in sumo-gui. Bushnell Park is the large green area on the left, and the Connecticut River and the I-91 corridor run along the right edge. Black lines are roads, the black blobs at intersections are junctions (the network has 71 traffic-signal programs), and the thin gray lines are sidewalks and paths. Screenshot by the team.*

## What the project does today

The repository contains one complete, runnable SUMO scenario of downtown Hartford:

- **A road network** built from OpenStreetMap data, covering roughly 2.1 km × 2.0 km of downtown, from Bushnell Park east to the river.
- **One hour of traffic demand**: 1,024 passenger-car trips that start during the first hour of simulated time.
- **Two kinds of driver**: 768 human-driven cars (75%) using SUMO's standard Krauss driving model, and 256 AVs (25%) using SUMO's Adaptive Cruise Control (ACC) model.
- **Outputs** describing every trip (duration, waiting time, delay) and every safety warning the simulator raises, such as emergency braking.

Our first results show AVs completing trips slightly faster and spending less time stopped. However, every emergency-braking event in the simulation came from an AV, and most of these happened near traffic lights. The [Results](Results) page explains why we believe this mainly reflects the limits of SUMO's ACC model rather than a real property of AVs, and what we plan to do about it.

## Why this matters to The Hartford

Our sponsor raised these questions at our first meetings:

1. If 10,000 human-driven cars were replaced by automated cars, what would happen to traffic and crashes?
2. If cities created **AV-only lanes**, how would that affect everyone else on the road?
3. When an AV crashes, **who is insured**: the passenger, the owner, or the company whose software was driving?
4. How would AVs affect The Hartford's existing insurance products, and what new products would be needed?

Simulation cannot answer the legal and business questions directly. It can, however, produce the evidence those decisions depend on: how often vehicles get into dangerous situations, where those situations happen, and how the answers change as the share of AVs grows. SUMO can measure dangerous interactions without real crashes by using **surrogate safety measures** such as time-to-collision. That makes it possible to study traffic mixes that do not exist yet.

## How this wiki is organized

| Page | What you will find there |
|---|---|
| [Getting Started](Getting-Started) | Installing SUMO on macOS or Windows, running the scenario, and fixing common setup errors |
| [Repository Structure](Repository-Structure) | What every file in the repository is for, and which files are generated |
| [Architecture and Technical Stack](Architecture-and-Technical-Stack) | The tools the project is built on, how they connect, the user interface, and a reference for every module and function |
| [Simulation Scenario](Simulation-Scenario) | How the road network, traffic demand, and human and AV driver models are built |
| [Running and Analyzing Simulations](Running-and-Analyzing-Simulations) | Running from the command line, the output files, and how to compare humans and AVs |
| [Results](Results) | What our runs show so far, and how much weight to put on it |
| [Roadmap](Roadmap) | Planned work for next semester, including real Connecticut traffic counts and AV lanes |
| [What We Learned](What-We-Learned) | What we learned about SUMO, driver models, safety measures, statistics and AV insurance, with the tutorials and papers we used |

## Team

Connor · Keaden · Henry · Jo · Nomar

Our team works collaboratively rather than splitting into fixed roles. Every member contributed to both halves of the project:

- **Technical work:** setting up and running SUMO, building the downtown Hartford scenario, configuring the human and AV driver models, and analyzing simulation results.
- **Insurance research:** how autonomous vehicles work today (SAE levels, deployments, safety data), how they change liability and regulation, and how simulation could support The Hartford's pricing and product decisions.

**Sponsor:** The Hartford
**Course:** CSE 4939W, University of Connecticut

## Key terms

- **SUMO**: Simulation of Urban Mobility, an open-source microscopic traffic simulator maintained by the Eclipse Foundation. "Microscopic" means it simulates every vehicle individually.
- **Scenario**: a road network plus the traffic that drives on it, tied together by a configuration file (`.sumocfg`).
- **Car-following model**: the rules a simulated driver uses to choose its speed based on the vehicle ahead. Human drivers and AVs differ mainly in this model.
- **SAE levels**: the industry scale of driving automation, from Level 0 (none) to Level 5 (full). Our ACC vehicles automate speed only, which is closest to **Level 1**.
- **Emergency braking (SUMO warning)**: SUMO reports this when a vehicle has to brake harder than it is comfortable with. It indicates a risky situation, not a crash.

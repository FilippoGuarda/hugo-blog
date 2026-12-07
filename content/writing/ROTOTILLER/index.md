---
title: Coordinating a fleet of robots with ROTOTILLER
date: 2026-12-07T13:55:00+01:00
draft: false
summary: "An overview of ROTOTILLER"
---

![Image Abstract](Image_abstract.png?width=1600 "Image Abstract")

## **DISCLAIMER**

Only for this article I went against my strict no-AI writing policy. I usually write for pleasure, but after more than 8 months of working on this paper, and presenting it at ROSCon Italy, I can't be assed to put even more work in. 
**ROTOTILLER** is the acronym of a paper Gianluca Palli and I just published in the journal *Robotics*: Rolling Optimization of Tasks and Online Trajectories for Integrated Multi-Robot Task Allocation and Fleet Navigation.
 
And yes, I absolutely worked backwards from "rototiller" to get that title, the paper I started from is called Extended Spades, this is the rolling version, get it? IT'S FUNNY. Sue me. From here on, assume that Claude did the writing.


The paper is open access, and this post is only a short overview. For the full details, see [ROTOTILLER on MDPI](https://www.mdpi.com/2218-6581/15/10/189) (DOI: 10.3390/robotics15100189).

![robot fleet](dynamic_scenario_simulation.png?width=1200 "A fleet of robots in a logistics environment")

## The problem

Consider a warehouse or a hospital where several robots transport goods. New jobs arrive continuously: pick up an item at one location, deliver it to another.

Two questions need to be answered, and they are closely connected:

- **Which robot takes which job?** This is *task allocation*.
- **How does each robot reach its destination without colliding with the others?** This is *fleet navigation*.

These two problems are often solved separately: first the jobs are assigned, then the routes are planned. However, the best assignment depends on how long each trip will actually take, which depends on the route, which in turn depends on what the other robots are doing.

On top of that, the environment keeps changing. New tasks arrive, obstacles appear in corridors, robots get delayed. Any plan computed in advance quickly becomes outdated, and a new one has to be produced quickly.

## My approach

I built on an earlier framework, extended-SPADES, which already coupled task assignment and motion planning. ROTOTILLER adds two main components.

![Rototiller system](ROTOTILLER_SYSTEM.png "The rototiller system overview")

**1. Rolling optimization.** Instead of computing a complete plan once and executing it unchanged, the system considers a limited time window ahead and continuously re-optimizes the trajectories of the *whole fleet* as conditions change. I called this component *rolling-CHOMP*, after CHOMP, an established method that iteratively refines a rough path into a smooth, collision-free trajectory.

**2. Fast cost estimates.** To decide which robot should take which job, the system needs an estimate of the travel distance between every robot and every station. Running a full motion planner for each possible pairing is too slow. Instead, I reduce the map to a skeleton of the free space (essentially the centerlines of corridors and rooms) and compute distances on that graph. These estimates are approximate but accurate enough to compare assignment options, while the more expensive trajectory optimization is reserved for the paths the robots actually follow.

![graph generation](Graph_and_detection.png?width=1200 "Multiple robots share detections across the map, so that the generated graph is omogeneous amongst them")

## Results

I evaluated the system in simulation. The main results are:

- **Faster distance estimates.** On a hospital-like benchmark, the average path computation time dropped from about 298 ms to about 2 ms per query, roughly **143 times faster**. The trade-off is that the estimated paths are about 21% longer than the exact ones, which is acceptable when they are used only to compare options.
- **Shorter task completion times.** In Gazebo simulations with fleets of up to six robots, rolling re-optimization reduced the average task completion time by about **34%** for six-robot fleets, compared to planning all trajectories in a single batch.
- **Safe operation.** The robots maintained a safe distance from each other throughout.



![collision avoidance](Collision_Avoidance.png "Robots planning in advance in order to avoid each other, left robot trajectory in blue, right robot trajectory in red")
![lane keeping](Lanes.png "We can see a lane-keeping behavior from robots moving in the same direction")

## Why it matters

Any setting where multiple robots share the same space, such as warehouses, hospitals and factories, faces this problem. As fleets grow, the ability to replan quickly and efficiently when conditions change becomes essential for reliable operation outside controlled demonstrations.

The code is open source and built on ROS 2, so anyone working with mobile robots can try it directly.

> This post is a simplified overview. The full method, the mathematical formulation and the complete experimental results are in the paper. Questions and feedback are welcome by email.

## Read the paper

The full article is available here: [ROTOTILLER: Rolling Optimization of Tasks and Online Trajectories for Integrated Multi-Robot Task Allocation and Fleet Navigation](https://www.mdpi.com/2218-6581/15/10/189).


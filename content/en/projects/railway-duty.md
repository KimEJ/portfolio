---
kind: "personal"
tier: "featured"
order: 11
title: "Railway Duty"
summary: "A freight train simulator set in Kansai, Japan, from coupling wagons to handing over the load"
period: {"start": "2026-12"}
role: "Game design and simulation development"
stack: ["Unreal Engine 5.9", "C++"]
platforms: ["desktop"]
cover: "/projects/railway-duty/01-Kyoto-Freight.jpg"
images: [{"src": "/projects/railway-duty/01-Kyoto-Freight.jpg", "alt": "Starting a shift at Kyoto Freight"}, {"src": "/projects/railway-duty/02-Driving-Desk.jpg", "alt": "EF510 controls and brake levers"}, {"src": "/projects/railway-duty/04-Osaka.jpg", "alt": "Driving through Osaka"}]
links: [{"label": "Download beta · Windows / macOS", "url": "https://kimuj5090.itch.io/rail-duty"}, {"label": "Gameplay video", "url": "https://www.youtube.com/watch?v=45W72IYLtHU"}]
metrics: [{"value": "7 terminals", "label": "Reachable by EF510 in the beta"}, {"value": "42 routes", "label": "Counting each direction separately"}, {"value": "9 lessons", "label": "From shunting to cargo handling"}]
code: "EJ106"
status: {"label": "Public beta", "tone": "go"}
---

## A shift from Kyoto Freight

Take a job bound for Suita, reverse the EF510 to couple the wagons and radio for a departure route. When the signal clears, join the passenger trains on the main line. Hand over the load at Suita, collect your pay and pick up the next job there.

## How the load changes the drive

I modeled coupling impact, longitudinal forces from acceleration and braking, and lateral forces on curves separately. Each cargo type has its own tolerances. With a fragile load, easing into the brakes early pays off. One training exercise asks you to reach 15 km/h and stop with no more than 0.10% damage.

## Public beta and development build

The screenshots show the quarter-scale Kansai network in public beta 0.2.0. Development build 0.4.0 expands the network to 16 freight terminals and adds salaries and promotions. A wave livery sold in Tsuruga gives you a reason to take a job there. Each locomotive keeps its own paint scheme and cab decorations.

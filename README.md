# Drone Survey Path Planner

> **Status: Concept.** This project is listed as a concept on [charlenecordero.com/portfolio](https://charlenecordero.com/portfolio). It has not been built or deployed yet. This repository currently holds the project plan and documentation only, with no application code.

## Overview

Drone Survey Path Planner lets a user draw a mangrove, farm, or trail area on a map and simulates battery-smart mapping paths for a survey drone.

Surveying natural areas with a drone needs efficient flight paths that respect battery limits. The planner is meant to simulate those paths before any real flight.

- **Category:** Robotics & IoT
- **Portfolio status:** Concept
- **Live demo:** None yet

## Planned features

- Draw a mangrove, farm, or trail area on a map
- Generate mapping paths that cover the area
- Simulate battery use and battery-smart path choices

## Planned architecture

```mermaid
flowchart LR
  A[Draw survey area] --> B[Path planning]
  B --> C[Battery-smart simulated flight path]
```

## Planned tech stack

- Drones
- Path planning
- Survey

These are planning choices taken from the portfolio tags and may change during the build.

## Setup and run

There is nothing to install or run yet, because no code has been written. Setup steps will be added here when the first prototype lands.

## Usage

Not available yet. The intended flow is: Draw survey area → Path planning → Battery-smart simulated flight path.

## Project structure

```
drone-survey-path-planner/
└── README.md    project plan (concept stage)
```

## Roadmap

1. Build area drawing on a map
2. Generate coverage paths
3. Add a battery model and compare path options
4. Visualize the simulated flight
5. Publish a demo

## License

No license file is included yet. Until one is added, all rights are reserved by the author. Ask before reusing the code or content.

## Author

Charlene Cordero — [charlenecordero.com](https://charlenecordero.com) · [Portfolio](https://charlenecordero.com/portfolio) · GitHub [@chainnes](https://github.com/chainnes)

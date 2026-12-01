# Virtual Drone Lab 3D

An interactive browser-based 3D drone flight simulator built with **HTML, CSS, JavaScript, and Three.js**.

Explore drone flight concepts in a visual training environment with manual controls, flight modes, waypoint planning, autopilot missions, live telemetry, environmental conditions, and simulated system faults.

## Features

- **3D flight environment** with procedural terrain, urban buildings, trees, water, and a landing pad.
- **Quadcopter model** with animated propellers and navigation lights.
- **Flight modes:** Angle, Acro, and GPS Loiter.
- **Camera modes:** Chase, FPV, and Line of Sight.
- **Time-of-day settings:** Golden Hour, Midday, and Night Flight.
- **Manual flight controls** using the keyboard or a compatible gamepad.
- **Waypoint planning:** click the 3D terrain or minimap to add up to 12 waypoints, then run an automated route.
- **Flight telemetry:** altitude, speed, vertical speed, GPS position, heading/attitude, battery voltage, current, estimated remaining time, and motor output.
- **Environmental simulation:** adjustable wind speed and direction.
- **Training scenarios:** simulated motor failure, GPS loss, and compass interference.
- **Return-to-home and landing assistance.**

## Technology

- HTML5 — page structure
- CSS3 — responsive control panels and HUD styling
- JavaScript — simulation logic, input handling, and telemetry
- [Three.js](https://threejs.org/) — 3D rendering with WebGL

Three.js is loaded from a CDN in `index.html`. An internet connection is required when opening the simulator.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern desktop browser such as Chrome or Edge.
3. Allow the Three.js CDN script to load.
4. Use the quick-start overlay or the controls below to begin.

No package manager, build command, or local server is required for the basic static version.

## Controls

| Key | Action |
| --- | --- |
| `T` | Take off |
| `L` | Land |
| `H` | Return home |
| `M` | Run waypoint mission |
| `W` / `S` | Pitch forward / backward |
| `A` / `D` | Roll left / right |
| `Q` / `E` | Yaw left / right |
| `↑` / `↓` | Climb / descend |
| `1` / `2` / `3` | Angle / Acro / GPS Loiter |
| `C` | Cycle camera view |
| `P` | Toggle down camera |
| `G` | Toggle gimbal stabilization |
| `R` | Reset simulator |
| `I` | Toggle help overlay |
| `N` | Toggle sound |

**Waypoint planning:** click the terrain in the 3D view or click the minimap to add waypoints. Set waypoint altitude and route speed in the control panel, then select **Run Mission**.

## Publish with GitHub Pages

1. Open the repository's **Settings** tab.
2. Select **Pages** from the sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then save.
5. GitHub Pages will provide a public website URL after deployment completes.

## Safety and scope

This is an educational visual simulation. It does **not** connect to, pilot, or send commands to a physical drone. Flight behavior and fault scenarios are simplified models for learning and demonstration, not validated flight-control software.

## Project structure

```
virtual-drone-lab-3d/
├── index.html
├── README.md
└── .gitignore
```

## License

No license is currently specified. Unless a license is added, the repository's source code is not automatically granted an open-source reuse license.

# Jackal Navigation with LiDAR and a Pan & Tilt Oak-D Camera

**Enhanced 3D mapping and autonomous navigation in ROS: a Clearpath Jackal with a 2D LiDAR, plus an Oak-D depth camera mounted on a WidowX XM430 pan & tilt turret that keeps its field of view on a target.**

![ROS Noetic](https://img.shields.io/badge/ROS-Noetic-22314E?logo=ros)
![Gazebo](https://img.shields.io/badge/Simulator-Gazebo-FF6F00)
![C++ / Python](https://img.shields.io/badge/Code-C%2B%2B%20%2F%20Python-00599C)
![Status](https://img.shields.io/badge/Status-Academic%20project%20(archived)-lightgrey)

> Final project for *Mobile and Articulated Robots* (ESPOL, Group 10, term 2023-2024 PAO 1).
> The full write-up is in [`Report.pdf`](Report.pdf). Spanish version of this README: [`README.es.md`](README.es.md).

---

## Overview

A 2D LiDAR gives a mobile robot a reliable floor-plane map, but it cannot see anything above or below its scan plane. A fixed depth camera sees in 3D but only along one heading. This project combines both:

| Sensor | Role | Output |
|---|---|---|
| 2D LiDAR (Jackal `front_laser`) | Localization and 2D mapping with `gmapping` | 2D occupancy grid used for navigation |
| Oak-D depth camera | 3D perception of obstacles, including their height | Point cloud fed to `octomap_server` |
| WidowX XM430 pan & tilt | Re-orients the camera toward a point of interest | 2-DoF joint commands from a tracking node |

The pan & tilt turret removes the "one fixed heading" limit of the camera: a tracking node computes the pan and tilt corrections that keep a chosen TF frame (or an arbitrary world coordinate) centered in the camera view while the robot moves.

The target application is **safer infrastructure inspection** (bridges, tunnels, pipelines, power lines): detect anomalies, build a 3D model of the structure and give the robot enough awareness to route around obstacles. Development was done **in simulation** (Gazebo), which allows fast, risk-free iteration before touching hardware.

## What the project demonstrates

- **2D mapping with LiDAR**: `gmapping` builds an occupancy grid while the Jackal drives (report, Fig. 15).
- **3D occupancy mapping**: depth data from the Oak-D (Gazebo depth plugin, topic `/camera1/depth/points`) plus odometry/SLAM pose are integrated by OctoMap at 5 cm resolution with a 5 m integration range (report, Fig. 16).
- **Obstacle detection and re-routing**: obstacles seen by the camera appear in RViz in real time and the robot plans an alternative path to its goal (report, Fig. 17).
- **Camera tracking with the pan & tilt**: closed-loop control that keeps a TF frame or world coordinate centered in the camera view, with handling of the ±π joint wrap-around.
- **A ROS service API** to move the turret in simulation and on the real WidowX XM430 (see below).

## System architecture

```mermaid
flowchart LR
    subgraph Jackal["Jackal (Gazebo)"]
        L[2D LiDAR<br/>front_laser]
        O[Odometry]
    end
    subgraph Turret["WidowX XM430 pan & tilt"]
        C[Oak-D camera<br/>depth / point cloud]
        J[Pan + tilt joints]
    end

    L --> G[gmapping] --> M[/2D map/]
    O --> G
    C -->|/camera1/depth/points| OM[octomap_server] --> M3[/3D occupancy map/]
    O --> OM
    M --> NAV[Navigation and<br/>obstacle avoidance]
    M3 --> NAV

    TF[(TF tree)] --> T[coord_tracker<br/>track_frame / track_coord]
    T -->|move_robot / move_pos_group| PT[pan_tilt node]
    PT --> J
```

## Repository layout

```
.
├── Report.pdf                 # Full project report (theory, method, results)
└── src/
    └── pckg/                  # The ROS package written for this project
        ├── src/
        │   ├── pan_tilt.cpp         # Turret motion services (simulation and real robot)
        │   ├── coord_tracker.cpp    # Closed-loop camera tracking of a frame or coordinate
        │   └── simple_interface.py  # Tkinter sliders to move pan/tilt by hand
        ├── srv/                     # Service definitions
        ├── launch/                  # pantilt.launch (full demo), turret Gazebo/control launches
        ├── urdf/ meshes/            # Turret + Oak-D model (xacro/URDF, STL)
        └── images/                  # Figures used by the package README
```

> `build/`, `devel/` and `logs/` in this repository are catkin build artifacts from the author's machine. They are not needed to use the project and are listed in `.gitignore` going forward.

The Jackal packages, Interbotix turret packages, `gmapping` and `octomap_server` are **external dependencies** and are not vendored here.

## Requirements

- Ubuntu 20.04 with **ROS Noetic** and Gazebo
- `catkin_tools` (`catkin build`)
- [Interbotix X-Series turrets](https://github.com/Interbotix/interbotix_ros_turrets) (`interbotix_xs_msgs`, `interbotix_xsturret_*`) and the DynamixelSDK
- Clearpath Jackal simulation: `jackal_gazebo`, `jackal_navigation`
- `gmapping`, `octomap_server`, `rviz`
- Python 3 with `tkinter` (only for `simple_interface.py`)

## Quick start (simulation)

1. Create a catkin workspace and clone this repository's `src/pckg` next to the dependencies above (the original layout is sketched in [`src/pckg/images/diagram_project.png`](src/pckg/images/diagram_project.png)).
2. Build and source it:

   ```bash
   cd ~/catkin_ws
   catkin build
   source devel/setup.bash
   ```

3. Launch the full demo (Jackal + turret + tracker + gmapping + OctoMap + RViz):

   ```bash
   roslaunch pckg pantilt.launch
   ```

   `pantilt.launch` spawns the Jackal with the `front_laser` configuration, starts the turret in Gazebo, runs the `pan_tilt` and `coord_tracker` nodes, the slider GUI, `gmapping_demo.launch` and an `octomap_server` subscribed to `/camera1/depth/points`.

To drive only the turret (simulation or real hardware), follow the step-by-step instructions in [`src/pckg/README.md`](src/pckg/README.md). For the real robot, set the ROS parameter `/is_real` to `true` so the tracker sends commands through the real-robot services.

## Pan & tilt service API

The package is service-driven. Run `rosservice list` to confirm names in your namespace.

| Service | Type | Purpose |
|---|---|---|
| `move_robot` | `move_pos_simu` (`pos[]`) | Move pan/tilt to an absolute position in simulation |
| `move_rand_robot` | `move_pos_simu_rand` | Move to a random position in simulation |
| `move_pos_group` | `move_pos_group` (`pos[]`) | Move both joints at once on the real turret |
| `move_pos_single` | `move_pos_single` (`name_motor`, `pos`) | Move one named joint on the real turret |
| `move_pos_traj` | `move_pos_traj` (`pos[]`, `vel`) | Trajectory move on the real turret |
| `track_frame` | `track_frame` (`frame`) | Keep a TF frame centered in the camera view |
| `track_coord` | `track_coord` (`pos[3]`) | Keep a world `(x, y, z)` coordinate centered |
| `stop` | `std_srvs/Empty` | Stop the active tracking loop |

Example:

```bash
rosservice call /track_coord "pos: [2.0, 1.0, 0.5]"
rosservice call /stop
```

## How the tracking works

For a target expressed in the camera frame `{C}` as `(x, y, z)`, the tracker looks up the transform from the TF tree and computes the incremental joint corrections

```
Δpan  =  atan2(y, d)
Δtilt = -atan2(z, d)
```

where `d` is a distance to the target. A correction is applied only when the target is outside a tolerance band (`0.015` in code) and the loop ends when the target is centered and no longer moving. Pan targets beyond the joint limit (±3.1388 rad) are wrapped to the opposite side. The derivation (homogeneous transforms between `{O}`, `{R}` and `{C}`) is in section 5.2.9 of the report.

## Results and conclusions

### What worked

- **The sensor split is effective.** The LiDAR supplies a consistent 2D map that is enough for localization and path planning, while the Oak-D adds the vertical dimension the LiDAR is blind to. Using both is what allowed the robot to see and avoid obstacles that sit outside the scan plane.
- **A 2-DoF turret is a cheap way to widen a camera's coverage.** Pointing the camera instead of rotating the whole robot lets the Jackal keep its heading while the 3D map grows in the direction of interest.
- **Probabilistic voxel maps are a good fit for dynamic scenes.** OctoMap's occupancy probabilities let the map update as obstacles appear or move, which suits the obstacle re-routing shown in the demo.
- **A service-based API decouples control from perception.** The same tracker works in simulation and on the real turret by switching one parameter, and any other node can point the camera with a single service call.

### Limitations (read before reusing the code)

- **Simulation-first validation.** The report presents the system as a simulated platform and its mapping and navigation results come from Gazebo/RViz. The code includes a real-hardware path for the turret, but no results from a physical Jackal + turret system are reported.
- **No quantitative evaluation.** Results are qualitative (map screenshots and RViz views). There is no map-accuracy error, obstacle-detection rate, tracking error or latency measurement.
- **Tracking controller is hand-tuned and simple.** Tolerances, joint limits and image-center constants are hard-coded, there is no filtering of the target estimate, and the loop is a proportional-style correction without a stability analysis.
- **Kinematic model assumes no wheel slip.** The Jackal's differential-drive equations in the report are valid only without longitudinal slip; on low-traction surfaces the parameters `r` and `c` would need to be identified experimentally.
- **Frame bookkeeping in the tracker deserves a second look.** The distance `d` used in the angle computation combines the camera's pose in `world` with a target position expressed in the camera frame; computing it purely in the camera frame is the cleaner formulation.

### Where to take it next

1. Repeat the experiments on the physical Jackal and Oak-D, and report quantitative metrics: map error against a ground truth, detection and avoidance success rate, tracking error and settling time.
2. Fuse LiDAR and depth data in a single estimator (the report's literature review points to Kalman-filter-based sensor fusion) instead of running 2D and 3D mapping side by side.
3. Replace the ad-hoc tracking loop with a controller that has explicit gains, rate limits and a smoothed target estimate.
4. Plan in 3D using the OctoMap directly, rather than using it only for visualization and obstacle awareness.
5. Close the inspection loop: add a vision module that flags anomalies (cracks, corrosion) and stores them as annotations in the 3D map.

### Recommendations from the report

- Understand the robot's kinematic constraints (wheelbase, wheel radius, wheel positions) before designing motion control.
- Plan for wheel slip on low-traction surfaces and compensate using sensor feedback.
- Generate smooth trajectories to avoid abrupt velocity or heading changes.

## Authors

Group 10 — Martín Sebastián Aguilar Zambrano, André Alberto Aguirre Apolo, Sebastián Alejandro Hidalgo Sánchez and Milton Josué Sánchez Veliz.

## References and credits

Related repository cited in the report's annexes: [Martinelli219/proyectoROS](https://github.com/Martinelli219/proyectoROS). Selected sources (full list in [`Report.pdf`](Report.pdf)):

- F. Endres et al., "3D Mapping with an RGB-D Camera," IEEE Transactions on Robotics, 2014.
- D. Hutabarat et al., "Lidar-based Obstacle Avoidance for the Autonomous Mobile Robot," ICTS, 2019.
- [Clearpath Jackal](http://wiki.ros.org/Robots/Jackal) · [WidowX X-Series Robot Turret](https://www.trossenrobotics.com/widowx-x-series-robot-turret.aspx) · [Luxonis OAK-D](https://docs.luxonis.com/projects/hardware/en/latest/pages/BW1098OAK/) · [OctoMap](https://octomap.github.io/)

## License

Released under the [MIT License](LICENSE). The `xsturret_*.launch` files in `src/pckg/launch/` are adapted from the Interbotix turret packages and remain under their upstream license; external dependencies keep their own licenses.

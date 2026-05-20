# Path Planning Assessment — Autonomous Driving Stack

**Micropolis AI — Senior Path Planning Engineer Assessment**
**Submitted:** May 2026
**Author:** Abdelrahman Eldesouky

---

## Table of Contents

- [Overview](#overview)
- [Demo Videos](#demo-videos)
- [Per-Task Documentation](#per-task-documentation)
- [Repository Layout](#repository-layout)
- [System Requirements](#system-requirements)
- [Installation](#installation)
- [Provided Resources](#provided-resources)
- [Running the Full Stack](#running-the-full-stack)
- [Manual Startup](#manual-startup-recommended-for-demos)
- [RViz2 Demo Workflow](#rviz2-demo-workflow)
- [Topic Architecture](#topic-architecture)
- [Custom Messages](#custom-messages-planning_msgs)
- [HD Map Summary](#hd-map-summary-town01)
- [Key Parameters](#key-parameters)
- [Assessment Notes](#assessment-notes--micropolis-ai-may-2026)

---

## Overview

This repository contains a complete six-task autonomous driving planning stack built in **Modern C++17** and **ROS 2 Humble**, running inside the **CARLA 0.9.16** simulator on **Town01**.

The stack covers every layer of the classical planning hierarchy — from HD map generation through mission planning, behavior arbitration, local trajectory generation, velocity profiling, and closed-loop vehicle control — wired together as a single launchable ROS 2 system.

```
CARLA Simulator (Town01)
        │
        ▼
┌───────────────────────────────────────────────────────────────────┐
│                         Planning Stack                            │
│                                                                   │
│  Task 1        Task 2         Task 3          Task 4              │
│  HD Map   ──▶  Mission   ──▶  Behavior   ──▶  Local              │
│  (JSON)        Planner        Planner          Planner            │
│                (A*)           (BT.CPP)         (Hybrid A*)        │
│                                   │                │              │
│                              Task 5          Task 6               │
│                              Velocity   ──▶  Controller           │
│                              Profiler        (Pure Pursuit)       │
└───────────────────────────────────────────────────────────────────┘
        │
        ▼
 /carla/ego_vehicle/vehicle_control_cmd
```

---

## Demo Videos

All demo videos are located in the `media/` directory at the workspace root.

### Route Planning

- [Route planning](media/Route%20planning.mp4) — End-to-end route planning from RViz2 goal pose to vehicle following the global route.

### Behavior Transitions

- [Behavior Follow leading vehicle](media/Behavior%20Follow%20leading%20vechile.mp4) — Ego vehicle detects a moving leading vehicle and switches to follow mode.
- [Behavior Avoid Obstacle](media/Behavior%20Avoid%20Obstacle.mp4) — Ego vehicle detects a static obstacle and executes an avoidance maneuver.
- [Behavior Wait Behind](media/Behavior%20Wait%20Behinde.mp4) — Ego vehicle waits behind a static obstacle when avoidance is not possible.
- [Behavior Red Traffic then Green](media/Behavior%20Red%20Traffic%20then%20Green.mp4) — Vehicle stops at red light then proceeds when light turns green.
- [Behavior Yellow Traffic then Red](media/Behavior%20Yollow%20Traffic%20then%20Red.mp4) — Vehicle decelerates at yellow then stops at red.

### Intersection Handling

- [Intersection handling from green to red](media/Intersection%20handling%20from%20green%20to%20red.mp4) — Full intersection crossing interrupted by red light.
- [Intersection handling from red to green](media/Intersection%20handling%20from%20red%20to%20green.mp4) — Vehicle held at red, releases and drives through on green.

### Obstacle Handling

- [Obstacle Avoidance](media/Obstacle%20Avoidance.mp4) — Hybrid A* avoidance maneuver around a parked vehicle, returning to route.

### Smooth Trajectory Tracking

- [Smooth trajectory tracking](media/Smooth%20trajectory%20tracking.mp4) — Cubic spline smoothed trajectory tracked by Pure Pursuit controller.

---

## Per-Task Documentation

Each task package contains its own detailed README covering algorithm design, ROS interfaces, parameter reference, and per-package build and run instructions.

- [Task 1 — HD Map Generation](src/task1_hd_map/readme.md)
- [Task 2 — Mission Planner](src/task2_mission_planner/readme.md)
- [Task 3 — Behavior Planner](src/task3_behavior_planner/readme.md)
- [Task 4 — Local Planner](src/task4_local_planner/readme.md)
- [Task 5 — Velocity Profiler](src/task5_velocity_profiler/readme.md)
- [Task 6 — Controller](src/task6_controller/readme.md)

---

## Repository Layout

```
path_planning_assessment/           ← colcon workspace root
├── SOLUTION_README.md              ← this file
├── media/                          ← demo videos
│   ├── Behavior Avoid Obstacle.mp4
│   ├── Behavior Follow leading vechile.mp4
│   ├── Behavior Red Traffic then Green.mp4
│   ├── Behavior Wait Behinde.mp4
│   ├── Behavior Yollow Traffic then Red.mp4
│   ├── Intersection handling from green to red.mp4
│   ├── Intersection handling from red to green.mp4
│   ├── Obstacle Avoidance.mp4
│   ├── Route planning.mp4
│   └── Smooth trajectory tracking.mp4
├── src/
│   ├── ros-bridge/                 ← CARLA ROS 2 bridge (submodule)
│   ├── planning_msgs/              ← custom ROS 2 message definitions
│   ├── planning_stack_bringup/     ← master launch file + RViz2 config
│   ├── task1_hd_map/
│   ├── task2_mission_planner/
│   ├── task3_behavior_planner/
│   ├── task4_local_planner/
│   ├── task5_velocity_profiler/
│   └── task6_controller/
└── data/
    └── CarlaMicropolis/            ← CARLA 0.9.16 simulator binary
```

---

## System Requirements

| Component    | Version          |
| ------------ | ---------------- |
| OS           | Ubuntu 22.04 LTS |
| ROS 2        | Humble Hawksbill |
| CARLA        | 0.9.16           |
| Python       | 3.10+            |
| C++ standard | C++17            |
| Build tool   | colcon           |

---

## Installation

### Install ROS 2 system dependencies

```bash
sudo apt install -y \
  ros-humble-derived-object-msgs \
  ros-humble-behaviortree-cpp \
  ros-humble-tf2-ros \
  ros-humble-tf2-geometry-msgs \
  ros-humble-nav-msgs \
  ros-humble-visualization-msgs \
  ros-humble-ament-cmake \
  ros-humble-ament-cmake-gtest \
  python3-colcon-common-extensions \
  python3-rosdep
```

### Install Python dependencies (Task 1 map generator)

```bash
pip3 install numpy scipy open3d
```

### Build the CARLA ROS bridge

```bash
cd <WORKSPACE_ROOT>/src/ros-bridge
./install_dependencies.sh
```

### Build the full workspace

```bash
cd <WORKSPACE_ROOT>
colcon build --cmake-args -DCMAKE_POLICY_VERSION_MINIMUM=3.5
source install/setup.bash
```

---

## Provided Resources

* [CARLA 0.9.16 Simulator](https://micropolis626-my.sharepoint.com/:u:/g/personal/ahmed_ashraf_micropolis_ai/IQCRABF9CEDqQ4ipYso-_qp-ASUmk_dEkhb1icquzEhoKwI?e=ilJG2s)
* [Town01 PCD map file](https://micropolis626-my.sharepoint.com/:u:/g/personal/ahmed_ashraf_micropolis_ai/IQAfF9unoSNfS5BCC_XcdUQdAZYYPbQlQxi606VC6U7KSEA?e=dlFXtF)

Place the CARLA simulator at `data/CarlaMicropolis/` and the PCD file at `src/task1_hd_map/data/Town01.pcd`.

---

## Running the Full Stack

### One-command launch

```bash
ros2 launch planning_stack_bringup planning_stack.launch.py \
  carla_root:=<WORKSPACE_ROOT>/data/CarlaMicropolis
```

This sequentially starts:

1. CARLA simulator
2. CARLA ROS bridge + ego vehicle (after 15 s)
3. All six planning nodes + RViz2 (after 20 s)

---

## Manual Startup (Recommended for Demos)

Running in separate terminals gives cleaner logs and makes it easier to restart individual nodes.

**Terminal 1 — CARLA simulator:**

```bash
cd <WORKSPACE_ROOT>/data/CarlaMicropolis
./CarlaUE4.sh
```

Wait until the CARLA window is fully loaded (~10–30 s depending on hardware).

**Terminal 2 — CARLA ROS bridge:**

```bash
source /opt/ros/humble/setup.bash
source <WORKSPACE_ROOT>/install/setup.bash
ros2 launch carla_ros_bridge carla_ros_bridge_with_example_ego_vehicle.launch.py
```

Wait until you see `[carla_ros_bridge]: Connected to CARLA` in the terminal output.

**Terminal 3 — HD map visualizer:**

```bash
source <WORKSPACE_ROOT>/install/setup.bash
ros2 launch task1_hd_map hd_map_visualizer.launch.py
```

**Terminal 4 — Mission planner:**

```bash
source <WORKSPACE_ROOT>/install/setup.bash
ros2 launch task2_mission_planner mission_planner.launch.py
```

**Terminal 5 — Behavior planner:**

```bash
source <WORKSPACE_ROOT>/install/setup.bash
ros2 launch task3_behavior_planner behavior_planner.launch.py
```

**Terminal 6 — Local planner:**

```bash
source <WORKSPACE_ROOT>/install/setup.bash
ros2 launch task4_local_planner local_planner.launch.py
```

**Terminal 7 — Velocity profiler:**

```bash
source <WORKSPACE_ROOT>/install/setup.bash
ros2 launch task5_velocity_profiler velocity_profiler.launch.py
```

**Terminal 8 — Controller:**

```bash
source <WORKSPACE_ROOT>/install/setup.bash
ros2 launch task6_controller controller.launch.py
```

**Terminal 9 — RViz2:**

```bash
source <WORKSPACE_ROOT>/install/setup.bash
rviz2 -d <WORKSPACE_ROOT>/src/planning_stack_bringup/rviz/planning_stack.rviz
```

---

## RViz2 Demo Workflow

Once all nodes are running and RViz2 is open:

1. Confirm the fixed frame is set to `map`.
2. Confirm the HD map markers are visible (blue lane centerlines, junction spheres).
3. In the RViz2 toolbar, select the **2D Goal Pose** tool.
4. Click and drag on the map to set a goal position and heading.
5. Watch the route appear as a white path in RViz2.
6. The vehicle begins moving toward the goal automatically.

### Topics to add in RViz2

| Display                  | Topic                                | Type        |
| ------------------------ | ------------------------------------ | ----------- |
| Lane centerlines         | `/hd_map/centerlines`              | MarkerArray |
| Lane boundaries          | `/hd_map/boundaries`               | MarkerArray |
| Junctions                | `/hd_map/junctions`                | MarkerArray |
| Global route             | `/mission_planner/route_display`   | Path        |
| Local trajectory         | `/local_planner/debug/trajectory`  | Path        |
| Velocity profile markers | `/velocity_profiler/debug/markers` | MarkerArray |
| Ego vehicle odometry     | `/carla/ego_vehicle/odometry`      | Odometry    |

---

## Topic Architecture

```
CARLA bridge
  │
  ├──▶ /carla/ego_vehicle/odometry         (nav_msgs/Odometry)
  ├──▶ /carla/objects                      (derived_object_msgs/ObjectArray)
  ├──▶ /carla/traffic_lights/status        (carla_msgs/CarlaTrafficLightStatusList)
  └──▶ /carla/traffic_lights/info          (carla_msgs/CarlaTrafficLightInfoList)

RViz2
  └──▶ /goal_pose                          (geometry_msgs/PoseStamped)

Task 2 — Mission Planner
  ├── sub: /carla/ego_vehicle/odometry
  ├── sub: /goal_pose
  ├── pub: /mission_planner/route          (planning_msgs/Route)  [transient_local]
  └── pub: /mission_planner/route_display  (nav_msgs/Path)        [transient_local]

Task 3 — Behavior Planner
  ├── sub: /mission_planner/route          [transient_local]
  ├── sub: /carla/ego_vehicle/odometry
  ├── sub: /carla/objects
  ├── sub: /carla/traffic_lights/status
  ├── sub: /carla/traffic_lights/info      [transient_local]
  └── pub: /behavior_planner/behavior_command  (planning_msgs/BehaviorCommand)

Task 4 — Local Planner
  ├── sub: /mission_planner/route          [transient_local]
  ├── sub: /carla/ego_vehicle/odometry
  ├── sub: /carla/objects
  ├── sub: /behavior_planner/behavior_command
  ├── pub: /local_planner/trajectory       (planning_msgs/Trajectory)
  └── pub: /local_planner/debug/trajectory (nav_msgs/Path)

Task 5 — Velocity Profiler
  ├── sub: /local_planner/trajectory
  ├── sub: /carla/ego_vehicle/odometry
  ├── pub: /velocity_profiler/trajectory         (planning_msgs/Trajectory)
  ├── pub: /velocity_profiler/debug/speed_profile (std_msgs/Float32MultiArray)
  └── pub: /velocity_profiler/debug/markers       (visualization_msgs/MarkerArray)

Task 6 — Controller
  ├── sub: /velocity_profiler/trajectory
  ├── sub: /carla/ego_vehicle/odometry
  └── pub: /carla/ego_vehicle/vehicle_control_cmd (carla_msgs/CarlaEgoVehicleControl)
```

---

## Custom Messages (`planning_msgs`)

| Message                           | Used by          | Description                                                                             |
| --------------------------------- | ---------------- | --------------------------------------------------------------------------------------- |
| `planning_msgs/Route`           | Task 2 → 3, 4   | Ordered route waypoints with heading, curvature, and road-width metadata                |
| `planning_msgs/RouteWaypoint`   | Route            | Single waypoint with position, heading, curvature, road/lane half-widths, junction flag |
| `planning_msgs/BehaviorCommand` | Task 3 → 4      | Selected behavior mode, target speed, safe distance, reason string                      |
| `planning_msgs/Trajectory`      | Task 4 → 5 → 6 | Ordered trajectory points with geometry, speed cap, and stop metadata                   |
| `planning_msgs/TrajectoryPoint` | Trajectory       | Single point: pose, max velocity, profiled velocity, acceleration, timing, stop flag    |

---

## HD Map Summary (Town01)

| Item             | Value |
| ---------------- | ----: |
| Lanelets         |   124 |
| Junctions        |    12 |
| Waypoint spacing | 1.0 m |

---

## Key Parameters

| Package | Parameter | Default | Description |
| ------- | --------- | ------- | ----------- |
| Task 3 | `normal_speed` | 8.0 m/s | Lane following speed |
| Task 3 | `junction_detection_distance` | 12.0 m | TL detection range |
| Task 3 | `minimum_avoidance_distance` | 3.0 m | Minimum runway for avoidance |
| Task 4 | `hybrid_astar.max_iterations` | 15000 | A* search depth |
| Task 4 | `hybrid_astar.heading_bins` | 72 | Heading discretization |
| Task 4 | `obstacle_detection.lookahead` | 30.0 m | Obstacle detection range |
| Task 5 | `cruise_speed` | 8.33 m/s | Nominal cruise speed |
| Task 5 | `a_max` | 2.0 m/s² | Maximum acceleration |
| Task 5 | `a_dec` | 3.0 m/s² | Maximum deceleration |
| Task 6 | `controller.lookahead_distance` | (see YAML) | Pure Pursuit base lookahead |

---

## Assessment Notes — Micropolis AI, May 2026

### Task 1 — HD Map Generation

The map is stored as a Lanelet-inspired JSON rather than a standard format such as Lanelet2 or OpenDRIVE. This was a deliberate choice to keep the format readable, compact, and directly loadable from a custom C++ library without external parser dependencies.

The **PCD map is used as the main geometric source** for the road environment, while the **CARLA Python APIs are used to annotate the map semantically**. The PCD provides the geometric road surface and spatial structure, and CARLA provides lane-level metadata such as lane IDs, topology, driving direction, junction information, and traffic-light associations.

Traffic lights are **not** stored as dynamic state in the HD map JSON. The behavior planner reads traffic light position and state directly from the CARLA ROS bridge topics at runtime.

The map contains 12 T-junctions and 104 lanelets that participate in closed road loops, satisfying both minimum requirements.

### Task 2 — Mission Planner

Lanelet snapping uses a 1-metre snap radius with a 90-degree heading tolerance. If no heading-compatible lanelet is found within the radius, the planner falls back to the raw nearest-lanelet search. Route waypoints carry curvature, road half-width, and lane half-width metadata for downstream use.

Topics are parameterized via YAML (consistent with Tasks 3–6) so the node supports alternate bridging configurations without recompilation.

### Task 3 — Behavior Planner

The behavior tree uses BehaviorTree.CPP v4 with a pure Fallback (Selector) root. Priority is encoded by branch order rather than explicit priority values.

Condition nodes access the context through `ConditionView` (read-only + avoidance latch mutators) and action nodes through `ActionView` (write `current_command` only). This prevents accidental cross-writes between behavior tree nodes and makes the access contract explicit at compile time.

The BT tick loop releases the context mutex before calling `bt_tree_.tickOnce()`. This is safe under the single-threaded `rclcpp::spin` executor. The node must continue to use a single-threaded executor for this design to remain race-free.

### Task 4 — Local Planner

The 1200-line `LocalPlannerNode` has been refactored into three independently testable helper classes: `ObstacleProcessor`, `AvoidanceLatch`, and `StopLatch`. The node itself is now a thin ROS wrapper.

The Hybrid A* grid key packs x, y, and heading each into 16 bits, supporting up to 65535 heading bins without aliasing. The default configuration uses 72 bins.

Obstacle avoidance uses Hybrid A* with a Dubins-path heuristic, constrained to the road corridor. The avoidance goal is a route point past the obstacle so the path automatically returns to the route after the manoeuvre.

### Task 5 — Velocity Profiler

The profiler runs three passes: a forward kinematic pass (acceleration limit), a backward deceleration pass (from every stop point), and a jerk-smoothing pass. Stop points are identified from the `is_stop_point` flag set by the local planner.

The early-exit optimization is intentionally omitted from the backward pass — a constraint at waypoint i does not imply a constraint at i-1, which may carry a higher velocity from the forward pass.

### Task 6 — Controller

Pure Pursuit uses a speed-scaled dynamic lookahead: `Ld = max(min_Ld, base_Ld + gain × speed)`. This improves lateral tracking stability at higher speeds while preserving tight tracking during low-speed manoeuvres.

CARLA uses a left-positive steering convention opposite to the ROS mathematical convention. The controller applies a sign inversion before publishing: `command.steer = -filtered_steer`.

Stale trajectory or odometry detection uses wall-clock reception time rather than message timestamps, so the controller remains safe during rosbag replay with non-monotonic simulation timestamps.

---

*Built for the Micropolis AI senior path planning engineer assessment, May 2026.*

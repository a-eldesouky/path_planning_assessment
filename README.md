# path_planning_assessment
![CARLA Map](data/images/carla.png)

## Table of Contents

- [Assessment Overview](#assessment-overview)
- [Provided Resources](#provided-resources)
- [General Requirements](#general-requirements)
- [Task 1: HD Map Generation](#task-1-hd-map-generation)
- [Task 2: Mission Planner](#task-2-mission-planner)
- [Task 3: Behavior Planner](#task-3-behavior-planner-behaviortreecpp-required)
- [Task 4: Local Planner](#task-4-local-planner)
- [Task 5: Velocity Profile Generation](#task-5-velocity-profile-generation)
- [Task 6: Trajectory Tracking / Control](#task-6-trajectory-tracking--control)
- [Deliverables](#deliverables)
- [Evaluation Criteria](#evaluation-criteria)
- [CARLA Python API Installation (Ubuntu 22.04)](#carla-python-api-installation-ubuntu-2204)
- [Build and Run CARLA ROS Bridge](#build-and-run-carla-ros-bridge)

## Assessment Overview

This project involves building a Path Planning driving pipeline using **Modern C++** within the **CARLA** simulator. You will work with **Town01 map** (provided) to implement mapping, planning, behavior selection, and control modules.

---

## Provided Resources

- [CARLA Simulator](https://micropolis626-my.sharepoint.com/:u:/g/personal/ahmed_ashraf_micropolis_ai/IQCRABF9CEDqQ4ipYso-_qp-ASUmk_dEkhb1icquzEhoKwI?e=ilJG2s)
- [Town01 PCD map file](https://micropolis626-my.sharepoint.com/:u:/g/personal/ahmed_ashraf_micropolis_ai/IQAfF9unoSNfS5BCC_XcdUQdAZYYPbQlQxi606VC6U7KSEA?e=dlFXtF)

---

## General Requirements

- Code must be **modular**, **well-structured**, and **well-documented**
- Implementation must be **fully runnable**
- Provide a **README** with clear setup and execution instructions
- Submit a **demo video** demonstrating required behaviors

---

## Task 1: HD Map Generation

### Input
- Town01 PCD map

### Objective
Create a High-Definition (HD) map representation (format of your choice) that can support downstream planning.

### Minimum Requirements
- Include at least:
  - Two connected T-junctions with thier traffic lights 
  - One closed-loop road segment(Include several roads that lead to the same goal pose)
- The generated map must be usable by the planning modules

---

## Task 2: Mission Planner

### Objective
Develop a global route planner.

### Inputs
- Current vehicle pose (**dynamic, not hard-coded**)
- Goal pose (received via **RViz2**)

### Requirements
- Generate valid routes using the HD map
- Avoid any hard-coded routes

---

## Task 3: Behavior Planner (BehaviorTree.CPP Required)

### Objective
Design a behavior planner using a Behavior Tree framework.

### Required Behaviors

#### 1. Follow Lane (Default)
- Active when no higher-priority behavior is triggered

#### 2. Follow Leading Vehicle
- Trigger: moving vehicle detected ahead
- Maintain a safe following distance

#### 3. Avoid Leading Vehicle (Static Obstacle)
- Trigger: leading vehicle is stationary
- It's allowed to go out the lane boundries but not the road boundaries
- If no safe maneuver exists, remain behind the obstacle
- Must return to global path after avoidance

#### 4. Controlled T-Junction Handling
- Use traffic light data from: `/carla/traffic_lights/status` and `/carla/traffic_lights/info`

**Behavior:**
- Stop on RED/Yellow
- Proceed on GREEN

### Additional Inputs
- Dynamic obstacles from: `/carla/objects`

### General Requirements
- Clear prioritization between behaviors
- Proper condition evaluation and transitions
- Clean and modular Behavior Tree design

---

## Task 4: Local Planner

### Objective
Generate feasible trajectories based on planning inputs.

### Requirements
- Output valid local trajectories
- Respect vehicle kinematic constraints
- Handle:
  - Lane following
  - Obstacle avoidance
  - Intersection navigation

---

## Task 5: Velocity Profile Generation

### Objective
Generate a smooth velocity profile along the trajectory.

### Requirements
- Respect:
  - Acceleration limits
  - Jerk constraints (smoothness is mandatory)
- Ensure stable and comfortable motion

---

## Task 6: Trajectory Tracking / Control

### Objective
Implement a controller to track the planned trajectory using a **double Ackermann vehicle model**.

### Approaches

- Geometric controllers:
  - Pure Pursuit
  - Stanley

- Optimization-based controllers (bonus):
  - MPC (Model Predictive Control)
  - MPPI (Model Predictive Path Integral)

### Evaluation Criteria
- Tracking accuracy
- Stability
- Smoothness

---

## Deliverables

- Complete source code
- README with setup and execution instructions
- Demo video demonstrating:
  - Route planning
  - Behavior transitions
  - Intersection handling
  - Obstacle handling
  - Smooth trajectory tracking

---

## Evaluation Criteria

- Correctness of implementation
- System modularity and clarity
- Realism of motion and control
- Behavior robustness
- Code quality and documentation

---

## CARLA Python API Installation (Ubuntu 22.04)

### To ensure proper integration with the CARLA simulator, follow the steps below to install the Python API:
### This is tested on Ubuntu 22.04

1. **After Downloading The Carla Simulator From [Provided Resources](#provided-resources) Navigate to the CARLA distribution directory**  
   Move to the folder containing the precompiled Python wheel:
   ```bash
   cd <CARLA_ROOT>/PythonAPI/carla/dist
   ```

2. **Install the CARLA Python Package**  
    Install the appropriate wheel file:
   ```bash
   pip3 install carla-0.9.16-cp310-cp310-linux_x86_64.whl
   ```

3. **Set the Python environment path**  
    Export the CARLA Python API path so it can be imported globally:
   ```bash
   export PYTHONPATH=$PYTHONPATH:<CARLA_ROOT>/PythonAPI/carla
   ```
  
---
## Build and Run CARLA ROS Bridge 

### To enable communication between CARLA and ROS2, build the CARLA ROS Bridge using the following steps:

1. **Install Dependencies**  
   ```bash
   cd <PATH_TO_REPO>/path_planning_assessment/src/ros-bridge
   ./install_dependencies.sh
   ```

2. **Build ros bridge**  
   ```bash
   cd <PATH_TO_REPO>/path_planning_assessment
   colcon build
   ```
3. **Run the carla server** 
   ```bash
    cd <CARLA_ROOT>
    ./CarlaUE4.sh
   ```

4. **Run the carla ros bridge with the required environment** 
   ```bash
    cd <PATH_TO_REPO>/path_planning_assessmen
    source install/setup.bash
    ros2 launch carla_ros_bridge carla_ros_bridge_with_example_ego_vehicle.launch.py
   ```
# Simple Mobile Robot using ROS

## Overview

This project demonstrates the development of a simple differential drive mobile robot using the Robot Operating System (ROS). The robot is capable of moving based on keyboard commands provided through the `teleop_twist_keyboard` package. Additionally, it is equipped with a simulated ultrasonic sensor that continuously measures and displays the distance between the robot and nearby obstacles.

The project serves as an introduction to robot modeling, simulation, teleoperation, and sensor integration in ROS.

---

## Features

- Differential drive mobile robot
- Keyboard-based teleoperation using `teleop_twist_keyboard`
- Simulated ultrasonic distance sensor
- Real-time obstacle distance measurement
- Robot visualization using RViz
- Gazebo simulation support
- Modular ROS package structure

---

## Technologies Used

- ROS (Robot Operating System)
- URDF (Unified Robot Description Format)
- Gazebo
- RViz
- Python
- XML (Launch Files)

---

## Project Structure

```
simple_mobile_robot/
│
├── launch/              # Launch files
├── urdf/                # Robot description files
├── meshes/              # Robot meshes (if applicable)
├── worlds/              # Gazebo world files
├── rviz/                # RViz configuration
├── scripts/             # Python scripts
├── config/              # Configuration files
├── CMakeLists.txt
└── package.xml
```

---

## Prerequisites

Before running this project, ensure the following are installed:

- Ubuntu 20.04
- ROS Noetic
- Gazebo
- RViz
- Python 3

---

## Installation

Clone the repository into your catkin workspace.

```bash
cd ~/catkin_ws/src

git clone https://github.com/Elective487/ros_day3.git
```

Build the workspace.

```bash
cd ~/catkin_ws

catkin_make
```

Source the workspace.

```bash
source devel/setup.bash
```

---

## Running the Project

### Launch the Robot

```bash
roslaunch simple_mobile_robot display.launch
```

or launch the simulation (depending on your package):

```bash
roslaunch simple_mobile_robot gazebo.launch
```

---

### Teleoperate the Robot

Open a new terminal.

```bash
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

Use the following keys to control the robot:

```
   u    i    o
   j    k    l
   m    ,    .
```

- **i** → Forward
- **,** → Backward
- **j** → Rotate Left
- **l** → Rotate Right
- **k** → Stop

---

## Ultrasonic Sensor

The robot includes a simulated ultrasonic sensor that continuously measures the distance between the robot and obstacles.

The sensor publishes distance readings in real time, allowing the robot's surroundings to be monitored during simulation.

Example output:

```
Distance : 1.85 m
Distance : 1.42 m
Distance : 0.93 m
Distance : 0.54 m
```

As the robot approaches an object, the reported distance decreases accordingly.

---

## Working Principle

1. The robot model is defined using URDF.
2. Launch files initialize the robot model in RViz or Gazebo.
3. The `teleop_twist_keyboard` node publishes velocity commands to the `/cmd_vel` topic.
4. The robot subscribes to these commands and moves accordingly.
5. The ultrasonic sensor continuously detects nearby obstacles.
6. Distance measurements are displayed in real time while the robot is moving.

---

## ROS Nodes

| Node | Description |
|------|-------------|
| Robot State Publisher | Publishes robot transforms |
| Joint State Publisher | Publishes joint states |
| teleop_twist_keyboard | Sends velocity commands using the keyboard |
| Ultrasonic Sensor Node | Calculates and publishes obstacle distance |

---

## Topics

| Topic | Description |
|--------|-------------|
| `/cmd_vel` | Velocity commands for robot movement |
| `/joint_states` | Joint information |
| `/tf` | Robot transformations |
| Ultrasonic sensor topic | Publishes measured obstacle distance |

---

## Applications

This project demonstrates:

- Robot modeling in ROS
- Differential drive kinematics
- Keyboard teleoperation
- Sensor integration
- Gazebo simulation
- RViz visualization
- Basic obstacle detection

---

## Future Improvements

- Add LiDAR sensor
- Integrate camera vision
- Implement autonomous obstacle avoidance
- Add SLAM for mapping
- Implement path planning using the ROS Navigation Stack

---

## Author

**arnavioli**

GitHub Repository:
https://github.com/arnavioli/ROS2_DAY3

---

## License

This project is intended for educational purposes.

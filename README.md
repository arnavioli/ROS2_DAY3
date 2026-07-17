# Simple Mobile Robot using ROS 2 Jazzy

## Overview

This project demonstrates a simple differential drive mobile robot developed using **ROS 2 Jazzy** and **Gazebo Harmonic**. The robot can be controlled using keyboard commands through the `teleop_twist_keyboard` package. It also includes a simulated ultrasonic sensor that detects nearby obstacles and publishes distance readings in real time.

This project was created to learn the basics of robot modeling, simulation, teleoperation, and sensor integration using ROS 2.

---

## Features

- Differential drive mobile robot
- Keyboard teleoperation
- Simulated ultrasonic sensor
- Real-time obstacle distance detection
- Robot visualization in RViz2
- Gazebo Harmonic simulation
- ROS-Gazebo bridge

---

## Technologies Used

- ROS 2 Jazzy
- Gazebo Harmonic
- RViz2
- URDF
- Python
- XML

---

## Project Structure

```
simple_mobile_robot/
│
├── launch/
├── urdf/
├── rviz/
├── simple_mobile_robot/
├── package.xml
├── setup.py
├── setup.cfg
└── README.md
```

---

## Requirements

- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Harmonic
- RViz2

---

## Installation

Clone the repository.

```bash
git clone https://github.com/arnavioli/ROS2_DAY3.git
```

Go to the package directory.

```bash
cd ROS2_DAY3/SIMPLE_MOBILE_ROBOT
```

Build the package.

```bash
colcon build --symlink-install
```

Source the workspace.

```bash
source install/setup.bash
```

---

## Running the Project

### Launch RViz

```bash
ros2 launch simple_mobile_robot display.launch.py
```

### Launch Gazebo

```bash
ros2 launch simple_mobile_robot gazebo.launch.py
```

---

## Control the Robot

Open a new terminal and run:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Use the following keys to move the robot:

```
u    i    o
j    k    l
m    ,    .
```

- **i** → Move Forward
- **,** → Move Backward
- **j** → Turn Left
- **l** → Turn Right
- **k** → Stop

---

## Ultrasonic Sensor

The robot has a simulated ultrasonic sensor mounted at the front. The sensor is implemented using a single-beam GPU LiDAR to behave like an ultrasonic distance sensor.

Published topic:

```
/ultrasonic_scan
```

The sensor continuously measures the distance to nearby obstacles while the robot is moving.

---

## Working

1. The robot model is created using URDF.
2. Gazebo loads the robot into the simulation.
3. Keyboard commands are published to the `/cmd_vel` topic.
4. The robot moves according to the received commands.
5. The ultrasonic sensor continuously detects nearby obstacles.
6. RViz2 displays the robot model and TF frames.

---

## ROS Topics

| Topic | Description |
|--------|-------------|
| `/cmd_vel` | Robot movement commands |
| `/odom` | Robot odometry |
| `/tf` | Robot transforms |
| `/ultrasonic_scan` | Ultrasonic sensor readings |

---

## Future Improvements

- Add LiDAR sensor
- Add camera sensor
- Obstacle avoidance
- SLAM
- Navigation2

---

## Author

**Arnav Dhaval**

GitHub: https://github.com/arnavioli

Repository: https://github.com/arnavioli/ROS2_DAY3

---

## License

This project is created for learning and educational purposes.

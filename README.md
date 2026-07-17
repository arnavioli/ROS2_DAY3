# Simple Mobile Robot using ROS2 Jazzy and Gazebo

## About

This project is a simple differential drive mobile robot made using **ROS2 Jazzy** and **Gazebo Harmonic**.

The robot can:
- Move using `/cmd_vel`
- Be visualized in RViz2
- Spawn inside Gazebo
- Publish odometry and TF
- Simulate an ultrasonic sensor

The ultrasonic sensor is created using a single beam GPU LiDAR to behave like a basic distance sensor.

---

## Folder Structure

```
simple_mobile_robot
│
├── launch
│   ├── display.launch.py
│   └── gazebo.launch.py
│
├── rviz
│   └── simple_mobile_robot.rviz
│
├── urdf
│   └── simple_mobile_robot.urdf
│
├── simple_mobile_robot
│   ├── __init__.py
│   └── diif_drive_sim.py
│
├── package.xml
├── setup.py
└── README.md
```

---

## Requirements

- Ubuntu 24.04
- ROS2 Jazzy
- Gazebo Harmonic
- RViz2

---

## Build the Package

```bash
cd ~/ROS2_DAY3/SIMPLE_MOBILE_ROBOT

colcon build --symlink-install

source install/setup.bash
```

---

## Run RViz

```bash
ros2 launch simple_mobile_robot display.launch.py
```

---

## Run Gazebo

```bash
ros2 launch simple_mobile_robot gazebo.launch.py
```

---

## Topics Used

- `/cmd_vel`
- `/odom`
- `/tf`
- `/ultrasonic_scan`

---

## Robot Features

- Differential drive robot
- Two drive wheels
- One caster wheel
- Ultrasonic sensor
- RViz visualization
- Gazebo simulation

---

## Ultrasonic Sensor

The ultrasonic sensor is attached to the front of the robot.

Settings used:
- Update Rate: 10 Hz
- Range: 0.03 m to 3.0 m
- Topic: `/ultrasonic_scan`

---

## Future Improvements

- Obstacle avoidance
- SLAM
- Navigation2
- Camera sensor
- Better robot model

---

## Author

Arnav Dhaval

BNM Institute of Technology

ECE Department

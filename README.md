# mocap4r2_optitrack_driver

[![rolling](https://github.com/MOCAP4ROS2-Project/mocap4ros2_optitrack/actions/workflows/rolling.yaml/badge.svg)](https://github.com/MOCAP4ROS2-Project/mocap4ros2_optitrack/actions/workflows/rolling.yaml)
[![codecov](https://codecov.io/gh/MOCAP4ROS2-Project/mocap4r2_optitrack_driver/rolling/graph/badge.svg)](https://codecov.io/gh/MOCAP4ROS2-Project/mocap4r2_optitrack_driver)

ROS 2 OptiTrack driver based on NatNet. Use this package when you want the native OptiTrack/Motive stream inside ROS 2.

---

## Overview

This package connects directly to the OptiTrack Motive NatNet stream and publishes motion-capture data for ROS 2 consumers.

Use `mocap4ros2_optitrack` when you want:

- the native OptiTrack/NatNet pipeline
- access to the `mocap4r2_*` ecosystem
- the lifecycle-based OptiTrack driver used in the ARM Lab flow

If you prefer a lighter VRPN-only interface that publishes standard `PoseStamped` and TF topics, see the sibling package `vrpn_client_ros2`.

---

## Installation

Create the workspace source directory:

```bash
mkdir -p ~/kfupm-arm-lab/arm_robot_ws/src
cd ~/kfupm-arm-lab/arm_robot_ws/src
```

Clone the repository:

```bash
git clone https://github.com/kfupm-arm-lab/mocap4ros2_optitrack
```

Install required tools if they are missing:

```bash
sudo apt install python3-rosdep python3-vcstool
sudo rosdep init
rosdep update
```

Install dependencies and import the required repositories:

```bash
cd ~/kfupm-arm-lab/arm_robot_ws
rosdep install --from-paths src --ignore-src -r -y
cd src
vcs import < mocap4ros2_optitrack/dependency_repos.repos
```

Build the workspace:

```bash
cd ~/kfupm-arm-lab/arm_robot_ws
colcon build --symlink-install
```

> [!IMPORTANT]
> When using this package with the PX4 workflow, always build the motion-capture workspace with `--symlink-install`.

Source the workspace:

```bash
source /opt/ros/humble/setup.bash
source ~/kfupm-arm-lab/arm_robot_ws/install/setup.bash
```

---

## OptiTrack Motive Setup

Before launching the ROS 2 driver in Ubuntu:

1. In Motive, open **View -> Data Streaming Pane**.
2. Enable **Broadcast Frame Data**.
3. Set the **Local Interface** to the IPv4 address of the Windows/Motive workstation.
4. Make sure the Ubuntu workstation can reach the Motive workstation on the same network.
5. Keep the Motive streaming configuration consistent with the ROS driver settings.

> [!IMPORTANT]
> Set the Motive `Up Axis` to `Z Up`. This is important for downstream transforms and RViz alignment.

---

## Configuration

Edit the driver parameters file:

```bash
~/kfupm-arm-lab/arm_robot_ws/src/mocap4ros2_optitrack/mocap4r2_optitrack_driver/config/mocap4r2_optitrack_driver_params.yaml
```

Update these fields:

1. `server_address`: IP address of the Windows PC running Motive.
   You can find it with `ipconfig` on Windows.
2. `local_address`: IP address of the Ubuntu PC running ROS 2.
   You can find it with `hostname -I` on Ubuntu.
3. `connection_type`: must match the Motive transmission mode (`Unicast` or `Multicast`).

Default configuration:

```yaml
mocap4r2_optitrack_driver_node:
  ros__parameters:
    connection_type: "Multicast" # Unicast / Multicast
    server_address: "198.168.2.5"
    local_address: "192.168.2.43"
    multicast_address: "239.255.42.99"
    server_command_port: 1510
    server_data_port: 1511
    rigid_body_name: "ground"
    lastFrameNumber: 0
    frameCount: 0
    droppedFrameCount: 0
    n_markers: 0
    n_unlabeled_markers: 0
    qos_history_policy: "keep_all"         # keep_all / keep_last
    qos_reliability_policy: "best_effort"  # best_effort / reliable
    qos_depth: 10                          # 10 / 100 / 1000
```

---

## Running

Launch the driver:

```bash
ros2 launch mocap4r2_optitrack_driver optitrack2.launch.py
```

Activate the lifecycle node:

```bash
ros2 lifecycle set /mocap4r2_optitrack_driver_node activate
```

> [!NOTE]
> If the node does not connect, first confirm both computers are on the same network and can reach each other with `ping`.

Visualize in RViz:

```bash
ros2 launch mocap4r2_marker_viz mocap4r2_marker_viz.launch.py mocap4r2_system:=optitrack
```

---

## Coordinate System Note

Take note to set `Up Axis` is `Z Up` in the Motive software. In ARM Lab workflows, incorrect axis settings in Motive are a common cause of confusing RViz and downstream TF results.

---

## ROS Graph

<p align="center">
  <img src="assets/mocap4ros2_topics.png" alt="MOCAP4ROS2 topics graph" width="700" />
</p>

## Message Type

<p align="center">
  <img src="assets/rigid_body_msg.png" alt="Rigid body message diagram" width="520" />
</p>

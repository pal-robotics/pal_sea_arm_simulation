# PAL SEA Arm ROS 2 Simulation

This repository contains the launch files to simulate the SEA Arm robot in ROS 2.

<img src="doc/media/arm.png" title="pal_sea_arm" width="500">

## Setup

### Prerequisites

1. Install ROS 2 Humble by following the [installation instructions](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html).

2. Update the apt package index and install needed packages

```bash
sudo apt-get update

sudo apt-get install git python3-vcstool python3-rosdep python3-colcon-common-extensions
```

> **Disclaimer**: In our testing environment, we've found out that the simulation is more reliable if we switch to Cyclone DDS. You can do this by installing it with `sudo apt install ros-humble-rmw-cyclonedds-cpp` and setting the `RMW_IMPLEMENTATION` environment variable: `export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp`. More information on working with different DDS implementations [here](https://docs.ros.org/en/humble/How-To-Guides/Working-with-multiple-RMW-implementations.html).
>
> We are still looking on the issues when working with Fast RTPS.

### Setting up the workspace

Create a workspace and clone all repositories:

```bash
mkdir -p ~/pal_sea_arm_public_ws/src
cd ~/pal_sea_arm_public_ws
vcs import --input https://raw.githubusercontent.com/pal-robotics/pal_sea_arm_simulation/humble-devel/pal_sea_arm_public.repos src
```

The [pal_sea_arm_public.repos](pal_sea_arm_public.repos) file clones the SEA Arm repositories together with all the PAL Robotics packages they depend on, so that their latest sources are used instead of the released binaries.

Install dependencies using `rosdep`

```bash
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro humble -y
```

Source the environment and build

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install
```

Finally, before running any application you have to source the workspace

```bash
source ~/pal_sea_arm_public_ws/install/setup.bash
```

Also, you can add it to your `.bashrc`

## Simulation

### Standalone

You can see all arguments that you can launch the simulation with using:

```bash
ros2 launch pal_sea_arm_gazebo pal_sea_arm_gazebo.launch.py --show-args
```

Launch gazebo simulation using PAL office gazebo world by executing:

```bash
ros2 launch pal_sea_arm_gazebo pal_sea_arm_gazebo.launch.py is_public_sim:=True world_name:=pal_office
```

<img src="doc/media/pal_sea_arm_gazebo.png" title="SEA Arm simulation" width="85%">


To move the arm you could use one of the available motions, that can be checked with

```bash
ros2 service call /play_motion2/list_motions play_motion2_msgs/srv/ListMotions "{}"
```

and execute it with

```bash
ros2 run play_motion2 run_motion first_motion
```

Alternatively, you could send a desired configuration to each arm via topic with the following command

```bash
ros2 topic pub /arm_controller/joint_trajectory trajectory_msgs/msg/JointTrajectory "header:
  stamp:
    sec: 0
    nanosec: 0
  frame_id: ''
joint_names:
  - arm_1_joint
  - arm_2_joint
  - arm_3_joint
  - arm_4_joint
  - arm_5_joint
  - arm_6_joint
  - arm_7_joint
points:
  - positions: [1.0, 1.0, 1.0, 1.0, 1.0, 1.0, 1.0]
    velocities: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
    time_from_start:
      sec: 3
      nanosec: 0" --once 
```

### Simulation + MoveIt 2

To launch SEA Arm simulation with MoveIt 2 you can use

```bash
ros2 launch pal_sea_arm_gazebo pal_sea_arm_gazebo.launch.py is_public_sim:=True moveit:=True
```

You can move the robot by:

- Launching rviz2

    ```bash
    ros2 launch pal_sea_arm_moveit_config moveit_rviz.launch.py
    ```

    <img src="doc/media/rviz_execute_movement.gif" title="Movement with rviz2 and MoveIt 2" width="85%">

- Using MoveIt 2 API. For further information see [MoveIt 2 Tutorials](https://moveit.picknik.ai/humble/doc/tutorials/tutorials.html)
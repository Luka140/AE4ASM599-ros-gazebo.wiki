# Simulation Package

This package provides a comprehensive simulation environment that includes both the Gazebo world and the robot description. By bundling these components together with a convenient launch file, the workflow for developing robotic systems is significantly simplified.

## Package Structure

The structure of the `simulation` package is as follows:

```
📦simulation
 ┣ 📂config
 ┣ 📂description
 ┣ 📂launch
 ┣ 📂worlds
 ┣ 📜CMakeLists.txt
 ┗ 📜package.xml
```

- **config**: Contains configuration files for controllers and other components.
- **description**: Holds the robot description files in URDF format, utilizing xacro for parameterization.
- **launch**: Includes launch files to start the simulation environment.
- **worlds**: Contains Gazebo world files in SDF format.

## Robot Description

The robot configuration is described in the `description` directory using multiple [URDF files](https://ocw.tudelft.nl/course-lectures/2-2-1-introduction-to-urdf/) (Unified Robot Description Format) with xacro for parameterisation. 

### Xacro Files

- **robot.urdf.xacro**: The main file that includes all other xacro files and parameters.
- **robot_core.xacro**: Describes the links and joints making up the robot, defining its physical layout.
- **ros2_control.xacro**: Contains the ROS2 control setup of the robot, defining the behavior of the actuators and exposing these to ROS2.
- **lidar.xacro**: Defines the setup for the LiDAR sensor.

The robot description is fully parameterised, and all parameters are located in `robot.urdf.xacro`.

### Controllers

The controllers for ROS2 control are specified in the configuration file `controllers.yaml` located in the `config` directory.

## Worlds

The Gazebo world files are provided in the `worlds` directory in SDF format. You can select the desired world in the launch file.

## Launch File

All parts of the simulation package are tied together in the launch files located in the [`launch`](../tree/navigation/src/simulation/launch) directory. The launch file contains the following critical entries:

* [**Robot state publisher**](https://index.ros.org/p/robot_state_publisher/): Publishes the robot urdf description to the `robot_description` topic. This is needed for the spawner to later spawn the robot into the gazebo world.
* [**Gazebo**](https://index.ros.org/p/ros_gz_sim/github-gazebosim-ros_gz/): Starts up Gazebo fortress and load the desired world.
* [**Spawner**](https://index.ros.org/p/ros_gz_sim/github-gazebosim-ros_gz/): Spawns a robot from a `robot_description` topic into the gazebo world.
* [**Bridge**](https://github.com/gazebosim/ros_gz/blob/ros2/ros_gz_bridge/README.md): Bridges the desired internal Gazebo topics to ROS2 topics.
* [**Controller spawner**](https://control.ros.org/master/doc/ros2_control/controller_manager/doc/userdoc.html): Creates the controller nodes for ROS2 Control manager.

All of these individual pieces play an important role in creating a functional simulation with ROS2 and Gazebo.
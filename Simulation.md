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

### Main Files

- **robot.urdf.xacro**: The main file that includes all other xacro files and parameters.
- **robot_core.xacro**: Describes the links and joints making up the robot, defining its physical layout.
- **ros2_control.xacro**: Contains the ROS2 control setup of the robot, defining the behavior of the actuators and exposing these to ROS2.
- **lidar.xacro**: Defines the setup for the LiDAR sensor.

The robot description is fully parameterised, and all parameters are located in `robot.urdf.xacro`.

## Controllers

The controllers for ROS2 control are specified in the configuration file `controllers.yaml` located in the `config` directory.

## Worlds

The Gazebo world files are provided in the `worlds` directory in SDF format. You can select the desired world in the launch file.

## Launch File

All parts of the simulation package are tied together in the launch files located in the `launch` directory.

## Dependencies

The following packages and tools are required in addition to ROS2 Humble:

- **Gazebo Fortress (Ignition)**: Provided as a package and can be installed with:
  ```bash
  sudo apt-get install ros-humble-ros-gz
  ```
- **Xacro**: Provided as a package and can be installed with:
  ```bash
  sudo apt-get install ros-humble-xacro
  ```
- **ROS2 Control**: Provided as a package and can be installed with:
  ```bash
  sudo apt-get install ros-humble-ign-ros2-control
  sudo apt-get install ros-humble-ros2-control
  sudo apt-get install ros-humble-ros2-controllers
  ```
# Installation Guide (Manual)

This guide provides step-by-step instructions for manually installing ROS2 Humble and Gazebo Fortress on an Ubuntu Jammy (22.04) system. ROS2 Humble offers a robust framework for building and simulating robotic systems, while Gazebo Fortress provides a powerful 3D simulation environment. Following this guide will help you set up these tools efficiently and ensure they work seamlessly together, enabling you to start developing and testing your robotics projects.

The installation process is divided into two main sections:

* Install ROS2 Humble: This section covers setting up the required locale, adding the necessary repositories, installing the ROS2 packages, and configuring the environment.
* Install Gazebo Fortress: This section explains how to install the default pairing of Gazebo Fortress with ROS2 Humble, along with additional tools to enhance your simulation and control capabilities.

## Install ROS2 Humble
ROS2 Humble can be installed from the precompiled debian packages available for Ubuntu Jammy (22.04).

### Set locale
ROS2 requires a locale that supports `UTF-8`. Check if the current locale supports `UTF-8`. 
```bash
locale | grep UTF-8
```
In case the current locale does not support `UTF-8`, the following settings recommended by the ROS2 installation guide can be used.

```bash
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```

### Setup Sources
Add the ROS2 repository to the sources list.

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

Add the ROS2 GPG key with apt.
```bash
sudo apt update && sudo apt install curl
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

Add the repository to your source list
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

### Install ROS2 packages
Update your apt repository caches
```bash
sudo apt update
sudo apt upgrade
```
Install the ROS2 Humble desktop install, the desktop install bundles some GUI tools such as RViz and ros tutorials.

```bash
sudo apt install ros-humble-desktop
```

Alternatively, a bare bone version can be installed which only includes ROS2 and the message packages.

```bash
sudo apt install ros-humble-ros-base
```

Lastly, the development tools can be installed, this includes the compiler and the tools to build ROS packages

```bash
sudo apt install ros-dev-tools
```

### Environment Setup
The ROS2 setup script must be sourced each time a new terminal window is opened to have access to the ros tools.
```bash
source /opt/ros/humble/setup.bash
```
Add this line to your bashrc file to automatically source the ROS2 setup script each time a new terminal is opened.



## Install Gazebo Fortress
The recommended pairing for ROS with gazebo is to use ROS2 Humble and Gazebo Fortress. Since this is the default pairing it is very easy to install Gazebo Fortress to work together with ROS2 Humble.

### Install the default Gazebo and ROS pairing
Update your apt repository caches
```bash
sudo apt update
sudo apt upgrade
```

The following command will install the correct version of Gazebo and `ros_gz` for ROS2 Humble installation on a Linux system. This command will install the Gazebo libraries recommended for your ROS installation.

```bash
sudo apt-get install ros-humble-ros-gz
```

### Install additional tools
To get the most out of Gazebo, a few additional tools are recommended.

* **Xacro:** [Xacro](http://wiki.ros.org/xacro) (XML macro) is a tool which allows for more features in urdf configuration files. This is very usefull to describe a robot.
  ```bash
  sudo apt install ros-humble-xacro
  ```
* **ROS2 Control:** [ROS2 Control](https://control.ros.org/rolling/index.html) is a framework for (real-time) control of robots using ROS 2. Its goal is to simplify integrating new hardware.
  ```bash
  sudo apt install ros-humble-ign-ros2-control
  sudo apt install ros-humble-ros2-control
  sudo apt install ros-humble-ros2-controllers
  ```



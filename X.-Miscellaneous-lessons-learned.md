## Bridging
Gazebo publishes data from sensors and other sources to topics, similarly to ROS. However, they do not normally communicate with each other. To 'bridge' a topic from ROS to Gazebo or the other way around, [Ros Gazebo bridge](https://github.com/gazebosim/ros_gz/tree/ros2/ros_gz_bridge) can be used. This is a node that can be launched from the commandline, or added to a Python launch file in the following manner:
```
bridge = Node(package='ros_gz_bridge', 
              executable='parameter_bridge', 
              arguments=['/clock@rosgraph_msgs/msg/Clock@ignition.msgs.Clock', 
                         '/cmd_vel@geometry_msgs/msg/Twist@ignition.msgs.Twist',])
```
A list of the mappings between ROS and Gazebo message types can be found in the README.md of the [bridge GitHub page](https://github.com/gazebosim/ros_gz/tree/ros2/ros_gz_bridge)

## Time
There are different types of [time](https://design.ros2.org/articles/clock_and_time.html) available in ROS, such as system time and simulation time. This may be important because the simulation may not be running in 'real-time' and will thus not be synchronized with system time. This may be important if tasks are meant to be run at a certain rate in the 'simulated world'. It can also be important if you want to visualize data in RViz. If you want to visualize LaserScan messages from the simulation for example, and ROS is running in system time, RViz will reject the messages as the simulation time timestamp on the messages appear like they are severely outdated since simulation time starts at zero when the simulation is launched.

To enable simulation time, the /clock topic needs to be bridged as in the example [bridge](#-bridging). RViz may not automatically be set to simulation time. To do this, the following command may be used:
```
ros2 param set /rviz use_sim_time true
```

## Quaternions and rotation matrices


## Camera coordinate frame 

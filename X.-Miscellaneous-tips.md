## Bridging
Gazebo publishes data from sensors and other sources to topics, similarly to ROS. However, they do not normally communicate with each other. To 'bridge' a topic from ROS to Gazebo or the other way around, [Ros Gazebo bridge](https://github.com/gazebosim/ros_gz/tree/ros2/ros_gz_bridge) can be used. This is a node that can be launched from the command line, or added to a Python launch file in the following manner:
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
ROS2 messages specify rotations in terms of quaternions, not Euler angles. There are various libraries that include functions to convert between the two, however, there is <u>no universal convention</u> for the specification. Some specify quaternions in (x,y,z,w) while others use (w,x,y,z), often without stating which is used. This can easily lead to mistakes. For an example of a quaternion to Euler angle function, see `euler_from_quaternion` [here](https://github.com/Luka140/AE4ASM599-ros-gazebo/blob/3d_reconstruction/src/image2map/image2map/utils.py).

This even leads to issues with some popular packages. For example, the [ros2_numpy](https://github.com/eric-wieser/ros_numpy) package provides the `numpify` function which converts ROS2 messages to NumPy arrays and the other way around. Among other messages, `numpify` allows you to convert a [Transform](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Transform.html) message to a 4x4 transformation matrix. However, <u> the resulting rotation matrix from this function is incorrect </u>  due to an incorrect conversion from quaternions to Euler angles. 




## Camera coordinate frame 
When working with cameras and computer vision, the coordinate from used is typically a different convention than the ROS2 conventions. If coordinates are obtained from a stereo camera reconstruction, typically a coordinate system will be used where the X direction is to the right, and Z is in the depth direction. The ROS convention is X is forward and Z is up. Due to this, when transforming from the camera coordinate frame to the world frame, the camera data first needs to be transformed with a rotation of -90 degrees around the x-axis and 90 degrees around the y-axis if you have a camera pointing forward on a robot. 

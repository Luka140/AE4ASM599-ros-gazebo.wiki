# Program a ROS2 Node
This section will cover creating a ROS2 node using Python. 

## Initialising a Node

## Interface Types
ROS2 supports three main [interface](https://docs.ros.org/en/humble/How-To-Guides/Topics-Services-Actions.html) types for inter-node communication:

* **Topics**
* **Services**
* **Actions**

 In addition, ROS2 offers the ability to configure nodes through [parameters](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-Python.html).

### Topics
[Topics](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) are used for unidirectional, many-to-many communication. A node can publish messages to a topic, and multiple nodes can subscribe to that topic to receive the messages. This is suitable for continuous data streams, such as sensor data or status updates.

**Example:** Publish the robot's current speed.

### Services
[Services](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Service-And-Client.html) provide a synchronous, bidirectional communication mechanism. A node can offer a service that performs a specific task, and other nodes can call this service to request that task. The communication involves a request from the client and a response from the server, similar to a function call in programming.

**Example:** Offer a service to reset the robot's position.

### Actions
[Actions](https://docs.ros.org/en/humble/Tutorials/Intermediate/Writing-an-Action-Server-Client/Py.html) are designed for long-running tasks that need to provide feedback and the ability to be preempted (cancelled) before completion. They combine the concepts of topics and services. A client can send a goal to an action server, which performs the task and provides periodic feedback. The client can also request to cancel the goal if needed.

**Example:** Implement an action to move the robot to a specific location with feedback.

### Parameters
In addition to these three main interfaces, a node can define [parameters](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-Python.html). Parameters in ROS2 are used to configure nodes at runtime without changing the code. They provide a flexible mechanism for passing configuration data to nodes, which can then use this data to alter their behaviour.

**Example:** Set the robot's maximum speed.

## 
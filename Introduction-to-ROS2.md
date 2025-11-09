# Introduction to ROS2

## Introduction

ROS2, or Robot Operating System (2), is NOT an operating system, contrary to what the name says; it is instead a set of open-source software libraries, algorithms, and tools for robotics development. It allows for the different hardware of a robot—the sensors and actuators—to interface and exchange data with one another through a communication protocol built on top of a real-time DDS (Data Distribution Service), the latter of which was a major change from ROS1.

This article will assume the reader has little to no familiarity with ROS2 and explain its concepts from the ground-up, though basic familiarity with terminal will be assumed.

## ROS2 Graph Explained

The ROS2 communication system is based on a graph of **nodes**, **topics**, and **services**. Each **node** should serve a single purpose (i.e., publish sensor data, control a motor, etc.). As shown in the graph below, nodes can publish or subscribe to **topics** by sending **messages**, or to **services**. A **service** would receive a request from a client and a response from a server. An example usage case of this model would be if, for instance, an encoder node published its feedback sensor data for an odometer node to subscribe to.

![Gif from https://docs.ros.org/en/jazzy/_images/Nodes-TopicandService.gif](https://docs.ros.org/en/jazzy/_images/Nodes-TopicandService.gif)

A node can publish and subscribe to indefinitely many topics. As such, they allow for nodes to publish and subscribe to a continuous stream of data. 

On the other hand, services, rather than being based on a publisher-subscriber model, are call-and-response. The service server only provides a response after receiving a call from a client. While there can be multiple clients for one service, there can only be one server per service name. An example usage case of a service over a topic is for a one-time call; for instance, in the odometry example mentioned above, we would want to use a service if we want to reset the robot's odometry back to 0, i.e. if we're starting a new mission or just want to re-home the system.


Another communication method is through **actions**. An action is made up of a **goal**, **feedback**, and a **result**. Based on topics and services, they have the additional usage intention of being cancelled. As such, they are primarily used for prolonged and cancellable tasks such as moving a robot arm end-effector from point A to point B. Actions use a client-server model, and the goal and results are treated as a service while the feedback should be continuous and hence behaves as a topic.

![Gif from https://docs.ros.org/en/jazzy/_images/Action-SingleActionClient.gif](https://docs.ros.org/en/jazzy/_images/Action-SingleActionClient.gif)

Lastly, the **parameters** of a node contain the global settings of the node and can be modified.

## Data Flow
The steps for the hardware to interface with ROS2 itself are as follows:
1. **Hardware** connects to the **OS** via a USB port, BLE connection, serial port, etc.
2. **Transport layer** interfaces between the **OS** and the **DDS** layer.
3. **DDS** (Data Distribution Service) layer handles message transmission between ROS2 nodes.
4. Atop the **DDS** layer lies the **ROS Abstract Middleware** (rmw) layer, which allows ROS2 code to interface with the DDS layer without issue.
5. Then lies the **ROS Client Library** (rcl) layer, which implements the ROS2 functionalities mainly involving communication between nodes.
6. Lastly is the application code itself, which interfaces with the rcl layer through language-specific libraries depending on the programming language used.

## Example Libraries Available
ROS2 has a vast collection of open-source libraries available for use; some of the most commonly used ones include the Gazebo set of libraries for simulation, or SLAM Toolbox. Either way, engineers are encouraged to find the appropriate libraries for their uses.

## Running TurtleSim Tutorial
In order to show a working example of ROS2 **packages** and **nodes** in use, this article will go into a quick tutorial of launching TurtleSim.

User installation of ROS2 will already be assumed, and a tutorial for such can be found here: https://docs.ros.org/en/jazzy/Installation.html

The first step whenever opening a new terminal to run ROS2 is to source the ROS2 setup files by running (assuming Jazzy version is installed and the user is on a Linux OS):

`source /opt/ros/jazzy/setup.bash`

Next, set a ROS2 domain ID in your terminal like so:

`export ROS_DOMAIN_ID=<your_domain_id>`

where the <your_domain_id> is ideally a number between 0 and 101. 

Install the TurtleSim package with sudo like so:

`sudo apt update`

`sudo apt install ros-jazzy-turtlesim`

In the same terminal, launch the turtlesim **node** by running 

`ros2 run turtlesim turtlesim_node`.

You should see a window pop open with a turtle in the center. Note that the turtle is not moving. 
![Turtlesim image](https://docs.ros.org/en/jazzy/_images/turtlesim.png)

In order to move the turtle, we will have to create another node for teleoperation. Open a new terminal, source ROS2 again, set the same ROS_DOMAIN_ID as before, and in the new terminal run `ros2 run turtlesim turtle_teleop_key`.

Staying in this terminal, start pressing your arrow keys to move the turtle. The turtle in the window should start to move.

This is a simple example of two nodes communicating with one another; the turtlesim_node receives data from the turtle_teleop_key node and moves the turtle on the screen accordingly.

To quit, press 'q' on the teleop terminal screen and Ctrl+C on the turtlesim_node terminal.

## Conclusion
ROS2 has also evolved over the past few years; there exists a Foxy Fitzroy version that runs on Ubuntu 20.04, a Humble Hawksbill version that runs on Ubuntu 22.04, and the newest Jazzy Jaguar version that now runs on Ubuntu 24.04, among others. The Foxy version has reached EOL (end-of-life) in June 2023, while the Humble version is expected to reach EOL in May 2027. The version of ROS2 one chooses to install ultimately is dependent on their OS version, hardware driver support, and the predicted EOL date.

## References
* https://medium.com/software-architecture-foundations/robot-operating-system-2-ros-2-architecture-731ef1867776
* https://www.electronicdesign.com/markets/automation/article/21214053/electronic-design-ros-2-explained-overview-and-features
* https://learnopencv.com/robot-operating-system-introduction/
* https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html
* https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html
* https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html
* https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html
* https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html
* https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html
* https://gazebosim.org/libs/
* https://docs.ros.org/en/foxy/Releases.html
* https://docs.ros.org/en/ros2_packages/jazzy/api/slam_toolbox/
* https://docs.ros.org/en/jazzy/Tutorials.html
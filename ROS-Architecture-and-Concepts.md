This page provides a brief explanation of the ROS concepts used in this project and some of the usage commands.
# Package
Software in ROS is organized in packages. A package might contain ROS nodes, a ROS-independent library, a dataset, configuration files, a third-party piece of software, or anything else that logically constitutes a useful module. <br>
To create a package, go into the src folder:
```
cd ISR/catkin_ws/src
```
And run the catkin_create_pkg command, followed by the arguments you want to include:
```
catkin_create_pkg name_of_package rospy roscpp std_msgs
```
The next step is to create a node

# Nodes
A node is a process that performs computation. Nodes are combined together into a graph and communicate with one another using streaming topics, services, and the Parameter Server. <br>
The first step is to create a folder within the the package folder:
```
mkdir scripts
```
there you can create python or c++ files.

# Parameter
 
# Topic

# Service

# Bag

# More Information
[ROS Official wiki](http://wiki.ros.org/ROS/Concepts)
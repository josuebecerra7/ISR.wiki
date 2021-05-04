
This page provides a brief explanation of the ROS concepts used in this project and some of the usage commands.

![nodes](https://miro.medium.com/proxy/0*n7FfmKCTMjXgD7_V.gif)

ROS interaction between nodes, services and topics, taken from [Medium ROS Architecture.](https://medium.com/software-architecture-foundations/robot-operating-system-2-ros-2-architecture-731ef1867776)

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
The next step is to create a [node](#Nodes).

# Nodes
A node is a process that performs computation. Nodes are combined together into a graph and communicate with one another using streaming topics, services, and the Parameter Server. <br>
The first step is to create a folder within the the package folder:
```
mkdir scripts
```
there you can create python or c++ files.

# Parameter Server 
A parameter server is a shared, multi-variate dictionary that is accessible via network APIs. Nodes use this server to store and retrieve parameters at runtime. 
Parameters are named using the normal ROS naming convention. This means that ROS parameters have a hierarchy that matches the namespaces used for topics and nodes. 

## Parameter tools
To list the parameters:
```
rosparam list
```
To get parameter value:
```
rosparam get /name_of_parameter
```
To set parameter value:
```
rosparam set /name_of_parameter
```
### Parameter file
All parameters can be load from a file, the first step is to create the file:
```
rosparam dump param.yaml
```
Then the parameters can be set within the file, and finally it can be loaded:
```
rosparam load param.yaml
```


# Topic
Topics are named buses over which nodes exchange messages. Topics have anonymous publish/subscribe semantics, which decouples the production of information from its consumption. In general, nodes are not aware of who they are communicating with. 
## Topic tools

# Service

# Bag

# More Information
[ROS Official wiki](http://wiki.ros.org/ROS/Concepts)
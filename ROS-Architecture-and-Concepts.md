
This page provides a brief explanation of the ROS concepts used in this project and some of the usage commands.

![nodes](https://miro.medium.com/proxy/0*n7FfmKCTMjXgD7_V.gif)

ROS interaction between nodes, services and topics, taken from [Medium ROS Architecture.](https://medium.com/software-architecture-foundations/robot-operating-system-2-ros-2-architecture-731ef1867776)

## Table of Contents
- [Package](#package)
- [Nodes](#nodes)
- [Parameter Server](#parameter-server)
  * [Parameter tools](#parameter-tools)
    + [Parameter file](#parameter-file)
- [Topic](#topic)
  * [Topic tools](#topic-tools)
- [Launch File](#launch-file)
- [Messages](#messages)
- [Service](#service)
- [Bag](#bag)
  * [Bag tools](#bag-tools)
- [Actions](#actions)
- [More Information](#more-information)

***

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
Show topic list:
```
rostopic list
```
Print topic values:
```
rostopic echo /topic_name
```

# Launch File
roslaunch is a tool for easily launching multiple ROS nodes locally and remotely via SSH, as well as setting parameters on the Parameter Server. It includes options to automatically respawn processes that have already died. roslaunch takes in one or more XML configuration files (with the .launch extension) that specify the parameters to set and nodes to launch, as well as the machines that they should be run on.

To use a launch file, the first step is to make executable the python scripts
```
chmod +x *py
```
Then create the launch file example.launch i.e:
```
<launch>
<param name="wheel_radius" type="double" value="0.3" />
<node name="rover_pub_node" pkg="project_1" type="item1.py" />
<node name="rover_sub_node" pkg="project_1" type="item2.py" />
<node name="speed_sub_node" pkg="project_1" type="item3.py" />
</launch>
```
then source your workspace:
```
source catkin_ws/devel/setup.bash
```
finally launch nodes using the launch file:
```
roslaunch package_name example.launch
```
# Messages
Nodes communicate with each other by publishing messages to topics. A message is a simple data structure, comprising typed fields. Standard primitive types (integer, floating point, boolean, etc.) are supported, as are arrays of primitive types. Messages can include arbitrarily nested structures and arrays (much like C structs). 

# Service
Like topics, services have an associated service type that is the package resource name of the .srv file. As with other ROS filesystem-based types, the service type is the package name + the name of the .srv file. For example, my_srvs/srv/PolledImage.srv has the service type my_srvs/PolledImage. 

The first step to create a service is to create a folder named "srv" inside the package folder:
```
mkdir srv
```
Create "file.srv" 
```
int32 input
---
string output
```
The three dashes mark the end of the input(s) and the beginning of the output(s).
Then it is necessary to modify the package.xml file, un-commenting the necessary packages for the service.

Also it is necessary to add the add_service_files and generate_messages to the CMakeLists.txt

Finally source and catkin_make the workspace and show the services
```
rossrv list
```
Run the service:
```
rosservice call /service_name argument
```

# Bag
A bag is a file format in ROS for storing ROS message data. Bags -- so named because of their .bag extension -- have an important role in ROS, and a variety of tools have been written to allow you to store, process, analyze, and visualize them. 

## Bag tools
Command to record a bag file with the content of the selected topics:
```
rosbag record topic-name
```
For more commands see [Rosbag commands](http://wiki.ros.org/rosbag/Commandline).

# Actions
An action in ROS is an asynchronous call to another node function.
![action_diagram](http://wiki.ros.org/actionlib?action=AttachFile&do=get&target=client_server_interaction.png)

To create an action the first step is to create a folder within the package folder
```
mkdir action
```
Then create the file action_file.action, for example:
```
uint32 goal 
---
float32 result
---
float32 feedback
```
The order of the parameters is goal, result and feedback.

The next step is to add the dependencies to the package.xml file:
```
  <build_depend>actionlib</build_depend>
  <build_depend>actionlib_msgs</build_depend>
  <exec_depend>actionlib</exec_depend>
  <exec_depend>actionlib_msgs</exec_depend>
```
Then add the dependencies to the CMakeLists.txt file:
```
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
  message_generation
  genmsg
  actionlib
  actionlib_msgs
  )
## Generate actions in the 'action' folder
 add_action_files(
   FILES
   action_file.action
 )

## Generate added messages and services with any dependencies listed here
 generate_messages(
   DEPENDENCIES
   std_msgs
   actionlib_msgs
 )
```

# More Information
[ROS Official wiki](http://wiki.ros.org/ROS/Concepts)
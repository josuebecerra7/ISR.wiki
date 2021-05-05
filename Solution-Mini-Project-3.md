For this project it is required to build a [Service](https://github.com/josuebecerra7/ISR/wiki/ROS-Architecture-and-Concepts#service).

The first step is to create the srv folder:
```
mkdir srv
```
Then create the  "Turn_Camera.srv" 
```
float32 turn_degrees
---
sensor_msgs/Image image
```

Then the packages are add to the CMakeLists.txt
```
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  sensor_msgs
  std_msgs
  message_generation
  )
## Generate services in the 'srv' folder
 add_service_files(
    FILES
    TurnCamera.srv
 )
## Generate added messages and services with any dependencies listed here
 generate_messages(
   DEPENDENCIES
   sensor_msgs
   std_msgs
 )
```
And the messages are add to the package.xml file:
```
  <build_depend>message_generation</build_depend> 
  <exec_depend>message_runtime</exec_depend> 
```
Then we can source and rebuilt the project:
```
source source catkin_ws/devel/setup.bash
catkin_make
```
And finally we can run the client and service:
```
rosrun project_3 turn_camera_service.py 
```
In a new terminal:
```
rosrun project_3 turn_camera_client.py 
```

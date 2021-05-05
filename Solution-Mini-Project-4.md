For this project it is required to build an [Action](https://github.com/josuebecerra7/ISR/wiki/ROS-Architecture-and-Concepts/_edit#action).

Within the action folder, create the Navigate2D.action file:

```
#Goal
geometry_msgs/Point point 
---
#Result
float32 elapsed_time
---
#feedback
float32 distance_to_point
```

Add dependencies to package.xml:
```
  <build_depend>actionlib</build_depend>
  <build_depend>actionlib_msgs</build_depend>
  <exec_depend>actionlib</exec_depend>
  <exec_depend>actionlib_msgs</exec_depend>
```
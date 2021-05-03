# Creating a Launch file
For creating a launch file, the first step is to source the work space:
```
source catkin_ws/devel/setup.bash
```
then the python scrips should have permission to be executed:
```
cd catkin_ws/src/project_1/scripts
chmod +X *.py
```
Create file rpm_sim.launch
```
<launch>
<param name="wheel_radius" type="double" value="0.3" />
<node name="rover_pub_node" pkg="project_1" type="item1.py" />
<node name="rover_sub_node" pkg="project_1" type="item2.py" />
<node name="speed_sub_node" pkg="project_1" type="item3.py" />
</launch>
```
Launch file
```
roslaunch project_1 rpm.launch
```

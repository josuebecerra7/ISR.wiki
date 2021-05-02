This repository contains 3 mini projects using [ROS](http://wiki.ros.org/) from the Intelligent Systems and Robotics module from [Leeds Beckett University](https://en.wikipedia.org/wiki/Leeds_Beckett_University).

## Mini Project 1: ROS Publishers and Subscribers
### Scenario
We have a mobile robot (A mars Rover for example)
 - The Robot has wheels of a certain radius.
 - The wheels have a rotary encoder sensor on it - which outputs how many rpm the wheel is rotating at.
 - For simplicity, we can assume that the Robot is moving at constant speed.
### Tasks
#### First item:
 - Create publisher node - Publishes to the topic ("/rpm").
 - Rpm is a constant value of your choice which represents the sensor value.<br>
_HINT: We have no idea how fast the robot is going - Unless we account for the wheel size_

#### Second Item:
 - This second node Subscribes to the /rpm topic.
 - Calculates speed of robot based on wheel size.
 - Publishes to topic /speed.<br>
_HINT: Speed is measured in m/s_


## Mini Project 2:

## Mini Project 3:

## Structure


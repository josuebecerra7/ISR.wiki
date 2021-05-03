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

_In Summary: You are creating 2 nodes - One publishes value (of rpm) - Second node subscribes to the value of rpm and publishes calculated speed._

### Solution
For solution check [Solution Mini Project 1](https://github.com/josuebecerra7/ISR/wiki/Solution-Mini-Project-1)

## Mini Project 2: ROS Launch File Build



## Mini Project 3: ROS Service
![project3](https://github.com/josuebecerra7/ISR/blob/main/p3.png)
You will make two nodes.
* One Node which acts like a client which sends the request of an angle to turn the camera.
* Another node, which takes in the request and sends back a response which will be an image that the robot takes after moving the camera to the angle specified.

Since we do not have a real robot and have not learned about making robots work in simulation, we are just going to have some pre-taken images which are named by an angle and return one of these images based off the request.
* These images are made available to you in the resources folder.It may be helpful to spend some time thinking about what message types would be ideal for our request and response in this project
## Structure


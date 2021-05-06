This repository contains 3 mini projects using [ROS](http://wiki.ros.org/) from the Intelligent Systems and Robotics module from [Leeds Beckett University](https://en.wikipedia.org/wiki/Leeds_Beckett_University).
## Table of contents:
- [Mini Project 1: ROS Publishers and Subscribers](#mini-project-1--ros-publishers-and-subscribers)
  * [Scenario](#scenario)
  * [Tasks](#tasks)
    + [First item:](#first-item-)
    + [Second Item:](#second-item-)
  * [Solution](#solution)
- [Mini Project 2: ROS Launch File Build](#mini-project-2--ros-launch-file-build)
  * [Solution](#solution-1)
- [Mini Project 3: ROS Service](#mini-project-3--ros-service)
  * [Review of Instructions](#review-of-instructions)
  * [Tips](#tips)
- [Mini Project 4: ROS Actions](#mini-project-4--ros-actions)
  * [Scenario](#scenario-1)
  * [Build Actions](#build-actions)

# Mini Project 1: ROS Publishers and Subscribers
## Scenario
We have a mobile robot (A mars Rover for example)
 - The Robot has wheels of a certain radius.
 - The wheels have a rotary encoder sensor on it - which outputs how many rpm the wheel is rotating at.
 - For simplicity, we can assume that the Robot is moving at constant speed.
## Tasks
### First item:
 - Create publisher node - Publishes to the topic ("/rpm").
 - Rpm is a constant value of your choice which represents the sensor value.<br>
_HINT: We have no idea how fast the robot is going - Unless we account for the wheel size_

### Second Item:
 - This second node Subscribes to the /rpm topic.
 - Calculates speed of robot based on wheel size.
 - Publishes to topic /speed.<br>
_HINT: Speed is measured in m/s_

_In Summary: You are creating 2 nodes - One publishes value (of rpm) - Second node subscribes to the value of rpm and publishes calculated speed._

## Solution
For solution check [Solution Mini Project 1](https://github.com/josuebecerra7/ISR/wiki/Solution-Mini-Project-1)

# Mini Project 2: ROS Launch File Build
Create a [Launch File](https://github.com/josuebecerra7/ISR/wiki/ROS-Architecture-and-Concepts#launch-file) for Project 1.

## Solution
For solution check [Solution Mini Project 2](https://github.com/josuebecerra7/ISR/wiki/Solution-Mini-Project-2)


# Mini Project 3: ROS Service
![project3](https://github.com/josuebecerra7/ISR/blob/main/p3.png)
You will make two nodes.
* One Node which acts like a client which sends the request of an angle to turn the camera.
* Another node, which takes in the request and sends back a response which will be an image that the robot takes after moving the camera to the angle specified.

Since we do not have a real robot and have not learned about making robots work in simulation, we are just going to have some pre taken images which are named by an angle and return one of these images based off the request.
* These images are made available to you in the resources folder.It may be helpful to spend some time thinking about what message types would be ideal for our request and response in this project.

## Review of Instructions
In this project, you will be creating a service client node and a service server node.
* The service client will make a request to the server for our robot to turn the camera the desired angle, and our request server will process the request and issue a response,which should be the image at that angle.
* This image will be chosen from a selection of pre taken images which you can download from the resources section.<br>
As an additional challenge once, the client has received the response. It will go ahead and display the image in an image display window so, the user can see the image that came in.
## Tips
* One of the easiest ways to implement this is using the OpenCV library which comes installed with your Python3 on Ubuntu 20.
* You can utilize the CV2 and CV Bridge functionalities such as converting an image message to a CV2 image andusingCV2 to create a display window for your image.
* Save your images folder in your scripts folder within your package.
* If in doubt use [ROS wiki](http://wiki.ros.org/)


# Mini Project 4: ROS Actions
## Scenario
* We have a robot that we want to travel to a certain point.
* We want updates about how far away it is from the point.
* We want feedback about how long it took to travel to the point ( By setting a threshold distance).

## Build Actions
Actions are made of 3 Attributes: Where Service files have a request and response. <br>
Actions on the other hand have:
* A Goal – In this case, a Point.
* Feedback – in this case the Distance to cover.
* Result – Referring to the Duration of Travel.




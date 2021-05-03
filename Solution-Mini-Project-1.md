![Rover Wheels](https://mars.nasa.gov//imgs/mars2020/rover/Mars2020_callouts_legs_and_wheels.gif)
# Speed Calculation 
The first item will publish the Revolutions per minute (rpm) so the
second item will be able to calculate the speed of the robot.\
After knowing the diameter of the wheels, it is
possible to calculate the circumference of it:<br>
```math
            circumference = π * r^2 
```
where <br> 
```
            r = 0.2625 m
```
   
The speed must be returned in m/s, therefore the rpm must be converted to revolutions per seconds (rps): <br>

```math
rps = (60rps/1rpm) * rpm
```


Finally it is possible to calculate the speed of the robot in m/s: <br>
```math
speed = circumference/rps
```
# Results
Results after publishing the topic /rpm and subscribing to the topic:

|     |                    |    
|:----|:------------------:|
| rpm |    speed (m/s)     |     
| 50  | 0.1803961406553514 |    
| 100 | 0.3607922813107028 |  
| 250 | 0.9019807032767571 |  
|     |                    |     

# Codes
The files for this mini-project are found in:
```
ISR/catkin_ws/src/project_1/scripts
```

# Speed Calculation 

The first item will publish the Revolutions per minute (rpm) so the
second item will be able to calculate the speed of the robot.\
After knowing the diameter of the wheels, it is
possible to calculate the circumference of it:<br>
            circumference = *π* \* *r*<sup>2</sup> <br>
where <br> 
            r = 0.2625 m.

![Rover Wheels](https://mars.nasa.gov//imgs/mars2020/rover/Mars2020_callouts_legs_and_wheels.gif)
   
The speed must be returned in m/s, therefore the rpm must be converted to revolutions per seconds (rps): <br>
$$rps = \\dfrac{60rps}{1rpm} \* rpm$$

```math
SE = \frac{\sigma}{\sqrt{n}}
```

Finally it is possible to calculate the speed of the robot in m/s: <br>
*s**p**e**e**d* = *c**i**r**c**u**m**f**e**r**e**n**c**e*/*r**p**s*

# Results
Results after publishing the topic /rpm and subscribing to the topic:

|     |                    |    
|:----|:------------------:|
| rpm |    speed (m/s)     |     
| 50  | 0.1803961406553514 |    
| 100 | 0.3607922813107028 |  
| 250 | 0.9019807032767571 |  
|     |                    |     

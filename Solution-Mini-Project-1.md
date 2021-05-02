# Speed Calculation 

The first item will publish the Revolutions per minute (rpm) so the
second item will be able to calculate the speed of the robot.\
After knowing the diameter of the wheels, it is
possible to calculate the circumference of it:<br>
$circumference = \pi * r^2$ 
where <br>
$r = 0.2625$ m.
![Rover Wheels](https://mars.nasa.gov//imgs/mars2020/rover/Mars2020_callouts_legs_and_wheels.gif)

The speed must be returned in m/s, therefore the rpm must be converted
to revolutions per seconds (rps): $$rps = \dfrac{60rps}{1rpm} * rpm$$

Finally it is possible to calculate the speed of the robot in m/s:
$$speed = circumference / rps$$

# Results {#results .unnumbered}

The results after publishing the topic /rpm and subscribing to the topic
/speed are shown in Table [1].

::: {#fig:tab1}
  ----- -------------------- -- -- --
  rpm       speed (m/s)            
  50     0.1803961406553514        
  100    0.3607922813107028        
  250    0.9019807032767571        
                                   
  ----- -------------------- -- -- --

  : Results obtained when publishing 50, 100 and 250 rpm
:::

[\[fig:tab1\]]{#fig:tab1 label="fig:tab1"}

  [1]: #fig:wheel {reference-type="ref" reference="fig:wheel"}
  [1]: #fig:tab1 {reference-type="ref" reference="fig:tab1"}
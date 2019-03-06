# Lab 6 - Simple Robot Sensing and Movement

# By: Chris Sanders and Brad Ballard

# Summary
The primary goal of this lab was to utilize sensors to actuate motors appropriately in a small robot. Specifically, an arduino board was programed with parameters and hooked up to two infrared sensors. The sensors would relay voltages to the arduino and the robot would respond appropriately.

# Materials


1x SparkFun RedBoard


1x Arduino Robot from BAE 305 Lab 1



![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/1.jpg)


2x Infrared Sensors (built in to robot chassis)


1x Micro USB Cord


Arduino Program on Laptop PC


Length of Black Electrical Tape


Tabletop


Tile Floor



# Assembly Procedures

First, the voltages of each sensor were recorded while over the table top, over the tile floor, or over a flashlight.  These values were used to determine the voltage value to use when distinguishing between surfaces.


The two infrared sensors were hooked up to a Breadboard and connected to the arduino in a previous lab. The main assembly tasks we had to do for this lab were all programing. For each part of the lab, the arduino board was hooked up to the computer and the following programs were coded and downloaded onto the board. 


Part 1 IV


For this part, we wrote the following code in order to read the values coming in from the sensors.  The values were then printed in the serial monitor.



![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/2.png)


Part 1 V


Next, the program was modified to actually “use” the incoming sensor input.  This took form in the printing area.  The values were compared with a base voltage that would differentiate whether the sensor was over the tile or over the black tape.  The if-else functions in the code below are used to print an X before the sensor value if it is over tape and an O before the sensor value if it is over the tile floor.



![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/3.png)


Part 2 VI


Next, the code used to actually control the motors was written.  The previous code was commented out and was pushed out of view for part 2.  The first section of the code sets up the variables to pins that will be used to control the speed and direction of the motors.  All of the digital write commands command either standby to turn on the H-bridge to power the motors or control one of the input commands (AIN1/BIN1 or AIN2/BIN2) which control the motor’s direction.  The analog write commands control the pulse width modulation (PWM) (frequency of crests and troughs in the square voltage output wave) and thus control the speed of the motors.


First off, the code was modified and tested several times to see how the inputs would change physical travel speed.  Speeds were timed on a 10 foot straight line course.  These results are listed in the Test Results section.

Slow PWMs: 70    



![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/4.png)


Medium PWMs: 140



![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/5.png)


Fast PWMs: 225 

![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/6.png)


The slowest possible speed that the robot would move under its own power was also determined, listed in the Test Results section.



Part 2 IX


The robot was then programmed to drive in a square by use of trial and error to determine the values that would make it do ninety-degree turns.  Delays were added so that the robot would complete straight line travel as well.



![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/7.png)


Part 2 X


Again, trial and error was used to determine the proper times to put in for delays so that the robot would travel forward and then back 10 feet.  Some knowledge was used from the first timing trials.  



![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/8.png)


Part 2 XII


Finally, the last code was written to make the robot drive straight for five feet (just by placing the robot there to begin with) and then stop at the line of electrical tape.  The sensor values were read again for this code and were converted to voltage values again so that they could be compared to the known surface voltage values found in for 1 for each sensor.  The values were then utilized in a comparatively large if-else statement which stopped the robot if the values were above the voltage cutoff to sense that the robot was on tape and have the robot continue moving if not yet there.



![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/9.png)


![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/IMG_1041.MOV)


# Test Equipment


1x Fluke Digital Multimeter


1x Stopwatch



# Test Procedures

For the most part, see Assembly Procedures above.  Arduino was used to test and was changed on the fly to find appropriate values.  To clarify,in the first part of this lab we took measurements of the responding voltage outputs as the sensors were placed over various surfaces and lighting parameters using the Fluke DMM.

In the second part of the lab, we used the stopwatch to determine how long it took for the robot to travel 10 feet for each speed level.

To find the slowest possible speed that the robot could travel and move its own weight, we used trial and error.

# Test Results

The Table below provides the results for the sensor values on various surfaces:



![](https://github.com/csandersc142/BAE305-Sp19-Lab6/blob/master/10.png)


At a value of 70 for the PWM inputs, the slow speed traveled 10 tiles or feet in 52 seconds.

At a value of 140 for the PWM inputs, the medium speed traveled 10 tiles or feet in 15 seconds.

At a value of 225 (the maximum) for the PWM inputs, the fast speed traveled 10 tiles or feet in 8.15 seconds.

Question 2: For the slowest possible speed of the robot, we found that it took a PWM value of 45.  We found this by trial and error.

Our robot ended up performing all checkpoints with the TA as expected.  This included making sure that the readings for part 1 were coming out correctly, showing that the robot could drive in a square, showing that the robot could drive straight and reverse 10 feet, and making sure that the robot came to a stop over the masking tape at the end of part 2.

For the proper coding of outputs and the numbers needed for the outputs, as these were technically test results from trial and error, see Assembly Procedures above.

Question 1:  The value we used to differentiate between floor (lower than 3.5V) and tape (higher than 3.5V) was 3.5V.  After analyzing the above table, we realized that 3.5V was near the middle of the voltage values for floor and tape for both sensors, allowing for greater simplicity and ease while coding (harder to make mistakes).



# Discussion

Several important decisions took place during this lab in order to achieve good results.  First, selecting the value of 3.5 volts to compare between tile and tape was very intuitive.  This is because using a value that would work for both sensors allowed us to only worry about one value while coding.  This reduced the possibility of error and also made it easier to focus on learning the functionalities of arduino and of our robot.  This meant that our robot was at least highly likely to be reading and processing the sensor data correctly so that we wouldn’t have to worry about that part of the codes when troubleshooting other sections.

During this lab we also used the adhesive backing on our breadboard and on the smaller breadboard to fasten them to the robot.  This was not clearly mentioned that we can remember during construction of the robot.  This helped to again minimize room for error in parts of the system that we did not want to be troubleshooting while trying to learn how arduino and the robot can work together.

Finally, one of the things we realized after completing this lab is that our last code could have been improved.  Our “if” section actually told the robot when to stop and our “else” section told our robot to keep going if it wasn’t supposed to stop yet.  Unfortunately, since it is written this way, the code is run through all the way most of the time instead of just skipping the second part if “if” was actually the condition being met most of the time.  This likely would make the arduino run slightly slower, which could probably cause lagging of a more complex code or system was being developed.  Simply switching the placement of the sections in “if” and “else” would alleviate this concern.  On the other hand, our code might be a tiny fit faster at stopping since it runs the stop code first as long as it isn’t bogged down in code.

Again note that the order of the code in something this simple and small would not really matter; mostly what matters is if the code was very, very large in comparison.

One last thing we learned is that the motors and wheels are not built equally, leading to some slight curvature in path travel over time.  Dissimilar PWM inputs for the motors in the correct proportions would correct this issue; however, our curve was not all that bad so it was not needed at this point in time.


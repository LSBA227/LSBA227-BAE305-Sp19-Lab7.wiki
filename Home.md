# Lab 7 - Sensors and Feedback Control
# By: Lukas Banhidy and AJ Smith
# Summary
The goal of this lab was to utilize the robot previously built in Lab 2 in conjunction with Arduino codes written in the previous lab to create one continuous loop that would drive the robot around the U-shaped track, complete a 180 degree turn and follow the track back to the beginning for one lap. In order for the robot to be successful, it must complete two laps on the track.

![](https://github.com/LSBA227/LSBA227-BAE305-Sp19-Lab7/blob/master/lab7Track.jpg)

# Materials
The main material used in this lab was the completely assembled robot, which consisted of the chassis assembly, two line followers, two motors and wheels, two bread boards, and an Arduino Uno board. Additionally, Arduino programing software was used to code the robot 
# Assembly Procedures
Coming into the lab, the robot was already assembled according to the instructions from Lab 2. From there, the only "assembly" was typing codes and uploading it to the Arduino on board of the robot. A majority of this code was reused from the previous lab and was modified and compiled together to make one continuous loop for it to follow the path.
# Test Procedure
The first test needed to be completed was ensuring the Line Follower sensor values for the tile and black tape were correct from the previous lab. The next step was testing the robots ability to track the tape by having it follow the black tape on the straight portions as well as the turns by adjusting speed and sensor values. The final step involved testing the robot's ability to complete the 180 degree turn by testing the robot stopping at the top of the U and turning around and sensing the tape again to continue back on the track.
# Test Results
The result of all the smaller tests was a complete code that allowed the robot to complete the track, turn back, and continue to follow the track repeatedly. We successfully completed the two laps necessary to get a pass for the lab, however our robot would have continued to follow the track as long as we wanted it to. An outside factor we discovered in our testing was that the back of the robot is back heavy and sometimes would require the addition of weight to the front to prevent the rear stud from severely dragging on the tape and causing issues with turns.

![](https://github.com/LSBA227/LSBA227-BAE305-Sp19-Lab7/blob/master/lab7codetop.png)
![](https://github.com/LSBA227/LSBA227-BAE305-Sp19-Lab7/blob/master/lab7codebottom.png)

# Discussion
This lab was fairly straightforward and easy once we found the necessary values for the line followers and made the small corrections needed for the robot to successfully detect the tape and the tile. As we tested our speed, we based our speed on the current sensor readings because the readings frequently changed as the robot traveled on the path and we incurred issues with the incremental changes of speed based on these readings. The incremental changes made the robot shake furiously as it moved because of the changing speeds to each motor. Another priority for our robot was to keep our robot traveling smoothly around the turns and not zigzagging or "ping ponging" along the track as it moved. To prevent this, we had our sensors search for the tile and correct itself once it detected the tape, allowing the robot to keep a fairly straight path and make small adjustments in the straight path areas and conduct smooth turns that drove the machine back to sensing tile rather than the black tape. For our coding, we utilized "if" and "else if" statements to allow us to have multiple groups be tested together in order to have readings from both sensors be constantly checked. This allowed the Arduino to micromanage the direction of the robot so it could maintain a straight path but quickly make the necessary changes to follow the turns and then return to straight travels. We also included a delay in one "else if" statement so that when the robot detected the tape with both sensors, it would execute a zero-turn for the specified turn and follow the path back.

![](https://github.com/LSBA227/LSBA227-BAE305-Sp19-Lab7/blob/master/lab7straight.jpg)
![](https://github.com/LSBA227/LSBA227-BAE305-Sp19-Lab7/blob/master/lab7-180.jpg)
![](https://github.com/LSBA227/LSBA227-BAE305-Sp19-Lab7/blob/master/lab7turn.jpg)
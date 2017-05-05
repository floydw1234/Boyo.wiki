# EECS 113 
# Processor HW/SW Interface


## Midterm Proposal


### Team 25: Boyo
### Tomohiro Ohkubo - 27466929
### William Floyd - 24489458

#### 1. Project Description and Features
Using the PYNQ-Z1 board, our goal is to create an autonomous obstacle-avoiding robot that traverses around a designated area, such as a living room, and maps out the relative location of all obstacles--such as walls, couches, or even a PlayStation. This is done with an ultrasonic sensor and a servo motor, rotating and scanning its surroundings and storing what it senses in its memory. For example, in a two-dimensional array of 10 units by 10 units, the robot would stop in the center of one of any 100 square units to scan left to right for a full 180˚ of range and marks down any objects that it sees within 0.5 units to √2 units of range. This robot would then move onto an open, adjacent unit-square to repeat the process again (scan area, locate objects, and move on) until all 100 unit-squares are mapped. 

#### 5-Week Plan
Week 6: Because of the lack of pynq support, we are forced to find workarounds for the HC-SR04 and servo peripherals. Our goal for the end of this week is to have all of the sensors working so we can start building and the device.

Week 7: Our goal for the seventh week is to work out and implement a way for our servo and HC-SR04 sensor to work in tandem to scan an area around the device and store the data into an array on the PYNQ board.

Week 8: Attach wheels and car frame to the PYNQ device and make it mobile. This will require us to rework our mapping algorithm to include the change in position associated with the newly acquired movement. 

Week 9: Continue to implement the changes in algorithms that are dependent on the movement of the car as well as debug things that are wrong with the device.

Week 10:  Debug and make the final touches on the way the device moves as well as work on the documentation and website for our presentation.


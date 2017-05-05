# EECS 113 
# Processor HW/SW Interface


## Midterm Proposal


### Team 25: Boyo
### Tomohiro Ohkubo - 27466929
### William Floyd - 24489458

#### 1. Project Description and Features

    Using the PYNQ-Z1 board, our goal is to create an autonomous obstacle-avoiding robot that traverses around a designated area, such as a living room, and maps out the relative location of all obstacles--such as walls, couches, or even a PlayStation. This is done with an ultrasonic sensor and a servo motor, rotating and scanning its surroundings and storing what it senses in its memory. For example, in a two-dimensional array of 10 units by 10 units, the robot would stop in the center of one of any 100 square units to scan left to right for a full 180˚ of range and marks down any objects that it sees within 0.5 units to √2 units of range. This robot would then move onto an open, adjacent unit-square to repeat the process again (scan area, locate objects, and move on) until all 100 unit-squares are mapped. 




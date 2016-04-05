# Basic overview

The SCARA arm's motion is controlled using a ROS based control system. 
The control system relies on the MoveIt package to perform motion planning of the arm. 
The implementation of the arm using MoveIt consists of a couple main parts: 

1. The robot model (the MoveIt package relies on an URDF model of the robot to do its calculations)
2. The hardware interface (the MoveIt package needs to connect to the arm to control it, but also the current state of the arm needs to be send back to the MoveIt package)
3. The control interface (clients need to connect to the arm to use it)

To start on the implementation of the arm, first a basic model of the robot is made to perform basic testing. 
Eventually, this model will be replaced by a more elaborate model containing more visual (and more importantly collision) data. 
An overview of the interfaces used between MoveIt, the hardware and our clients are given in the next sections. 

# MoveIt overview

The MoveIt package has one central part: the move_group. This piece of software basically ties together a wide variety of software and information. 
An overview of the data going in and coming out of the move_group can be found below. 

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/MoveItComponents.png)

# Hardware interface

**_TODO_**

# Control interface

**_TODO_**

### Kop 3

* Punt 1
* Punt 2
* Punt 3

1. num 1
2. num 2
3. num 3

**Bold**
_italic_
`mono`

[link](http://www.google.nl/)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [**System Requirements**](#system-requirements)
- [System engineering](#system-engineering)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)

# **System Requirements**
First a set of requirements is made and discussed with the customer to get a better view of how the project will be. These requirements are divided in mechanical, electrical, and software parts. 

**Mechanical**

*	The system will be mounted on a frame to hold the robot arm.
*	The system will have a space to place an object of 300x300x300 mm.
*	The movement over the surface will be done with a SCARA arm.
*	The SCARA arm will get a third axis to move in three dimensions. 
*	A demo end-effector will be placed to demonstrate the robot.
*	The end effector will have a fifth axis for following objects with radius. 
*	A 3d vision sensor will be used to scan the object.
*	The maximum weight of the arm will be 5 kg which is given by customer. 

**Electrical**

*	The robot will have 5 dynamixel RX-64 motors to power the arm.
*	The input for the RX-64 motors is 12-18.5V (recommended 14.8V)
*	A computer will control the system.

**Software**

*	To control the robot, the robot will be programmed in ROS Indigo.
*	Linux Ubuntu operating system will be used to drive ROS Indigo.
*	The programming language will be c++.
*	For documentation an online github will be used. 
 


# System engineering

System engineering is used to get an overview of the project and for understanding complexity. Making a system divided in subsystems makes it possible to zoom in into details of the project and it will give an helicopter view from the project in global lines. 
For making a system a virtual machine on the computer is used for running the software, which is Rhapsody. This runs on Windows XP. Rhapsody is a program with tools which makes it possible to make block diagrams of the system. The language used for this system is called SysML.

**First global physical block diagram for set up:**

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/global%20block%20diagram.png)

**Process:**

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/process%20digitaal.PNG)

**Global electrical block diagram**

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/global%20electrical%20setup.jpg)


![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing ROS & Git](#installing-ros-&-git)
- [Installing ROS workspace](#installing-ros-workspace)


<!-- END doctoc generated TOC please keep comment here to allow auto update -->


***
## Installing ROS & Git
Start with installing ROS Indigo:
[install ROS indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)

install git:

`$ sudo apt-get install git gitk git-gui`

## Installing ROS workspace
Clone the github repository (home directory preferred):

`$ git clone --recursive https://github.com/MinorAR/Fontys_SCARA_Arm.git`

## Install dependencies & compile
From the base directory (Fontys_SCARA_Arm). 

`$ rosdep install --from-path . --ignore-src --rosdistro=indigo`

`$ catkin_make`

## Install dynamixel_hr
This library is necessary for the connection to the dynamixels. 

From the base directory (Fontys_SCARA_Arm): 

`$ cd additional_code/dynamixel_hr`

`$ sudo python setup.py install`

`$ rm -rf build/`

## Add yourself to the dialout group
Otherwise you will get errors when connecting to the arduino / dynamixels

Replace USER with your username, log out and log in to make this effective!

`$ sudo adduser USER dialout`

## To be able to edit the code on the Arduino
[Install rosserial for the Arduino IDE](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup)
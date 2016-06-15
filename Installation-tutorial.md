![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing ROS & Git](#installing-ros-&-git)
- [Installing ROS workspace](#installing-ros-workspace)
- [Install dependencies & compile](#install-dependencies-&-compile)
- [Install DynamixelSDK](#install-dynamixelsdk)
- [Install dynamixel_hr](#install-dynamixel_hr)
- [Add yourself to the dialout group](#add-yourself-to-the-dialout-group)
- [To be able to edit the code on the Arduino](#to-be-able-to-edit-the-code-on-the-arduino)
- [Running the software on hardware](#running-the-software-on-hardware)
- [Running the software in simulation (Gazebo)](#running-the-software-in-simulation-gazebo)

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

## Install DynamixelSDK
Move to the SDK directory (from the base directory Fontys_SCARA_Arm):

`$ cd additional_code/DynamixelSDK/`

Follow [this tutorial](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/wiki/3.2.2-Linux) to install the library.

## Install dynamixel_hr
This library is necessary for the connection to the dynamixels. 

From the base directory (Fontys_SCARA_Arm): 

`$ cd additional_code/dynamixel_hr`

`$ sudo python setup.py install`

`$ sudo rm -rf build/`

## Add yourself to the dialout group
Otherwise you will get errors when connecting to the arduino / dynamixels

Replace USER with your username, log out and log in to make this effective!

`$ sudo adduser USER dialout`

## To be able to edit the code on the Arduino
[Install rosserial for the Arduino IDE](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup)

## Running the software on hardware

`$ roslaunch roslaunch scara_setup_bringup scara_setup.launch`

## Running the software in simulation (Gazebo)

`$ roslaunch roslaunch scara_setup_bringup scara_setup.launch sim:=true`



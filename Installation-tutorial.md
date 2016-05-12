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

`$ sudo apt-get install git`

## Installing ROS workspace
Clone the github repository (home directory preferred):

`$ git clone --recursive https://github.com/MinorAR/Fontys_SCARA_Arm.git`

Make the Catkin workspace:

`$ catkin_make`

Source the install file:

`$ source /opt/ros/indigo/setup.bash`

## Installing ROS packages
Install Openni camera and launch packages:

`sudo apt-get install ros-indigo-openni-camera ros-indigo-openni-launch`

Note: for Kinect 1 it can be that you have to follow steps 1-3 from this [guide](http://www.20papercups.net/programming/kinect-on-ubuntu-with-openni/) to install Openni

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Installing ROS](#installing-ros)
- [Load model in ROS](#load-model-in-ros)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


***
## Installing ROS & Git
Start with installing ROS Indigo:
[install ROS indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)

install git:

`$ sudo apt-get install git`

## Installing ROS workspace
First source the install file:

`$ source /opt/ros/indigo/setup.bash`

Go to the directory where the workspace must be placed (default is home/):

`$ cd <location for workspace>`

make the catkin_ws directory:

`$ mkdir -p ~/catkin_ws/`

Goto the directory that is just created: 

`$ cd ~/catkin_ws/`

Clone the github repository:

`$ git clone https://github.com/MinorAR/Fontys_SCARA_Arm.git`

Make the Catkin workspace:

`$ catkin_make`





## Load model in ROS
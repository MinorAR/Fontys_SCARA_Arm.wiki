<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)

# Description

The SCARA arm is based on 3 parallel revolute joints. 
With this configuration the SCARA arm has 3 degrees of freedom (x, y, rz). 
Current applications of SCARA arms involve mainly pick and place applications. 
This particular SCARA arm is based on 3 dynamixel RX-64 servos, and will be controlled using ROS.

The SCARA arm will be extended during the project with a:

* Z axis (linear control of some sort)
* Additional dynamixel motor on the effector (to allow for ry)

The complete setup at the end of the project will be 5DOF (x, y, z, rz, ry) leaving only the rotation around the axis of the effector (x) constrained. 

# Pictures

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/SCARA_pic_1.png)

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/SCARA_pic_2.png)

# Dimensions

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/scaradimensions.png)

# Specifications motors

Type: Dynamixel MX-64

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Dynamixel_MX-64-spec.png)

# Additional information 

* [Hardware control system](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Hardware-control-system)
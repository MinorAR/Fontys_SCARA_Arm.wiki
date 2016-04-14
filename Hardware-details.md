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

# Additional materials supplied by Fontys

Besides the SCARA arm some other materials are available within Fontys, an overview of those materials is given below to verify they are suitable for our application. 

## Linear guide

| **Type:**              | THK SKR33__A (Where XX is the length code) |
| ---------------------- | ------------------------------------------ |
| **Available strokes:** | 195mm & 395mm							  |


# Breakdown of work

The mechanical work to be done to make the existing SCARA arm suited for the desired application can be broken down into some subtasks: 

* Design a linear axis to allow for motion in the z axis (preferably based on existing components)
* Design an extension to the arm to allow for motion around the y axis (preferably based on the same type of motors already used)
* Design a frame to mount the system and the objects that needs processing
* Design a mount for the vision sensor

Besides the mechanical work some electrical work needs to be done as well (since it is not much and closely related to the mechanical work it is listed here)

* Refurbish the existing arm (some connections are broken)
* Design a cable guide for the linear motion
* Design a simple connection system (for example: 1 USB cable & 1 mains connection) to the entire setup

# Additional information 

* [[Hardware control system documentation|Hardware-control-system-documentation]]
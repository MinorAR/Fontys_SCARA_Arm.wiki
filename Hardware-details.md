<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Description](#description)
- [Pictures](#pictures)
- [Dimensions](#dimensions)
- [Specifications motors](#specifications-motors)
- [Additional materials supplied by Fontys](#additional-materials-supplied-by-fontys)
  - [Dynamixel AX-12](#dynamixel-ax-12)
  - [Linear guide](#linear-guide)
  - [Linear encoder](#linear-encoder)
- [Breakdown of work](#breakdown-of-work)
- [Additional information](#additional-information)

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

Type: Dynamixel MX-64 / MX-64AT
Communication: TTL

IMPORTANT NOTICE: The motors have an internal 1:2 gear ratio to the arm!

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Dynamixel_MX-64-spec.png)

[More information](http://support.robotis.com/en/product/dynamixel/mx_series/mx-64.htm) MX-64

[More information](http://support.robotis.com/en/product/dynamixel/mx_series/mx-64at_ar.htm) MX-64AT 

# Additional materials supplied by Fontys

Besides the SCARA arm some other materials are available within Fontys, an overview of those materials is given below to verify they are suitable for our application. 

## Dynamixel AX-12

Type: Dynamixel AX-12+
Communication: TTL

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Dynamixel_AX-12-spec.png)

[More information](http://support.robotis.com/en/product/dynamixel/ax_series/dxl_ax_actuator.htm)

This motor will be used to control Ry, so will only be loaded with the end effector (for the demonstrator this will be something like a paint brush). 

Analysis:

* Motor runs on the same communication interface as the MX-64's so it can be chained
* Motor strength and speed are more than sufficient for the end effector

## Linear guide

Type: THK KR33 06 A 500L
Motor: Paravex RS240B

Specifications linear guide:

| Spec | Value | Unit |
| :--- | :---: | :--- |
| Stroke | 400 | mm |
| Lead | 6 | mm |
| Shaft diameter | 10 | mm |
| Axial load | 1790 | N |
| Ma | 166 | Nm |
| Mb | 166 | Nm |
| Mc | 428 | Nm |
| Speed | 470 | mm /s | 

Specifications motor:

| Spec | Value | Unit |
| :--- | :---: | :--- |
| Low speed torque | 0.39 | Nm |
| Permanent current at low speed | 6 | A |
| Supply voltage with loaded motor | 28 | V |
| Definition speed | 3000 | rpm |

Analysis: 

* Static load of the arm is 38.3 N, so the linear guide is strong enough
* Static load moment of arm is ± 17.4 Nm, so the linear guide is strong enough 
* Necessary torque of the motor is T = F * (lead / (2 * pi * 0.9)); 0.9 is the estimated efficiency of a ball screw unit, using F = 50 for safety margin, T = 0.05 Nm so the motor is strong enough
* No controllers are available within Fontys for the supplied motor

Conclusion:

* The linear guide is suitable for this project
* It might be a better solution to swap the motor for (for example) another dynamixel MX-64 because this connects to the motor control chain directly

## Linear encoder

Encoder: Heidenhain LS403C [More information](http://www.heidenhain.nl/nl_NL/documentatie-informatief/infobase/)

Controller: Heidenhain signal converter [More information](http://www.heidenhain.nl/nl_NL/documentatie-informatief/infobase/)

Specifications (of total unit):

| Spec | Value | Unit |
| :--- | :---: | :--- |
| Power supply | 5 | V |
| Output levels | TTL | |
| Measuring length | 420 | mm | 
| Resolution | 0.02 | mm | 
| Accuracy | ±0.005 | mm |

This encoder is a linear incremental encoder which outputs two current signals. The controller is a PCB which converts these current signals to a quadrature encoder signal on TTL level. 

Analysis: 

* The encoder can be used, together with for example an arduino to connect it to the ROS pc
* Downside is that the encoder is not absolute which calls for additional hardware

Conclusion: 

* An absolute encoder is preffered, however when this is not desired by the customer due to the higer cost, this encoder is suitable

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
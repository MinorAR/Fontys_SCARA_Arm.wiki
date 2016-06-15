![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)

#Contents of Wiki
* [Home](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki)
* [Vision & Surface](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Vision-&-Surface-detection)
  * [PCL_capturing documentation](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/PCL_capturing-documentation)
  * [PCL_filtering documentation](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/PCL_filtering-documentation)
  * [PCL_extraction documentation](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/PCL_extraction-documentation)
* [Mechanical design](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Mechanical-design)
* [Scara arm hardware](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/SCARA-arm-hardware)
* [Hardware details](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Hardware-details)
  * [Hardware control system design](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Hardware-control-system-design)
  * [Hardware control system documentation](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Hardware-control-system-documentation)
* [Safety requirements](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Safety-Requirements)
* [System integration](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/System-integration)
* [Installation tutorial](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Installation-tutorial)

***
# Fontys SCARA Arm wiki!

![](https://github.com/MinorAR/Fontys_SCARA_Arm/raw/master/img/SCARA_pic_2.png)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Global flowchart](#global-flowchart)
- [Project information](#project-information)
- [Project context](#project-context)
- [Project goals](#project-goals)
  - [Optional Project goals:](#optional-project-goals)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction
This project is within the minor Adaptive Robotics for the Fontys university of applied sciences engineering department in Eindhoven (the Netherlands) as part of the Composite Automation System (C.A.S.)

[Information poster](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Poster-fontys-MinorAR.pdf)

For the software in ROS are several projects found which have a overlap with this project such as [Scan n plan](http://rosindustrial.org/scan-n-plan/) and [Bezier](https://github.com/ros-industrial-consortium/bezier).
From the [Scan n plan](http://rosindustrial.org/scan-n-plan/) website there are a few images which is also applicable for this adaptive robotics project:
![](http://static1.squarespace.com/static/51df34b1e4b08840dcfd2841/t/55b3d1cfe4b07dd5b896ad78/1437848023721/?format=750w)
![](http://static1.squarespace.com/static/51df34b1e4b08840dcfd2841/t/55b3d1f5e4b0edbb36a4ac7c/1437848066183/?format=750w)

# Global flowchart

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/flowchartVS.png)

# Project information
The [Project team](https://github.com/orgs/MinorAR/teams/scara-arm-team) consist of one Automotive , one Mechanical and  three Mechatronics students (bachelor of engineering, third years).
The division of tasks is as follows:

| Subproject | Teammembers |
| --- | --- | 
| SCARA arm | [JRikken](https://github.com/JRikken) (Mechatronics) |
| Vision & Contours | [ruudvd](https://github.com/ruudvd) & [woutkanters](https://github.com/woutkanters) (Mechatronics) |
| System integration | [lorenzjanssen](https://github.com/lorenzjanssen) (Mechanical) & [CVH96](https://github.com/CVH96) (Automotive) |

For more information about the minor Adaptive Robotics: [Minor Adaptive Robotics information](http://minoradaptiverobotics.nl/)

# Project context
The process is about making products with composite materials which require a complex producing method which costs a lot of time. So the first question was: which part of this process can be automated with the available material the robotics lab? The following parts of process were interesting for this project which are: product polishing, cleaning the surface of the mold, and putting a gel coat.
The purpose of this project is to deliver a working demonstrator that is able to detect a certain object and follow the surfaces. A scara robotic arm is given to use for this goal. An extra axis is needed to be able to reach all over the object. To detect the object a vision system will be designed.

# Project goals
* [ ] A working SCARA arm which is capable to follow XYZ (+R(z/y/z)) coordinates controlled by ROS
* [ ] A system which is capable to convert an object to a pointcloud and turn this pointcloud into a movement plan for the end effector.
* [ ] A clear overview of the system and making sure the various components can be adjusted separately and not changing the whole. Also a calculation of the dynamic features of the SCARA arm.

## Optional Project goals:
* [ ] Modular effector & control software capable of regulating the pressure delivered by the effector.
* [ ] Create a safety system which is capable to recognize and detect body parts and adjust the movement of the robot arm.
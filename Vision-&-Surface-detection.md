![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Hardware abstraction model](#hardware-abstraction-model)
  - [Sensor layer](#sensor-layer)
  - [Pointcloud layer](#pointcloud-layer)
  - [Hardware layer](#hardware-layer)
- [Comparison 3D sensor](#comparison-3d-sensor)
  - [Comparison scoring table](#comparison-scoring-table)
  - [Asus XtionPro Live](#asus-xtionpro-live)
  - [Microsoft Kinect 2.0](#microsoft-kinect-20)
  - [Stereolabs ZED](#stereolabs-zed)
- [3D sensor placing](#3d-sensor-placing)
  - [on the arm or on the frame?](#on-the-arm-or-on-the-frame)
  - [Alternative](#alternative)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction
For this project is a 3D vision sensor needed to generate a pointcloud that is needed for following surfaces with the Scara arm. We consider a few sensors which are available from the Fontys Mechatronics lectorate.

# Hardware abstraction model

For the hardware abstraction model of the vision part of the project, the following parts are used:

| [Sensor layer](#sensor-layer) | [Pointcloud layer](#pointcloud-layer) | [Filtering](#filtering) | [Extraction](#extraction) |[Hardware layer](#hardware-layer) |
| --- | --- | --- | --- | --- |
| Kinect 1 (Openni) | [PCL_capturing](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/PCL_capturing-documentation) | [PCL_filtering](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/PCL_filtering-documentation) | [PCL_extraction](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/PCL_extraction-documentation) | [SCARA moveit](https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Hardware-control-system-design)|
| Asus Xtion (Openni) | 

## Sensor layer

For the modularity of the system there is a seperate sensor layer so the that a kinect 1, xtion or any other ROS compatible vision sensor for pointclouds can be used.

## Pointcloud layer

The software will be written in a cpp programm and uses the [Pointcloud library](http://docs.pointclouds.org/1.0.1/index.html) and uses the publish and subscribe of ROS.

![](http://www.pointclouds.org/assets/images/contents/logos/pointcloudlibrary_logo.png)

## Hardware layer

For controlling the hardware, see the hardware control documentation on this wiki.

# Comparison 3D sensor

[Source](http://rosindustrial.org/news/2016/1/13/3d-camera-survey)

## Comparison scoring table
Score 1-5

| 3D camera | Depth Range | 3D resolution | ROS drivers | **Total** |
| --- | --- | --- | --- | --- |
| **Multiplier:** | 4 | 3 | 3 | - |
| [XtionPro live / Kinect 1](#asus-xtionpro-live) | 3(12) | 3(9) | 4(12) | 33 |
| [Kinect 2](#microsoft-kinect-20) | 4(16) | 3(9) | 2(6) | 31 |
| [ZED stereocamera](#stereolabs-zed) | 2(8) | 4(12) | 3(9) | 29 |

## Asus XtionPro Live
![ASUS® XtionPro™ Live](http://static1.squarespace.com/static/51df34b1e4b08840dcfd2841/t/5699636e1c121004ba2524be/1452893039087/?format=200w)

| Info | Data |
| --- | --- |
| Type: | Structured light | 
| Depth Range: | 0.8 to 3.5 m |
| 3D Resolution: | 640 x 480 | 
| RGB Resolution: | 1280 x 1024 |  
| Frame Rate: | 30 |
| fps Latency: | ~1.5 frames | 
| FOV: | 58° H, 45° V |  
| Physical dims: | ~180x40x25 mm (head) | 
| Interface: | USB 2.0 |
| Notes: | Similar internals to the Xbox Kinect 1.0. |

## Microsoft Kinect 2.0
![Microsoft® Kinect™ 2.0](http://static1.squarespace.com/static/51df34b1e4b08840dcfd2841/t/56996b391a5203aa7d499cb8/1452895036930/?format=200w)

| Info | Data |
| --- | --- | 
| Type: | Time of flight | 
| Depth Range: | 0.5 to 4.5 m | 
| 3D Resolution: |  512 x 424 | 
| RGB Resolution: |  1920 x 1080 | 
| Frame Rate: | 30 |  
| fps Latency: | 20 ms minimum | 
| FOV: |  70° H, 60° V | 
| Physical dims: | ~250x70x45 mm (head) |
| Interface: | USB 3.0 |
| Notes: |  Latency with ROS is multiple frames. Active cooling. | 

## Stereolabs ZED
![Stereolabs® ZED™](http://static1.squarespace.com/static/51df34b1e4b08840dcfd2841/t/569d37dd3b0be35eb45deb7d/1453144045683/?format=200w)

| Info | Data |
| --- | --- | 
| Type: | Embedded stereo |
| Depth Range: | 1.5 to 20 m |
| 3D Resolution: | 2208 x 1242 max |
| RGB Resolution: | 2208 x 1242 max |
| Frame Rate: | 15 fps at max res, 120 fps at VGA res. |
| fps Latency: | 1 frame |
| FOV: | 96° H, 54° V |
| Physical dims: | 175x30x33 mm |
| Interface: | USB 3.0 |
| Notes: | Latency not confirmed. |

# 3D sensor placing

## on the arm or on the frame?
The camera can be mounted on two different positions. One is somewhere on the frame (fixed position) and the other is on the SCARA arm (moveable position). To be able to see the whole object we need to mount the camera onto the SCARA arm. Then we can move the camera around the object and map the all surfaces. As you can see in the picture below, we cant see the whole object if the camera is at a fixed position.

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Blindspots_Vision.png)

## Alternative

On the [Bezier](https://github.com/ros-industrial-consortium/bezier/tree/indigo-devel/bezier_library/doc#how-b%C3%A9zier-works) github is good example of the principle of surface following.

![](https://github.com/ros-industrial-consortium/bezier/blob/indigo-devel/bezier_library/doc/mesh_slicing.png)
[source](https://github.com/ros-industrial-consortium/bezier/tree/indigo-devel/bezier_library/doc#3-number-of-slices)


![](https://github.com/ros-industrial-consortium/bezier/blob/indigo-devel/bezier_library/doc/mesh_normals.jpg)
[source](https://github.com/ros-industrial-consortium/bezier/tree/indigo-devel/bezier_library/doc#4-mesh-normals)






![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Global flowchart](#global-flowchart)
- [Vision & surface detection software design](#vision-&-surface-detection-software-design)
- [Hardware abstraction model](#hardware-abstraction-model)
  - [Sensor layer](#sensor-layer)
  - [Pointcloud layer](#pointcloud-layer)
  - [Slicer](#slicer)
  - [Pathplanner](#pathplanner)
  - [Hardware layer](#hardware-layer)
- [Comparison 3D sensor](#comparison-3d-sensor)
  - [Comparison scoring table](#comparison-scoring-table)
  - [Asus XtionPro Live](#asus-xtionpro-live)
  - [Microsoft Kinect 2.0](#microsoft-kinect-20)
  - [Stereolabs ZED](#stereolabs-zed)
- [3D sensor placing](#3d-sensor-placing)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction
For this project is a 3D vision sensor needed to generate a pointcloud that is needed for following surfaces with the Scara arm. We consider a few sensors which are available from the Fontys Mechatronics lectorate.

# Global flowchart

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/flowchartVS.png)

# Vision & surface detection software design

For the software in ROS are several projects found which have a overlap with this project such as [Scan n plan](http://rosindustrial.org/scan-n-plan/) and [Bezier](https://github.com/ros-industrial-consortium/bezier).
From the [Scan n plan](http://rosindustrial.org/scan-n-plan/) website there are a few images which is also applicable for this adaptive robotics project:
![](http://static1.squarespace.com/static/51df34b1e4b08840dcfd2841/t/55b3d1cfe4b07dd5b896ad78/1437848023721/?format=750w)
![](http://static1.squarespace.com/static/51df34b1e4b08840dcfd2841/t/55b3d1f5e4b0edbb36a4ac7c/1437848066183/?format=750w)

# Hardware abstraction model

| [Sensor layer](#sensor-layer) | [Pointcloud layer](#pointcloud-layer) | [Slicer](#slicer) | [Pathplanner](#pathplanner) |[Hardware layer](#hardware-layer) |
| --- | --- | --- | --- | --- |
| Kinect 1 | ROS pcl cpp program | ROS cpp program | ROS cpp program | SCARA moveit |
| Asus Xtion | 
| ZED stereocamera | 

## Sensor layer

For the modularity of the system there is a seperate sensor layer so the that a sensor can be replaced.

## Pointcloud layer

The software will be written in a cpp programm and uses the [Pointcloud library](http://docs.pointclouds.org/1.0.1/index.html)

![](http://www.pointclouds.org/assets/images/contents/logos/pointcloudlibrary_logo.png)

## Slicer

On the [Bezier](https://github.com/ros-industrial-consortium/bezier/tree/indigo-devel/bezier_library/doc#how-b%C3%A9zier-works) github is good example of the principle we want to use in this project.

![](https://github.com/ros-industrial-consortium/bezier/blob/indigo-devel/bezier_library/doc/mesh_slicing.png)
[source](https://github.com/ros-industrial-consortium/bezier/tree/indigo-devel/bezier_library/doc#how-b%C3%A9zier-works)
## Pathplanner

Also on the [Bezier](https://github.com/ros-industrial-consortium/bezier/tree/indigo-devel/bezier_library/doc#4-mesh-normals) github is a nice example to find for the point for a pointplanner.

![](https://github.com/ros-industrial-consortium/bezier/blob/indigo-devel/bezier_library/doc/mesh_normals.jpg)
[source](https://github.com/ros-industrial-consortium/bezier/tree/indigo-devel/bezier_library/doc#3-number-of-slices)
## Hardware layer

For controlling the hardware, the data is send to Moveit package of the scara hardware

# Comparison 3D sensor

[Source](http://rosindustrial.org/news/2016/1/13/3d-camera-survey)

## Comparison scoring table
Under Construction

| 3D camera | Depth Range | 3D resolution | **Total** |
| --- | --- | --- | --- | --- |
| **Multiplier:** | 4 | 3 | - |
| [XtionPro live / Kinect 1](#asus-xtionpro-live) | 3(12) | 3(9) | 21 |
| [Kinect 2](#microsoft-kinect-20) | 4(16) | 3(9) | 25 |
| [ZED stereocamera](#stereolabs-zed) | 2(8) | 4(12) | 20 |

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






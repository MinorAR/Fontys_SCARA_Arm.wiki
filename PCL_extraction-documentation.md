![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Global flowchart](#global-flowchart)
- [Code breakdown](#code-breakdown)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction
When the pointcloud is captured and filtered there must be a tool path extracted.

# Global flowchart
The extraction algorithm works as follows:

1. When the PCL_filtering is finished it can start. 
2. A normal direction of every point is calculated, is uses a algorithm from the pcl library.  
3. Converting the input cloud to a search cloud and set the Y direction to zero.
4. then a kdtree is build for a nearest neighbour search further in the program.
5. Inside two for loops a path is made and with the kdtree there will be searched for the nearest neighbour of the path and from the nearest point the Y coordinate is extracted from the input cloud (not search cloud) also a visualisation is made of the points.
6. when the for loops are finised the node wil wait for ros to shut it down.

After the extraction the visualization it looks like this image:

![PCL_extraction](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Screenshot%20from%202016-06-09%2013:09:58.png)

# Code breakdown
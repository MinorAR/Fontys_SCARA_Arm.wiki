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
  * It uses a boolean from the ros parameter server, if filtering is finished it sets the boolean to true and the extraction node knows then it can start.

2. A normal direction of every point is calculated, is uses a kdtree from the pcl library.  
  * [More information](http://pointclouds.org/documentation/tutorials/normal_estimation.php#normal-estimation)

3. Converting the input cloud to a search cloud and set the Y direction to zero.
  * The Y direction is not needed because the path is in the XZ plane.

4. then a kdtree is build for a nearest neighbor search further in the program.
  * With a kdtree it is possible to do quick searching for the nearest points.

5. Inside two for loops a path is made.
  * and with the previously created kdtree there will be searched for the nearest neighbor of the path and from the nearest point the Y coordinate is extracted from the input cloud (not search cloud).
  * The normal direction of the nearest point is added to the needed position.
  * A visualisation is made of the points and send as a pose to moveit.

6. when the for loops are finised the node wil wait for ros to shut it down.

After the extraction the visualization it looks like this image:

![PCL_extraction](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Screenshot%20from%202016-06-09%2013:09:58.png)

# Code breakdown
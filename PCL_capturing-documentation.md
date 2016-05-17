![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Global flowchart](#global-flowchart)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction
The pointcloud has to be captured and processed in the pcl_capturing node.

# Global flowchart
The program is within a for loop to execute the steps 4 times (on different positions).

1. Move to goal position with Moveit signal.

2. Call callback to capture pointcloud from subscribed topic.

3. Rough pass through filter

4. Transform pointcloud by transform from camera.

5. Merge pointclouds.

6. Publish pointcloud to topic.

Next loop






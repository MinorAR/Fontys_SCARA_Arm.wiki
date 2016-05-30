![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction
After the PCL_capturing the pointcloud will be filtered, this is necessary to filter out data which is needed and to lower the pointcloud size for faster processing.

# Global flowchart
1. Subscribe to topic and wait for PCL_capturing is finished.
2. Pass through filter.
3. Statistical outlier removal filter.
4. voxel grid filter.
5. publish pointcloud. 

# Code breakdown

 
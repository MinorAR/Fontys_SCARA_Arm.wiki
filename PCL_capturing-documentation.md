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

#Code breakdown

Main loop:

`int main(int argc, char **argv)`

Init ros node with the name pointcloud_capturing, start the ros nodehandle (n_).

```
//Initiate ROS`
ros::init(argc, argv, "pointcloud_capturing");
//  ros::NodeHandle n_;
```

Start service to position arm

```
// start service to position arm
  ros::ServiceClient client = n_.serviceClient<pcl_capturing::position_request>("/request_position");
  pcl_capturing::position_request srv;
```
Set the finished status to false on the ros parameter server (so pcl_filtering can`t start untill pcl_capturing is finished)

``
 // set finish status to false
  ros::param::set("pcl_capturing/finished", false);
``

Print a message on the terminal that pcl_capturing is started

`
std::cerr << "start pcl_capturing" << std::endl;
`

init the ros publisher to publish on a ros topic, int this case /pointcloud_captured

``
// init pointcloud publisher
  ros::Publisher pub_ = n_.advertise<pcl::PointCloud<pcl::PointXYZ> > ("pointcloud_captured", 1, true);
``

define arrays for the four arm positions
````````
// positions for arm to move to
  double posX[] = {-0.155, 0, 0, 0};
  double posY[] = {0.992, 1, 1, 1};
  double posZ[] = {0.5, 0.5, 0.7, 0.7};
  double oriX[] = {0, 0, 0, 0};
  double oriY[] = {0, 0, 0, 0};
  double oriZ[] = {0, 0, 0, 0};
  double oriW[] = {1, 1, 1, 1};
````````

make pointers and define variables

``````
 // make pointcloud pointer and wait for message on input topic.
  sensor_msgs::PointCloud2::ConstPtr input_cloud; 

  // init variables
  pcl::PointCloud<pcl::PointXYZ> cloud_pass, cloud_tf, cloud_merged;
  pcl::PointCloud<pcl::PointXYZ>::Ptr cloud_converted (new pcl::PointCloud<pcl::PointXYZ>);
`````` 

Init objects for pass-through filter, ros time and transformlistener

```````
// init objects
  // init passthrough filter
  pcl::PassThrough<pcl::PointXYZ> pass_through_filter;
  // time for transform
  ros::Time now;
  // transform object
  tf::TransformListener listener;
```````



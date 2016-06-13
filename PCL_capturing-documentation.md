![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Global flowchart](#global-flowchart)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction
For scanning a object the arm will be moved to four positions with this package and on that four position pointclouds will be captured, roughly filtered, transformed and merged by this pcl_capturing node.

# Global flowchart
The program is within a for loop to execute the steps four times (on different positions).
Steps in for loop:

1. Move to goal position with Moveit signal.
  * For move is a pose needed which contains xyz data and xyzw (quaternion) orientation data.

2. Capture pointcloud.
  * Here is one pointcloud message on the input topic captured to a pointxyz variable.

3. Rough pass through filter.
  * This filters the points that a laying to far from the camera to be part of the workspace.

4. Transform pointcloud by transform from camera.
  * The poincloud is transformed here with target frame /world, so that all pointclouds are positions relative to the world.

5. Merge pointclouds.
  * Here are the pointclouds points added to one pointcloud.

6. Publish pointcloud to pointcloud_captured topic.
  * The merged pointcloud is published to the output.

The result of a scan is like the following image:

![PCL_capturing](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Screenshot%20from%202016-06-09%2013:08:11.png)

#Pointcloud explanation 

A pointcloud is a standard for storing points in space. In this project the pointXYZ standard is used which only stores XYZ coordinates and not also RGB information like the Pointcloud2 standard.
The pointXYZ standard is as following:

```````````````````
# .PCD v0.7 - Point Cloud Data file format
VERSION 0.7
FIELDS x y z
SIZE 4 4 4
TYPE F F F
COUNT 1 1 1
WIDTH 3010
HEIGHT 1
VIEWPOINT 0 0 0 1 0 0 0
POINTS 3010
DATA ascii
-0.6749562 0.98427832 0.17665471
-0.67524374 0.99178362 0.17804694
-0.68682039 1.008459 0.17632549
-0.68468779 1.0109618 0.17673516
-0.6755718 1.0159538 0.17294535
-0.67276222 1.0200241 0.17610835
-0.67581958 0.98566812 0.1854752
-0.67508268 0.99201691 0.18456641
-0.68943757 1.0099485 0.18278503
```````````````````

As you can see it begins with standard information and ends with XYZ coordinates.

#Dependencies 

The following dependencies are needed for the pcl_capturing package:

`````
roscpp 
rospy 
std_msgs 
message_runtime
geometry_msgs
`````

To run the package with a Asus xtion the [openni2_launch](http://wiki.ros.org/openni2_launch) and openni2_camera (or openni for kinect 1) are needed to run the package, in the scara_setup_bringup package is a launchfile called scara_setup_pcl.launch where all packages will be launched that are needed.


#Launchfile breakdown

This piece of launchfile is included by the topic, it starts the node and set the input to /camera/depth/points topic (openni2 default topic)

````````
<launch>
<node
        name="pcl_capturing"
        pkg="pcl_capturing"
        type="pcl_capturing"
        output="screen"
        args="input:=/camera/depth/points">
</node>
</launch>
````````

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

```
// set finish status to false
ros::param::set("pcl_capturing/finished", false);
```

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

Check if ros node can run, while that is true run for loop.

```
// main for loop while ros node is ok  
  while (ros::ok())
  {
```

make for loop that loops four times, one for every position, and print on the terminal which goal (0-3).

````
// run four times to capture four pointclouds
  	for (int i = 0; i < 4; i++)
  		{
  		std::cerr << "Move to goal: " << i << std::endl;
````

send a request to the service for positioning the arm and get feedback if there a error.

````````````
// move to goal
		srv.request.pose.position.x = posX[i];
		srv.request.pose.position.y = posY[i];
		srv.request.pose.position.z = posZ[i];
		srv.request.pose.orientation.x = oriX[i];
		srv.request.pose.orientation.y = oriY[i];
		srv.request.pose.orientation.z = oriZ[i];
		srv.request.pose.orientation.w = oriW[i];
		if(!client.call(srv))
			{
			ROS_INFO("There was some error on the service call");
			}
````````````

Wait for a message from the MoveGroupActionResult for max 50 seconds, print if goal is reached then sleep for 7 seconds because the linear axle rolls out (move group action result is given within a specified tolerance)

`````
// sleep /wait to reach position
		ros::topic::waitForMessage<moveit_msgs::MoveGroupActionResult>("/move_group/result", ros::Duration(50.0));
		std::cerr << "Goal Reached: " << i << std::endl;
  		sleep(7);
`````

Now the position is reached and will be waited for max 5 seconds for a input pointcloud on the input topic

```
// position reached, capture pointcloud now
		// wait for input cloud for 5 sec
		input_cloud = ros::topic::waitForMessage<sensor_msgs::PointCloud2>("input", ros::Duration(5.0));
```

Now the pointcloud2 type will be converted to cloud_converted of type pointXYZ

```
// convert pointcloud2 to pointxyz
    		//pcl::fromPCLPointCloud2(*input_cloud, *cloud_converted);
		pcl::fromROSMsg(*input_cloud, *cloud_converted);
```

now the converted cloud will be filtered by a rough pass-through filter because point further away are not necessary and will processing time later on.

`````````
// (rough) pass through filter
    		pass_through_filter.setInputCloud (cloud_converted);
    		pass_through_filter.setFilterFieldName ("x");
    		pass_through_filter.setFilterLimits (-1,1);
    		pass_through_filter.setFilterFieldName ("y");
    		pass_through_filter.setFilterLimits (-1,1);
    		pass_through_filter.setFilterFieldName ("z");
    		pass_through_filter.setFilterLimits (-1,1);
   		pass_through_filter.filter (cloud_pass);
`````````

Now the roughly filtered pointcloud will be transformed according to the camera position. first the transform time will be set to moment when executed in ros, then there will we waited for a transform for max 5 seconds and if a transform is found the pointcloud will be transformed.

``````
// set now (ros::Time) for transform pointcloud
		now = ros::Time::now();
		// wait max 5 sec for transform
    		listener.waitForTransform("/world", "/camera_link", now, ros::Duration(5.0));
    		// transform pointcloud
    		pcl_ros::transformPointCloud ("/camera_link", cloud_pass , cloud_tf, listener);
``````

After the transform of the pointcloud it can be merged with the other pointclouds, if the cloud_merged is empty it will take over the transformed pointcloud otherwise it will add the cloud to it.

``````````
	// merge pointcloud
        	if (cloud_merged.points.size () == 0)
    			{
			cloud_merged = cloud_tf;
    			std::cerr << "first cloud" << std::endl;
    			}
    		else
    			{
    			cloud_merged += cloud_tf;
    			std::cerr << "cloud added" << std::endl;
    			}
``````````

Now the pointcloud can published to the pointcloud_captured topic. and the for loop ends here and will loop for the next position.

```
	// publish pointcloud
    		pub_.publish (cloud_merged);
    		}
```

When the for loop has done four cycles it will print a finished message and set it finished parameter on the ros parameter server to true so the pcl_filtering can start. after that it waits for ros to shut it down.

``````
std::cerr << "PCL_capturing Finished" << std::endl;
	// set finish status to true
  	ros::param::set("pcl_capturing/finished", true);
        // wait for ros to shutdown this node
	ros::waitForShutdown();	
  }
``````









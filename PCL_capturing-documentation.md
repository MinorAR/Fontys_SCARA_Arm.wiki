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

Init ros node with the name pointcloud_capturing, start the ros nodehandle (n_) and start a multi threaded spinner (4, for every position one)

````
//Initiate ROS`
ros::init(argc, argv, "pointcloud_capturing");
//  ros::NodeHandle n_;
ros::MultiThreadedSpinner spinner(4); // Use 4 threads
````

Print a message on the terminal, and start a for loop to move to four positions and capture the pointclouds with a pcl_capturing class Object.

``````````  
std::cerr << "start pcl_capturing" << std::endl;
for (int i = 0; i < 4; i++)
{
std::cerr << "Move to goal: " << i << std::endl;
// move to goal
sleep(10.0);
//Create an object of class PCL_capturing that will take care of everything
PCL_capturing Object;
spinner.spin();
}
``````````

While the ros node can run spin the main loop:

````
while (ros::ok())
{
  ros::spinOnce();
}
````

##Class breakdown

Define the class PCL_capturing and subscribe to the "input" topic and publish a pointxyz pointcloud on the pointcloud_captured topic.

```````````
class PCL_capturing
{
public:
  PCL_capturing()
  {
    // Create a ROS subscriber for the input point cloud
    sub_ = n_.subscribe("input", 1, &PCL_capturing::callback, this);
    // Publish to pointcloud_captured topic
    pub_ = n_.advertise<pcl::PointCloud<pcl::PointXYZ> > ("pointcloud_captured", 1, true);
    //ros::spin();
  }
```````````

Now we break down the code of the callback function, this callback function is called by the ROS subscribe.

``````
  void callback(const pcl::PCLPointCloud2ConstPtr& input)
  {
    pcl::PointCloud<pcl::PointXYZ>::Ptr cloud_converted (new pcl::PointCloud<pcl::PointXYZ>);
    std::cerr << "callback" << std::endl;
    // get transform position of camera
    ros::Time now = ros::Time::now();
``````

Now the pointcloud2 is converterted to pointxyz, which doesn`t have the rgbd information only xyz coordinates 

``
    // convert pointcloud2 to pointxyz
    pcl::fromPCLPointCloud2(*input, *cloud_converted);
``

After the converting the pointcloud will be filtered (roughly) to filter out points that are not necessary

`````````
    // (rough) pass through filter
    pass_through_filter.setInputCloud (cloud_converted);
    pass_through_filter.setFilterFieldName ("x");
    pass_through_filter.setFilterLimits (-2,2);
    pass_through_filter.setFilterFieldName ("y");
    pass_through_filter.setFilterLimits (-2,2);
    pass_through_filter.setFilterFieldName ("z");
    pass_through_filter.setFilterLimits (0,3);
    pass_through_filter.filter (cloud_pass);
````````

Then the pointcloud needs to be transformed because the camera moves, Ros will wait for 5 seconds for the transform.

```
   // transform pointcloud
    listener.waitForTransform("/camera_link", "/world", now, ros::Duration(5.0));
    pcl_ros::transformPointCloud ("/camera_link", cloud_pass , cloud_tf, listener);
```
After transforming the pointcloud it will be merged into one pointcloud (cloud_merged)

```````````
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
````````````

When the pointcloud is filtered there are some points which are filtered out or point which are out of range of the camera en become Not a Number (NaN), we will remove these points

```
    //remove NAN points from the cloud
    std::vector<int> indices;
    pcl::removeNaNFromPointCloud(cloud_merged,cloud_merged, indices);
```

Now the pointcloud is finished it can be published to the cloud_merged topic

``
    // publish data
    pub_.publish (cloud_merged);//merged);
``

When pointcloud is published there is a check which waits for shutdown when the four pointclouds are captured and print information to the terminal.

``````````````
    count++;
    // shutdown thread
    if (count < 4)
    {
    	ros::param::set("/pcl_capturing/finished", false);
	ros::shutdown();
    }
    else
    {
     	std::cerr << "cloud_merged published: " << cloud_merged << std::endl;
  	std::cerr << "pcl_capturing finished" << std::endl;
	ros::param::set("/pcl_capturing/finished", true);
        ros::waitForShutdown();
    }
  }
```````````````
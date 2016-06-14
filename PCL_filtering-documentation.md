![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Global flowchart](#global-flowchart)
- [Code breakdown](#code-breakdown)
  - [Main function](#main-function)
  - [cloud_cb (callback) function](#cloud_cb-callback-function)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction
After the PCL_capturing the pointcloud will be filtered, this is necessary to filter out data which is needed and to lower the pointcloud size for faster processing.

# Global flowchart
1. Subscribe to topic and wait for PCL_capturing is finished.
  * It uses a boolean from the ros parameter server, if capturing is finished it sets the boolean to true and the filtering node knows then it can start.
2. Pass through filter.
  * This filters points between the given input, points that lay outside these parameters it will remove.
3. Statistical outlier removal filter.
  * From a pointcloud scan you will have some noise on the pointcloud. what this filter does, it computes the mean distance from a point to all its neighbors. By assuming that the resulted distribution is Gaussian with a mean and a standard deviation, all points whose mean distances are outside an interval defined by the global distances mean and standard deviation can be considered as outliers and trimmed from the dataset.

  * Here a example video on youtube:

  * [![Removing outliers from noisy data](http://img.youtube.com/vi/RjQPp2_GRnI/0.jpg)](https://youtu.be/RjQPp2_GRnI)

4. voxel grid filter.
  * This filter down samples the pointcloud for faster processing.
  * [![Downsampling a point cloud using voxel grids](http://img.youtube.com/vi/YHR6_OIxtFI/0.jpg)](https://youtu.be/YHR6_OIxtFI)

5. publish pointcloud. 

After the filtering you should see a difference between the captured pointcloud and the filtered pointcloud.

![PCL_filtering](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Screenshot%20from%202016-06-09%2013:09:03.png)

# Code breakdown
## Main function
Init ros node with the name pcl_filtering and init nodehandle nh.
`````
int main (int argc, char** argv)
{
  // Initialize ROS
  ros::init (argc, argv, "pcl_filtering");
  ros::NodeHandle nh;
`````
Subscribe to input topic with callback to cloud_cb, and define publisher to publish to output_filtered topic.
`````
  // Create a ROS subscriber for the input point cloud
  ros::Subscriber sub = nh.subscribe("input", 1, cloud_cb);
  // Create a ROS publisher for the output point cloud
  pub = nh.advertise<pcl::PointCloud<pcl::PointXYZ> > ( "output_filtered", 1, true);
`````
Check if ros node can still run and spin.
`````
  while (ros::ok())
        {
                ros::spinOnce();
        }
}
`````
## cloud_cb (callback) function

cloud_cb (cb = callback) will filter the pointcloud. define nodehandle object and define pointclouds, and convert input to pointxyz type.

``````````
void cloud_cb(const pcl::PCLPointCloud2ConstPtr& input)
{
  ros::NodeHandle nh;
  pcl::PointCloud<pcl::PointXYZ>::Ptr cloud_converted (new pcl::PointCloud<pcl::PointXYZ> );
  pcl::PointCloud<pcl::PointXYZ>::Ptr cloud_pass (new pcl::PointCloud<pcl::PointXYZ>);
  pcl::PointCloud<pcl::PointXYZ>::Ptr cloud_stat (new pcl::PointCloud<pcl::PointXYZ>);
  pcl::PointCloud<pcl::PointXYZ>::Ptr cloud_voxel (new pcl::PointCloud<pcl::PointXYZ>);

  // convert pointcloud2 to pointxyz
  pcl::fromPCLPointCloud2(*input, *cloud_converted);
```````````
Define start and finish booleans and get parameters from ROS parameter server and check if the filtering may start. 
````````````````````
  bool start;
  nh.getParam("/pcl_capturing/finished" , start);
  bool finished;
  nh.getParam("/pcl_filtering/finished" , finished);

  if (start == false && finished == false)
  {
	std::cerr << "pcl_filtering: start signal NOT received" << std::endl;
  	return;
  }
  else if (cloud_converted == 0)
  {
        std::cerr << "pcl_filtering: input is empty" << std::endl;
	return;
  }
  else
  {
        std::cerr << "pcl_filtering: start" << std::endl;
  }
````````````````````
Write message to terminal, apply passthrough filter with parameter from ros parameter server (to adjust parameters without recompiling the programm) 

```````````````````````
  std::cerr << "PointCloud before filtering: " << cloud_converted->width * cloud_converted->height << " data points." << std::endl;

  //pass through filter
  float xmin, xmax, ymin, ymax, zmin, zmax;
  nh.getParam("/pcl_filtering/xmin", xmin);
  nh.getParam("/pcl_filtering/xmax", xmax);
  nh.getParam("/pcl_filtering/ymin", ymin);
  nh.getParam("/pcl_filtering/ymax", ymax);
  nh.getParam("/pcl_filtering/zmin", zmin);
  nh.getParam("/pcl_filtering/zmax", zmax);

  pcl::PassThrough<pcl::PointXYZ> pass_through_filter;
  pass_through_filter.setInputCloud (cloud_converted);

  pass_through_filter.setFilterFieldName ("x");
  pass_through_filter.setFilterLimits (xmin, xmax);
  pass_through_filter.setFilterFieldName ("y");
  pass_through_filter.setFilterLimits (ymin, ymax);
  pass_through_filter.setFilterFieldName ("z");
  pass_through_filter.setFilterLimits (zmin, zmax);
  pass_through_filter.filter (*cloud_pass);
```````````````````````

To filter noise out of the pointcloud a statistical outlier filter is used. [More information](http://pointclouds.org/documentation/tutorials/statistical_outlier.php#statistical-outlier-removal)

```````
  //statistical ourlier removal filter
  pcl::StatisticalOutlierRemoval<pcl::PointXYZ> stat;
  stat.setInputCloud (cloud_pass);
  stat.setMeanK (50);
  stat.setStddevMulThresh (1.0);
  stat.filter (*cloud_stat);
```````

A voxelgrid filter will be applied to reduce the amount of points with a grid of points 1cm from each other. [More information about voxel grid](http://pointclouds.org/documentation/tutorials/voxel_grid.php)

`````
  //voxel grid filter
  pcl::VoxelGrid<pcl::PointXYZ> voxel;
  voxel.setInputCloud(cloud_stat);
  voxel.setLeafSize(0.01f, 0.01f, 0.01f);
  voxel.filter(*cloud_voxel);
`````

The filtering is done now, a info message is sent and the cloud will be published and the finished parameter is set to true and the node is waiting for shutdown.

``````````
  std::cerr << "PointCloud after filtering: " << cloud_voxel->width * cloud_voxel->height << " data points." << std::endl;

  // Publish the data
  pub.publish(cloud_voxel);
  ros::param::set("/pcl_filtering/finished", true);

  // wait for shutdown
  ros::waitForShutdown();
}
``````````




 
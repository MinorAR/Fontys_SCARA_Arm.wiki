![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Basic overview](#basic-overview)
- [MoveIt overview](#moveit-overview)
- [Control interface](#control-interface)
- [Hardware interface](#hardware-interface)
  - [Robot feedback](#robot-feedback)
  - [Robot control](#robot-control)
    - [Implementation based on the _dynamixel_meta_controller_ package](#implementation-based-on-the-_dynamixel_meta_controller_-package)
    - [Implementation based on _ros_control_](#implementation-based-on-_ros_control_)
- [Breakdown of work](#breakdown-of-work)
- [Simulation](#simulation)
  - [The model](#the-model)
  - [The bringup package](#the-bringup-package)
  - [The control package](#the-control-package)
  - [The MoveIt package](#the-moveit-package)
  - [Kinematics plugin](#kinematics-plugin)
- [Current state](#current-state)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Basic overview

The SCARA arm's motion is controlled using a ROS based control system. 
The control system relies on the MoveIt package to perform motion planning of the arm. 
The implementation of the arm using MoveIt consists of a couple main parts: 

1. The robot model (the MoveIt package relies on an URDF model of the robot to do its calculations)
2. The hardware interface (the MoveIt package needs to connect to the arm to control it, but also the current state of the arm needs to be send back to the MoveIt package)
3. The control interface (clients need to connect to MoveIt to use it)

To start on the implementation of the arm, first a basic model of the robot is made to perform basic testing. 
Eventually, this model will be replaced by a more elaborate model containing more visual (and more importantly: collision) data. 
An overview of the interfaces used between MoveIt, the hardware and the arm's clients are given in the next sections. 

# MoveIt overview

The MoveIt package has one central part: the move_group. This piece of software basically ties together a wide variety of software and information and will generally be the point where we need to connect most of our custom software. 
An overview of the data going in and coming out of the move_group can be found below. 

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/MoveItComponents.png)

# Control interface

Various options can be used to connect clients to the move_group, but for this application cartesian path planning looks promising. 

# Hardware interface

Looking at the interface with the hardware it is important to note that there are two distinctly different parts we need to take care of: 

1. Receiving information about the robot
2. Controlling the robot

More information about these tasks is given below. 

## Robot feedback

The robot has to send back feedback about its current configuration to the move_group for it to be able to now where it is at what time. This is done in two parts: joint states and robot state. Joint state tells something about the individual joints, where robot state tells something about the entire robot (tf). 

## Robot control

The move_group connects to the hardware using a _FollowJointTrajectoryAction_ interface. 
This interface is supplied by an action server which basically receives information about the desired state (position or effort) of a group of joints. 
This information then has to be distributed over the individual joints, which each have an individual controller.
There are a couple of ways to connect hardware to MoveIt using this interface, the following are interesting for our application: 

1. Create a complete custom solution
2. Use the _dynamixel_meta_controller_ package 
3. Use the _ros_control_ package

For now, point of focus will be option two and three, because it will give the possibility to reuse existing ROS packages, and will therefore save us valuable time. These two options will be discussed in detail below. 

### Implementation based on the _dynamixel_meta_controller_ package

In this case the dynamixel meta controller is used as the main action server to execute joint trajectory actions coming from the move_group. This means that the following needs to be created by us: 

1. A controller package 'posing' as a dynamixel position controller which controls the linear axis
2. Translator nodes which translate the joint states from dynamixel_msgs/JointState to control_msgs/JointState

Pro's: 

* Quicker start up time: the dynamixel controllers should work 'out of the box' with MoveIt (that is, if we create the translator nodes for the joint states)

Con's:

* The control system will only work with the dynamixel based SCARA arm, for other motors we probably need to swap the meta controller as well

### Implementation based on _ros_control_

In this case we use the joint trajectory action software supplied by the ros_controllers package. We have to set this up in combination with the dynamixel controllers for the dynamixel controlled joints, and with a custom controller for the linear axis. The idea behind the _ros_control_ package is that standardized packages are supplied to control (for example) positions. These standardized controllers are connected to the actual hardware using a hardware abstraction layer. 

Pro's: 

* Connection to the hardware is based on an hardware abstraction layer which makes the control code more reusable
* A similar setup (using dynamixel motors) is built by TU Darmstadt: [see here](https://github.com/tu-darmstadt-ros-pkg/hector_small_arm_common), so ros_control is proven to work with dynamixel motors
* A plugin is available to connect the control software to gazebo

Con's: 

* An additional layer is inserted between the dynamixel motors and move_group, so the system will be a bit more complex 

# Breakdown of work

Desired end result of the control system will be a system that can perform the following tasks: 

* Purely simulate the system's operation
* Merge simulation with real vision data (to do soft testing of new products)
* Physical control of the hardware

# Simulation

The setup will be simulated using Gazebo. Since the choice was made for a ros_control based implementation, it was best to set up the simulation first since we can then dry test the ros_control structure and move_group settings. To move to the hardware, all we need to do is add a hardware abstraction layer on the place of gazebo, and we should end up with a working system. 

## The model

When simulating the setup, first thing needed is a model of the setup. This model contains visual information about the robot as well as collision information used by the simulation software (and MoveIt). The robot model was made using the SolidWorks URDF exporter plugin which exports an URDF model of the robot from a SolidWorks assembly. After exporting some edits were made to make the model more suitable for simulation and MoveIt: 

* A dummy link was added to mount the setup (MoveIt apparently does not like a root link with an inertia)
* A dummy link was added to the tip of the effector (after all, we want to plan where the tip goes)

Some notes on exporting the URDF

* Sometimes the exporter does not properly recognize the axes of the joints. You can specify them yourself using SolidWorks reference geometry
* Be sure to add minimum maximum information and maximum speed and effort. If you dont do this simulation will not work!
* Keep everything lower case, ROS does not like upper case
* If you export the URDF it is placed in a description package, but this is based on the old rosbuild system. It is best to convert this to catkin so the package can then be set as a dependency lowering the risk on future errors (a matter of opinion tough) 

## The bringup package

The bringup package contains launch files which start either: 

* The robot and corresponding controllers in simulation mode
* The robot and corresponding controllers in hardware mode

## The control package

The control package contains everything to set up the controllers. This is generally done using a joint trajectory controller which is spawned by a controller spawner. This controller spawner also spawns controllers for the subsequent joints of the joint trajectory controller. 

The robot state publisher and joint state publisher are also spawned using this package. 

## The MoveIt package

The MoveIt package contains all MoveIt information and is generated by the moveit setup wizzard. When creating the package the controller for the robot should be manually registered with MoveIt using the controllers.yaml and launch files. 

Notes: 

* Dont forget to remap the joint states topic if you are using robot namespaces!

## Kinematics plugin

For now, two plugins are installed and tested: 

* KDL (the default plugin)
* TRAC-IK (supposed to be faster and more reliable)

IK Fast could be interesting as well because it specifically supports 5DOF systems and optimizes for that (whereas the others are based on 6DOF systems. IK fast is reported to be less stable than KDL for example because it does not take previous joint states into account and is therefore prone to a jumpy system where more than one configuration is possible. 

# Current state

At the time of writing a ROS controller based implementation seems most promising. This because: 

* This will result in a more reusable system
* This will be actively maintained by the ROS community
* Standard plugins are available to connect to Gazebo
* The concept (ros_control & dynamixel motors) has already been proven to work by other projects 

The simulation is now in a working state (that is: from the rviz moveIt plugin -> move_group -> ros_control joint trajectory effort controller -> ros_control joint effort controller -> gazebo)

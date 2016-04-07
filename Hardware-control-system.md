# Basic overview

The SCARA arm's motion is controlled using a ROS based control system. 
The control system relies on the MoveIt package to perform motion planning of the arm. 
The implementation of the arm using MoveIt consists of a couple main parts: 

1. The robot model (the MoveIt package relies on an URDF model of the robot to do its calculations)
2. The hardware interface (the MoveIt package needs to connect to the arm to control it, but also the current state of the arm needs to be send back to the MoveIt package)
3. The control interface (clients need to connect to the arm to use it)

To start on the implementation of the arm, first a basic model of the robot is made to perform basic testing. 
Eventually, this model will be replaced by a more elaborate model containing more visual (and more importantly: collision) data. 
An overview of the interfaces used between MoveIt, the hardware and the arm's clients are given in the next sections. 

# MoveIt overview

The MoveIt package has one central part: the move_group. This piece of software basically ties together a wide variety of software and information and will generally be the point where we need to connect most of our custom software. 
An overview of the data going in and coming out of the move_group can be found below. 

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/MoveItComponents.png)

# Hardware interface

## Robot control

The move_group connects to the hardware using a _FollowJointTrajectoryAction_ interface. 
This is an action server which basically receives information about the desired state (position or effort) of a group of joints. 
This information then has to be distributed over the individual joints, which each have an individual controller. 

## Robot feedback

The robot has to send back feedback about its current configuration to the move_group for it to be able to now where it is at what time. 
This is done in two parts: joint states and robot state. Joint state tells something about the individual joints, where robot state tells something
about the entire robot (tf). 

# Control interface

Various options can be used, but for this application cartesian path planning looks promising. 

# Implementation
For now, two main methods of implementation can be identified: 

1. An implementation based on the dynamixel meta controller
2. An implementation based on the ROS controllers

## Implementation based on dynamixel meta controller

In this case the dynamixel meta controller is used as the main action server to execute joint trajectory actions coming from the move_group. This means that the following needs to be created by us: 

1. A controller package 'posing' as a dynamixel position controller which controls the linear axis
2. Translator nodes which translate the joint states from dynamixel_msgs/JointState to control_msgs/JointState

Pro's: 

* Quicker startup time: the dynamixel controllers should work 'out of the box' with MoveIt (that is, if we create the translator nodes for the joint states)

Con's:

* The control system will only work with the dynamixel based SCARA arm, for other motors we probably need to swap the meta controller as well

## Implementation based on ros controllers

In this case we use the joint trajectory action software supplied by the ros_controllers package. We have to set this up in combination with the dynamixel controllers for the dynamixel controlled joints, and with a custom controller for the linear axis. The following has to be created by us: 

1. Translator nodes which translate the joint states from dynamixel_msgs/JointState to control_msgs/JointState
2. Custom controller for the linear axis (based on standard ROS messages)

Pro's: 

* A more reusable system: main controller is part of ros, when changing to an arm based on other motors we can just swap the joint controllers

Con's: 

* Usage of dynamixel controllers combined with the ros joint trajectory action server is not tested yet

# Current state

At the time of writing a ROS controller based implementation seems most promising. This because: 

* This will result in a more reusable system
* This will be actively maintained by the ROS comunity
* We can test the dynamixel controllers combined with the ros trajectory server already in an early stage of development (relatively low risk)


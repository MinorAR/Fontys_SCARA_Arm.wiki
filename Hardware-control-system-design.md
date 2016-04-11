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

For now, point of focus will be option two and three, because it will give the possibility to reuse existing ROS packages, and will therefore save us valueable time. These two options will be discussed in detail below. 

### Implementation based on the _dynamixel_meta_controller_ package

In this case the dynamixel meta controller is used as the main action server to execute joint trajectory actions coming from the move_group. This means that the following needs to be created by us: 

1. A controller package 'posing' as a dynamixel position controller which controls the linear axis
2. Translator nodes which translate the joint states from dynamixel_msgs/JointState to control_msgs/JointState

Pro's: 

* Quicker startup time: the dynamixel controllers should work 'out of the box' with MoveIt (that is, if we create the translator nodes for the joint states)

Con's:

* The control system will only work with the dynamixel based SCARA arm, for other motors we probably need to swap the meta controller as well

### Implementation based on _ros_control_

In this case we use the joint trajectory action software supplied by the ros_controllers package. We have to set this up in combination with the dynamixel controllers for the dynamixel controlled joints, and with a custom controller for the linear axis. The idea behind the _ros_control_ package is that standardized packages are supplied to control (for example) positions. These standardized controllers are connected to the actual hardware using an hardware abstraction layer. 

Pro's: 

* Connection to the hardware is based on an hardware abstraction layer which makes the control code more reusable
* A similar setup (using dynamixel motors) is build by TU Darmstadt: [see here](https://github.com/tu-darmstadt-ros-pkg/hector_small_arm_common), so ros_control is proven to work with dynamixel motors
* A plugin is available to connect the control software to gazebo

Con's: 

* An additional layer is inserted between the dynamixel motors and move_group, so the system will be a bit more complex 

# Breakdown of work

Desired end result of the control system will be a system that can perform the following tasks: 

* Purely simulate the system's operation
* Merge simulation with real vision data (to do soft testing of new products)
* Physical control of the hardware

Work on the control system can be divided in a number of subtasks:

* To control the hardware (first priority)
  * Create a proper URDF model containing all relevant physical data of the system
  * Set up MoveIt
  * Set up motor controllers
  * Set up joint state publishers
  * Set up a robot state publisher
* To do simulation
  * Connect the existing hardware control system to Gazebo
* To do merged simulation
  * Connect the vision sensor's input to Gazebo

# Current state

At the time of writing a ROS controller based implementation seems most promising. This because: 

* This will result in a more reusable system
* This will be actively maintained by the ROS comunity
* Standard plugins are available to connect to Gazebo
* The concept (ros_control & dynamixel motors) has already been proven to work by other projects 

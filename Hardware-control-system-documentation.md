![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Global flowchart](#global-flowchart)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction

During the project phase of the minor adaptive robotics, a control system was built for the Composite Automation System (CAS). CAS is a 5 Degrees Of Freedom (DOF) robot based of a 3 DOF Selective Compliance Articulated Robot Arm (SCARA) arm, a lift, and an additional servo to control effector rotation. When developing the control system the team attempted to implement hardware abstraction and modularity across the system to ensure large parts of the software (and hardware) can be reused in other projects.

# Architecture of the control system

The control software of CAS is based on Robot Operating System (ROS). This creates the opportunity to divide the control software in clearly separated layers. An overview of the architecture&#39;s layers can be found in Figure 1. A detailed description of the layers and their interfacing with neighbouring layers is given in the next sections. A short overview of the layers responsibilities is given in Table 1.

INSERT LAYER OVERVIEW HERE

Figure 1: Architecture layers

| Layer | Responsibility |
| --- | --- |
| Motion planning | Connect the hardware control to ROS, perform high level planning |
| Motion control | Distribute robot information over separate joints |
| Hardware abstraction | Calculate actuator control signals, taking into account joint to actuator transmissions |
| Firmware | Communication with actuators and low level control |
| Graphical User Interface | Allow the user to control the robot&#39;s state |

Table 1: Layer responsibilities

## Motion planning layer

The motion planning layer is used to perform high level control of the robot. The motion planning layer is based on MoveIt, which task it is to process effector pose requests (or series of poses) and turn them into motion plans for the robot&#39;s joints. Other applications can request MoveIt to create motion plans over a ROS action interface or service calls (the _PlanPath_ service). Besides the request for the creation of motion plans, MoveIt can also be requested to execute those motion plans (using the _ExecutePath_ service). Each motion plan consists of a series of timecoded joint positions, which are sent to the motion control layer. This is done over a _JointTrajectoryAction_ interface. MoveIt depends on an inverse kinematic plugin to calculate the joint positions (in this case TRAC-IK). Interfacing to these inverse kinematic plugins is standardized within MoveIt, so these plugins can be replaced with ease. TRAC-IK was selected because it works better with parallel joints, and results in a more stable system.

MoveIt is configured using the robot&#39;s URDF model and a configuration wizard. With the configuration wizard the complete robot can be separated in groups of joints (called _MoveGroups_) which can be controlled separately (for example when a robot has two arms). This wizard also generates self-collision data, which is used to speed up the collision checking that is built into the motion planning. The collision checking is done to prevent the robot from hitting itself or its surroundings. Information about the robot&#39;s surroundings are supplied to MoveIt using point clouds, which are supplied over ROS topics. Besides running the configuration wizard, some manual configuring needs to be done to MoveIt, mainly to connect the motion planning layer to the motion control layer. More specifically: the _controllers.yaml_ file is used to tell MoveIt which type of controllers are used for which joint. Feedback from the robot to MoveIt is received in two ways: via the TF tree and via the _JointStates_ topic. The TF tree is built by processing the _JointStates_ with a robot state publisher.

## Motion control layer

The motion control layer is based upon ros\_control and can be seen as a system to create individual joint information (connecting to the actuators of the joints) out of combined packets of joint information (connecting to MoveIt). The motion control layer mainly consists of a joint trajectory controller which turns the motion plan into actual control commands for each joint. The joint trajectory controller consists of multiple sub-controllers (one for each joint), which can be of various types. Depending on the type of controller needed for the actuators (position based, velocity based or effort based) different sub-controllers are loaded. The motion control layer is connected to the motion planning layer with the _JointTrajectoryAction_ interface. Each sub-controller is connected to the hardware abstraction layer over the _hardware\_interface_ (proprietary to ros\_control), both for the joint commands (using the _JointHandle_) and the feedback (using the _JointStateHandle_). The sub-controllers are loaded using joint names: the joint names are first specified in the robot&#39;s URDF model, which is used by MoveIt to perform planning for a group of joints. Then for each joint in the URDF a controller of a specific type is loaded using the _scara\_setup\_joint\_trajectory\_controller.yaml_ file, where for each joint name the controller type is listed. Then, for each joint using its name, the corresponding interfaces are created which are connected to the hardware abstraction layer.

## Hardware abstraction layer

The hardware abstraction layer acts like a central hub where the control signals are connected. It connects the motion control layer to the actuators. In order to do this correctly, the hardware abstraction layer is also responsible for calculating the influences of transmissions in the robot. Generally speaking, in the hardware abstraction layer the joint control signals are connected to the actuator control signals. The actuator control signals coming from the hardware abstraction layer are still in SI units (meters or radians in this setup). The the control signals for the actuators are connected over ROS topics to the firmware layer, using standardized topic names for each joint (respectively _/robot\_name/joint\_name/command_ and _/robot\_name/joint\_name/state_). This is done to be able to easily swap out low level control components without the need to alter the higher level layers.

## Firmware layer

The firmware layer comprises local PID control loops (in the case the motor and encoder are separated, the PID loops can run on the ROS PC or on embedded hardware for example) and a ROS node which communicates with the dynamixel motors. Besides that, the embedded software running on an Arduino and several propeller boards also fall under the firmware layer. The embedded software on the Arduino is connected to ROS using the ROS serial node. The firmware layer is responsible for the translation of the actuator commands which are in SI units to actual control values (for example 0 – 4096 integer values in the case of the dynamixel motors). The other way round, the firmware layer is responsible for the translation of raw encoder values to SI units which on its turn are send to the hardware abstraction layer as well. The embedded software on the Arduino is used to interface between electrical components (encoders, limit switches, etc.) and ROS.

## Graphical User Interface

The graphical user interface is used to control the highest level of the robot&#39;s functions: its operation state. The GUI can be used to change the robot&#39;s mode of operation from manual (where the motors are not excited and freely movable) to planned (where the motors are excited and controlled by the control system). This is done by interfacing with the firmware layer (to enable and disable the motors), by interfacing with the hardware abstraction layers (to reset the controllers in case of a mode switch) and the embedded software (to reset encoders and read the state of the limit switches). Interfacing to the control layers is done over ROS topics.

# Implementation of the architecture

Because the software is based on ROS, we can already reuse a lot of software from the ROS community. An overview of the modules used in the control system can be found in **Figure 1**. Existing ROS modules are marked in green and custom modules are marked in red. The modules below (and including) the hardware abstraction layer can be replaced with a simulation environment (Gazebo) to allow for validation of the control system without the need for the hardware.

INSERT THE MODULE OVERVIEW HERE

Figure 2: Module overview of the CAS control system

## Implementation of the motion planning layer

Since the motion planning layer largely consists of existing modules, implementation was assumed to be relatively easy. However, it consists of a large amount of modules, and it needs a lot of configuration to tailor it to a specific usage. Next sections explain the steps taken to get to a working motion planning layer.

### Creation of the URDF model

The URDF model is used by the motion planning layer for both the purposes of visualization and planning. Since the URDF model contains information about the lengths of the links and orientations of the joints, MoveIt can calculate all joint angles for a specific effector position based on this URDF model. For this project the URDF was generated by the _urdf\_exporter_ tool for SolidWorks. This tool aims to create a ros package containing the robot definition. However, the tool creates a package for the rosbuild system rather than for the catkin build system, so the generated data was only partially reused (mainly the URDF file and the mesh files for visual and collision data). Besides the issues with the package, also some manual edits where done to the URDF model (mainly to add the necessary information for the motion control layer). Problems arose with the creation of the URDF model when the simulation of the robot would not work. After investigation it turned out that the exported file accidently had its joint limits (for torque and speed) set to zero. So, the joint controllers were not able to  perform any corrections. Also, the URDF exporter plugin does not seems to be consistent with the creation of the coordinate systems. This resulted in problems where on updating the URDF some joints where suddenly inverted. This was overcome by manually drawing the coordinate systems for each joint. To make MoveIt use the generated URDF, we simply run the MoveIt configuration wizard, which generates a package containing the necessary files, and select the robot description package containing the URDF. Because we created the robot description package instead of copying the URDF directly in the MoveIt package, the URDF is now linked &quot;dynamically&quot; to MoveIt, that is, we can move the description package or MoveIt around without any issues.

### Switching the kinematics plugin

When testing in simulation, sometimes the robot was experiencing strange jumps in position. Also, it proved difficult to control the desired effector position in the RViz planning plugin (especially for effector rotation). Research showed that these problems could come from the kinematics plugin, because our specific joint configuration was not suited to be solved with the current kinematics plugin: KDL. KDL is the standard kinematics plugin that is supplied with MoveIt. Apparently it is not ideal to be used on less than 6DOF robots, especially when it has parallel joints (such as the SCARA arm has). Initially IK-Fast was selected as the successor of KDL, because it is supposed to be much faster and stable. Also, IK-Fast has several setup scripts to generate a kinematics plugin for your specific robot. However, IK-Fast was not able to generate a plugin for our robot because of the combination between 5DOF and parallel joints. Because of this, TRAC-IK was selected since it was a more stable solution than KDL for the 5DOF case and it should be able to cope with parallel joints as well.

To start using TRAC-IK instead of KDL the TRAC-IK repository was simply cloned as a submodule for the _Fontys\_SCARA\_Arm_ repository, after which it can be compiled using _catkin\_make._ When the package is compiled, we can simply select it in the MoveIt configuration wizard to select it as the desired kinematics plugin.

### Connection to the motion control layer

At some point, the motion planning layer needs to be connected to the motion planning layer. This is done using some configuration files in the MoveIt package, configure both the controller manager used and the controller type used.  The trick is to find the correct file where this information is stored which proved to be rather difficult. To specify the controller type (and which joint the controller controls) the _controllers.yaml_ file needs to be edited. Here it is specified that there is a _FollowJointTrajectory_ controller which controls several joints at once. It is worth noticing that this file is not used to start the controllers themselves, the file is merely used to notify MoveIt of the existence of the controllers.

### Interfacing with the motion planning layer

The motion planning layer will interface with other ROS modules using the _moveit::planning\_interface_. This object is used in C++ code to communicate to the _move\_group_ node which forms the heart of the MoveIt system. The planning\_interface needs to be supplied with the name of the move group (in this case the entire arm forms a single move group, but it is possible to create and control multiple groups, such system is implemented in the baxter robot for example). Please note that the _move\_group_ node and the move group name are not related in any way. Generally there is only a need for a single _move\_group_ node, which can take care of multiple physical move groups! The motion plan is created by specifying a target pose for the effector using the _geometry\_msgs::Pose_ object. This object is filled with the desired effector position in SI units (meters and radians) in respect to the world coordinate system. The desired effector rotation is specified using a quaternion (the Pose message breaks down into a position and an orientation which are of the types _geometry\_msgs/Point_ and _geometry\_msgs/Quaternion_ respectively). The desired effector position is send to the _move\_group_ node by calling the _setPoseTarget_ function, after which the movement is planned by calling the _plan_ function which is part of the planning interface. This function is supplied with a motion plan variable, which is used to store the plan that is returned by the move\_group. Please note that these steps do not result in any movement and that multiple plans can be created without ever executing one. Finally, the robot is moved by calling the _move_ function (also part of the planning interface) which will move the robot according to the last motion plan that was created. Feedback from the _move\_group_ is returned when calling these functions, this information can be used to verify that the robot has requested a valid position, that the _move\_group_ was able to plan a path to this position and that the _move\_group_ was able to move the arm accordingly.

Besides the planning of single effector poses it is also possible to plan for series of effector poses. This is done using the _cartesianPath_ interface. This basically works the same as the planning for single effector poses, but now multiple effector poses (also in _geometry\_msgs::Pose_ format) are stored in a vector which is eventually processed with the _computeCartesianPath_ function which is part of the planning interface.

## Implementation of the motion control layer

The motion control layer is used to start the controllers forming the connection between the motion planning layer and the hardware abstraction layer. The controllers are specified in configuration files where we can set controller types and which joints they control. Based on these configuration files the _controller\_spawner_ node (part of _ros\_control_) starts the correct ROS nodes. The main problem with _ros\_control_ is that it performs quite a bit of work behind the scenes, and it is not always straightforward how to look inside the processes.

## Implementation of the hardware abstraction layer

The hardware abstraction layer consists of a single node which serves as the connection point between the motion control layer and the firmware layer. This node is based on the _hardware\_interface::RobotHW_ class which is part of _ros\_control_. Connecting to the motion control layer is relatively straightforward by using the _hardware\_interface::JointStateInterface_ and the _hardware\_interface::PositionJointInterface_ (because we use joint position controllers for this setup). These interfaces basically form the bridge between a C++ variable and the controllers which run elsewhere. The C++ variables which are connected to the controllers can be used to control the robot by reading and writing them using the read and write functions which are periodically called by the main loop. The values are synchronized with the controllers by periodically calling the _controller\_manager::update_ function. Since this layer is responsible to calculate the influences of transmissions, an attempt was made to implement them using the _transmission\_interface_ but there were some issues with this. Because of these issues and the fact that the setup uses only position controllers (and therefore it is very simple to calculate the actuator control values manually) the transmissions are now hardcoded in the hardware abstraction layer.

## Implementation of the firmware layer

In the firmware layer, translation takes place between SI units for the hardware abstraction layer and register values for the motors. In the firmware layer there are two distinct control methods which are used, these being:

- Direct position control (using the internal PID loop in the servos)
- Velocity based position control (using a PID loop running in ROS)

More in depth information is given in the next sections. Since there are two types of servos used in the setup (dynamixel AX-12 &amp; MX-64), control values are given for both types.

The hardware connection section of the firmware layer is based upon the _dynamixel\_hr_ python library. This library takes care of the communication to the dynamixel motors and can be used to write the register values based on register names rather than on register addresses. This greatly simplifies the control of the motors. The library also contains a tool called _DynamixelLab_ which can be used to test the connection, and experiment with motor settings.

### Direct position control

Where direct position control is used, the internal PID loops of the servos are used, and there are no PID loops present in the firmware layer. The servos are placed in position mode by setting the clockwise and counter-clockwise position limits. To move the servo to a specific position we need to write the desired position to the goal position register. The present position can be read from the present position register. Control values and conversion formulas from values in radians to register values and vice versa can be found in Table 2. The hardware communication part of the firmware layer is connected directly to the hardware abstraction layer using ROS topics.

Table 2: Position control values

| _Dynamixel AX-12_ | _Min_ | _Max_ | _Units_ |
| --- | --- | --- | --- |
| _Position range_ | 0 | 1024 |   |
| _Position range_ | -2.62 (CW) | 2.62 (CCW) | radians |
| _Conversion (rad – reg)_ | reg = round(rad / 0.00511) + 512 |
| _Conversion (reg – rad)_ | rad = (reg – 512) \* 0.00511 | radians |
| _Dynamixel MX-64_ | _Min_ | _Max_ | _Units_ |
| _Position range_ | 0 | 4095 |   |
| _Position range_ | -3.14 (CW) | 3.14 (CCW) | radians |
| _Conversion (rad – reg)_ | reg = round(rad / 0.00153) + 2048 |   |
| _Conversion (reg – rad)_ | rad = (reg – 2048) \* 0.00153 | radians |

### Velocity based position control

For each of the joints controlled by a combination of a servo and an absolute encoder, there is a PID loop running on the ROS pc. The servos are set in velocity mode by setting both the clockwise and counter-clockwise position limits to zero. In the PID loop, a position error (in radians) is mapped to a desired motor velocity (in radians/s). The hardware connection part of the firmware layer is used to calculate the desired register values out of the desired motor velocity. Control values and conversion formulas from values in radians/s to register values can be found in Table 3. The PID loop&#39;s set point is connected to the hardware abstraction layer and the position information from the encoder is connected to both the PID loop and the hardware abstraction layer. The PID loop is then connected to the hardware communication part, which does the final translation between the desired speed and the corresponding control register value. Connections between the PID loop, the hardware abstraction layer and the hardware connection layer are al implemented using ROS topics.

Table 3: Velocity control values

| _Dynamixel AX-12_ | _Min_ | _Max_ | _Units_ |
| --- | --- | --- | --- |
| _Velocity range_ | 0 | 1023 |   |
| _Velocity range_ | 0 | 12.21 | radians/s |
| _Conversion (rad/s – reg)_ | reg = round(rad / 0.01194) (for CCW, for CW add 1024) |
| _Conversion (reg – rad/s)_ | rad = (reg – 1024) \* 0.00153 (for CW) | radians/s |
| _Conversion (reg – rad/s)_ | rad = reg \* 0.00153 (for CCW) | radians/s |
| _Dynamixel MX-64_ | _Min_ | _Max_ | _Units_ |
| _Velocity range_ | 0 | 1023 |   |
| _Velocity range_ | 0 | 12.21 | radians/s |
| _Conversion (rad/s – reg)_ | reg = round(rad / 0.01194) (for CCW, for CW add 1024) |
| _Conversion (reg – rad/s)_ | rad = (reg – 1024) \* 0.00153 (for CW) | radians/s |
| _Conversion (reg – rad/s)_ | rad = reg \* 0.00153 (for CCW) | radians/s |

### Safety and status indication

Both types (AX-12 and MX-64) are equipped with an LED which indicates the current status of the servo. We can configure the behaviour of the servos in case of an error using register 0x11 (alarm LED register) and 0x12 (alarm shutdown register). These registers are located at the same address for both types. By setting bits to a high state we can control which alarms cause the LED to flash (with the alarm LED register) or when the servo stops delivering torque (with the alarm shutdown register). The alarm cases are evaluated using OR ports, so we can enable multiple alarms at the same time. An overview of the alarm conditions can be found in Table 4. The bits are the same for the alarm LED register and the alarm shutdown register.

Table 4: Alarm conditions

| Bit | Error description |
| --- | --- |
| 6 | Instruction error, undefined instruction is transmitted to the servo |
| 5 | Overload error, the servo exceeds its maximum current |
| 4 | Checksum error, received control package has an invalid checksum |
| 3 | Range error, the requested position is out of bounds |
| 2 | Overheating error, the internal temperature is too high |
| 1 | Angle limit error, the requested position is out of bounds set in the registers |
| 0 | Input voltage error, the input voltage is out of bounds |

### _Interfacing with the firmware layer_

The firmware layer is connected to the hardware control layer over ROS topics (of type _std\_msgs::Float64_). This is true for both the control signal (a position in radians) or the feedback signal (a position in radians) of the actuators. The actuator&#39;s control signals are effectively limited by the joint limits which are specified in the URDF and the transmission. The actuators are internally limited as well, to ensure its control values are never exceeded.

## Implementation of safety features

Safety features are mainly implemented in the hardware (active high limit switches, emergency stop for motor power, etc.). Besides these safety measures in hardware, all safety critical components are designed in such a way that in the case of a software crash (for example, when the communication to the motors breaks down) they are restarted in a safe way. For example, when changing the robot&#39;s state from manual to planned, the controllers are reset, to avoid the robot jumping from its current position to an old position.

# Modularity and reusability

Because the control system is separated in several layers, we can reuse large parts of the control system for other applications by swapping those layers. Also, when changes to the robot are needed, only a limited amount of modules need alteration. Several levels of reusability can be defined, which are discussed in the next sections.

## The robot platform

Because the robot is controlled using MoveIt, which is the de-facto standard for motion planning in ROS, the robot and its control system can easily be reused for applications other than the automation of composite processes. Any other system that needs a 5 DOF robotic arm can use this system as a whole as long as the application software uses the generic MoveIt interfaces.

The other way round, for the application of composite automation, we can swap the current robotic arm for any other 5 DOF (or more) robotic arm which is controlled using MoveIt. Because of the standardized interface of MoveIt, the vision and application software would require very little alteration (we would need to supply some information about the robot, specifically the topic names, namespace of the robot and name of the move group).

## Joint control loops

The joints are controlled using dynamixel MX64 servos which, when in position mode, can rotate ±180º. Since there is a transmission (1:2) between the servos and the joint, the joint rotation is limited to ±90º. Because the joints need to rotate more than 90º, absolute encoders where added to the joints. The servos were then put into velocity mode (where they can rotate infinitely) and PID control loops were created in ROS to control the joint position. This control setup can be reused on any joint with a similar design, only the topics for the joint / motor commands and joint / motor states need to be connected properly and the PID loop needs to be tuned for the specific configuration.

## Electric changes

When changes are made to the hardware, specifically the motors and the encoders, only the firmware layer needs editing. The hardware abstraction layer is designed to work with SI units only, so we only need to set up the translation from SI units to motor control values.

## Mechanical changes

In the case of changing mechanics (for example when different gears are mounted between the motors and the joints) we would only need to edit the hardware abstraction layer, since this is the layer responsible for calculating actuator control signals out of joint control signals.

# Possible improvements

At this moment the GUI is somewhat entangled with the firmware layer, which is not desired for the purpose of hardware abstraction and reusability of the modules. It would be better to create a generic robot state message which is regularly sent over  a ROS topic, from which the layers that are affected by the robot state can determine what they need to do.

Besides issues with the GUI, the firmware layer is not very modular: all motors are controlled from a single node (because there is a single communication object which talks to the motors). It would be better to set up the firmware layer using a controller manager and controller spawner system similar to the way ROS control sets up its joint controllers. This would allow for greater reusability of code. The dynamixel control packages from ROS provide such a system, however, the dynamixel control packages only provide limited access to the dynamixel&#39;s internal registers, which can be accessed with the dynamixel\_hr library on which the current firmware layer is based. For a final version of the control system it would be best to either create a custom controller manager and spawner, or to improve the existing ROS dynamixel controllers.

In the hardware abstraction layer, the transmissions are hardcoded, and their effect is calculated manually. As a future improvement it would be best to calculate the influence of transmissions using the transmission interface supplied by ros\_control. Also, the transmissions are specified in the URDF model, but those values are never used. This could lead to confusion, and it would be best to set up the control system in such the way that the values in the URDF model are used.

At this moment the ROS nodes run in only two namespaces. For clarity it would be best to create a single namespace for each layer in the architecture. Also, it would be best to separate the packages better. For example, the motion control layer and the hardware abstraction layer now live in the same package.

# Summary of levels

## Level 1

This level was covered by the initial hardware abstraction assignment, and is therefore not included in this document.

## Level 2 – extend an existing HWA interface

To reach level two in this project, MoveIt and ros\_control were used to set up a generic interface to the robot. This included research on the architectures of MoveIt and ros\_control and the implementation of these modules. An implementation based on ros\_control requires work in extending the existing modules with a custom hardware abstraction layer based upon ros\_control modules and interfaces.

## Level 3 – debug an existing HWA interface

After creating the hardware control layer a lot of effort was put in the debugging of the system. Namely the hardware abstraction layer itself and the MoveIt setup required a lot of tweaking to get it to work. This work mainly consisted of doing more research to the way the hardware abstraction interface was implemented in those modules in order to figure out how to use it properly.

## Level 4 – build an HWA interface

For level four the firmware layer was built which created a generic interface to our robot&#39;s joints using standardized control signals. Because of this it is possible to clearly separate the communication with the hardware from the mechanical model and high level control of the robot.
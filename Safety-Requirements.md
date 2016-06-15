<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
  - [Crushing and hitting](#crushing-and-hitting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
# Introduction
In this part we’re going to look at the safety requirements that will be needed to make sure there will be a minimal chance of dangerous situations or injuries. The safety requirements will be evaluated based on the Fontys EHSR check which is created together with PILZ. 

## Crushing and hitting
To make sure nobody will get crushed or get hit by the arm there will be various safety measures. The primary one will be a cage which contains the SCARA arm and the product that needs to be processed. The dimensions of the cage will be decided on the movement of the arm, this will be simulated and be looked at so the arm has the freedom to move around the object. Also the product has to be placed inside the cage so it should have the possibility of being opened without any risk for the operator. who has to place the product in the right position in reach of the arm so there will be a hazard that needs to be tackled. Therefor there needs to be a door sensor which detects whether the door is opened or not, and if it is shut the robot down. But we don’t want shut the process down in the middle of a cycle so the door has to be on lock until the robot is finished with the process or when the emergency stop is hit. 
Dimensions of the cage
The dimensions of the cage will be decided on the movement of the arm, this will be simulated and be looked at so the arm has the freedom to move around the object. The dimension of the cage will be 200 millimetres around the minimal safety zone of the robot to ensure it doesn’t hit anything.

![safety zone](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Safety%20Zone.png)
 
##Emergency stop   
The emergency stop will be a standard red button with yellow background which will be placed on the outside of the cage. Therefor the robot can be shutdown easy when going haywire. Also the emergency stop has to be easily accessible and a logically placed. When the emergency stop is pressed the robot will stop moving and stay in this position to ensure nothing gets crushed or increase damage 
Controls 
The control unit will also be placed outside the cage so the process can be easily monitored and can be manipulated if necessary. Also the process can only be started if the door is closed; the emergency stop is not pressed; and the button to start the process has to be pressed manually. A diagram of this is seen below
 
![Safety check diagram](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/Safety%20Check.png)
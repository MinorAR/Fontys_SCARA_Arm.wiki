![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/header.png)
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Mechanical design](#mechanical-design)
  - [Different constructions](#different-constructions)
    - [Extra axis on the end of the arm](#extra-axis-on-the-end-of-the-arm)
    - [Extra axis on the base](#extra-axis-on-the-base)
    - [extra axis in the form of joints with an arm](#extra-axis-in-the-form-of-joints-with-an-arm)
  - [Concept selection](#concept-selection)
    - [the choice](#the-choice)
    - [The object](#the-object)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Mechanical design
In this chapter you will find information about the mechanical design of the C.A.S project. Click <a href="https://github.com/MinorAR/Fontys_SCARA_Arm/wiki/Hardware-details">here</a> to find out more about the scara arm.  

## Different constructions

### Extra axis on the end of the arm
If an extra z axis is added on the end of the arm in the form of a linear guide we reduce the amount of costs and total weight of the system, but we add a lot of moment of inertia. This means that the arm has to move a lot slower to accomplish the same precision. This option has 5 degrees of freedom as we attend to build an effector with a ry axis.

**pros and cons**

| pro | con |
| --- | --- |
| less total weight | more moment of inertia |
| - | relatively slow |
| - | relatively less acurate |
| - | cannot press under different angles on the surface |

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/situatie1.png)


### Extra axis on the base
If an extra z axis is added to the base of the arm in the form of a linear guid, we need to use a much larger linear guide to make sure it can lift the whole scara arm. This makes the movement of the arm more precise and faster in comparison to the option above. The costs and total weight of the system will be more. This option has 5 degrees of freedom as we attend to build an effector with a ry axis.

**pros and cons**

| pro | con |
| --- | --- |
| Less moment of inertia | More weight |
| relatively fast | - |
| relatively accurate | - |
| can press in different angles on the surface | - |

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/situatie2.png)

### extra axis in the form of joints with an arm
An other idea was to add multiple axis by adding joints with arms. This gives the robot more axis than only an extra z axis. his option has 6 degrees of freedom as we attend to build an effector with a ry axis.

**pros and cons**

| pro | con |
| --- | --- |
| more moment of inertia | Less weight than the extra axis on the base |
| provides an extra axis | - |

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/situatie3.png)

## Concept selection

### the choice
After some discussion the second option was chosen for our project. This is the option with the extra z axis at the base of the scara arm. We think that this option suits our needs the best. We think we can move around more easily with less moment of inertia. This way we can move faster and more accurate. The extra axis that option three provides is not a requirement for this project. The fact that option one can only press on the surface in one direction is not enough.

### The object
With this choice we needed to place our object against the wall. This way the system can touch the whole surface fitted within the specified range.

CAD model of the concept frame structure:

![](https://github.com/MinorAR/Fontys_SCARA_Arm/blob/master/img/foto%20frame%20cad.png)






# LTL_stack Overview

This stack consists of three packages that you can use with ROS to execute provably-correct robot controllers. 
Please follow the instructions below to get started. 

## Installation 
1. Clone or download this package to the src directory of your workspace.
2. Download and compile this [version](https://github.com/wongkaiweng/slugs/tree/patching_multiRobot) of slugs. Make sure you can execute `slugs` in your terminal.

# Package Overview
## slugs_ros
This is a wrapper of [slugs](https://github.com/VerifiableRobotics/slugs) to send and receive messages with ROS. 

## controller_executor
You can launch the a controller with slugs easily using this package.
The controller node then waits for inputs and outputs to the controller.

## rqt_mapping_and_analysis
This package provides a graphical user interface (GUI) for users to map inputs and outputs of the controller to ROS nodes.
The GUI also provides suggestions to modify the specification. 

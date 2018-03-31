Welcome to the LTL_stack wiki!
This stack consists of three packages that you can use with ROS to execute provably-correct robot controllers. 
Please follow the instructions below to execute controllers synthesized from LTL with ROS.

If you are interested in the theoretical portion of the work, you can refer to this [paper](https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxjYXRoZXJpbmVrYWl3ZW5nd29uZ3xneDoxNGI5NTY3Njg0YmM2MjYw)[1]. 

_[1] Kai Weng Wong, Hadas Kress-Gazit, From High-level Task Specification to Robot Operating System (ROS) Implementation. IEEE International Conference on Robotic Computing (IRC2017). Taichung, Taiwan. 2017._

# Package Overview
### slugs_ros
This is a wrapper of [slugs](https://github.com/VerifiableRobotics/slugs) to send and receive messages with ROS. 

### controller_executor
You can launch the a controller with slugs easily using this package.
The controller node then waits for inputs and outputs to the controller.

### rqt_mapping_and_analysis
This package provides a graphical user interface (GUI) for users to map inputs and outputs of the controller to ROS nodes.
The GUI also provides suggestions to modify the specification. 


# Dependencies
You need the following dependencies to run LTL_stack:
* slugs: Download and compile this [version](https://github.com/wongkaiweng/slugs/tree/patching_multiRobot) of slugs. 
  - This is the **patching_multiRobot** branch in the repo, not the **master** branch or the official **master** branch.
  - Instructions:
    1. Compile slugs by running `make` in the 'slugs/src' directory. 
    2. Make sure slugs can be found anywhere by adding this line `export PATH=$PATH:</path/to/slugs_src_folder>` to your ~/.bashrc file. Replace `</path/to/slugs_src_folder>` with the path to your slugs/src folder.
* Tkinter:`sudo apt-get install python-tk`

# Tutorials
### [[A. Try an example|Try an example]]
### [[B. Writing a proposition node|Writing a proposition node]]


# Other Useful Information 
* [[Proposition YAML File|Proposition YAML File]]: YAML file that specifies the correspondence of each proposition to a ROS file/program.
* [[Setup Launch YAML File|Setup Launch YAML File]]: YAML file needed to automatically generate launch files.
* [[How do you generate another example easily|Setup-Launch-YAML-File#how-do-you-generate-another-example-easily]]

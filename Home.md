Welcome to the LTL_stack wiki! Below are some instructions to execute controller synthesized from LTL with ROS.

## Dependencies
You need the following dependencies to run LTL_stack:
* [slugs](https://github.com/VerifiableRobotics/slugs) 
* Tkinter:`sudo apt-get install python-tk`

## Tutorial
### Try an example
1. Download the repo into your workspace: `git clone https://github.com/VerifiableRobotics/LTL_stack.git`
2. `catkin_make` your workspace to make sure LTL_stack can be found.
3. Try a simple example by running `roslaunch controller_executor simple_all.launch`

Welcome to the LTL_stack wiki! Below are some instructions to execute controllers synthesized from LTL with ROS.

# Dependencies
You need the following dependencies to run LTL_stack:
* [slugs](https://github.com/VerifiableRobotics/slugs) 
* Tkinter:`sudo apt-get install python-tk`

# Tutorial
## A. Try an example
1. Download the repo into your workspace src folder: `git clone https://github.com/VerifiableRobotics/LTL_stack.git`
2. `catkin_make` your workspace to make sure LTL_stack can be found.
3. Open `LTL_stack/controller_executor/examples/src/simple/simple_all.launch` and make sure you replace `/home/catherine/LTLROS_ws/src` with the directory to `LTL_stack`.
4. Try a simple example by running `roslaunch controller_executor simple_all.launch`

#### What's in the example folder
|File | Description|
|---| ---|
|setup_launch_simple.yaml| Config file to automatically generate all the launch files. |
|simple.slugsin |LTL specification in slugs format. |
|simple.yaml    | Define how each proposition corresponds to a ROS file. It also specifies the topic of each proposition. |
|simple_background.launch | Launch nodes other than proposition nodes.	|
|simple_executor.launch | Take in the LTL specification, synthesize a controller and execute it with slugs. |
|simple_propositions.launch | Launch all the proposition files as defined in simple.yaml. |
|simple_all.launch| Launch all the other launch files in the folder. An easy way to start running the example.


#### How do you generate another example easily
1. `rosrun controller_executor setup_launch_file_with_yaml.py [yaml_file_dir/yaml_file_name]`
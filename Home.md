Welcome to the LTL_stack wiki! Below are some instructions to execute controllers synthesized from LTL with ROS.

If you are interested in the theoretical portion of the work, you can refer to this [paper](https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxjYXRoZXJpbmVrYWl3ZW5nd29uZ3xneDoxNGI5NTY3Njg0YmM2MjYw)[1]. 

_[1] Kai Weng Wong, Hadas Kress-Gazit, From High-level Task Specification to Robot Operating System (ROS) Implementation. IEEE International Conference on Robotic Computing (IRC2017). Taichung, Taiwan. 2017._

# Dependencies
You need the following dependencies to run LTL_stack:
* [slugs](https://github.com/VerifiableRobotics/slugs) 
* Tkinter:`sudo apt-get install python-tk`

# Tutorial
## A. Try an example
1. Download the repo into your workspace src folder: `git clone https://github.com/VerifiableRobotics/LTL_stack.git`
2. `catkin_make` your workspace to make sure LTL_stack can be found.
4. Try a simple example by running `roslaunch controller_executor tutorial_all.launch`. You should see windows below.

![](./pics/turtlesim_example_startup.png)

5. Click the **run_executor** button to start execution (The button turns green). Turtlesim should start spinning.
6. Now if you click the **sense_object** button (The button turns green), Turtlesim should stop. Green is True and Red is False here. The grey box indicates the values of each proposition.
 
![](./pics/turtlesim_example_stop.png)

7. You are done! If you want to know more about what each file is doing, you can find more information below.

#### What's in the example folder
|File | Description|
|---| ---|
|setup_launch_tutorial.yaml| Config file to automatically generate all the launch files. |
|tutorial.slugsin |LTL specification in slugs format. |
|tutorial.yaml    | Define how each proposition corresponds to a ROS file. It also specifies the topic of each proposition. |
|tutorial_background.launch | Launch nodes other than proposition nodes.	|
|tutorial_executor.launch | Take in the LTL specification, synthesize a controller and execute it with slugs. |
|tutorial_propositions.launch | Launch all the proposition files as defined in simple.yaml. |
|tutorial_all.launch| Launch all the other launch files in the folder. An easy way to start running the example.

#### Other Useful Information 
* [[Proposition YAML File|Proposition YAML File]]: YAML file that specifies the correspondance of each proposition to a ROS file/program.
* [[Setup Launch YAML File|Setup Launch YAML File]]: YAML file needed to automatically generate launch files.

#### How do you generate another example easily
1. `rosrun controller_executor setup_launch_file_with_yaml.py [yaml_file_dir/yaml_file_name]`
By writing a setup launch YAML file (e.g.: [setup_launch_simple.yaml](https://github.com/VerifiableRobotics/LTL_stack/blob/master/controller_executor/examples/simple/setup_launch_simple.yaml)), it allows you to automatically generate all the necessary launch files to start running an example. Here are the description of the fields in the file.

* `slugsin_file` : directory+filename of a LTL slugs file.
* `region_file` : directory+filename of a LTLMoP region file. (only the JSON part)
* `destination_folder`: directory to save all the launch files generated.
* `example_name` : name of your example
* `yaml_file` : YAML file directory+filename that defines ROS files corresponding to each proposition. See 
------------ To finish
LTLMoP_src_dir : '/home/catherine/LTLMoP/src'
controller_executor_dir : '/home/catherine/LTLROS_ws/src/controller_executor'
init_region : ''
rot : 0
scale : 0.01
x_trans : 0
y_trans : 0
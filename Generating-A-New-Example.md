1. Populate a [[Proposition YAML File|Proposition YAML File]] that specifies the correspondence of each proposition to a ROS file/program
2. Create a [[Setup Launch YAML File|Setup Launch YAML File]] to automatically generate launch files.
3. With the two YAML files, you can automatically generate all the launch files with the following command:

`rosrun controller_executor setup_launch_file_with_yaml.py [yaml_file_dir/yaml_file_name]`


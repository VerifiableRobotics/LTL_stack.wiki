Proposition YAML file defines files that correspond to each proposition. Here are the description of the fields in the file.

* `node`: name of the proposition
* `node_publish_topic`: topic name that this node is publishing to in connection with the provably-correct controller. **(For an environment (input) proposition)**
* `node_subscribe_topic`: topic name that this node is subscribing to from the provably-correct controller determine an actuation status. **(For a system/robot (output) proposition)**
* `pkg`: package name that the ROS program sits in
* `filename`: file name of the ROS program
* `parameters`(optional): if the ROS program is taking it parameters, you can specify them there.

Note that following this convention allows you to easily generate a launch file for all proposition nodes but it is not necessary. 

Here is an example of a proposition YAML file.

![](./pics/proposition_yaml_example.png)
## Writing an INPUT (environment) proposition node

For this ROS node, you need one Publisher sending Bool messages to the topic: <example_name>/inputs/<input_name>.
<example_name> is the name of your example and <input_name> is the name of the input proposition.

## Writing an OUTPUT (system) proposition node

For this ROS node, you need one Subscriber retrieving Bool messages from the topic: <example_name>/outputs/<output_name>.
<example_name> is the name of your example and <output_name> is the name of the output proposition.

This example provides a standalone execution with ROS together with a GUI for you to visualize the current inputs and outputs during execution.

1. Go into the directory of the package slugs_ros: `~/LTL_stack/slugs_ros/src/slugs_ros`
2. Run the Executor with `python executor_standalone.py --ltl_filename  ~/LTL_stack/controller_executor/examples/firefighting/firefighting.slugsin --option interactiveStrategy --wait_for_init_env 0'
3. Run the Monitor with 'python proposition_monitor_standalone.py'

The executor is now waiting for incoming inputs.
Save the following file as **input_broadcaster_example.py**
```python
import socket

# socket setup to communicate with executor standalone
UDP_IP = "127.0.0.1"
UDP_PORT = 5010
print "UDP target IP:", UDP_IP
print "UDP target port:", UDP_PORT
print "message:", MESSAGE

sock = socket.socket(socket.AF_INET, # Internet
                     socket.SOCK_DGRAM) # UDP

# test broadbast with firefighting example
#MESSAGE = "'00'" # STR MSG
MESSAGE = str({'person':0, 'hazardous_item':0}) # DICT MSG

count = 0
while count < 100:
    count +=1
    print count
    sock.sendto(MESSAGE, (UDP_IP, UDP_PORT))
```
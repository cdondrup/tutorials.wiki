## Setting up your local ros workspace
**I will assume these standard names for workspace and packages. Please amend the commands where necessary if your workspace or package is called differently.**

* Create a workspace if you don't have one yet (skip if you have done that for the ROS tutorial already):

  ```
  mkdir -p ~/catkin_ws/src; cd ~/catkin_ws/src; catkin_init_workspace .;
  ```
* Create a package _assuming dependencies suitable for the first workshop task_:

  ```
  cd ~/catkin_ws/src
  catkin_create_pkg commanding_velocity rospy std_msgs geometry_msgs
  ```
* Create a scripts directory for your first python ROS node:

  ```
  mkdir ~/catkin_ws/src/commanding_velocity/scripts
  ```
* Build the workspace

  ```
  cd ~/catkin_ws
  catkin_make
  ```

You can see that catkin created a lot of the infrastructure ROS needs to function so you don't have to worry about that any further (for now). The only thing that you have to keep in mind is that **you have to source an environment file every time you open a new terminal**:
```
source ~/catkin_ws/devel/setup.bash
```

## Starting to code
If you are not working on the robot you do need a `roscore` running on your machine:
  ```
  roscore
  ```

Everything will be done in python and spyder. To ensure that spyder knows about ROS, please do not start it from the icon in the short cut panel but from a terminal:
```
source ~/catkin_ws/devel/setup.bash
spyder
```
* Create a new file `Ctrl + N` and save it `Ctrl + S` in `catkin_ws/src/commanding_velocity/scripts` as `command_velocity.py`
* Make the script executable: `chmod a+x ~/catkin_ws/src/commanding_velocity/scripts/command_velocity.py` _only has to be done once_

* Now you can use your new script to start coding.

## Some hints:

### Simple sending out on a topic

Here is a nice object oriented little coding example

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

import rospy
from geometry_msgs.msg import Twist # This is the message type the robot uses for velocities


class CommandVelocity():
    """Driving my robot
    """

    def __init__(self):
        rospy.loginfo("Starting node")
        self.pub = rospy.Publisher("...", Twist) # Creating a publisher with whatever name...
        
    # A function to send velocities until the node is killed
    def send_velocities(self):
        r = rospy.Rate(10) # Setting a rate (hz) at which to publish
        while not rospy.is_shutdown(): # Runnin until killed
            rospy.loginfo("Sending commands")
            twist_msg = Twist() # Creating a new message to send to the robot

            # ... put something relevant into your message

            self.pub.publish(twist_msg) # Sending the message via our publisher
            r.sleep() # Calling sleep to ensure the rate we set above

if __name__ == '__main__':
    rospy.init_node("command_velocity")
    cv = CommandVelocity()
    cv.send_velocities() # Calling the function
    rospy.spin()
```
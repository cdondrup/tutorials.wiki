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

**Spoiler Alert!** [[Code snippet to send Twist messages on a topic|Sending-Twist-messages]]
# Welcome to the Turtlebot tutorial

This Wiki is adapted from the Robotics course work of the [University of Lincoln](http://www.lincoln.ac.uk) from the [L-CAS teaching wiki](https://github.com/LCAS/teaching/wiki/CMP3103M) developed by [Christian Dondrup](http://www.dondrup.net) and [Marc Hanheide](http://www.hanheide.net).

## Tasks

### Task 1: First Steps

This task mostly looks at simulation and setting up our computers and working environments. You should

1. boot into the Virtual box for Linux
1. get used to work with the terminal in Linux: a good starting point is [the official tutorial for beginners](https://help.ubuntu.com/community/UsingTheTerminal). _Please skip the bit about adding a new user._
1. familiarise yourself with the programming environment [Spyder](https://pythonhosted.org/spyder/) ([python intro slides](https://docs.google.com/presentation/d/1zYNBNJngCGD5w5bpJtIxIkYpqjoz5vuVZ4m9nLRuR8A/edit?usp=sharing))
1. get some basic ROS commands and python programming going: the tutorials 1-7 form [the official ROS tutorials](http://wiki.ros.org/ROS/Tutorials). *Please start at 1.3. If prompted for a build version select **catkin** and if asked for a ROS version select **Indigo** *
1. try the simulation following the [[simulator_tutorial]].

### Task 2: First steps with ROS

*If you closed it, start the simulator using the Lab C environment, see the [[simulator_tutorial]] for that* 

1. In a terminal try out the command: `rostopic` you have seen in the ROS tutorials.
1. First run `rostopic -h` in your terminal to see all the options it has (`-h` is always a good idea for any command in a terminal, sometimes it needs `--help` instead). 
1. Run `rostopic list` and discuss with your neighbour what you see. Also try `rostopic echo /odom` and make the robot move in simulation using the keyop. What do you see?
1. Then run `rostopic pub -h` to get more detail about the sub-command `pub`. 
1. Finally, we'll use `rostopic pub` to make the robot move try to develop the following command using the `Tab` key for auto completion (do not directly copy this as it will not work): 

    ```
  rostopic pub /cmd_vel geometry_msgs/Twist "
  linear:
    x: 0.0
    y: 0.0
    z: 0.0
  angular:
    x: 0.0
    y: 0.0
    z: 0.2" -r 1 
    ```

    (You can stop this command by hitting `[Ctrl]-C` on your keyboard!)

1. Watch your turtlebot move. Try to make it go around in a circle by modifying the above command.

**Programming task**

1. Have a look at the tutorial: [how to create a publisher in python](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29). 
1. Now we want to publish a `geometry_msgs/Twist` to `/cmd_vel`.

1. To create a workspace and package and start spyder correctly, please have a look at [[First Turtlebot coding]]

1. Time to code our first Python program using ROS: The goal is (again) to have the turtlebot first go around in a circle, this time from the Python program! **Optional:** When you have accomplished this, the next challenge for you is to make it go in the shape of a square of 1m length each side.

**What to sent to the robot?***

A [`Twist` message](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html) has two parts that are important:
* `Twist.linear`: this has x,y,z components for which you can specify the speed in m/s. Please don't go beyond 0.6
* `Twist.angular`: this also has x,y,z components and determines how quick the robot should rotate around one of the axes in radians/s. Please don't go beyond PI.
To determine which axis you want to move along and turn around, please have a look at the picture below:

![Turtlebot axes](turtlebot_axes.png)

_Red: x, green: y, blue: z_

Good luck!

*Recordings of the relevant parts of the related lecture by [Marc Hanheide](http://www.hanheide.net) can be found on youtube*:

  1. [Use of the commandline tools](https://youtu.be/_2VmTefxCBk)
  2. [Python Programming](https://youtu.be/nHPDBJZWZqo)

### Task 3: Computer Vision with ROS and OpenCV

In this workshop, you shall learn how to 

1. retrieve images from ROS topics
1. convert images into the OpenCV format
1. perform image processing operations on the image
1. (optionally) command the robot based on your image processing output

To get you off the ground quickly, all the source code shown in the lecture is available [online](https://github.com/LCAS/teaching/tree/indigo-devel/cmp3641m-code-fragments/scripts). In particular, have a look at

* [`opencv_intro.py`](https://github.com/cdondrup/tutorials/blob/master/scripts/opencv_intro.py) which shows you how to load an image in OpenCV without ROS and address it. Also look at the official [OpenCV Python tutorials](https://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_tutorials.html) to gain a better understanding
* [`opencv_bridge.py`](https://github.com/cdondrup/tutorials/blob/master/scripts/opencv_bridge.py) showing you how to use [CvBridge](http://wiki.ros.org/cv_bridge/Tutorials/ConvertingBetweenROSImagesAndOpenCVImagesPython) to read image from a topic. 
* [`color_contours.py`](https://github.com/cdondrup/tutorials/blob/master/scripts/color_contours.py) to get an idea about colour slicing as introduced in the lecture. Also read about [Changing Colour Spaces](https://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_imgproc/py_colorspaces/py_colorspaces.html#converting-colorspaces).

#### Tasks

*Make sure you call in a demonstrator to show your achievements to gain those marks*

1. Take the example code fragment [`color_contours.py`](https://github.com/cdondrup/tutorials/blob/master/scripts/color_contours.py). Please modify it so you can read from the camera of one of your two simulated turtlebots in the simulation environment.
1. You shall try write Python code to read images from your robot, display them using OpenCV methods, and try out colour slicing as presented in the example file to segment a coloured object of your choice. Maybe the brightly green-coloured box located on top of each simulated robot?! Try to find suitable parameters to robustly segment that blob and show the output.

### Task 4: Control and more Programming

Combining perception and control to create a closed loop reactive system.

1. Using your colour segmentation, try to find a suitable representation to determine if the green box is on the right or left side of the image. Examples would be:
  * Splitting the image in half. Remember that an image is nothing more than a 2D array. We can use array slicing of python using the (:) operator to split the image from one 640x480 to two 320x480 images. Then you could count the green pixels in either image.
  * Compute the centroid of the contour as described [here](http://docs.opencv.org/master/dd/d49/tutorial_py_contour_features.html#gsc.tab=0) and compare its x value to the centre: `320`.
1. Develope a controller that makes the robot go forward if it sees green at all and also drive to the left if more green is left and to the right if more green is right. You can use fixed twist messages for this which would be called a [Bang-Bang controller](https://en.wikipedia.org/wiki/Bang–bang_control) or calculate the distance of the centroid to the centre of the image to find the correct angle using [atan2](https://docs.python.org/2/library/math.html#math.atan2) to create a [proportional controller](https://en.wikipedia.org/wiki/Proportional_control).
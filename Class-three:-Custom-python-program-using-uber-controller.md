### Class 2 recap:
* How did using the robot go?  Any problems?
Did people accomplish these tasks?  Why or why not?
1. How to use RVIZ
2. How to launch Kinect
3. How to launch telop keyboard
4. Recording a video
--------

Class three: Custom python program using uber controller
* assignment
* sensors
* echo.py
* guided tutorial for making a rospy subscriber

Last week you used open-loop control to program the robot.  The robot implemented actions based on a predetermined program.  

This week you are going to create a reactive controller:
__ based on some sensory input, the robot should take some action __

The lis_pr2_pkg has an interface for using the gripper_sensor_action package.  Write a program using the interface or try to make your own using a rospy subscriber.

### Available Sensors
* kinect point cloud 
* any camera stream
* gripper_sensor action package
  * wrist accelerometer
  * finger pad sensors
* raw accelerometer data
* raw force pad data

### Echo.py -- look at and explain
### Guided tutorial -- rospy subscriber for `/accelerometer/l_gripper_motor`
# someone needs to document this while I run the tutorial

Sanity check: Look at the current values being output by the left gripper accelerometer topic
`rostopic echo /accelerometer/l_gripper_motor`

See acceldemo.py for example of using information from a topic in code

1. Import rospy and the relevant message type

1a. To subscriber to messages on the accelerometer/l_gripper_motor topic you need to know the type of message being published to theat topic. Run the following to find the type:

rostopic info accelerometer/l_gripper_motor

For this example the type is Accelerometer___

2. rospy.init_node("")

3. Make a class with a subscriber member and a callback method

3a. rospy.Subscriber()

3b. In callback put code that you want to run whenever a message is published to your topic

** See [ROS Tutorial](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber(python)) (only Section 2 is relevant) for more guidance on writing a subscriber node in ROS

Debugging:


Suggested programs:
* robot starts with arm in front, if you bump the wrist it moves the arm to a new position
* robot starts with hand open, once you place object in its hand it closes it (gently)
* robot starts dancing whenever it sees a large amount of red and stops when it sees blue 
* visual servoing! robots head tracks a colored blob

### Open ended assignment
Gripper sensor action provides a suite for detecting if an object slipped and has a grasping action to prevent it. It also provides information about different events - finding contact, force being applied, accelerometer toggled.

The gripper sensor action suite subscribes to 2 topics for sensory input:
`/pressure/r_gripper_motor`
`/accelerometer/r_gripper_motor`

Your task is to write a simple subscriber to learn more about the sensor day.  Try to create your own event detector and use it in a reactive program.

![](http://wiki.ros.org/ethercat_hardware/Tutorials/GripperAccelerometer?action=AttachFile&do=get&target=gripper-accelerometer-directions.jpg)



### Class 1 recap:
* How did using the robot go?  Any problems?
* watch video of class 1 dances here: (youtube link)

# Robot visualization, using the kinect, and teleop

1. How to use RVIZ
2. How to launch Kinect
3. How to launch telop keyboard
4. Recording a video


--------

### PR2 Dashboard
`rosrun rqt_pr2_dashboard rqt_pr2_dashboard`

### How to use RVIZ

`rviz` on ariadne computer should load default rviz profile

make modifications and save your profile.  
you can open a custom profile with eg.: `rviz -d ~/.rviz/ari.rviz`

### How to launch kinect

Use the file in lis_pr2_pkg 

On robot run `roslaunch lis_pr2_pkg pr2_launch.launch`

### Teleop keyboard

`roslaunch pr2_teleop teleop_keyboard.launch`

`roslaunch pr2_teleop_general pr2_teleop_general_keyboard.launch`

(if gustavo has it working we will talk about joystick )

### Recording a video

`roslaunch lis_pr2_pkg record_video.launch`

this will save video in lis_pr2_pkg/test.avi .  You can specify a specific output file as:

`roslaunch lis_pr2_pkg record_video.launch filename:=/home/ari/boop.avi`

--------------

### Assignment 2:
* Create a custom rviz profile
* launch the kinect and record a video while driving via teleop
* __optional open ended assignment__: lis_pr2_pkg_experimental has simple vision processing code to detect a table and place bounding boxes around objects. I will host a tutorial on this code on Friday at 4pm. You are welcome to modify/improve it.



------------------------

### Next Class: Custom python program using uber controller
 
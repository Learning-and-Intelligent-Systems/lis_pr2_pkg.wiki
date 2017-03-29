### Project title: Fast switching between Cartesian and Joint Control
* Project members: 
* Project mentors: Gustavo, Michael
* Objective: Write a low level controller that combines 2 robot mechanism controllers: joint_trajectory_action and jtcartesian.
Currently to switch between cartesian and joint control, we have to use pr2_controller_manager which takes a long time.  Integate the 2 controllers by creating a custom command message- this message will allow for both joint commands and cartesian commands, but it will have a variable for joint_control, cartesian_control, or freeze.  The freeze command should stop the arms in their current location regardless of Cartesian or joint command running.

### Project title: Heavy Clustering, finding objects
* Project members: Ferran, Rohan
* Project mentors: ???
* Implement our clustering algorithm on the robot using the kinect, with the robot moving around instead of multiple cameras

### Project title: Pure pursuit end effector trajectory tracking
* Project members: Ari
* Project mentors: Gustavo
* Implement an action interface for the low level jacobian transpose cartesian controller using pure pursuit for smooth 
trajectory tracking.


### Project title: Common parameterized tasks
* Project members: 
* Project mentors: Ari, Caris
* Objective: Make some simple parameter common tasks for the robot 
    * placing
    * high five
    * handshake
    * hold tray

### Project title: Learning to wipe
* Project members: Michael
* Project mentors: Ari, Zi

### Project title: Active learning for pushing with tools
* Project members: Zi
* Project mentors: Ari
* Objective: We analyze the contact force/location/area when pushing objects and train an inverse transition model which predicts the necessary force and contact location pairs (in the form of stochastic samples) given the current robot/object state and goal state with data actively selected by self-supervision. Based on the prediction, we infer the necessary tools to use to achieve the sampled force and contact location while maintaining safety for the robot (e.g. no collision of the gripper with table surface). With the separation of inferring pushing details and inferring the ability of the tools, we achieve the generalization over a variety of tools.
### Project title: NLP Project
* Project members: Alex
* Project mentors: Ari

### Project title: Collision-Free Navigation
* Project members: Caelan
* Objective: Base navigation controller that avoids collisions using octomap.

-----------------------
# Lists of Functions lis_pr2_pkg should have

| feature | project members | project mentor |
|:--|:--|:--|
| cartesian controller |  | Ari | 
| ik service | Caelan | Ari |
| table detection | Caelan, Rohan, Ferran | Ari |
| object detection| Caelan, Rohan, Ferran | Ari |
| force torque integration| | Gustavo|
|RVIZ to Video Stream projection| Clement| Ari |




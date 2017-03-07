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

### Project title: Stochastic Pushing
* Project members: Zi
* Project mentors: Ari

### Project title: NLP Project
* Project members: Alex
* Project mentors: Ari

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




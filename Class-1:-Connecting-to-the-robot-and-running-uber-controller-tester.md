#Connecting to the robot and running uber controller tester

1. safety video (http://www.youtube.com/watch?v=9OQK_h6ZB6Q)
2. rules and procedures (https://projects.csail.mit.edu/pr2/wiki/index.php?title=Rules_and_Procedures)
3. using the demo account
4. run uber controller tester
5. look at uber_controller_tester.py

Steps for running uber controller tester:

1. start E-stop

2. ssh onto robot and start robot launch:

   ```
   robot claim
   robot start
   rosrun lis_pr2_pkg uber_controller_tester.py 
   ```
 
3. To end your session with the robot:

   ```
   robot stop
   robot release
   ```

4. Stop the E-stop

### Assignment: Make the robot dance
 write `scripts/dance_[yourname].py` to create a new robot dance.  
Push your file to github by Sunday night.  
Next week we will run through all dances!


next class: robot visualization, using the kinect, and teleop

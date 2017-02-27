
### Program won't shut down when I use control c
This can happen when the program has a while loop in it. The solution is to add another condition "not rospy.is_shutdown()" in the while condition. 


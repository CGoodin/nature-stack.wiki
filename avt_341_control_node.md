# Control Node
The vehicle control node uses the pure-pursuit algorithm for steering. Algorithm details can be found in ["Implementation of the Pure Pursuit Path Tracking Algorithm"](https://apps.dtic.mil/sti/citations/ADA255524) by Craig Coulter and ["Automatic Steering Methods for Autonomous Automobile Path Tracking"](https://www.ri.cmu.edu/pub_files/2009/2/Automatic_Steering_Methods_for_Autonomous_Automobile_Path_Tracking.pdf)
by Jarrod M. Snider.

A [PID controller](https://en.wikipedia.org/wiki/PID_controller) is used to control the throttle to reach the desired speed.

The control algorithm uses the current vehicle state, recieved as an odometry message, and the current local path to calculate a vehicle control command, delivered as a twist message.

## Subuscribed Topics
* *avt_341/odometry* ([nav_msgs/Odometry](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Odometry.html)) Vehicle odometry from real-time-kinematic or other localization sensor.
* *avt_341/local_path* ([nav_msgs/Path](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Path.html)) Local path with obstacle avoidance and safe steering properties.

## Published Topics
* *avt_341/cmd_vel* ([geometry_msgs/Twist](https://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) Output driving command.
  * throttle = *cmd_vel.linear.x*
  * braking = *cmd_vel.linear.y*
  * steering = *cmd_vel.angular.z*

## Parameters
* *~wheelbase* (double, default: 2.6) Front-axle to rear-axle length of the vehicle, in meters.
* *~vehicle_mavs_steer_angle_degrees* (double, default: 25.0) Maximum steering angle of the vehicle in degrees.
* *~vehicle_speed* (double, default: 5.0) The disred speed in m/s.
* *~steering_coefficient* (double, default: 2.0) Higher value equals smoother steering, lower gives more agressive steering.
* *~throttle_coefficient* (double, default: 1.0) Scale factor for the output of the throttle. >1.0 makes the acceleration more agressive, <1.0 makes the acceleration more sluggish
* *~throttle_kp* (double, default: 0.09) Proportional coefficient for the PID speed controller
* *~throttle_ki* (double, default: 0.01) Integral coefficient for the PID speed controller
* *~throttle_kd* (double, default: 0.16) Derivative coefficient for the PID speed controller
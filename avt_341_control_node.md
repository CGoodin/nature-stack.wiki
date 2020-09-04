# Control Node
The vehicle control node uses the pure-pursuit algorithm. Algorithm details can be found in ["Implementation of the Pure Pursuit Path Tracking Algorithm"](https://apps.dtic.mil/sti/citations/ADA255524) by Craig Coulter and ["Automatic Steering Methods for Autonomous Automobile Path Tracking"](https://www.ri.cmu.edu/pub_files/2009/2/Automatic_Steering_Methods_for_Autonomous_Automobile_Path_Tracking.pdf)
by Jarrod M. Snider.

The control algorithm uses the current vehicle state, recieved as an odometry message, and the current local path to calculate a vehicle control command, delivered as a twist message.


## Node Overview
### Subuscribed Topics
* *avt_341/odometry* ([nav_msgs/Odometry](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Odometry.html)) Vehicle odometry from real-time-kinematic or other localization sensor.
* *avt_341/local_path* ([nav_msgs/Path](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Path.html)) Local path with obstacle avoidance and safe steering properties.

### Published Topics
* *avt_341/cmd_vel* ([geometry_msgs/Twist](https://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) Output driving command.
  * throttle = *cmd_vel.linear.x*
  * braking = *cmd_vel.linear.y*
  * steering = *cmd_vel.angular.z*

### Parameters

* *~wheelbase* (double, default: 2.6) Front-axle to rear-axle length of the vehicle, in meters.
* *~vehicle_mavs_steer_angle_degrees* (double, default: 25.0) Maximum steering angle of the vehicle in degrees.
* *~vehicle_speed* (double, default: 5.0) The disred speed in m/s.
* *~steering_coefficient* (double, default: 2.0) Higher value equals smoother steering, lower gives more agressive steering.

### Launch File
An example launch file entry for the vehicle control node is given below.
```xml
<node name="vehicle_control_node" pkg="avt_341" type="avt_341_control_node" required="true" output="screen" >
  <param name="vehicle_wheelbase" value="2.0" />
  <param name="vehicle_max_steer_angle_degrees" value="30.0" />
  <param name="steering_coefficient" value="2.5" />
  <param name="vehicle_speed" value="5.0" />
</node>
```
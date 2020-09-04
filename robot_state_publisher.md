# Robot State Publisher Node
This node publishes the current robot state to the transform tree. It uses the vehicle configuration defined in the [URDF file](wiki/robot_configuration).

## Subuscribed Topics
* *avt_341/odometry* ([nav_msgs/Odometry](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Odometry.html)) Vehicle odometry from real-time-kinematic or other localization sensor.

## Published Topics
* *joint_states* ([sensor_msgs/JointState](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/JointState.html)) 

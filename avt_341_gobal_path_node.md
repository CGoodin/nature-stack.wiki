# Global Path Node
The global path node publishes a set of user-defined waypoints that are used by the local planner as the desired center-line for the local path.

The waypoints are provided in a YAML file, which must be loaded by the ROS parameter server when the simulation is run.

The global path node also monitors the vehicle odometry to check when the simulation is complete. When the vehicle reaches the final waypoint, the simulation is complete and the global path node will shut down.

## Node Overview
### Subuscribed Topics
* *avt_341/odometry* ([nav_msgs/Odometry](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Odometry.html)) Vehicle odometry from real-time-kinematic or other localization sensor.

### Published Topics
* *avt_341/global_path* ([nav_msgs/Path](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Path.html)) Global path defined by user as waypoints in East-North-Up coordinates.

### Parameters

* *waypoints_x* ([double]) X-coordinates of the waypoints list, in local ENU coordinates.
* *waypoints_y* ([double]) Y-coordinates of the waypoints list, in local ENU coordinates.
* *~goal_dist* (double, default: 3.0) The minimum distance from the final goal the vehicle must reach to complete the simulation, in meters.

### Launch File
The launch file must contain an entry to load te waypoints and an entry to start the node.
```xml
<rosparam file="$(find avt_341)/config/waypoints.yaml" />

<node name="global_path_node" pkg="avt_341" type="avt_341_global_path_node" required="true" output="screen" >
  <param name="goal_dist" value="4.0" /> 
</node>
```
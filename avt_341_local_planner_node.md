# Local Planner Node
The local planning algorithm is a spline-based planner for local path planning. The algorithm is based on ["Dynamic path planning for autonomous driving on various roads with avoidance of static and moving obstacles" by Hu, Chen, Tang, Cao, and He](https://www.sciencedirect.com/science/article/pii/S0888327017303825?casa_token=jvXhlTgKFVQAAAAA:jnnYnooDkS3Tp8Sj0DoMQPNGtEGCB4Bp2IWNZrKKoTTTju5mxpaeBUGv6EVYKzqHKId_k1-caLIn).

The planning algorithm requires a road centerline to follow. In the off-road case, the road centerline is assumed to be the "global path" published by the [global path node](wiki/avt_341_global_path.md).


## Node Overview
### Subuscribed Topics
* *avt_341/odometry* ([nav_msgs/Odometry](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Odometry.html)) Vehicle odometry from real-time-kinematic or other localization sensor.
* *avt_341/occupancy_grid* ([nav_msgs/OccupancyGrid](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/OccupancyGrid.html)) Grid showing obstacle locations.
* *avt_341/global_path* ([nav_msgs/Path](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Path.html)) Global path defined by user as waypoints in East-North-Up coordinates.

### Published Topics
* *avt_341/local_path* ([nav_msgs/Path](http://docs.ros.org/kinetic/api/nav_msgs/html/msg/Path.html)) Local path with obstacle avoidance and safe steering properties.

### Parameters

* *~path_look_ahead* (double, default: 15.0) Defines how far along the global path the planner should look for calculating obstacle avoidance and comfort planning.
* *~vehicle_width* (double, default: 3.0) The width of the vehicle in meters.
* *~num_paths* (int, default: 31) The number of candidate paths to generate. More paths will result in a more optimal solution, but increase the computation time.
* *~max_steer_angle* (double, default: 0.5) The maximum desired steering angle of the vehicle, in radians.
* *~output_path_step* (double, default: 0.5) The spacing between points in the output path, in meters. 
* *~path_integration_step* (double, default: 0.35) The discretization step along the global path. Lower values will give more accurate calculations but be slower.
* *~dilation_factor* (int, default: 0) The number of cells to expand around each obstacle. Provides a safety buffer around obstacles.
* *~trim_path* (bool, default: false) Reduce the length of the global path to only include points near the vehicle.
* *~display* (bool, default: false) Display the map and calculated paths in an Xwindow.
* *~rate* (double, default: 50.0) The rate in Hz at which the calculation will run.
* *~w_c* (double, default: 0.2) The "comfort" weight for the path cost.
* *~w_s* (double, default: 0.2) The "static safety" weight for the path cost.
* *~w_d* (double, default: 0.2) The "dynamic safety" weight for the path cost.
* *~w_r* (double, default: 0.4) The "path deviation" weight for the path cost.


### Launch File
An example launch file entry for the local planner is given below.
```xml
<node name="local_planner_node" pkg="avt_341" type="avt_341_local_planner_node" output="screen" required="true" >
    <param name="path_look_ahead" value="40.0" /> 
    <param name="vehicle_width" value="3.0" />
    <param name="num_paths" value="21" />
    <param name="max_steer_angle" value="0.43" />
    <param name="output_path_step" value="0.5" />
    <param name="path_integration_step" value="0.25" />
    <param name="dilation_factor" value="2" />
    <param name="w_c" value="0.3" />
    <param name="w_s" value="0.5" />
    <param name="w_d" value="0.0" />
    <param name="w_r" value="0.2" /> 
    <param name="rate" value="10.0" />
    <param name="trim_path" value="false" />
    <param name="display" value="true" />
</node>
```
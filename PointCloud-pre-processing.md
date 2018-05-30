This example takes PointCloud data and performes simple pre processing, compose of:

1. Voxelgrid filter: Which will downsample the incomming PointCloud and remove NaN 
2. Stadistical Outliner Removal filter:  Which will remove noisy data from the PointCloud

You will also be able to tune the pre processing parameters in order to get the best filtering outcome for your specific camera raw output.

# Running the Example
You can test this example with your real camera output or with a simulated camera one, in this case we will show how to test it with the RS200 simulated camera and a simple tabletop scenareo.

Setup simulated scenareo and camera 
```
# Launching simulated camera
roslaunch robot_eyes rs200_simulation.launch
```
_Note: If you want to pre-process your real camera output be sure to set it up to output a sensor_msgs/PointCloud2 message to a specific topic_

Launch the preprocessing Nodelets 
```
roslaunch robot_eyes pointcloud_pre_processing.launch tunning:=true
```
_Note: If your will be using a real camera set another launch parameter next to the `tunning` parameter indicating the sensor_msgs/PointCloud2 topic containing your camera PointCloud: `input_topic:=<REAL_CAMERA_TOPIC>`_

## Expected output
The _rs200_simulation.launch_ file will open Rviz with the adecuate GUI configuation for displaying the input Point Cloud, and the _rqt_rqt_reconfigure_ GUI will also come up showing active nodes.

In order to see dynamicly the output from the filter Nodelets, on the PointCloud2 pannel of Rviz change thhe active topic to `voxelgrid/output` or `<input_cloud_topic>/filtered`, the first one will show the output of the voxelgrid Nodelet and the second the output of both the Voxelgrid and Stadistical Outliner Removal Nodelets.


<img src="https://user-images.githubusercontent.com/8356912/40696677-6974ddb0-638c-11e8-9c3c-31b735728e1a.png" height="280"/>

<img src="https://user-images.githubusercontent.com/8356912/40696679-69acafa6-638c-11e8-9118-d88feac7edca.png" height="280"/>

_Voxelgrid downsampling output     ------------     Stadistical Outliner Removal output_
## Tunning the filtering parameters

If you set the `tunning` launch parameter to `true` the rqt_reconfigure GUI will pop-up. By choosing one of the two Nodelets listed on the left container, you will be able to visualize which Node's parameters can be modified dinamicly, and see the effect in real time on the output from the filters in Rviz.

<img src="https://user-images.githubusercontent.com/8356912/40696678-69918348-638c-11e8-9d07-91f37d3d17e7.png" width="500"/>

## Understanding the example

Lets have a look at the `pointcloud_pre_processing.launch` file, focusing on the important stuff.

First configure the logging format (optional), setup the launching arguments (not important for now) and launch the nodelet manager node, which will administrate the Nodelets to run (see [starting steps](https://github.com/Danfoa/robot_eyes/wiki/Starting-Steps) for more information).
```
  <env name="ROSCONSOLE_FORMAT" value="[${severity}] [${node}]: ${message}"/>
    
  <node pkg="nodelet" type="nodelet" name="pcl_pre_processing" args="manager" output="screen" />

  <arg name="tunning" default="false"/>
  <arg name="input_topic" default="/realsense/camera/depth_registered/points"/>
```
Then we launch the first Nodelet, the Voxelgrid filter:
```
  <node pkg="nodelet" type="nodelet" name="voxel_grid" args="load pcl/VoxelGrid pcl_pre_processing" output="screen">
    <remap from="~input" to="$(arg input_topic)" />
    <rosparam>
      # Dynamic parameters
      leaf_size: 0.01               # The size of a leaf (on x,y,z) used for downsampling. Range: 0.0 to 1.0
      filter_field_name: z          # The field name used for filtering; z axis points out from the camera, meaning is the depth dimension.
      filter_limit_min: 0.35        # The minimum allowed field value a point will be considered from Range: -1000.0 to 1000.0 
      filter_limit_max: 3.7         # The maximum allowed field value a point will be considered from Range: -1000.0 to 1000.0 
      filter_limit_negative: false  # Set to true if we want to return the data outside [filter_limit_min; filter_limit_max]
      keep_organized: false         # Keep cloud structure; if set to true NaNs points will be kept.
      # Static parameters
      max_queue_size: 1             # Incomming messages queue/buffer (process always newest cloud).
    </rosparam>
  </node>
```
Besides the normal ay of launching Nodelets, its important to notice the remapping of the `input` argument in order to indicate the nodelet from which topic is the input comming from, and the general `rosparam` block which will load private parameters that will be used by the Node/Nodelet during operation. The voxelgrid filter will downsample and clean the input cloud, downsampling comes in handy when the cloud data is to big, since post processing algorithms will require a lot of computational time and CPU resources. More information about the voxelgrid filter can be found [here]().   
```
  <node pkg="nodelet" type="nodelet" name="stadistical_outliner_removal" args="load pcl/StatisticalOutlierRemoval  pcl_pre_processing" output="screen">
    <remap from="~input" to="/voxel_grid/output" />
    <remap from="~output" to="$(input_topic)/filtered" />
    <rosparam>
      # Dynamic paramerers
      mean_k: 20                    # The number of points to use for mean distance estimation Range: 2 to 100 
      stddev: 1.8                   # The standard deviation multiplier threshold. All points outside the mean +- sigma * std_mul will be considered outliers. Range: 0.0 to 5.0 
      max_queue_size: 1             # Incomming messages queue.
    </rosparam>
  </node>
```
The stadistical outliner removal method will will use PointCloud search methods to analyse the distance from each point to its `mean_k` nearest neightboors, and use normal distribution analysis to determine if the point is an outliner or not. This algorithm is used to reduce the noise in depth data, where noise is mostly present as random points in the space which do not belong to any specific body of points, and thus the mean distance of a point of noise will be different from a point belonging to a solid body. More information about the algorithm can be found [here]()

```
  <group if="$(arg tunning)">
    <node name="pre_processing_config" pkg="rqt_reconfigure" type="rqt_reconfigure"/>
  </group>
</launch>
``` 
Here we launch the rqt_reconfigure Node which will spawn the GUI for diinamicly tunning parameters.
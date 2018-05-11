# Cloud Colorer Node
This Node uses a point cloud message and an array of cloud points indices indicating cluster inliners (points belonging to a cluster), to generate a cloud with clusters colored for visualization purposes. 

![cloud_colorer](https://user-images.githubusercontent.com/8356912/39875019-09cdb906-5435-11e8-9a47-3729a2554d81.png)

* **Methods:**
  
  `void colorCloud( const robot_eyes::segmented_cloud )`
  
  This method is used as callback for the main subscriber of the `cloud_colorer` node, the topic to which this method responds to uses message of type `robot_eyes/msg/segmented_cloud`,and uses the cluster inliers information to color and publisih the cloud to visualize clusters graphically.

## Subscribers
* "`input`": This is the only subscriber for the Node, the topic name is a console line argument. 
    * Topic message type: `robot_eyes/msg/segmented_cloud`.
    * Callback method: `colorCloud`.
    * Message Buffer size: `1`.
## Publishers
* "`input/cluster_colored`": This is the only publisher for the Node, the topic name is dependent on the "`input`" console line argument. 
    * Topic message type: `sensor_msgs/PointCloud2`.
    * Message Buffer size: `1`.

## Launching
The node has only one console line argument; "`input`" which is the name of the input topic, this name is used as output topic name as "_`input`/cluster_colored_"
```
  <node pkg="robot_eyes" type="cloud_colorer" name="cloud_colorer"
            args="input:=/robot_eyes/plane_segmented_cloud"/>
```

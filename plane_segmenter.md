# Plane Segmenter Node

This Node uses a point cloud message and RANSAC algorithm to find planar component in the cloud, publishing an array of models inliners indices (points belonging to each planar components found). 

![plane_segmented](https://user-images.githubusercontent.com/8356912/39875020-09f349d2-5435-11e8-8f5f-28ae623d0e73.png)

* **Methods:**
  
  `void segment( const sensor_msgs::PointCloud2ConstPtr cloud_msg )`
  
  This method is the callback method from a subscriber to a PointCloud2 topic. It will mantain the structure/order of the input pointcloud while searching for plane components using RANSAC algorithm to fit plannar models. It will publish a `robot_eyes/msg/segmented_cloud` message with the original cloud and an array of found models inliers indices.

  * Parameters
    - cloud_msg: `sensor_msgs/PointCloud2` message containing the pointcloud to segment. 


## Subscribers
* "`input`": This is the only subscriber for the Node, the topic name is a console line argument. S
    * Topic message type: `sensor_msgs/PointCloud2`.
    * Callback method: `segment`.
    * Message Buffer size: `1`.
## Publishers
* "`output`": This is the only publisher for the Node, the topic name is dependent on the "`output`" console line argument. 
    * Topic message type: `robot_eyes/msg/segmented_cloud`.
    * Message Buffer size: `1`.

## Launching
The node receive as parameters the subscriber ("`input`") and publisher ("`output`") topics names.
```
  <node pkg="robot_eyes" type="plane_segmenter" name="plane_segmenter" 
        args="input:=/realsense/camera/depth_registered/points
              output:=/robot_eyes/plane_segmented_cloud"/>
```

![plannar_segmentation](https://user-images.githubusercontent.com/8356912/40269511-3821775e-5b45-11e8-9431-cc66e41db78b.png)
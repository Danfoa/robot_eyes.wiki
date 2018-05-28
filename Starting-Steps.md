Before operation and development for this repository, there are a series of concepts and theory that is recommended to be understood.
# [PCL](http://www.pointclouds.org/about/)
_PCL framework contains numerous state-of-the art algorithms including filtering, feature estimation, surface reconstruction, registration, model fitting and segmentation. These algorithms can be used, for example, to filter outliers from noisy data, stitch 3D point clouds together, segment relevant parts of a scene, extract keypoints and compute descriptors to recognize objects in the world based on their geometric appearance, and create surfaces from point clouds and visualize them -- to name a few_.

This framework is used as backbone of this project due to its great library of functions, documentation and support, besides its provides a guideline for structured further development.
 
## PCL + ROS

PCL has a support package for ROS, which works as a wrapper for the PCL libraries, it provides documentation, tutorials and examples.

### sensor_msgs::PointCloud2

### PCL PointT structures

# [Nodes](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes) and [Nodelts](http://wiki.ros.org/nodelet)
_Nodelets are the main structure used on 3D sensor data processing applications_

Nodes are the standard way of running algorithms in ROS, nevertheless its implementation faces a series of disadvantages when the data stream between Nodes is high/heavy, since bandwidth consumption is high and several copy paste operations of data are performed while messaging. Specifically for applications where 3D sensor data is being processed in-between several nodes this issues tend to increase computation time and use of memory.

In order to solve this the [Nodelet](http://wiki.ros.org/nodelet) package, provides a way to run multiple algorithms on a single machine, in a single process, without incurring copy costs when passing messages intraprocess. `roscpp` has optimizations to do zero copy pointer passing between publish and subscribe calls within the same node.

Hint: [Lenting Jopephs's book - Mastering ROS for robotics programming](http://pdf.th7.cn/down/files/1603/Mastering%20ROS%20for%20Robotics%20Programming.pdf) has a good explanation of Nodelets and how to use them. 


### [NodeletLazy](http://docs.ros.org/jade/api/nodelet_topic_tools/html/classnodelet__topic__tools_1_1NodeletLazy.html)

Lazy Nodelets are important to reduce CPU load while performing processes which require high computational requirements (like processing PointClouds). NodeletsLazy is a Nodelet that automatically subscribe/unsubscribe to topics according to subscription of advertised topics, meaning that the Node will not start processing any input data unless the output advertise publisher have registered subscribers, since It's important not to subscribe topic if no output is required.

NodeletLazy's methods [`subscribe`](http://docs.ros.org/jade/api/nodelet_topic_tools/html/classnodelet__topic__tools_1_1NodeletLazy.html#a2acd8a0e8bb7fb545f86c9996342d277) and [`unsubscribe`](http://docs.ros.org/jade/api/nodelet_topic_tools/html/classnodelet__topic__tools_1_1NodeletLazy.html#ae21c75b99fa853210bf9a49e15fa8571) are callbacks that lets the Nodelet know when its publisher topic has a registered subscriber and when the subscription ends, respectively.

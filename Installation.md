The following section will explain the required steps to bring the project to work. 

Initially this repository support ROS Kinetic and newer distributions.
## Prerequisites 
* **ROS Kinetic**: For obtaining and configuring ROS follow the installation instructions for [full-desktop kinetic installation](http://wiki.ros.org/kinetic/Installation/Ubuntu).
* **Catkin workspace**: If you don't have a workspace already configured follow this [instructions](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) to create one (it is recommended to create it in a directory where you have full access permissions).
* **PCL**: Installation instructions for PCL can be found [here]() 
* **Gazebo**: Gazebo packages are required if simulation is going to be performed, it usually comes by default with the [full-desktop kinetic installation](http://wiki.ros.org/kinetic/Installation/Ubuntu)
## Required Repositories

Clone [this](https://github.com/Danfoa/invite-robotics) and the following repositories in your catkin workspace: 
* [gazebo_realsense_plugin](This is a repository containing gazebo plugin definition for the Intel realsense RS200 camera, this is required for simulating the RS200 camera)
* TO-DO: Repositories required for real operation of the RS200 camera.

## Dependencies 
Run the following commands on your terminal:
```
# Install third party dependencies
sudo apt-get update
# Move to root of workspace
cd [path_to_your_catkin_package]
# Install all dependencies of packages in workspace
rosdep install --from-paths src --ignore-src -r -y
```

## Build catkin workspace
To check that all dependencies were installed, type the following commands on your terminal.
```
# Move to root of workspace
cd [path_to_your_catkin_package]
# Build catkin workspace, this will compile all node files and check for dependencies errors
catkin_make
```
### Install missing dependencies
If the catkin build fail, it occurs usually to missing package dependencies or missing third party (non-ros) packages. When this occurs the build log in the terminal indicates the name of the package dependency that it is missing, then try:
```
sudo apt-get update ros-[ros-distro]-[package-name]
# separate the package name words with a '-'
```   
If package is not found it is probably a third party dependency, google the name of the package and search for installation instructions :s.


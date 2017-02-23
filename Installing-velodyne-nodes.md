## Installing velodyne nodes
Velodyne is a collection of ROS packages supporting Velodyne high definition 3D LIDARs. They produce a ROS Topic '/velodyne_points' of [PointCloud2](http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud2.html) type containning
Updated wiki can be found here : http://ros.org/wiki/velodyne
#### Required ros packages :
* diagnostic-updater
```
sudo apt-get install ros-indigo-diagnostic-updater
```
* angles
```
sudo apt-get install ros-indigo-angles
```
#### Required libraries :
* libyaml-cpp-dev
```
sudo apt-get install libyaml-cpp-dev
```
* libpcap-dev
```
sudo apt-get install libpcap-dev
```

### Velodyne nodes
in 'catkin_ws/src/'
```
git clone https://github.com/ros-drivers/velodyne.git
```
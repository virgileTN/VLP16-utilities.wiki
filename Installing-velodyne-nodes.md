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
Then run 
```
catkin_make
```
## Running VLP16 lidar reader
This node reads broadcasted data from the sensor and publish them to **/velodyne_points** 
```
roslaunch velodyne_pointcloud VLP16_points.launch calibration:=/home/virgile/vlp16cf.yaml
```
As you can see, it need a **calibration file** provided by constructor in the USB stick as an XML file. You have to convert it into YAML like that : 
```
rosrun velodyne_pointcloud gen_calibration.py 32db.xml
``` 
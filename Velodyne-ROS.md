Velodyne is a collection of ROS packages supporting Velodyne high definition 3D LIDARs. They produce a ROS Topic '/velodyne_points' of [PointCloud2](http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud2.html) type containning
Updated wiki can be found here : http://ros.org/wiki/velodyne
#Network configuration
Your ip need to be static and set to 192.168.1.X (X cannot be 201 if the VLP is set so). the mask must be set to /24 or 255.255.255.0.
#Quick way with Docker
You need to have docker installed : [docker install](https://github.com/virgileTN/VLP16-utilities/wiki/Docker#docker-install).  

Then run the container :
```
docker run -it \
        --rm \
        --net host \
        virgiletn/ros-kinetic-vlp16
```
The container will automatically use default calibration file (for the vlp i'm currently using).  
# Classic way (Install on computer)
#### Required ros packages :
* diagnostic-updater
```
sudo apt-get install ros-kinetic-diagnostic-updater
```
* angles
```
sudo apt-get install ros-kinetic-angles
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
#How to run it
## Running VLP16 lidar reader
This node reads broadcasted data from the sensor and publish them to **/velodyne_points** 
###Launching the node
```
roslaunch velodyne_pointcloud VLP16_points.launch calibration:=/pathTo/vlp16cf.yaml
```
As you can see, it need a **calibration file** provided by constructor in the USB stick as an XML file. You have to convert it into YAML like that : 
```
rosrun velodyne_pointcloud gen_calibration.py 16db.xml
```
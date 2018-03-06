# Network Usage :
There is several ways to use VLP16 data. The Lidar can broadcast two types of packets on is own network :
- Position packets (position provided by gps if granted)
- Data packets (Lidar ranges and intensities)

The ROS node who handles networks messages convert them to [PointCloud2](http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud2.html) messages published on '/Velodyne_points' topic.

The following table gives several measurements and data obtained respectively by Documentation (DOC), capturing packets with Wireshark (Network) and using rostopic bw and hz tools (ROS).


|                      	| DOC    	|        	| Network 	|       	| Ros    	|         	|
|----------------------	|--------	|--------	|---------	|-------	|--------	|---------	|
|                      	| Single 	| Dual   	| Single  	| Dual  	| Single 	| Dual    	|
| Bandwidth(MB)        	| ~1      	| ~2     	| 1.1 (data only)     	| 2.08 (data only) 	| 6      	| 12      	|
| Data packet size     	| 1248B  	| 1248B  	| 1248B   	| 1248B 	| 0.6MB  	| 0.75MB  	|
| Position packet size 	| 554B   	| 554B   	| 554B    	| 554B  	|      - 	|       - 	|
| Frequency (Hz)       	|      754 	|      1508 	| 900     	| 1700  	| 10     	| 16      	|

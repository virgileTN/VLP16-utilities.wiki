Blam require [gtsam](https://research.cc.gatech.edu/borg/gtsam) and [ROS](http://www.ros.org/) indigo *or newer*. It turns out that Blam is not compiling with **Kinetic** for me. Don't worry, it's possible to get it work with kinetic through ros-indigo docker container. 

## Installing Blam (on a commputer with ros indigo installed)
###Installing gtsam lib (latest as described in blam instructions)
```
git clone https://bitbucket.org/gtborg/gtsam.git

mkdir gtsam/build/ && cd gtsam/build/

cmake ..

make install
```
That may take a while...
###Installing required ros-packages : 
```
sudo apt-get install libeigen3-dev
sudo apt-get install ros-indigo-pcl-ros
```

##Installing Blam 
Where you want (you should avoid catkin workspace, Blam is creating this own catkin_workspaces, not sure how that affect the process) 
```
git clone https://github.com/erik-nelson/blam.git
cd blam/
./update
```
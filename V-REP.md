#User Manual (pro and edu version)
[http://www.coppeliarobotics.com/helpFiles/index.html](http://www.coppeliarobotics.com/helpFiles/index.html)

#Install 
##Quick Way 
Just run the install script (will also try to install ros-kinetic and required tools).
```
 bash scripts/vrep-kinetic-install.sh
```
It will 
* Install ros-kinetic
* Install old ros building tools (required for building vrep rosInterface)
* Download and install vrep v3.3.2 64bits
* Install [saxon XSLT](http://saxon.sourceforge.net/)
* Initialize your catkin_ws/
* Build rosInterface plugin for vrep
* Copy generated files into VREP directory

#Usage
Run the starting script from the top directory: 
```
./vrep.sh
```

#Adding VLP16
Just grab it from components/sensors

#Using rosInterface
Loading of compiled Ros plugins failed, so i compiled them again : 
need to copy directory /VREP/programming/ros_packages to your catkin_ws.

Joystick drivers package is required : 
```
sudo apt-get install ros-kinetic-joystick-drivers
```

Then in catkin_ws/
```
export VREP_ROOT=~/path/to/v_rep/folder
```
